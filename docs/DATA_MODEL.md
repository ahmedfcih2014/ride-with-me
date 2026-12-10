We'll use document based db + SQL DB.<br>
When we need the schemaless paradigm will depends on documents, and when needs for ACID and its common concepts will depends on SQL

Each entity is read and written only by its owning backend module ([Architecture §2](ARCHITECTURE.md#2-backend-modules)). Outside the Account module, passengers and drivers are identified by their **profile ID**.

| Module | Entities |
|---|---|
| Account | Users, PassengerProfile, DriverProfile, Admin; Redis: OTPs, reset tokens |
| Ride | Ride, RideOffer, RideStatusAudit; Redis: `drivers:geo`, `drivers:lastseen` |
| Invoice | Invoice, PaymentTransaction, invoice_payment_transaction |
| Lookup | ProfileLevel, Country, CarType, CarMake, RideType (+ Redis cache) |
| Promotion | Promotion |

**Money rule.** All money has 2 decimals. In MongoDB it is stored as `Number` (`milePrice`, fees, `cappedDiscount`, `acceptedPrice`, `RideOffer.price`), and in MySQL as `DECIMAL(10,2)`. Entered values must have at most 2 decimals. Computed values go through `round2`, or `ceil2` for the minimum offer ([Architecture §6.1](ARCHITECTURE.md#61-invoice)).

**Lookups are soft-deleted.** Every lookup has `isActive Boolean` (default true). "Delete" sets it to false, so rides and profiles never point at a missing document. Existing references are kept and stay readable. The apps list only active entries, and a new write that sends an inactive entry (RideType on request, Country on register, CarMake / CarType on a driver profile update) gets `422`; a field that is not changed is not checked.

**Seed.** The backend creates the first Manager admin (from env vars) and a default ProfileLevel on start, if they are missing ([Architecture §10](ARCHITECTURE.md#10-deployment-code-layout-logging)).

```mermaid
erDiagram
    Users ||--o| PassengerProfile : has
    Users ||--o| DriverProfile : has
    Users }o--|| Country : mobileCountry
    PassengerProfile }o--|| ProfileLevel : level
    DriverProfile }o--|| ProfileLevel : level
    DriverProfile }o--|| CarMake : carMake
    DriverProfile }o--|| CarType : carType
    Ride }o--|| RideType : rideType
    Ride }o--o| Promotion : promotion
    Ride }o--|| PassengerProfile : passenger
    Ride }o--o| DriverProfile : driver
    Ride ||--o{ RideOffer : offers
    RideOffer }o--|| DriverProfile : driver
    Ride ||--|{ RideStatusAudit : history
    Ride ||--o{ Invoice : "rideId (MySQL)"
    Invoice ||--o{ invoice_payment_transaction : ""
    PaymentTransaction ||--|{ invoice_payment_transaction : ""
```
`Ride → Invoice` crosses stores (MongoDB → MySQL): it is a string ID, not a foreign key. `Invoice.profileId` and `PaymentTransaction.profileId` point at a passenger or driver profile the same way.

# Documents

## ProfileLevel
- id ObjectID
- name String
- benefits Array[String]
- isDefault Boolean, exactly one level is the default given on registration; the default level cannot be deactivated
- isActive Boolean

## Country
- id ObjectID
- name String
- mobileCode String
- isActive Boolean

## CarType
- id ObjectID
- name String
- isActive Boolean

## CarMake
- id ObjectID
- name String
- isActive Boolean

## Users
- id ObjectID
- name String
- mobile String, normalised before save and before the unique check: digits only, no leading `0`
- mobileCountry Country
- password String, bcrypt hash
- profileType ENUM [passenger, driver], a fixed enum (not an editable lookup)
- isActive Boolean
- createdAt Date

Register writes `Users` and the matching profile in one Mongo transaction.

## PassengerProfile
- id ObjectID
- user User
- pictureUrl String, nullable
- level ProfileLevel

## DriverProfile
- id ObjectID
- user User
- pictureUrl String, nullable
- level ProfileLevel
- availableForRides Boolean, display only; who is searchable is decided in Redis ([Architecture §4](ARCHITECTURE.md#4-driver-availability-and-search-ride-module))
- carMake CarMake
- carManufacturerYear Number
- carType CarType

A driver's rating is not stored; it is computed on read as the average of `rateDriver` over their `Rated` rides.

## RideType
- id ObjectID
- name String
- pictureUrl String
- milePrice Number
- waitingMinutesIncluded Number
- extraWaitingMinutePrice Number, charged per minute the passenger is late after the driver arrived at pickup and `waitingMinutesIncluded` passed
- cancellationPassengerFees Number, charged to the passenger as an unpaid Cancellation invoice
- cancellationDriverFees Number, charged to the driver as an unpaid Cancellation invoice
- isActive Boolean

## Promotion
- id ObjectID
- code String, unique
- discountPercentage Number, 0..100, applied on the invoice `total` (VAT excluded)
- cappedDiscount Number, max discount amount per invoice

General for now (any passenger can use any code); expected to evolve (validity dates, usage limits, targeting by level, ...).

## Point
- lat String, kept as String so no precision is lost/missed (converted to Number only for calculations)
- lng String, same as `lat`

## Ride
- id ObjectID
- rideType RideType
- rideTypeSnapshot Json
- passenger PassengerProfile
- driver DriverProfile, **absent** (not null) until an offer is accepted, so the partial unique index below ignores unassigned rides
- notifiedDrivers Array[DriverProfile], the drivers who received the request; only they may offer, and they get `ride.closed`
- pickupPoint Point
- dropoffPoint Point
- distanceMile Number, route distance from Google Maps at request time
- extraWaitingMinute Number, nullable; set when the ride starts
- acceptedPrice Number, nullable; the driver's offer accepted by the passenger (must be >= `minOffer` = ceil2(`milePrice` x `distanceMile`)), used in the invoice
- rateCar Number, nullable, 1..5 set by passenger after completion
- rateDriver Number, nullable, 1..5 set by passenger after completion
- paymentMethod ENUM [cash, online], chosen by the passenger at request time
- promotion Promotion, nullable, optional code entered by the passenger at request time
- promotionSnapshot Json, nullable, copy of the promotion at request time (like `rideTypeSnapshot`)
- status ENUM [Created, Pending, WaitingDriver, DriverArrived, Ongoing, Arrived, Completed, Cancelled, Rated]
- active Boolean, true from `Created` until `Completed` or `Cancelled`
- cancelledBy ENUM [passenger, driver, admin], nullable; `admin` = force-closed by an admin (no fee)
- cancellationFeePayer ENUM [passenger, driver], absent when no fee is charged; decided in the cancel transaction. Usually the canceller; `passenger` when a driver cancels a no-show (in `DriverArrived` after `waitingMinutesIncluded`). Tells `createCancellation` and the sweep who owes the Cancellation invoice.
- createdAt Date
- updatedAt Date
- closedAt Date, nullable; set on `Completed` or `Cancelled`
- invoiceSynced Boolean, absent while the ride is active. Set on close: `false` when an Invoice call is needed (finalize, cancellation fee, or voiding the ride invoice of a force-closed ride), `true` when none is. Set to `true` once the call succeeds. The sweep job picks rides with `invoiceSynced = false`.

## RideOffer
- id ObjectID
- ride Ride
- driver DriverProfile
- price Number, at most 2 decimals, must be >= `minOffer` = ceil2(`milePrice` x `distanceMile`) from `rideTypeSnapshot`
- isAccepted Boolean
- createdAt Date
- expiresAt Date, nullable. Set to `createdAt` + 15 minutes; a MongoDB TTL index on it deletes offers not accepted in time. On accept it is unset, so the accepted offer lives forever. A new offer from the same driver on the same ride replaces the old one.

## RideStatusAudit
- id ObjectID
- ride Ride
- fromStatus ENUM (Ride status), nullable for the first record (`Created`)
- toStatus ENUM (Ride status)
- actor ENUM [Passenger, Driver, Admin, System]
- actorId String, nullable (null when actor is System); the actor's profile ID, or the admin ID when actor is Admin
- createdAt Date

Cancellation is recorded here (`toStatus = Cancelled` + `actor`), no cancellation reason is stored.

## Admin
- id ObjectID
- name String
- username String
- password String, bcrypt hash
- role ENUM [Accountant, Content, Manager]

---

# Tables
Money columns are `DECIMAL(10,2)`; IDs are ULIDs stored as `CHAR(26)`; Mongo IDs are stored as strings.

## Invoice
- id ULID
- rideId String
- profileId String, the profile that owes the invoice (passenger for Ride invoices; `Ride.cancellationFeePayer` for Cancellation invoices)
- type ENUM [Ride, Cancellation]
- total Number, vat excluded; Ride: round2(`acceptedPrice` + `extraWaitingMinute` x `extraWaitingMinutePrice`); Cancellation: the fee
- discount Number, vat excluded, = round2(min(`total` x `discountPercentage` / 100, `cappedDiscount`)) from `Ride.promotionSnapshot`, 0 if none (always 0 for Cancellation)
- vatRate Number, the configured rate at the time the amounts were computed
- vat Number, = round2((`total` - `discount`) x `vatRate`)
- grandTotal Number, = (total - discount) + vat
- status ENUM [Draft, Pending, Paid, Void]: Draft from ride started until completed (Ride invoices only); Paid is final. Void = the ride was force-closed by an admin: the Draft is turned into Void, or a Void row with zero amounts is inserted if no Draft exists yet, so a late `createDraft` is a no-op. Void is final and never counted as unpaid.
- paymentMethod ENUM [cash, online], copied from `Ride.paymentMethod`; always `online` for Cancellation invoices
- createdAt Datetime
- updatedAt Datetime
- paidAt Datetime, nullable

## PaymentTransaction
One row per online payment attempt.
- id ULID, also sent to the gateway as the client reference
- profileId String, the payer
- amount Number, sum of the `grandTotal` of the linked invoice(s)
- status ENUM [Pending, Paid, Rejected, Refunded]
- gatewayReference String, nullable until the checkout session is created
- paymentUrl String, nullable; returned again when the same attempt is resumed
- sessionExpiresAt Datetime, created + 30 minutes
- capturedAmount Number, nullable
- failureReason ENUM [rejected, expired, error, captured_not_applicable], nullable
- createdAt Datetime
- completedAt Datetime, nullable; when it left Pending
- refundedAt Datetime, nullable; set when the automatic refund succeeds (the `id` is its idempotency key), or when an accountant marks a manual refund (`POST /admin/payments/:id/mark-refunded`)

## invoice_payment_transaction
Links each attempt to the invoice(s) it covers (one for a passenger payment, one or many for a driver settlement). Kept for every attempt, so failed ones stay traceable.
- invoiceId ULID
- transactionId ULID

---

# Indexes & Constraints

| Store | Entity | Index | Purpose |
|---|---|---|---|
| Mongo | Users | unique (`mobileCountry`, `mobile`) | FR-IDN-2 |
| Mongo | Admin | unique (`username`) | FR-IDN-8 |
| Mongo | PassengerProfile, DriverProfile | unique (`user`) | One profile per user |
| Mongo | Promotion | unique (`code`) | FR-RID-1 |
| Mongo | ProfileLevel | unique (`isDefault`) where `isDefault = true` | Exactly one default level |
| Mongo | Ride | unique (`passenger`) where `active = true` | One active ride per passenger (FR-RID-2) |
| Mongo | Ride | unique (`driver`) where `active = true` and `driver` exists | A driver is never on two active rides; also the "busy" filter in search |
| Mongo | Ride | (`passenger`, `createdAt`), (`driver`, `createdAt`), (`status`, `createdAt`) | Ride history, admin filters |
| Mongo | Ride | (`notifiedDrivers`, `status`) | Driver's open requests after reconnect |
| Mongo | Ride | (`closedAt`) partial where `invoiceSynced = false` | Sweep job |
| Mongo | RideOffer | unique (`ride`, `driver`); TTL on `expiresAt`; (`driver`, `expiresAt`) | One offer per driver per ride; expiry; a driver's open offers (withdrawn on accept / offline) |
| Mongo | RideStatusAudit | (`ride`, `createdAt`) | Ride history, waiting minutes |
| MySQL | Invoice | unique (`rideId`, `type`) | A ride never gets two invoices of a type (NFR-9) |
| MySQL | Invoice | (`profileId`, `status`), (`createdAt`) | Unpaid check (FR-RID-2), reports (FR-ADM-5) |
| MySQL | PaymentTransaction | (`profileId`, `createdAt`), (`status`, `createdAt`) | History, reports (incl. "refund owed") |
| MySQL | invoice_payment_transaction | primary key (`invoiceId`, `transactionId`); index (`transactionId`) | Both directions of the link |
