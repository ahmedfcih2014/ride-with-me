# Software Requirements Specification (SRS)
## Ride With Me — Simple Ride-Hailing System

| Item | Value |
|---|---|
| Version | 1.0 (Draft) |
| Source documents | [DATA_MODEL.md](DATA_MODEL.md), [FUNCTIONALITIES.md](FUNCTIONALITIES.md), [TECH_STACK.md](TECH_STACK.md) |

---

## 1. Introduction

### 1.1 Purpose
This document specifies the functional and non-functional requirements of **Ride With Me**, a simple ride-hailing ecosystem that connects passengers with nearby drivers, tracks rides end to end, and handles invoicing and payment (cash or online).

### 1.2 Scope
The system consists of:
- **Passenger App** (React JS) — register, request rides, receive driver offers, track rides, pay invoices.
- **Driver App** (React JS) — go online/offline, share location, receive ride requests, offer prices, run rides.
- **Admin Portal** (React JS) — manage lookups, users, admins, view rides, and financial reporting.
- **Backend** (NestJS) — REST APIs, Server-Sent Events (SSE) for real-time updates, and Redis pub/sub for internal events.

Out of scope for v1: in-app chat, scheduled rides, promo-code management, multi-currency, driver payouts.

### 1.3 Definitions & Abbreviations
| Term | Meaning |
|---|---|
| SSE | Server-Sent Events: one-way server → client push over HTTP |
| Pub/Sub | Publish/subscribe messaging via Redis between backend modules |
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
 Admin Portal  ─┘                         ├── Redis    (cache + pub/sub + driver GEO)
                                          ├── Google Maps (geo, distance, maps)
                                          └── Payment Gateway (online payments)
