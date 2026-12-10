# Software Requirements Specification (SRS)
## Ride With Me — Simple Ride-Hailing System

| Item | Value |
|---|---|
| Version | 1.0 (Draft) |
| Source documents | [DATA_MODEL.md](DATA_MODEL.md), [FUNCTIONALITIES.md](FUNCTIONALITIES.md), [TECH_STACK.md](TECH_STACK.md), [ARCHITECTURE.md](ARCHITECTURE.md) |

---

## 1. Introduction

### 1.1 Purpose
This document specifies the functional and non-functional requirements of **Ride With Me**, a simple ride-hailing ecosystem that connects passengers with nearby drivers, tracks rides end to end, and handles invoicing and payment (cash or online).

### 1.2 Scope
The system consists of:
- **Passenger App** (React JS) — register, request rides, receive driver offers, track rides, pay invoices.
- **Driver App** (React JS) — go online/offline, share location, receive ride requests, offer prices, run rides.
- **Admin Portal** (React JS) — manage lookups, users, admins, view rides, and financial reporting.
- **Backend** (NestJS) — one modular-monolith instance: REST APIs, Server-Sent Events (SSE) for real-time updates, in-process calls between modules.

Out of scope for v1: in-app chat, scheduled rides, advanced promotion rules (validity dates, usage limits, targeting), multi-currency, driver payouts, customer-requested refunds, a real SMS provider, running more than one backend instance.

### 1.3 Definitions & Abbreviations
| Term | Meaning |
|---|---|
| SSE | Server-Sent Events: one-way server → client push over HTTP |
| Lookup | Reference data managed by admins (Country, CarType, CarMake, RideType, ProfileLevel). Profile type (`passenger`, `driver`) is a fixed enum, not a lookup. |
| Active ride | A ride whose status is not `Completed`, `Cancelled`, or `Rated` |
| Nearest driver | An online, non-busy driver within 3 miles of the pickup point |
| ULID | Universally Unique Lexicographically Sortable Identifier |

---

## 2. Overall Description

### 2.1 Product Perspective
```
 Passenger App ─┐                         ┌── MongoDB  (documents: users, profiles, rides, offers, audit, lookups)
 Driver App    ─┼── REST + SSE ── NestJS ─┼── MySQL    (tables: invoices, payment transactions)
 Admin Portal  ─┘   (one instance)        ├── Redis    (cache + driver GEO + OTP)
                                          ├── Google Maps (geo, distance, maps)
                                          ├── Payment Gateway (online payments)
                                          └── SMS Gateway (OTP; fake/log-only in v1)
```
- **MongoDB** stores schemaless/document entities.
- **MySQL** stores financial entities that require ACID guarantees.
- **Redis** provides read-through caching for lookups, the driver GEO index and OTPs. It holds nothing that cannot be lost.
- Modules call each other in process; there is no message bus. Details: [ARCHITECTURE.md](ARCHITECTURE.md).

### 2.2 User Classes
| Actor | Description |
|---|---|
| Passenger | Registered user (profile type `passenger`) who requests and pays for rides. |
| Driver | Registered user (profile type `driver`) with a car profile who accepts and performs rides. |
| Admin – Manager | Full admin access, including managing other admins. |
| Admin – Content | Manages lookups and views users/rides. |
| Admin – Accountant | Views payment and invoice reports. |
| Payment Gateway | External system that processes online payments. |

### 2.3 Operating Environment
- Backend: Node.js / NestJS, MongoDB, MySQL, Redis.
- Clients: modern web browsers (React JS apps), with location access for Passenger and Driver apps.
- Third parties: Google Maps APIs, an online payment gateway.

### 2.4 Assumptions & Dependencies
- A1. Users authenticate by mobile number + password.
- A2. Distances are computed in miles (Google Maps).
- A3. VAT rate is a system configuration value.
- A4. One currency is used across the system.
- A5. Ride price is the driver's offer accepted by the passenger (`acceptedPrice`). `minOffer = ceil2(milePrice × distanceMile)` is the minimum allowed offer (DR-14).
- A6. Ratings (`rateCar`, `rateDriver`) use a 1–5 scale.

---

## 3. Functional Requirements

Requirement IDs: `FR-<module>-<n>`. Priority: **M** = Must, **S** = Should.

