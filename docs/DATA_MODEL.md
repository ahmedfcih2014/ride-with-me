We'll use document based db + SQL DB.<br>
When we need the schemaless paradigm will depends on documents, and when needs for ACID and its common concepts will depends on SQL

# Ownership
Each entity is read and written only by its owning backend module; other modules use that module's exported methods or events ([Architecture §2](architecture/02-backend-modules.md)).

| Module | Entities |
|---|---|
| Identity | Users, Admin, OTPs, OTP rate counters, password reset tokens (Redis) |
| Profile | PassengerProfile, DriverProfile |
| Driver | Redis: `drivers:geo` (live locations), `drivers:lastseen`, `drivers:busy` ([Architecture §3.3](architecture/03-main-flows.md#33-driver-online-location-updates-offline)) |
| Ride | Ride, RideOffer, RideStatusAudit, OutboxEvent, ReconciliationIssue |
| Invoice / Payment | Invoice, PaymentTransaction, invoice_payment_transaction, payment_status_audit, processed_event |
| Realtime (shared) | Redis: `sse:buf:<userId>` per-user SSE replay buffers ([Architecture §6.6](architecture/06-realtime-sse.md#66-redis-keys-owned-by-realtime)) |
| Promotion (shared) | Promotion |
| Lookup (shared) | ProfileLevel, ProfileType, Country, CarType, CarMake, RideType (+ Redis cache) |

# Documents

## ProfileLevel
- id ObjectID
- name String
- benefits Array[String]

## ProfileType
- id ObjectID
- name String

## Country
- id ObjectID
- name String
- mobileCode String

## CarType
- id ObjectID
- name String

## CarMake
- id ObjectID
- name String

## Users
- id ObjectID
- name String
- mobile String
- mobileCountry Country
- password String
- profileType ProfileType
- isActive Boolean

## PassengerProfile
- id ObjectID
- user User
- pictureUrl String
- level ProfileLevel

## DriverProfile
- id ObjectID
- user User
- pictureUrl String
- level ProfileLevel
- availableForRides Boolean
- carMake CarMake
- carManufacturerYear Number
- carType CarType

## RideType
- id ObjectID
- name String
- pictureUrl String
- milePrice Number
- waitingMinutesIncluded Number
- extraWaitingMinutePrice Number, should calculated once the driver in pickup point + the `waitingMinutesIncluded` passed and the passenger didn't picked in.
- cancellationPassengerFees Number, charged to the passenger as an unpaid Cancellation invoice
- cancellationDriverFees Number, charged to the driver as an unpaid Cancellation invoice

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
- passengerUserId String, the passenger's `Users` ID taken from the access token at request time; carried in ride events and stored as `Invoice.userId`
- driver DriverProfile
- pickupPoint Point
- dropoffPoint Point
- distanceMile Number
- extraWaitingMinute Number
- acceptedPrice Number, the driver's offer accepted by the passenger (must be >= `milePrice` x `distanceMile`), used in the invoice
- rateCar Number, nullable, 1..5 set by passenger after completion
- rateDriver Number, nullable, 1..5 set by passenger after completion
- paymentMethod ENUM [cash, online], chosen by the passenger at request time
- promotion Promotion, nullable, optional code entered by the passenger at request time
- promotionSnapshot Json, nullable, copy of the promotion at request time (like `rideTypeSnapshot`)
- status ENUM [Created, Pending, WaitingDriver, DriverArrived, Ongoing, Arrived, Completed, Cancelled, Rated]
- active Boolean, true from `Created` until the ride becomes `Completed` or `Cancelled`. A unique partial index on (`passenger`) where `active = true` guarantees one active ride per passenger, even for two requests sent at once.

## RideOffer
- id ObjectID
- ride Ride
- driver DriverProfile
- price Number, must be >= `milePrice` x `distanceMile` from `rideTypeSnapshot`
- isAccepted Boolean
- createdAt Date
- expiresAt Date, nullable. Set to `createdAt` + 15 minutes; a MongoDB TTL index on it deletes offers not accepted in time. On accept it is unset, so the accepted offer lives forever.

## RideStatusAudit
- id ObjectID
- ride Ride
- fromStatus ENUM (Ride status), nullable for the first record (`Created`)
- toStatus ENUM (Ride status)
- actor ENUM [Passenger, Driver, System]
- actorId String, nullable (null when actor is System); the actor's `Users` ID, so a `ride.cancelled` event can be rebuilt from it ([Architecture §5.3](architecture/05-cross-store-consistency.md#53-reconciliation-job))
- createdAt Date
- Index (`toStatus`, `createdAt`), used to find closed rides for reconciliation

Cancellation is recorded here (`toStatus = Cancelled` + `actor`), no cancellation reason is stored.

## OutboxEvent
Transactional outbox of the Ride module ([Architecture §4](architecture/04-event-catalog.md)). Inserted in the same Mongo transaction as the ride status change that raises the event.
- id String (ULID), the `eventId`; idempotency key for consumers
- type String, e.g. `ride.started`, `ride.completed`, `ride.cancelled`
- version Number, payload schema version
- aggregateId String, the ride ID
- payload Json, see the event catalog
- occurredAt Date
- publishedAt Date, nullable; set by the relay after it is added to the `ride-events` stream. Partial index on `id` where `publishedAt` is null; TTL index on `publishedAt` (7 days).

## ReconciliationIssue
One record per inconsistency found by the reconciliation job ([Architecture §5](architecture/05-cross-store-consistency.md)).
- id ObjectID
- check ENUM [C1, C2, C3, C4, C5, C6]
- subjectId String, the ride ID (C1–C4), invoice ID (C5) or driver profile ID (C6)
- detail Json, what was expected and what was found (e.g. direction of a C6 mismatch)
- status ENUM [Open, Resolved, Escalated]
- repairAttempts Number
- firstSeenAt Date
- lastSeenAt Date
- resolvedAt Date, nullable
- Unique partial index (`check`, `subjectId`) where `status = Open`

## Admin
- id ObjectID
- name String
- username String
- password String
- role ENUM [Accountant, Content, Manager]

---

# Tables

## Invoice
- id ULID
- rideId String
- userId String, the user who owes the invoice (passenger for Ride invoices, the cancelling passenger or driver for Cancellation invoices)
- type ENUM [Ride, Cancellation]
- total Number, vat excluded
- vat Number
- discount Number, vat excluded, = min(`total` x `discountPercentage` / 100, `cappedDiscount`) from `Ride.promotionSnapshot`, 0 if none (always 0 for Cancellation)
- grandTotal Number, = (total - discount) + vat
- status ENUM [Draft, Pending, Paid]: Draft from ride started until completed (Ride invoices only); transitions in [Architecture §7.2](architecture/07-payment-state-machines.md#72-invoice)
- paymentMethod ENUM [cash, online], copied from `Ride.paymentMethod`; always `online` for Cancellation invoices
- paidTransactionId ULID, nullable; the transaction that paid it (null for cash and unpaid invoices). Every attempt is linked through `invoice_payment_transaction`.
- createdAt Datetime
- updatedAt Datetime
- finalizedAt Datetime, nullable; when it left Draft (amounts frozen)
- paidAt Datetime, nullable

## PaymentTransaction
- id ULID
- amount Number, sum of the `grandTotal` of the linked invoice(s)
- userId String
- gatewayReference String
- status ENUM [Pending, Paid, Rejected, Expired, Refunding, Refunded]; transitions in [Architecture §7.3](architecture/07-payment-state-machines.md#73-payment-transaction)
- paymentUrl String, nullable; the gateway checkout link, returned again when the same attempt is resumed
- sessionExpiresAt Datetime, nullable; created + 30 minutes
- capturedAmount Number, nullable; amount the gateway reports as captured
- failureReason String, nullable
- refundAttempts Number, default 0
- createdAt Datetime
- updatedAt Datetime
- completedAt Datetime, nullable; when it reached Paid, Rejected, Expired or Refunded

## invoice_payment_transaction
Links each payment attempt to the invoice(s) it covers; one row per invoice per attempt, kept for every status.
- invoiceId ULID
- transactionId ULID
- Primary key (`invoiceId`, `transactionId`); index on `transactionId`

## payment_status_audit
One row per status change of an invoice or a transaction (NFR-13), written in the same MySQL transaction as the change.
- id ULID
- entityType ENUM [Invoice, PaymentTransaction]
- entityId ULID
- fromStatus String, nullable for creation
- toStatus String
- reason String, nullable (e.g. `webhook:success`, `status-check:expired`, `late-success`, `amount-mismatch`)
- createdAt Datetime

## processed_event
Inbox of event consumers ([Architecture §4.5](architecture/04-event-catalog.md#45-consumer-rules-invoice)). Inserted in the same MySQL transaction as the event's effect, so a redelivered event is applied only once.
- eventId String (ULID), from the event envelope
- consumer String, e.g. `invoice`
- eventType String
- processedAt Datetime
- Primary key (`eventId`, `consumer`). Rows older than 30 days may be purged.