```
- **MongoDB** stores schemaless/document entities.
- **MySQL** stores financial entities that require ACID guarantees.
- **Redis** provides read-through caching for lookups and the pub/sub event bus.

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
| FR-IDN-6 | The system shall provide a forget-password flow that verifies ownership of the mobile number (e.g. OTP) before allowing a reset. | M |
| FR-IDN-7 | On registration, the system shall create the matching PassengerProfile or DriverProfile with the default ProfileLevel. | M |
| FR-IDN-8 | Admins shall log in separately with username + password. | M |

### 3.2 Profile (PRF)
| ID | Requirement | P |
|---|---|---|
| FR-PRF-1 | Passenger/driver shall be able to view their own profile. | M |
| FR-PRF-2 | Passenger shall be able to update name and picture. | M |
| FR-PRF-3 | Driver shall be able to update name, picture, car make, car manufacturer year, and car type. | M |
| FR-PRF-4 | Profile level shall be read-only to users (managed by the system/admin). | M |

### 3.3 Driver Operations (DRV)
| ID | Requirement | P |
|---|---|---|
| FR-DRV-1 | Driver shall be able to update their current location (lat/lng) periodically while online. The location shall be stored in a Redis GEO index for nearest-driver search. | M |
| FR-DRV-2 | Driver shall be able to go online (`availableForRides = true`). | M |
| FR-DRV-3 | Driver shall be able to go offline **only if** not on an active ride. | M |
| FR-DRV-4 | Driver shall receive ride requests (SSE) from passengers within range. | M |
| FR-DRV-5 | Driver shall be able to submit a price offer for a pending ride request. The offer shall be rejected if it is lower than `milePrice × distanceMile` (from the ride type snapshot). | M |
| FR-DRV-6 | Driver shall be able to mark: arrived at pickup, ride started, arrived at drop-off, ride completed. | M |
| FR-DRV-7 | Driver shall be able to cancel an assigned ride; `cancellationDriverFees` of the ride type shall be deducted from their next trip. | M |

### 3.4 Ride (RID)
| ID | Requirement | P |
|---|---|---|
| FR-RID-1 | Passenger shall be able to request a ride by selecting a ride type, pickup point, and drop-off point. | M |
| FR-RID-2 | A ride request shall be rejected if the passenger is blocked, already has an active ride, or has any unpaid invoice. | M |
| FR-RID-3 | On creation, the ride shall store `rideTypeSnapshot` (a copy of the ride type's pricing at request time). | M |
| FR-RID-4 | On request, the system shall notify (SSE) the nearest drivers: online, not on an active ride, and within **3 miles** of the pickup point (Redis GEO radius search). | M |
| FR-RID-5 | Driver offers shall be pushed (SSE) to the passenger as they arrive. | M |
| FR-RID-6 | Passenger shall be able to accept one offer, assigning that driver to the ride and saving the offered amount as the ride's `acceptedPrice`. Other offers become void. | M |
| FR-RID-7 | Passenger shall be notified (SSE) when the driver arrives at pickup, starts the ride, and completes the ride. | M |
| FR-RID-8 | Extra waiting minutes shall be counted from when the driver arrives at pickup plus `waitingMinutesIncluded`, until the ride starts, and charged at `extraWaitingMinutePrice`. | M |
| FR-RID-9 | Passenger shall be able to cancel a ride; `cancellationPassengerFees` shall be added to their next trip once a driver is assigned. | M |
| FR-RID-10 | Passenger shall be able to view their current active ride. | M |
| FR-RID-11 | Passenger and driver shall be able to list their rides and view ride details. | M |
| FR-RID-12 | Passenger shall be able to rate a completed ride by giving `rateCar` and `rateDriver` (1–5 each); status → `Rated`. | S |
| FR-RID-13 | Ride status shall follow the state machine in §3.4.1; invalid transitions shall be rejected. | M |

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
| FR-INV-2 | On ride completed, the invoice shall be finalized: `total` = `acceptedPrice` + (`extraWaitingMinute` × `extraWaitingMinutePrice`) + pending cancellation fees; `grandTotal = (total − discount) + vat`. | M |
| FR-INV-3 | For **cash** rides, the invoice shall be marked **Paid** on ride completion. | M |
| FR-INV-4 | For **online** rides, on completion the system shall publish an event that starts payment; invoice becomes **Pending** until a gateway result is received. | M |
| FR-INV-5 | A PaymentTransaction shall be recorded for each online payment attempt with gateway reference and status (Pending, Paid, Rejected, Refunded). | M |
| FR-INV-6 | On successful payment, the invoice shall be marked **Paid** and linked to the transaction. | M |
| FR-INV-7 | Passenger shall be able to list their invoices and view details. | M |
| FR-INV-8 | Passenger shall be able to pay unpaid invoices online, **one at a time**. | M |
| FR-INV-9 | Invoice and transaction writes shall be atomic (MySQL transactions). | M |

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

### 3.7 Real-Time & Events Summary
| Type | Trigger | Consumer / Effect |
|---|---|---|
| SSE | Passenger requests a ride | Nearest drivers receive the request |
| SSE | Driver submits offer | Passenger receives the offer |
| SSE | Driver arrived / ride started / ride completed | Passenger is notified |
| Pub/Sub | Ride started | Invoice module creates Draft invoice |
| Pub/Sub | Ride completed | Invoice finalized; online payment started if paid online |

---

## 4. Data Requirements
The full entity definitions are in [DATA_MODEL.md](DATA_MODEL.md). Summary:

| Store | Entities |
|---|---|
| MongoDB | ProfileLevel, ProfileType, Country, CarType, CarMake, Users, PassengerProfile, DriverProfile, RideType, Ride, Admin |
| MySQL | Invoice, PaymentTransaction |
| Redis | Cached lookups, driver live locations (geo index), pub/sub channels |

Rules:
- DR-1. A ride keeps a `rideTypeSnapshot` so later price changes do not affect existing rides.
- DR-1a. `Ride.acceptedPrice` holds the accepted driver offer and is the base of the invoice; it must be ≥ `milePrice × distanceMile`.
- DR-1b. `Ride.rateCar` and `Ride.rateDriver` are nullable until the passenger rates the ride.
- DR-1c. Driver live locations are kept only in Redis (GEO index keyed by driver profile ID), not in MongoDB.
- DR-2. Invoice IDs and PaymentTransaction IDs are ULIDs; `rideId` / `userId` reference Mongo ObjectIDs as strings.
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

### 5.3 Communication Interfaces
- REST over HTTPS (JSON).
- SSE over HTTPS for server → client push.
- Redis pub/sub for internal backend events.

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
| NFR-10 | Reliability | SSE clients shall reconnect automatically and fetch current state via REST. |
| NFR-11 | Maintainability | Backend organized into NestJS modules: Identity, Profile, Ride, Driver, Invoice/Payment, Admin. |
| NFR-12 | Usability | Apps shall be responsive and usable on mobile browsers. |
| NFR-13 | Auditability | Ride status changes and payment status changes shall be timestamped. |

---

## 7. Open Issues

### 7.1 Resolved
| # | Issue | Decision |
|---|---|---|
| OI-1 | Driver offer vs `milePrice`: which one is used? | `milePrice × distanceMile` is the minimum offer. The accepted offer (`acceptedPrice`) is used in the invoice. |
| OI-3 | No rating fields. | Added `rateCar` and `rateDriver` to Ride. |
| OI-5 | Driver location not in data model. | Stored in Redis GEO index, used for the 3-mile search. |

### 7.2 Not Fulfilled Yet
These are known requirements whose details are still to be defined.

| # | Issue | Status |
|---|---|---|
| OI-4 | Cancellation fees: where pending passenger/driver cancellation fees are stored until applied to the next trip. | Not fulfilled yet |
| OI-6 | Forget-password mechanism (OTP via SMS provider?). | Not fulfilled yet |
| OI-7 | Discount source (promotions, profile level benefits?). | Not fulfilled yet |
| OI-8 | How ProfileLevel is assigned/upgraded. | Not fulfilled yet |

### 7.3 Still Open
| # | Issue |
|---|---|
| OI-2 | Ride still has no field for offers, cancellation actor/reason, status timestamps, or payment method chosen at request. |
| OI-9 | Is a driver offer time-limited, and what happens if no driver responds (timeout → Cancelled)? |
| OI-10 | Minor typos in DATA_MODEL.md: `isActive bBoolean`; `Point.lat/lng` typed as String (Number is recommended). |