### 3.1 Identity (IDN)
| ID | Requirement | P |
|---|---|---|
| FR-IDN-1 | The system shall allow a user to register as passenger or driver with name, mobile, mobile country, and password. The user and the profile are written in one transaction. | M |
| FR-IDN-2 | Mobile number shall be unique per country. It is normalised (digits only, no leading `0`) before the check. | M |
| FR-IDN-3 | Passwords shall be stored hashed, never in plain text. | M |
| FR-IDN-4 | The system shall allow login with mobile + password and return an access token. | M |
| FR-IDN-5 | Blocked users (`isActive = false`) shall not be able to log in. | M |
| FR-IDN-6 | The system shall provide a forget-password flow that verifies ownership of the mobile number by OTP before allowing a reset. The OTP is sent through an SMS gateway interface; in v1 a **fake SMS gateway** only writes the OTP to the application log. The OTP is kept in Redis with a short TTL (5 minutes) and is single-use. At most 3 OTP requests per mobile per hour and 5 verify attempts per OTP; a verified OTP returns a single-use reset token (10 minutes) that the reset step requires. Responses do not reveal whether a mobile is registered. | M |
| FR-IDN-7 | On registration, the system shall create the matching PassengerProfile or DriverProfile with the default ProfileLevel. | M |
| FR-IDN-8 | Admins shall log in separately with username + password. | M |

### 3.2 Profile (PRF)
| ID | Requirement | P |
|---|---|---|
| FR-PRF-1 | Passenger/driver shall be able to view their own profile. | M |
| FR-PRF-2 | Passenger shall be able to update name and picture. | M |
| FR-PRF-3 | Driver shall be able to update name, picture, car make, car manufacturer year, and car type. | M |
| FR-PRF-4 | Profile level shall be read-only to users; it is changed only by an admin (FR-ADM-8). New profiles get the default level (FR-IDN-7). | M |

### 3.3 Driver Operations (DRV)
| ID | Requirement | P |
|---|---|---|
| FR-DRV-1 | Driver shall be able to update their current location (lat/lng) periodically while online. The location shall be stored in a Redis GEO index for nearest-driver search. | M |
| FR-DRV-2 | Driver shall be able to go online (`availableForRides = true`). | M |
| FR-DRV-3 | Driver shall be able to go offline **only if** not on an active ride. | M |
| FR-DRV-4 | Driver shall receive ride requests (SSE) from passengers within range. | M |
| FR-DRV-5 | Driver shall be able to submit a price offer for a pending ride request while online (seen in the last 60 s) and not on an active ride. The offer shall have at most 2 decimals and shall be rejected if it is lower than `minOffer = ceil2(milePrice × distanceMile)` (from the ride type snapshot). An offer not accepted within **15 minutes** expires. When the driver is accepted on another ride or goes offline, their open offers are withdrawn and the passengers are notified (SSE). | M |
| FR-DRV-6 | Driver shall be able to mark: arrived at pickup, ride started, arrived at drop-off, ride completed. | M |
| FR-DRV-7 | Driver shall be able to cancel an assigned ride; an unpaid **Cancellation** invoice for `cancellationDriverFees` (from the ride type snapshot) shall be created for the driver. **Passenger no-show:** if the driver cancels in `DriverArrived` after `waitingMinutesIncluded` has passed since arriving, the driver pays no fee and the passenger is charged `cancellationPassengerFees` instead (per FR-RID-2 they must pay it before requesting a new ride). | M |

