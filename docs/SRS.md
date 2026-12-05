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
- **Backend** (NestJS) — REST APIs, Server-Sent Events (SSE) for real-time updates, and Redis Streams (fed by a transactional outbox) for internal events.

Out of scope for v1: in-app chat, scheduled rides, advanced promotion rules (validity dates, usage limits, targeting), multi-currency, driver payouts, customer-requested refunds (only automatic refunds of over-payments, FR-INV-13), a real SMS provider.

### 1.3 Definitions & Abbreviations
| Term | Meaning |
|---|---|
| SSE | Server-Sent Events: one-way server → client push over HTTP |
| Domain event | A message one backend module publishes for others, delivered at least once through a Redis Stream ([ARCHITECTURE.md §3](ARCHITECTURE.md#3-event-catalog-and-delivery-guarantees)) |
| Outbox | A Mongo collection where an event is written in the same transaction as the change that raises it, then relayed to the stream |
| Lookup | Reference data managed by admins (Country, CarType, CarMake, RideType, ProfileType, ProfileLevel) |
| Active ride | A ride whose status is not `Completed`, `Cancelled`, or `Rated` |
| Nearest driver | An online, non-busy driver within 3 miles of the pickup point |
| ULID | Universally Unique Lexicographically Sortable Identifier |

---

## 2. Overall Description

### 2.1 Product Perspective
```
 Passenger App ─┐                         ┌── MongoDB  (documents: users, profiles, rides, lookups)
 Driver App    ─┼── REST + SSE ── NestJS ─┼── MySQL    (tables: invoices, payment transactions)
 Admin Portal  ─┘   (api + worker roles)  ├── Redis    (cache + event stream + driver GEO)
                                          ├── Google Maps (geo, distance, maps)
                                          ├── Payment Gateway (online payments)
                                          └── SMS Gateway (OTP; fake/log-only in v1)
```
- **NestJS** is one modular-monolith application deployed in two roles: **api** (REST, SSE, payment webhook) and **worker** (event relay and consumer, background jobs). Containers and instance counts: [ARCHITECTURE.md §7](ARCHITECTURE.md#7-system-context-and-containers).
- **MongoDB** stores schemaless/document entities.
- **MySQL** stores financial entities that require ACID guarantees.
- **Redis** provides read-through caching for lookups and the event stream between modules.

### 2.2 User Classes
| Actor | Description |
|---|---|
| Passenger | Registered user (ProfileType = passenger) who requests and pays for rides. |
| Driver | Registered user (ProfileType = driver) with a car profile who accepts and performs rides. |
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
- A5. Ride price is the driver's offer accepted by the passenger (`acceptedPrice`). `milePrice × distanceMile` is the minimum allowed offer.
- A6. Ratings (`rateCar`, `rateDriver`) use a 1–5 scale.

---

## 3. Functional Requirements

Requirement IDs: `FR-<module>-<n>`. Priority: **M** = Must, **S** = Should.

### 3.1 Identity (IDN)
| ID | Requirement | P |
|---|---|---|
| FR-IDN-1 | The system shall allow a user to register as passenger or driver with name, mobile, mobile country, and password. | M |
| FR-IDN-2 | Mobile number shall be unique per country. | M |
| FR-IDN-3 | Passwords shall be stored hashed, never in plain text. | M |
| FR-IDN-4 | The system shall allow login with mobile + password and return an access token. | M |
| FR-IDN-5 | Blocked users (`isActive = false`) shall not be able to log in. | M |
| FR-IDN-6 | The system shall provide a forget-password flow that verifies ownership of the mobile number by OTP before allowing a reset. The OTP is sent through an SMS gateway interface; in v1 a **fake SMS gateway** only writes the OTP to the application log. The OTP is kept in Redis with a short TTL (5 minutes) and is single-use. At most 3 OTP requests per mobile per hour and 5 verify attempts per OTP; a verified OTP returns a single-use reset token (10 minutes) that the reset step requires. The response to an OTP request does not reveal whether the mobile is registered. | M |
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
| FR-DRV-5 | Driver shall be able to submit a price offer for a pending ride request. The offer shall be rejected if it is lower than `milePrice × distanceMile` (from the ride type snapshot). An offer not accepted within **15 minutes** expires. | M |
| FR-DRV-6 | Driver shall be able to mark: arrived at pickup, ride started, arrived at drop-off, ride completed. | M |
| FR-DRV-7 | Driver shall be able to cancel an assigned ride; an unpaid **Cancellation** invoice for `cancellationDriverFees` (from the ride type snapshot) shall be created for the driver. | M |

### 3.4 Ride (RID)
| ID | Requirement | P |
|---|---|---|
| FR-RID-1 | Passenger shall be able to request a ride by selecting a ride type, pickup point, drop-off point, payment method (`cash` or `online`), and optionally a promotion code. An unknown code shall be rejected; a valid one is stored with a `promotionSnapshot`. | M |
| FR-RID-2 | A ride request shall be rejected if the passenger is blocked, already has an active ride, or has any unpaid invoice. | M |
| FR-RID-3 | On creation, the ride shall store `rideTypeSnapshot` (a copy of the ride type's pricing at request time). | M |
| FR-RID-4 | On request, the system shall notify (SSE) the nearest drivers: online, not on an active ride, and within **3 miles** of the pickup point (Redis GEO radius search). If no driver is found, the ride stays Pending and the passenger is notified (SSE); drivers who come online later do not receive rides that are already Pending. | M |
| FR-RID-5 | Driver offers shall be pushed (SSE) to the passenger as they arrive. | M |
| FR-RID-6 | Passenger shall be able to accept one non-expired offer, assigning that driver to the ride and saving the offered amount as the ride's `acceptedPrice`. Other offers become void and expire. The accepted offer is kept permanently. | M |
| FR-RID-7 | Passenger shall be notified (SSE) when the driver arrives at pickup, starts the ride, and completes the ride. | M |
| FR-RID-8 | Extra waiting minutes shall be counted from when the driver arrives at pickup plus `waitingMinutesIncluded`, until the ride starts, and charged at `extraWaitingMinutePrice`. They are computed once at ride start from the `RideStatusAudit` timestamps (`DriverArrived` → `Ongoing`), rounded up to whole minutes. | M |
| FR-RID-9 | Passenger shall be able to cancel a ride. If a driver was already assigned, an unpaid **Cancellation** invoice for `cancellationPassengerFees` (from the ride type snapshot) shall be created for the passenger; per FR-RID-2 they must pay it before requesting a new ride. | M |
| FR-RID-10 | Passenger shall be able to view their current active ride. | M |
| FR-RID-11 | Passenger and driver shall be able to list their rides and view ride details. | M |
| FR-RID-12 | Passenger shall be able to rate a completed ride by giving `rateCar` and `rateDriver` (1–5 each); status → `Rated`. | S |
| FR-RID-13 | Ride status shall follow the state machine in §3.4.1; invalid transitions shall be rejected. | M |
| FR-RID-14 | Every ride status change shall be recorded as a `RideStatusAudit` document (from, to, actor, timestamp). A cancellation is recorded the same way with its actor; no reason is stored. | M |

#### 3.4.1 Ride State Machine
```
Created ──► Pending ──► WaitingDriver ──► DriverArrived ──► Ongoing ──► Arrived ──► Completed ──► Rated
  │            │              │                 │
  └────────────┴──────────────┴─────────────────┴──► Cancelled
```
| Status | Meaning |
|---|---|
| Created | Request saved, validations passed. |
| Pending | Broadcast to nearest drivers; collecting offers. |
| WaitingDriver | Offer accepted; driver heading to pickup. |
| DriverArrived | Driver at pickup; waiting timer running. |
| Ongoing | Passenger picked up; ride in progress. |
| Arrived | Driver at drop-off. |
| Completed | Ride closed; invoice finalized. |
| Cancelled | Cancelled by passenger or driver before `Ongoing`. |
| Rated | Passenger submitted a rating. |

### 3.5 Invoices & Payments (INV)
| ID | Requirement | P |
|---|---|---|
| FR-INV-1 | On ride started, the system shall publish an event that creates a **Draft** invoice for the ride. | M |
| FR-INV-2 | On ride completed, the invoice shall be finalized: `total` = `acceptedPrice` + (`extraWaitingMinute` × `extraWaitingMinutePrice`); `discount` = min(`total` × `discountPercentage` / 100, `cappedDiscount`) from the ride's `promotionSnapshot` (0 if none); `grandTotal = (total − discount) + vat`. | M |
| FR-INV-3 | For **cash** rides, the invoice shall be marked **Paid** on ride completion. | M |
| FR-INV-4 | For **online** rides, on completion the system shall publish an event that starts payment; invoice becomes **Pending** until a gateway result is received. Starting payment creates a gateway checkout session and pushes its payment link to the passenger (SSE). A Pending invoice blocks the passenger's next ride request (FR-RID-2) until paid. | M |
| FR-INV-5 | A PaymentTransaction shall be recorded for each online payment attempt with gateway reference and status (Pending, Paid, Rejected, Expired, Refunding, Refunded). Every attempt stays linked to its invoice(s). Statuses and transitions: [ARCHITECTURE.md §6](ARCHITECTURE.md#6-invoice-and-payment-transaction-state-machines). | M |
| FR-INV-6 | On successful payment, the invoice shall be marked **Paid** and linked to the transaction. | M |
| FR-INV-7 | Passenger shall be able to list their invoices and view details. | M |
| FR-INV-8 | Passenger shall be able to pay unpaid invoices online, **one at a time**. | M |
| FR-INV-9 | Invoice and transaction writes shall be atomic (MySQL transactions). | M |
| FR-INV-10 | On ride cancelled with a driver assigned, the system shall create a **Cancellation** invoice (`type = Cancellation`, `userId` = the cancelling user, status **Pending**, `paymentMethod = online`, no discount) for the matching cancellation fee. | M |
| FR-INV-11 | Driver shall be able to list their Cancellation invoices and **settle** them online: one, several, or all unpaid ones in a single payment. One PaymentTransaction covers all selected invoices; on success they are all marked **Paid** atomically. | M |
| FR-INV-12 | Unpaid Cancellation invoices shall **not** block a driver from going online, receiving requests, or submitting offers. | M |
| FR-INV-13 | A payment session shall expire after 30 minutes; a rejected or expired attempt leaves the invoice Pending and a new attempt may be started. Asking to pay the same invoice(s) while an attempt is still open shall return the same payment link. A payment captured after its attempt was rejected or expired shall be applied if the invoices are still unpaid; money that cannot be applied (invoice already paid, or wrong amount) shall be refunded automatically, and the payer notified. Paid invoices never change again. | M |

### 3.6 Admin (ADM)
| ID | Requirement | Role | P |
|---|---|---|---|
| FR-ADM-1 | CRUD for lookups: Country, CarType, CarMake, RideType, ProfileType, ProfileLevel. | Manager, Content | M |
| FR-ADM-2 | Lookups shall be served read-through from Redis cache; cache entries shall be invalidated on create/update/delete. | — | M |
| FR-ADM-3 | View passengers and drivers, and block/unblock them. | Manager, Content | M |
| FR-ADM-4 | View rides (list, filter by status/date, details). | Manager, Content | M |
| FR-ADM-5 | Reports on invoices and payments (by date range, status, payment method, totals). | Manager, Accountant | M |
| FR-ADM-6 | CRUD for admin accounts and assignment of roles. | Manager | M |
| FR-ADM-7 | Each admin endpoint shall enforce role-based access. | — | M |
| FR-ADM-8 | Upgrade/downgrade a passenger's or driver's ProfileLevel. | Manager, Accountant | M |
| FR-ADM-9 | CRUD for promotions (code, discount percentage, capped discount). | Manager, Accountant | M |

### 3.7 Real-Time & Events Summary
| Type | Trigger | Consumer / Effect |
|---|---|---|
| SSE | Passenger requests a ride | Nearest drivers receive the request |
| SSE | Driver submits offer | Passenger receives the offer |
| SSE | Driver arrived / ride started / ride completed | Passenger is notified |
| SSE | No driver found in range | Passenger is notified; the ride stays Pending |
| SSE | Offer accepted / ride cancelled | Assigned driver notified; other offering drivers told the ride is closed; the other party told of a cancellation |
| SSE | Online payment needed / succeeded / failed / refunded | Passenger (or settling driver) receives the payment link and the result |
| Event `ride.started` | Ride started | Invoice module creates Draft invoice |
| Event `ride.completed` | Ride completed | Invoice finalized; online payment started if paid online |
| Event `ride.cancelled` | Ride cancelled (driver assigned) | Invoice module creates an unpaid Cancellation invoice for the cancelling user |

All events are published by the Ride module and consumed by the Invoice module, delivered at least once (NFR-14). Channels, payloads and idempotency keys are in the [event catalog](ARCHITECTURE.md#3-event-catalog-and-delivery-guarantees). Ride affects invoices only through these events. Driver busy / free is set by synchronous calls from Ride, not by events. Module interfaces are in [ARCHITECTURE.md §1.3](ARCHITECTURE.md#13-cross-module-interfaces) and the flows in [ARCHITECTURE.md §2](ARCHITECTURE.md#2-main-flows).

---

## 4. Data Requirements
The full entity definitions are in [DATA_MODEL.md](DATA_MODEL.md). Summary:

| Store | Entities |
|---|---|
| MongoDB | ProfileLevel, ProfileType, Country, CarType, CarMake, Users, PassengerProfile, DriverProfile, RideType, Promotion, Ride, RideOffer, RideStatusAudit, Admin, OutboxEvent, ReconciliationIssue |
| MySQL | Invoice, PaymentTransaction, invoice_payment_transaction, payment_status_audit, processed_event |
| Redis | Cached lookups, driver live locations (geo index), driver last-seen and busy sets, the `ride-events` stream and its dead-letter stream, per-user SSE replay buffers, forget-password OTPs, OTP rate counters and reset tokens (TTL) |

Each entity has exactly one owning backend module; see [DATA_MODEL.md](DATA_MODEL.md#ownership) and [ARCHITECTURE.md §1.2](ARCHITECTURE.md#12-module-ownership).

Rules:
- DR-1. A ride keeps a `rideTypeSnapshot` so later price changes do not affect existing rides.
- DR-1a. `Ride.acceptedPrice` holds the accepted driver offer and is the base of the invoice; it must be ≥ `milePrice × distanceMile`.
- DR-1b. `Ride.rateCar` and `Ride.rateDriver` are nullable until the passenger rates the ride.
- DR-1c. Driver live locations are kept only in Redis (GEO index keyed by driver profile ID), not in MongoDB.
- DR-1i. The Driver module keeps a Redis **busy set** of drivers on an active ride. Ride adds the driver atomically when an offer is accepted (`reserve`, which fails if the driver is offline or already busy) and removes them when the ride is completed or cancelled (`release`). A Redis **last-seen** set drops drivers whose location was not updated for 60 s from search. Nearest-driver search (FR-RID-4) and the go-offline check (FR-DRV-3) read these sets, not the Ride collection.
- DR-1j. `Ride.active` is true until the ride is `Completed` or `Cancelled`; a unique partial index on (`passenger`, `active = true`) enforces one active ride per passenger (FR-RID-2).
- DR-2. Invoice IDs and PaymentTransaction IDs are ULIDs; `rideId` / `userId` reference Mongo ObjectIDs as strings.
- DR-1d. `Point.lat` / `Point.lng` are stored as String so no precision is lost; they are converted to numbers only for calculations.
- DR-1e. `RideOffer` documents carry `expiresAt` (created + 15 min) with a MongoDB TTL index, so unaccepted offers are deleted automatically. Accepting an offer unsets `expiresAt`, so it is kept forever.
- DR-1f. `RideStatusAudit` holds one document per ride status change (timestamped, with actor), including cancellations.
- DR-1g. `Ride.paymentMethod` (`cash` | `online`) is chosen at request time and copied to `Invoice.paymentMethod`.
- DR-1h. `Ride.promotionSnapshot` keeps the promotion as it was at request time, so later promotion changes do not affect existing rides.
- DR-2a. `Invoice.type` is `Ride` or `Cancellation`; `Invoice.userId` is the user who owes it. Any unpaid invoice of a passenger blocks new ride requests (FR-RID-2); a driver's unpaid invoices block nothing and are settled by the driver (FR-INV-11, FR-INV-12).
- DR-2b. A PaymentTransaction may be linked to several invoices (driver settlement), and an invoice to several transactions (one per attempt), through `invoice_payment_transaction`; the transaction's `amount` equals the sum of its invoices' `grandTotal`. `Invoice.paidTransactionId` names the one that paid it.
- DR-3. Monetary values: `total` and `discount` exclude VAT; `grandTotal = (total − discount) + vat`.

---

## 5. External Interface Requirements

### 5.1 User Interfaces
- Passenger App: map with pickup/drop-off selection, ride type picker, offers list, live ride tracking, ride history, invoices, profile.
- Driver App: online/offline toggle, incoming requests with offer input, active ride controls, ride history, profile.
- Admin Portal: lookup management, users, rides, reports, admins.

### 5.2 Software Interfaces
- **Google Maps**: geocoding, map rendering, distance (miles) between points.
- **Payment Gateway**: create payment, receive callback/webhook with result; references stored in `gatewayReference`.
- **SMS Gateway**: send OTP. v1 uses a fake implementation behind the same interface that writes the message to the log; a real provider can replace it later.
- All three are reached only through adapters in the backend **Gateways** module ([ARCHITECTURE.md §1.2](ARCHITECTURE.md#12-module-ownership)).

### 5.3 Communication Interfaces
- REST over HTTPS (JSON).
- SSE over HTTPS for server → client push.
- Redis Streams (consumer groups) for internal backend events, fed by a transactional outbox.

---

## 6. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-1 | Performance | Nearest-driver lookup shall return within 1 s for the 3-mile radius. |
| NFR-2 | Performance | SSE notifications shall reach connected clients within 2 s of the triggering action. |
| NFR-3 | Performance | Lookup reads shall be served from cache when available. |
| NFR-4 | Security | All endpoints except register/login/forget-password require authentication (token-based). |
| NFR-5 | Security | Passwords hashed with a strong algorithm (e.g. bcrypt). |
| NFR-6 | Security | Users can access only their own rides, profiles, and invoices. |
| NFR-7 | Security | No card data is stored; payments go through the gateway only. |
| NFR-8 | Reliability | Financial operations (invoice, payment transaction) shall be ACID (MySQL). |
| NFR-9 | Reliability | Event handlers shall be idempotent (e.g. a ride never gets two invoices). |
| NFR-10 | Reliability | SSE clients shall reconnect automatically. Events missed during a short disconnect (up to 10 minutes) shall be replayed in order from the last received event ID (`Last-Event-ID`); otherwise the server tells the client to reload its current state via REST. SSE shall work across several backend instances without sticky sessions ([ARCHITECTURE.md §5](ARCHITECTURE.md#5-real-time-delivery-sse-at-scale)). |
| NFR-11 | Maintainability | Backend organized into NestJS modules: Identity (users, admin accounts, OTP), Profile, Driver (live location, busy set), Ride (incl. RideOffer, RideStatusAudit), Invoice/Payment (incl. driver settlement), Admin (admin endpoints only, owns no data), Gateways (SMS, payment, maps adapters), and the shared sub-modules Auth (token guards), Promotion, Lookup and Realtime (SSE). Modules communicate only through exported service methods or events, with no dependency cycles; Ride affects invoices only through events. Ownership and interfaces: [ARCHITECTURE.md §1](ARCHITECTURE.md#1-backend-modules). |
| NFR-12 | Usability | Apps shall be responsive and usable on mobile browsers. |
| NFR-13 | Auditability | Ride status changes (via `RideStatusAudit`) and invoice / payment transaction status changes (via `payment_status_audit`) shall be timestamped. |
| NFR-14 | Reliability | Domain events shall be delivered at least once: written in the same database transaction as the change that raises them (outbox), kept in the stream until the consumer acknowledges them after committing its effects, retried on failure, and moved to a dead-letter stream after repeated failures ([ARCHITECTURE.md §3](ARCHITECTURE.md#3-event-catalog-and-delivery-guarantees)). |
| NFR-15 | Reliability | A scheduled reconciliation job shall check that rides (MongoDB), invoices (MySQL) and the driver busy set (Redis) agree: every completed ride has one finalized Ride invoice, every cancelled ride with a driver has one Cancellation invoice, and only drivers on an active ride are busy. Missing invoices and busy-set mismatches shall be repaired automatically (by republishing the ride event, or releasing / marking the driver); value mismatches and orphan invoices shall only be reported. Unresolved issues shall raise an alert ([ARCHITECTURE.md §4](ARCHITECTURE.md#4-cross-store-consistency)). |

---

## 7. Open Issues

### 7.1 Resolved
| # | Issue | Decision |
|---|---|---|
| OI-1 | Driver offer vs `milePrice`: which one is used? | `milePrice × distanceMile` is the minimum offer. The accepted offer (`acceptedPrice`) is used in the invoice. |
| OI-3 | No rating fields. | Added `rateCar` and `rateDriver` to Ride. |
| OI-5 | Driver location not in data model. | Stored in Redis GEO index, used for the 3-mile search. |
| OI-2 | Ride had no field for offers, cancellation actor/reason, status timestamps, or payment method. | Offers → `RideOffer` documents. Status timestamps and cancellation actor → `RideStatusAudit` documents (no cancellation reason). Payment method → `Ride.paymentMethod` ENUM [cash, online]. |
| OI-9 | Is a driver offer time-limited? | Yes: an unaccepted offer expires after 15 minutes (MongoDB TTL). The accepted offer is kept forever. If no offer is accepted, the passenger can cancel the ride (no automatic ride timeout in v1). |
| OI-10 | Typos in DATA_MODEL.md; `Point.lat/lng` typed as String. | Typos fixed. `lat/lng` stay String on purpose, to avoid losing precision. |
| OI-4 | Where pending cancellation fees are stored. | A cancellation after driver assignment creates an unpaid `Cancellation` invoice for the cancelling passenger or driver (FR-RID-9, FR-DRV-7, FR-INV-10). Drivers are not blocked; they settle their invoices one or many at a time (FR-INV-11, FR-INV-12). |
| OI-6 | Forget-password mechanism. | OTP sent through an SMS gateway interface; v1 uses a fake gateway that logs the OTP (FR-IDN-6). |
| OI-7 | Discount source. | New `Promotion` document (`code`, `discountPercentage`, `cappedDiscount`), general for now and expected to evolve (FR-RID-1, FR-INV-2, FR-ADM-9). |
| OI-8 | How ProfileLevel is assigned/upgraded. | Default level on registration; upgraded/downgraded manually by a Manager or Accountant admin (FR-ADM-8). |

All open issues are resolved.
