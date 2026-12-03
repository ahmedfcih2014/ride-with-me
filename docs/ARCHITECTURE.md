# Architecture

| Item | Value |
|---|---|
| Version | 0.3 (Draft) |
| Related | [SRS.md](SRS.md), [DATA_MODEL.md](DATA_MODEL.md), [FUNCTIONALITIES.md](FUNCTIONALITIES.md), [TECH_STACK.md](TECH_STACK.md) |
| Covers | §1 Backend modules and ownership. §2 Main flows (sequence diagrams). Other views (containers, event catalog, deployment) will be added in later sections. |

---

## 1. Backend Modules

The backend is a set of NestJS modules. Each module **owns** its data and is the only one that reads or writes it. Other modules reach that data in only two ways:

1. **Exported service method**: a synchronous, in-process call to a service the owning module exports (for queries, checks, and anything that must be atomic with the caller's request).
2. **Event**: the owning module publishes a domain event; interested modules subscribe (for side effects that may happen later, such as creating invoices).

No module queries another module's MongoDB collections, MySQL tables, or Redis keys directly.

### 1.1 Module Diagram

```mermaid
flowchart LR
    subgraph Shared["Shared sub-modules"]
        AUTH[Auth]
        PROMO[Promotion]
        LOOKUP[Lookup]
        RT[Realtime / SSE]
    end

    subgraph Core["Domain modules"]
        IDN[Identity]
        PRF[Profile]
        DRV[Driver]
        RID[Ride]
        INV[Invoice / Payment]
        ADM[Admin]
    end

    GW[Gateways]

    IDN -- "sign tokens" --> AUTH
    IDN -- "send OTP" --> GW
    IDN -- "create profile on register" --> PRF
    IDN -- "countries, profile types" --> LOOKUP
    PRF -- "car types, makes, levels" --> LOOKUP
    ADM -- "CRUD" --> PROMO
    ADM -- "CRUD" --> LOOKUP
    ADM -- "admins, users, block/unblock" --> IDN
    ADM -- "views, set level" --> PRF
    ADM -- "ride views" --> RID
    ADM -- "reports" --> INV
    RID -- "isActive(userId)" --> IDN
    RID -- "validate code + snapshot" --> PROMO
    RID -- "ride type snapshot" --> LOOKUP
    RID -- "route distance" --> GW
    RID -- "findNearby / reserve / release" --> DRV
    RID -- "hasUnpaidInvoices(userId)" --> INV
    RID -- "push to passenger / drivers" --> RT
    RID -. "ride.started / ride.completed / ride.cancelled" .-> INV
    DRV -- "availableForRides" --> PRF
    INV -- "payment session, webhook check" --> GW
    INV -- "push payment status" --> RT
```

Solid arrow = exported service call. Dotted arrow = event (transport is decided in the event catalog, Report 2 A4). Every controller uses the **Auth** guards; those arrows are left out to keep the diagram readable.

### 1.2 Module Ownership

| Module | Owns (data) | Responsibilities |
|---|---|---|
| **Identity** | `Users`, `Admin` (Mongo); OTPs, OTP rate counters, reset tokens (Redis) | All principals and credentials. Register, login, block check at login (FR-IDN-1…5, 7). Forget-password: request OTP, verify OTP, reset password (FR-IDN-6, flow §2.6). Sends the OTP through **Gateways**. Admin login (FR-IDN-8). Exports `isActive(userId)` for Ride, admin-account methods and user `block/unblock` for Admin. |
| **Profile** | `PassengerProfile`, `DriverProfile` (Mongo) | View/update own profile (FR-PRF-1…4). Creates the profile with the default level when Identity registers a user (FR-IDN-7). Exports `setAvailability(driverId, bool)` for Driver and `setLevel(...)` for Admin (FR-ADM-8). |
| **Driver** | Redis: GEO index of live locations, last-seen set, busy set | Location updates (FR-DRV-1), go online/offline (FR-DRV-2, 3), flow §2.3. Exports to Ride: `findNearbyDrivers` (online, recently seen, not busy), `reserve(driverId)` and `release(driverId)`, each an atomic Redis script. Consumes no events. |
| **Ride** | `Ride`, `RideOffer`, `RideStatusAudit` (Mongo) | Request, offers, accept, status transitions, cancel, rate (FR-RID-*, FR-DRV-4…7), flows §2.1, §2.2, §2.4, §2.5. Writes a `RideStatusAudit` on every status change (FR-RID-14). Reserves the driver on accept and releases them when the ride completes or is cancelled. Publishes ride events for Invoice. |
| **Invoice / Payment** | `Invoice`, `PaymentTransaction` (MySQL) | Draft / finalize / cancellation invoices from ride events (FR-INV-1…4, 10). Online payment, payment webhook, passenger pay (FR-INV-5…8). Driver settlement of cancellation invoices, with endpoints restricted to drivers (FR-INV-11, 12). Exports `hasUnpaidInvoices(userId)` for Ride (FR-RID-2). |
| **Admin** | None (orchestration only) | All admin-facing endpoints and their RBAC (FR-ADM-7). Admin accounts and roles through Identity (FR-ADM-6); lookups and promotions CRUD through the shared sub-modules (FR-ADM-1, 2, 9); users, rides and reports through methods exported by Identity, Profile, Ride and Invoice (FR-ADM-3…5, 8). Exports nothing. |
| **Auth** (shared sub-module) | None (signing keys from config) | Signs and verifies access tokens; `AuthGuard` (valid token) and `RolesGuard` (admin roles, profile type) used by every controller (NFR-4, FR-ADM-7). The token carries `userId`, `profileType`, `profileId` (or `adminId`, `role`). It reads no module data. Token lifetime, refresh and revocation of blocked users' tokens are Report 2 A9. |
| **Promotion** (shared sub-module) | `Promotion` (Mongo) | CRUD service used by Admin (FR-ADM-9). Lookup by code used by Ride at request time to validate the code and build `promotionSnapshot` (FR-RID-1, DR-1h). No controllers of its own. |
| **Lookup** (shared sub-module) | `Country`, `CarType`, `CarMake`, `RideType`, `ProfileType`, `ProfileLevel` (Mongo) + Redis cache | CRUD service used by Admin; read-through cached reads used by every module (FR-ADM-1, 2, NFR-3). Public read endpoints (countries, ride types, car types, car makes) are served by this sub-module; write endpoints only through Admin. |
| **Realtime / SSE** (shared sub-module) | SSE connections | SSE subscribe endpoint; holds client streams and exports `pushToUser(userId, event)`. Ride and Invoice push through it (FR-DRV-4, FR-RID-5, 7, payment status). Scaling is Report 2 A6. |
| **Gateways** | None (adapters only) | Outbound adapters to third parties, each behind an interface so it can be swapped: **SmsGateway** `send(mobile, message)`, v1 binds the fake implementation that writes to the log (FR-IDN-6); **PaymentGateway** `createSession`, `verifyWebhook` (FR-INV-4…6); **MapsGateway** `routeDistanceMiles` (`distanceMile`). The payment webhook endpoint is handled by Invoice, which uses PaymentGateway to verify it. |

### 1.3 Cross-Module Interfaces

#### Exported service methods (synchronous)
| Caller | Provider | Method | Used for |
|---|---|---|---|
| Ride | Identity | `isActive(userId): boolean` | Reject a ride request from a blocked passenger (FR-RID-2). |
| Ride | Invoice | `hasUnpaidInvoices(userId): boolean` | Reject a ride request when the passenger has any unpaid invoice (FR-RID-2). |
| Ride | Promotion | `findByCode(code): Promotion \| null` | Validate the code and take the snapshot (FR-RID-1). |
| Ride | Lookup | `getRideType(id)` | Build `rideTypeSnapshot` (FR-RID-3). |
| Ride | Gateways (MapsGateway) | `routeDistanceMiles(pickup, dropoff)` | Set `distanceMile` at request time. |
| Ride | Driver | `findNearbyDrivers(point, radiusMiles): driverId[]` | Nearest-driver search (FR-RID-4). |
| Ride | Driver | `reserve(driverId): boolean` | On accept: atomically mark the driver busy; fails if the driver is offline, not recently seen, or already busy (FR-RID-6). |
| Ride | Driver | `release(driverId)` | On ride completed or cancelled after assignment: remove the driver from the busy set. |
| Ride, Invoice | Realtime | `pushToUser(userId, event)` | SSE notifications (FR-DRV-4, FR-RID-5, 7, payment status). |
| Identity | Auth | `signToken(claims)` | Login and admin login (FR-IDN-4, 8). |
| Identity | Gateways (SmsGateway) | `send(mobile, message)` | Deliver the OTP (FR-IDN-6). |
| Identity | Profile | `createForUser(user, profileType)` | Profile with default level on register (FR-IDN-7). |
| Driver | Profile | `setAvailability(driverId, available)` | Online/offline (FR-DRV-2, 3). |
| Invoice | Gateways (PaymentGateway) | `createSession(...)`, `verifyWebhook(...)` | Online payment (FR-INV-4…6, 8, 11). |
| Admin | Promotion | `create / update / delete / list` | Promotion CRUD (FR-ADM-9). |
| Admin | Lookup | `create / update / delete / list` (invalidates cache) | Lookup CRUD (FR-ADM-1, 2). |
| Admin | Identity | Admin accounts: `create / update / delete / list / setRole` | Admin management (FR-ADM-6). |
| Admin | Identity, Profile, Ride, Invoice | Read-only list/detail/report methods; `block/unblock` (Identity), `setLevel` (Profile) | Admin views and actions (FR-ADM-3…5, 8). |

#### Events (asynchronous)
| Event | Publisher | Consumer | Effect |
|---|---|---|---|
| `ride.started` | Ride | Invoice | Create Draft Ride invoice (FR-INV-1). |
| `ride.completed` | Ride | Invoice | Finalize invoice; cash → Paid, online → start payment (FR-INV-2…4). |
| `ride.cancelled` | Ride | Invoice | If a driver was assigned: create a Cancellation invoice for the cancelling user (FR-INV-10). |

Driver availability (reserve / release) uses **synchronous** calls, not events: two passengers may accept offers from the same driver at the same moment, and only an atomic check-and-set inside the accept request can stop both from winning (flow §2.2).

Ride never calls Invoice to create or change invoices; it only publishes events. Its only synchronous call into Invoice is the read-only `hasUnpaidInvoices` check.

Channel names, payloads, idempotency keys and delivery guarantees belong to the event catalog (Report 2 A4).

### 1.4 Dependency Rules

1. **No cycles.** Allowed call directions follow §1.1. In particular:
   - Ride → Driver (search, reserve, release); Driver never calls Ride. Driver knows who is on an active ride from its Redis **busy set**, which Ride keeps through `reserve` / `release`. This answers FR-DRV-3 (no going offline while busy) and keeps the FR-RID-4 search inside Redis for NFR-1.
   - Ride → Invoice is one read method plus events; Invoice never calls Ride. Anything Invoice needs from the ride (prices, snapshots, payment method, user) travels in the event payload.
   - Ride → Identity (`isActive`) and Identity → Profile; neither Profile nor Identity calls Ride.
   - Admin is a pure consumer: it calls Identity, Profile, Ride, Invoice, Promotion and Lookup, and nothing calls Admin. Admin account data lives in Identity with the other credentials, so admin login needs no call into Admin.
2. **Shared sub-modules depend on nothing domain-specific.** Auth, Promotion, Lookup and Realtime must not import any domain module. Auth guards rely only on the token, never on a call into Identity.
3. **Gateways depend on nothing in the domain.** Domain modules depend on the gateway **interface**; the implementation (fake or real) is chosen by module configuration.

---

## 2. Main Flows

Sequence diagrams for the main flows (Report 2 A3). Participants are the backend modules of §1; each store is drawn next to the module that owns it.

Conventions used in every flow:
- **Status change** = a conditional update on the expected current status (`update Ride where _id = :id and status = <from>`) plus a `RideStatusAudit` insert. If no document matched, the transition is rejected with 409. This is how a status change racing a cancel, or two accepts, is resolved: the first write wins.
- **Event bus** stands for the transport chosen in the event catalog (A4). Consumers are idempotent (NFR-9): Invoice uses the unique key `(rideId, type)`.
- **SSE events** used below: `ride.requested`, `ride.offer`, `ride.no_drivers`, `ride.assigned`, `ride.closed`, `ride.driver_arrived`, `ride.started`, `ride.completed`, `ride.cancelled`, `payment.required`, `payment.succeeded`, `payment.failed`.
- Endpoint paths are working names; the contracts are defined in the OpenAPI spec (A14).

### 2.1 Request a Ride and Notify Nearest Drivers
FR-RID-1…4, FR-DRV-4, NFR-1.

```mermaid
sequenceDiagram
    autonumber
    actor P as Passenger App
    participant RID as Ride
    participant DB as Mongo (Ride)
    participant IDN as Identity
    participant INV as Invoice
    participant LK as Lookup
    participant PR as Promotion
    participant MAP as Gateways (Maps)
    participant DRV as Driver
    participant RT as Realtime
    actor D as Driver Apps

    P->>RID: POST /rides (rideTypeId, pickup, dropoff, paymentMethod, promoCode?)
    RID->>IDN: isActive(userId)
    RID->>INV: hasUnpaidInvoices(userId)
    break blocked or has unpaid invoice
        RID-->>P: 409 with reason
    end
    RID->>LK: getRideType(rideTypeId)
    opt promoCode given
        RID->>PR: findByCode(code)
        break unknown code
            RID-->>P: 422 unknown promotion
        end
    end
    RID->>MAP: routeDistanceMiles(pickup, dropoff)
    RID->>DB: insert Ride (Created, active = true, snapshots, distanceMile) + audit
    break unique index (passenger, active = true) violated
        RID-->>P: 409 already has an active ride
    end
    RID->>DRV: findNearbyDrivers(pickup, 3)
    DRV-->>RID: driverIds (online, seen in last 60 s, not busy)
    RID->>DB: status Created to Pending + audit
    loop each driver found
        RID->>RT: pushToUser(driver, ride.requested)
        RT-->>D: SSE ride.requested
    end
    opt no driver found
        RID->>RT: pushToUser(passenger, ride.no_drivers)
    end
    RID-->>P: 201 ride (Pending)
```

- The "one active ride per passenger" check is enforced by a unique partial index, so two requests sent at once cannot both pass.
- With no driver in range the ride stays **Pending**; the passenger is told and may cancel (no automatic timeout, OI-9). Drivers who come online later do not receive rides that are already Pending.

### 2.2 Driver Offer and Passenger Accept
FR-DRV-5, FR-RID-5, FR-RID-6, DR-1e.

```mermaid
sequenceDiagram
    autonumber
    actor D as Driver App
    participant RID as Ride
    participant DB as Mongo (Ride)
    participant DRV as Driver
    participant RT as Realtime
    actor P as Passenger App

    D->>RID: POST /rides/:id/offers (price)
    RID->>DB: load ride
    break ride not Pending, or price below milePrice x distanceMile
        RID-->>D: 409 or 422
    end
    RID->>DB: insert RideOffer (expiresAt = now + 15 min)
    RID->>RT: pushToUser(passenger, ride.offer)
    RT-->>P: SSE ride.offer
    RID-->>D: 201 offer

    P->>RID: POST /rides/:id/offers/:offerId/accept
    RID->>DRV: reserve(driverId)
    break driver offline, not seen recently, or busy
        DRV-->>RID: false
        RID-->>P: 409 driver not available
    end
    RID->>DB: begin transaction
    RID->>DB: update Ride where status = Pending, set WaitingDriver, driver, acceptedPrice
    RID->>DB: update RideOffer where expiresAt > now, set isAccepted, unset expiresAt
    RID->>DB: insert audit Pending to WaitingDriver
    alt both updates matched
        RID->>DB: commit
        RID->>RT: pushToUser(driver, ride.assigned)
        RT-->>D: SSE ride.assigned
        RID->>RT: pushToUser(other offering drivers, ride.closed)
        RID-->>P: 200 ride (WaitingDriver)
    else ride already accepted or offer expired
        RID->>DB: abort
        RID->>DRV: release(driverId)
        RID-->>P: 409
    end
```

- **Same driver, two passengers:** `reserve` is one Redis script (check online and fresh, then `SADD busy`), so only one accept can reserve the driver.
- **Two accepts on the same ride:** only one matches `status = Pending`; the other aborts and releases its driver.
- **Accept racing the TTL delete:** the offer update requires `expiresAt > now`, because the Mongo TTL monitor runs only about once a minute. Once accepted, `expiresAt` is unset, so the TTL index can no longer delete the offer.
- The ride and offer updates share one Mongo transaction, which needs MongoDB running as a replica set (A12).
- Other offers are not touched: they become void because the ride is no longer Pending, and the TTL index deletes them later.
- A driver may go offline with open offers; accepting such an offer fails at `reserve`.

### 2.3 Driver Online, Location Updates, Offline
FR-DRV-1…3, DR-1c, DR-1i.

```mermaid
sequenceDiagram
    autonumber
    actor D as Driver App
    participant DRV as Driver
    participant R as Redis (Driver)
    participant PRF as Profile

    D->>DRV: POST /driver/online (lat, lng)
    DRV->>PRF: setAvailability(driverId, true)
    DRV->>R: GEOADD drivers:geo, ZADD drivers:lastseen now
    DRV-->>D: 200

    loop every 10 s while online
        D->>DRV: PUT /driver/location (lat, lng)
        alt driver is in drivers:geo
            DRV->>R: GEOADD drivers:geo, ZADD drivers:lastseen now
            DRV-->>D: 204
        else driver is offline
            DRV-->>D: 409 go online first
        end
    end

    D->>DRV: POST /driver/offline
    DRV->>R: script: if in drivers:busy fail, else ZREM drivers:geo and drivers:lastseen
    alt driver is busy
        DRV-->>D: 409 on an active ride
    else
        DRV->>PRF: setAvailability(driverId, false)
        DRV-->>D: 200
    end
```

Redis keys owned by Driver (members are driver profile IDs):

| Key | Type | Meaning |
|---|---|---|
| `drivers:geo` | GEO | Live location of every online driver. Membership = online. |
| `drivers:lastseen` | Sorted set, score = last update time | Drivers not seen for 60 s are treated as gone (app closed without going offline). |
| `drivers:busy` | Set | Drivers on an active ride; changed only by `reserve` / `release`. |

`findNearbyDrivers` = `GEOSEARCH drivers:geo` by 3-mile radius, then drop members that are in `drivers:busy` or have a `drivers:lastseen` score older than 60 s; all in Redis, so it meets NFR-1. A periodic job removes stale members from `drivers:geo` and `drivers:lastseen` (A10). The 10 s update interval and the 60 s stale limit are config values.

### 2.4 Ride Lifecycle, Invoice and Online Payment
FR-DRV-6, FR-RID-7, FR-RID-8, FR-INV-1…6, FR-INV-9.

```mermaid
sequenceDiagram
    autonumber
    actor D as Driver App
    participant RID as Ride
    participant DRV as Driver
    participant RT as Realtime
    actor P as Passenger App
    participant BUS as Event bus
    participant INV as Invoice
    participant DB as MySQL (Invoice)
    participant PG as Gateways (Payment)
    participant PSP as Payment Provider

    D->>RID: POST /rides/:id/arrived
    RID->>RID: status WaitingDriver to DriverArrived + audit
    RID->>RT: pushToUser(passenger, ride.driver_arrived)
    D->>RID: POST /rides/:id/start
    RID->>RID: status DriverArrived to Ongoing + audit, set extraWaitingMinute
    RID->>RT: pushToUser(passenger, ride.started)
    RID->>BUS: ride.started (pricing inputs)
    BUS->>INV: ride.started
    INV->>DB: insert Draft Ride invoice (unique rideId + type)
    D->>RID: POST /rides/:id/dropoff
    RID->>RID: status Ongoing to Arrived + audit
    D->>RID: POST /rides/:id/complete
    RID->>RID: status Arrived to Completed, active = false + audit
    RID->>DRV: release(driverId)
    RID->>RT: pushToUser(passenger, ride.completed)
    RID->>BUS: ride.completed (pricing inputs)
    BUS->>INV: ride.completed
    alt cash
        INV->>DB: compute totals, invoice Paid (one transaction)
    else online
        INV->>DB: compute totals, invoice Pending, insert PaymentTransaction Pending
        INV->>PG: createSession(transactionId, amount)
        PG->>PSP: create checkout session
        PSP-->>PG: gatewayReference, paymentUrl
        INV->>DB: save gatewayReference
        INV->>RT: pushToUser(passenger, payment.required with paymentUrl)
        RT-->>P: SSE payment.required
        P->>PSP: pays on the provider page
        PSP->>INV: POST /payments/webhook
        INV->>PG: verifyWebhook(signature)
        INV->>DB: lock transaction by gatewayReference
        alt transaction already Paid or Rejected
            INV-->>PSP: 200, ignored (duplicate delivery)
        else success and amount = sum of invoice grandTotal
            INV->>DB: transaction Paid, linked invoices Paid (one transaction)
            INV->>RT: pushToUser(passenger, payment.succeeded)
        else failure or amount mismatch
            INV->>DB: transaction Rejected, invoices stay Pending
            INV->>RT: pushToUser(passenger, payment.failed)
        end
        INV-->>PSP: 200
    end
```

- **Waiting minutes (FR-RID-8)** are computed once, at start, from audit timestamps: `extraWaitingMinute = max(0, ceil(minutes(DriverArrived to Ongoing)) − waitingMinutesIncluded)`. No live timer is needed.
- **Pricing inputs in both events:** `ride.started` and `ride.completed` both carry `rideId`, the passenger `userId`, `paymentMethod`, `acceptedPrice`, `extraWaitingMinute`, `extraWaitingMinutePrice` and `promotionSnapshot`. If `ride.started` is lost or arrives late, `ride.completed` creates the invoice instead (an upsert on `(rideId, type)`), so a ride never gets two invoices and never ends up without one.
- The external gateway call happens **outside** any MySQL transaction: the transaction row is committed as Pending first, then the session is created.
- **A payment that never arrives:** the invoice stays Pending, so the passenger cannot request another ride (FR-RID-2) until they pay it through flow §2.5b. Timeouts for Pending transactions with no webhook are A10.
- **Rejected attempt:** the invoice stays **Pending**; a new attempt creates a new transaction (§2.5b).

### 2.5 Cancellation and Settling Invoices
FR-RID-9, FR-DRV-7, FR-INV-8, FR-INV-10…12.

#### 2.5a Cancel a ride

```mermaid
sequenceDiagram
    autonumber
    actor U as Passenger or Driver App
    participant RID as Ride
    participant DRV as Driver
    participant RT as Realtime
    participant BUS as Event bus
    participant INV as Invoice
    participant DB as MySQL (Invoice)

    U->>RID: POST /rides/:id/cancel
    RID->>RID: update where status in allowed set and caller is on the ride, set Cancelled, active = false + audit (actor)
    break no match (already Ongoing, Cancelled, or not the caller's ride)
        RID-->>U: 409
    end
    alt a driver was assigned
        RID->>DRV: release(driverId)
        RID->>RT: pushToUser(other party, ride.cancelled)
    else still Pending
        RID->>RT: pushToUser(drivers who offered, ride.closed)
    end
    RID->>BUS: ride.cancelled (rideId, cancelling userId and role, driverAssigned, fee)
    RID-->>U: 200
    BUS->>INV: ride.cancelled
    opt driverAssigned
        INV->>DB: insert Cancellation invoice, Pending, online (unique rideId + type)
    end
```

Allowed set: a passenger may cancel from `Created`, `Pending`, `WaitingDriver` or `DriverArrived`; a driver only from `WaitingDriver` or `DriverArrived`, and only their own ride. The fee comes from the ride type snapshot (`cancellationPassengerFees` or `cancellationDriverFees`).

#### 2.5b Pay one invoice (passenger) or settle many (driver)

```mermaid
sequenceDiagram
    autonumber
    actor U as Passenger or Driver App
    participant INV as Invoice
    participant DB as MySQL (Invoice)
    participant PG as Gateways (Payment)
    participant PSP as Payment Provider

    alt passenger pays one invoice
        U->>INV: POST /invoices/:id/pay
    else driver settles cancellation invoices
        U->>INV: POST /invoices/settle (invoiceIds or all)
    end
    INV->>DB: begin, SELECT invoices FOR UPDATE
    break any invoice not owned by caller, not Pending, or already in a Pending transaction
        INV->>DB: rollback
        INV-->>U: 409
    end
    INV->>DB: insert PaymentTransaction Pending (amount = sum of grandTotal), link invoices, commit
    INV->>PG: createSession(transactionId, amount)
    PG->>PSP: create checkout session
    PSP-->>PG: gatewayReference, paymentUrl
    INV->>DB: save gatewayReference
    INV-->>U: 200 paymentUrl
    Note over U,PSP: Result arrives by webhook, handled as in §2.4. On success all linked invoices become Paid in one MySQL transaction.
```

- A passenger with any unpaid invoice is rejected at ride request (§2.1, step 3) until it is paid here.
- An invoice may belong to only **one Pending transaction at a time**; the row lock plus this check stops double payment from two tabs or a settle racing a single pay.
- A driver's unpaid invoices block nothing (FR-INV-12); settling is optional for them in v1.

### 2.6 Forget Password (OTP)
FR-IDN-6.

```mermaid
sequenceDiagram
    autonumber
    actor U as Passenger or Driver App
    participant IDN as Identity
    participant R as Redis (Identity)
    participant DB as Mongo (Users)
    participant SMS as Gateways (SMS)

    U->>IDN: POST /auth/password/otp (country, mobile)
    IDN->>R: INCR otp:rate:country:mobile (TTL 1 h)
    break more than 3 requests in the hour
        IDN-->>U: 429
    end
    IDN->>DB: find active user by country + mobile
    opt user found
        IDN->>R: SET otp:userId = hash(code), attempts = 0, TTL 5 min (replaces any older code)
        IDN->>SMS: send(mobile, code)
        Note over SMS: v1 fake gateway writes the code to the log
    end
    IDN-->>U: 202 (same answer whether or not the user exists)

    U->>IDN: POST /auth/password/otp/verify (country, mobile, code)
    IDN->>R: increment attempts on otp:userId
    alt no code, or more than 5 attempts
        IDN->>R: DEL otp:userId
        IDN-->>U: 400 request a new code
    else wrong code
        IDN-->>U: 400 invalid code
    else code matches
        IDN->>R: DEL otp:userId (single use)
        IDN->>R: SET reset:token = userId, TTL 10 min
        IDN-->>U: 200 resetToken
    end

    U->>IDN: POST /auth/password/reset (resetToken, newPassword)
    IDN->>R: GETDEL reset:token
    break token missing or expired
        IDN-->>U: 400
    end
    IDN->>DB: update password = bcrypt(newPassword)
    IDN-->>U: 204
```

- The code is 6 digits and stored hashed. With at most 5 attempts per code and 3 codes per hour, guessing is not practical.
- The short-lived, single-use **reset token** proves the OTP was verified before the reset.
- Logging the code is for v1 only and must be off in production (A15).