### 3.4 Ride (RID)
| ID | Requirement | P |
|---|---|---|
| FR-RID-1 | Passenger shall be able to request a ride by selecting a ride type, pickup point, drop-off point, payment method (`cash` or `online`), and optionally a promotion code. An unknown code shall be rejected; a valid one is stored with a `promotionSnapshot`. An unknown or inactive ride type shall be rejected (`422`). If the passenger cancels while the request is still in progress, no driver is notified and the request is rejected (`409`). | M |
| FR-RID-2 | A ride request shall be rejected if the passenger is blocked, already has an active ride, or has any unpaid invoice. | M |
| FR-RID-3 | On creation, the ride shall store `rideTypeSnapshot` (a copy of the ride type's pricing at request time). | M |
| FR-RID-4 | On request, the system shall notify (SSE) the nearest drivers: online, not on an active ride, and within **3 miles** of the pickup point (Redis GEO radius search). If none is found, the ride stays Pending and the passenger is notified (SSE); drivers who come online later do not receive rides already Pending. | M |
| FR-RID-5 | Driver offers shall be pushed (SSE) to the passenger as they arrive. | M |
| FR-RID-6 | Passenger shall be able to accept one non-expired offer, assigning that driver to the ride and saving the offered amount as the ride's `acceptedPrice`. Other offers become void and expire. The accepted offer is kept permanently. | M |
| FR-RID-7 | Passenger shall be notified (SSE) when the driver arrives at pickup, starts the ride, and completes the ride. | M |
| FR-RID-8 | Extra waiting minutes shall be counted from when the driver arrives at pickup plus `waitingMinutesIncluded`, until the ride starts, and charged at `extraWaitingMinutePrice`. They are computed once at ride start from the `DriverArrived` audit timestamp, rounded up to whole minutes. | M |
| FR-RID-9 | Passenger shall be able to cancel a ride in `Created`, `Pending`, `WaitingDriver` or `DriverArrived`. If a driver was already assigned, an unpaid **Cancellation** invoice for `cancellationPassengerFees` (from the ride type snapshot) shall be created for the passenger; per FR-RID-2 they must pay it before requesting a new ride. No fee is charged if the assigned driver has not been seen in the last 60 s. | M |
| FR-RID-10 | Passenger shall be able to view their current active ride. | M |
| FR-RID-11 | Passenger and driver shall be able to list their rides and view ride details. | M |
| FR-RID-12 | Passenger shall be able to rate a completed ride by giving `rateCar` and `rateDriver` (1–5 each); status → `Rated`. | S |
| FR-RID-13 | Ride status shall follow the state machine in §3.4.1; invalid transitions shall be rejected. | M |
| FR-RID-14 | Every ride status change shall be recorded as a `RideStatusAudit` document (from, to, actor, timestamp). The actor is the passenger, the driver, an admin or the system. A cancellation is recorded the same way with its actor; no reason is stored. | M |
| FR-RID-15 | While a driver is assigned and the ride is not finished, the passenger shall see the driver's last known position on the active ride view (refreshed about every 10 s). | S |

#### 3.4.1 Ride State Machine
```
Created ──► Pending ──► WaitingDriver ──► DriverArrived ──► Ongoing ──► Arrived ──► Completed ──► Rated
  │            │              │                 │               ┊           ┊
  └────────────┴──────────────┴─────────────────┴───────────────┴───────────┴──► Cancelled
```
Solid lines: cancel by the passenger (from `Created` to `DriverArrived`) or the driver (`WaitingDriver`, `DriverArrived`). Dotted lines: from `Ongoing` and `Arrived`, only an admin can close the ride (FR-ADM-10).
| Status | Meaning |
|---|---|
| Created | Request saved, validations passed. |
| Pending | Broadcast to nearest drivers; collecting offers. |
| WaitingDriver | Offer accepted; driver heading to pickup. |
| DriverArrived | Driver at pickup; waiting timer running. |
| Ongoing | Passenger picked up; ride in progress. |
| Arrived | Driver at drop-off. |
| Completed | Ride closed; invoice finalized. |
| Cancelled | Cancelled by the passenger or driver before `Ongoing`, or closed by an admin from any active status. |
| Rated | Passenger submitted a rating. |

### 3.5 Invoices & Payments (INV)
| ID | Requirement | P |
|---|---|---|
| FR-INV-1 | On ride started, the system shall create a **Draft** invoice for the ride. | M |
| FR-INV-2 | On ride completed, the invoice shall be finalized: `total` = `acceptedPrice` + (`extraWaitingMinute` × `extraWaitingMinutePrice`); `discount` = min(`total` × `discountPercentage` / 100, `cappedDiscount`) from the ride's `promotionSnapshot` (0 if none); `vat = (total − discount) × vatRate` (rate from configuration, stored on the invoice); `grandTotal = (total − discount) + vat`. | M |
| FR-INV-3 | For **cash** rides, the invoice shall be marked **Paid** on ride completion. | M |
| FR-INV-4 | For **online** rides, on completion the invoice becomes **Pending** and the system starts a payment: it creates a gateway checkout session and pushes the payment link to the passenger (SSE). A Pending invoice blocks the passenger's next ride request (FR-RID-2) until paid. | M |
| FR-INV-5 | A PaymentTransaction shall be recorded for each online payment attempt with gateway reference and status (Pending, Paid, Rejected, Refunded). Every attempt stays linked to its invoice(s). | M |
| FR-INV-6 | On successful payment, the invoice shall be marked **Paid** and linked to the transaction. | M |
| FR-INV-7 | Passenger shall be able to list their invoices and view details. | M |
| FR-INV-8 | Passenger shall be able to pay unpaid invoices online, **one at a time**. | M |
| FR-INV-9 | Invoice and transaction writes shall be atomic (MySQL transactions). | M |
| FR-INV-10 | On ride cancelled with a driver assigned, the system shall create a **Cancellation** invoice (`type = Cancellation`, `profileId` = the profile that pays the fee: normally the cancelling passenger or driver, or the passenger on a no-show (FR-DRV-7), status **Pending**, `paymentMethod = online`, no discount) for the matching cancellation fee. | M |
| FR-INV-11 | Driver shall be able to list their Cancellation invoices and **settle** them online: one, several, or all unpaid ones in a single payment. One PaymentTransaction covers all selected invoices; on success they are all marked **Paid** atomically. | M |
| FR-INV-12 | Unpaid Cancellation invoices shall **not** block a driver from going online, receiving requests, or submitting offers. | M |
| FR-INV-13 | A payment session shall expire after 30 minutes. An invoice may be in only one open payment attempt at a time; asking to pay the same invoice(s) again returns the same link while the session is open, or asks the app to retry while the session is still being created. A rejected or expired attempt leaves the invoice Pending, and a new attempt may be started. A payment captured but not applicable (wrong amount, or invoice already paid) shall be refunded, never more than once (the transaction ID is the refund idempotency key). The payer is notified of the refund only when it succeeds; a failed refund is shown as "refund owed" (FR-ADM-5). Paid invoices never change. | M |
| FR-INV-14 | The payment webhook shall be acknowledged only after its result is saved (or when nothing had to change); on an internal error it shall fail so the gateway retries. | M |

### 3.6 Admin (ADM)
| ID | Requirement | Role | P |
|---|---|---|---|
| FR-ADM-1 | CRUD for lookups: Country, CarType, CarMake, RideType, ProfileLevel. Delete is a soft delete (`isActive = false`); the default ProfileLevel cannot be deactivated. An inactive entry stays readable on the records that already reference it, but the apps list only active entries, and any new write that sends an inactive entry is rejected (`422`), see DR-15. | Manager, Content | M |
| FR-ADM-2 | Lookups shall be served read-through from Redis cache; cache entries shall be invalidated on create/update/delete. | — | M |
| FR-ADM-3 | View passengers and drivers, and block/unblock them. A blocked driver is removed from the nearest-driver search at once. | Manager, Content | M |
| FR-ADM-4 | View rides (list, filter by status/date, details). | Manager, Content | M |
| FR-ADM-5 | Reports on invoices and payments (by date range, status, payment method, totals), including a "refund owed" filter (captured but not applicable, refund not done). After refunding by hand at the provider, an admin can mark such a payment as refunded, which removes it from the filter. | Manager, Accountant | M |
| FR-ADM-6 | CRUD for admin accounts and assignment of roles. The first Manager is created by a seed at startup from environment variables. The last Manager cannot be deleted or demoted (`409`). | Manager | M |
| FR-ADM-7 | Each admin endpoint shall enforce role-based access, using the admin's **stored** role (not the one in the token). A deleted or demoted admin loses their rights at once. | — | M |
| FR-ADM-8 | Upgrade/downgrade a passenger's or driver's ProfileLevel. | Manager, Accountant | M |
| FR-ADM-9 | CRUD for promotions (code, discount percentage, capped discount). | Manager, Accountant | M |
| FR-ADM-10 | Close (cancel) any active ride from any status, with no fee for anyone. The ride's invoice is **voided** (status `Void`, final, never counted as unpaid); a Draft that is created late is voided too, so a force-closed ride can never block the passenger. Both parties are notified (SSE). | Manager, Content | M |

### 3.7 Real-Time & Events Summary
| Type | Trigger | Consumer / Effect |
|---|---|---|
| SSE | Passenger requests a ride | Nearest drivers receive the request |
| SSE | Driver submits offer | Passenger receives the offer |
| SSE | Driver arrived / ride started / ride completed | Passenger is notified |
| SSE | No driver found / offer accepted / ride cancelled | Passenger told no driver is nearby; chosen driver notified and other notified drivers told the ride is closed; the other party told of a cancellation (both parties when an admin closes the ride) |
| SSE | Driver accepted elsewhere or gone offline | Passengers holding that driver's open offers are told the offer is withdrawn |
| SSE | Online payment needed / succeeded / failed / refunded | Payer receives the payment link and the result |
| Call | Ride started | Ride calls Invoice: create Draft invoice |
| Call | Ride completed | Ride calls Invoice: finalize; online payment started if paid online |
| Call | Ride cancelled (driver assigned) | Ride calls Invoice: unpaid Cancellation invoice for the fee payer (the canceller, or the passenger on a no-show) |
| Call | Ride closed by an admin after start | Ride calls Invoice: void the ride invoice |

Ride calls Invoice in process, right after its own commit. Calls are idempotent, and a sweep job repeats failed ones ([Architecture §5](ARCHITECTURE.md#5-ride-flows)).

---

## 4. Data Requirements
The full entity definitions are in [DATA_MODEL.md](DATA_MODEL.md). Summary:

| Store | Entities |
|---|---|
| MongoDB | ProfileLevel, Country, CarType, CarMake, Users, PassengerProfile, DriverProfile, RideType, Promotion, Ride, RideOffer, RideStatusAudit, Admin |
| MySQL | Invoice, PaymentTransaction, invoice_payment_transaction |
| Redis | Cached lookups, driver live locations (geo index) and last-seen times, forget-password OTPs and reset tokens (TTL) |

Rules:
- DR-1. A ride keeps a `rideTypeSnapshot` so later price changes do not affect existing rides.
- DR-2. `Ride.acceptedPrice` holds the accepted driver offer and is the base of the invoice; it must be ≥ `minOffer = ceil2(milePrice × distanceMile)` (DR-14).
- DR-3. `Ride.rateCar` and `Ride.rateDriver` are nullable until the passenger rates the ride.
- DR-4. Driver live locations are kept only in Redis (GEO index keyed by driver profile ID), not in MongoDB. Whether a driver is on an active ride is decided by MongoDB (unique index on active rides per driver), not Redis.
- DR-5. `Point.lat` / `Point.lng` are stored as String so no precision is lost; they are converted to numbers only for calculations.
- DR-6. `RideOffer` documents carry `expiresAt` (created + 15 min) with a MongoDB TTL index, so unaccepted offers are deleted automatically. Accepting an offer unsets `expiresAt`, so it is kept forever.
- DR-7. `RideStatusAudit` holds one document per ride status change (timestamped, with actor), including cancellations.
- DR-8. `Ride.paymentMethod` (`cash` | `online`) is chosen at request time and copied to `Invoice.paymentMethod`.
- DR-9. `Ride.promotionSnapshot` keeps the promotion as it was at request time, so later promotion changes do not affect existing rides.
- DR-10. Invoice IDs and PaymentTransaction IDs are ULIDs; `rideId` / `profileId` reference Mongo ObjectIDs as strings. Outside the Account module, passengers and drivers are identified by their profile ID.
- DR-11. `Invoice.type` is `Ride` or `Cancellation`; `Invoice.profileId` is the profile that owes it. Any unpaid invoice of a passenger blocks new ride requests (FR-RID-2); a driver's unpaid invoices block nothing and are settled by the driver (FR-INV-11, FR-INV-12). A ride has at most one invoice of each type. `Invoice.status` is `Draft`, `Pending`, `Paid` or `Void`; "unpaid" means `Draft` or `Pending`. `Paid` and `Void` are final.
- DR-12. A PaymentTransaction may be linked to several invoices (driver settlement), and an invoice to several transactions (one per attempt), through `invoice_payment_transaction`; the transaction's `amount` equals the sum of its invoices' `grandTotal`.
- DR-13. Monetary values: `total` and `discount` exclude VAT; `vat = (total − discount) × vatRate`; `grandTotal = (total − discount) + vat`.
- DR-14. All money has 2 decimals: entered values have at most 2, computed values are rounded (`round2`, or `ceil2` for the minimum offer). MongoDB stores money as `Number` under this rule; MySQL uses `DECIMAL(10,2)`.
- DR-15. Lookups are soft-deleted (`isActive = false`), never removed, because rides and profiles reference them. Existing references are kept and stay readable. New writes accept only active entries: a ride request with an inactive RideType, a register with an inactive Country, and a driver profile update with an inactive CarMake or CarType are rejected (`422`). A field that is not changed is not checked.
- DR-16. `Ride.invoiceSynced` records whether the Invoice call due at close has succeeded; the sweep job repeats the call for rides where it is `false`.
---

## 5. External Interface Requirements

### 5.1 User Interfaces
- Passenger App: map with pickup/drop-off selection, ride type picker, offers list, live ride tracking, ride history, invoices, profile.
- Driver App: online/offline toggle, incoming requests with offer input, active ride controls, ride history, profile.
- Admin Portal: lookup management, users, rides, reports, admins.

### 5.2 Software Interfaces
- **Google Maps**: geocoding, map rendering, distance (miles) between points.
- **Payment Gateway**: hosted checkout session with expiry, signed webhook with the result, status query, refund; references stored in `gatewayReference`.
- **SMS Gateway**: send OTP. v1 uses a fake implementation behind the same interface that writes the message to the log; a real provider can replace it later.

### 5.3 Communication Interfaces
- REST over HTTPS (JSON).
- SSE over HTTPS for server → client push.

---

## 6. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-1 | Performance | Nearest-driver lookup shall return within 1 s for the 3-mile radius. |
| NFR-2 | Performance | SSE notifications shall reach connected clients within 2 s of the triggering action. |
| NFR-3 | Performance | Lookup reads shall be served from cache when available. |
| NFR-4 | Security | All endpoints except register, login, admin login, forget-password, the payment webhook (signature-verified) and `GET /health` require authentication (token-based). |
| NFR-5 | Security | Passwords hashed with a strong algorithm (e.g. bcrypt). |
| NFR-6 | Security | Users can access only their own rides, profiles, and invoices. |
| NFR-7 | Security | No card data is stored; payments go through the gateway only. |
| NFR-8 | Reliability | Financial operations (invoice, payment transaction) shall be ACID (MySQL). |
| NFR-9 | Reliability | Invoice creation from ride changes shall be idempotent (a ride never gets two invoices of a type) and shall be retried by a periodic sweep if it fails, so no invoice is lost. |
| NFR-10 | Reliability | SSE clients shall reconnect automatically and fetch current state via REST. |
| NFR-11 | Maintainability | Backend organized into NestJS modules: Account (identity + profiles), Ride (incl. driver availability), Invoice/Payment, Admin, and shared Lookup, Promotion, Realtime, Integrations. Modules call each other only through exported services, with no cycles ([Architecture §2](ARCHITECTURE.md#2-backend-modules)). |
| NFR-12 | Usability | Apps shall be responsive and usable on mobile browsers. |
| NFR-13 | Auditability | Ride status changes (via `RideStatusAudit`) and invoice / payment transaction status changes (via `createdAt`, `paidAt`, `completedAt`, `refundedAt`) shall be timestamped. |

---

## 7. Open Issues

### 7.1 Resolved
| # | Issue | Decision |
|---|---|---|
| OI-1 | Driver offer vs `milePrice`: which one is used? | `minOffer = ceil2(milePrice × distanceMile)` is the minimum offer. The accepted offer (`acceptedPrice`) is used in the invoice. |
| OI-3 | No rating fields. | Added `rateCar` and `rateDriver` to Ride. |
| OI-5 | Driver location not in data model. | Stored in Redis GEO index, used for the 3-mile search. |
| OI-2 | Ride had no field for offers, cancellation actor/reason, status timestamps, or payment method. | Offers → `RideOffer` documents. Status timestamps and cancellation actor → `RideStatusAudit` documents (no cancellation reason). Payment method → `Ride.paymentMethod` ENUM [cash, online]. |
| OI-9 | Is a driver offer time-limited? | Yes: an unaccepted offer expires after 15 minutes (MongoDB TTL). The accepted offer is kept forever. If no offer is accepted, the passenger can cancel the ride (no automatic ride timeout in v1). |
| OI-10 | Typos in DATA_MODEL.md; `Point.lat/lng` typed as String. | Typos fixed. `lat/lng` stay String on purpose, to avoid losing precision. |
| OI-4 | Where pending cancellation fees are stored. | A cancellation after driver assignment creates an unpaid `Cancellation` invoice for the cancelling passenger or driver, or for the passenger on a no-show (FR-RID-9, FR-DRV-7, FR-INV-10). Drivers are not blocked; they settle their invoices one or many at a time (FR-INV-11, FR-INV-12). |
| OI-6 | Forget-password mechanism. | OTP sent through an SMS gateway interface; v1 uses a fake gateway that logs the OTP (FR-IDN-6). |
| OI-7 | Discount source. | New `Promotion` document (`code`, `discountPercentage`, `cappedDiscount`), general for now and expected to evolve (FR-RID-1, FR-INV-2, FR-ADM-9). |
| OI-8 | How ProfileLevel is assigned/upgraded. | Default level on registration; upgraded/downgraded manually by a Manager or Accountant admin (FR-ADM-8). |
| OI-11 | A ride could be stuck forever (in `Created`, or after pickup with a vanished driver). | Passenger may cancel from `Created` (FR-RID-9); an admin can close any active ride (FR-ADM-10). |

All open issues are resolved.
