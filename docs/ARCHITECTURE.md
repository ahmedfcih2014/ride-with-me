# Architecture

| Item | Value |
|---|---|
| Version | 0.4 (Draft) |
| Related | [SRS.md](SRS.md), [DATA_MODEL.md](DATA_MODEL.md), [FUNCTIONALITIES.md](FUNCTIONALITIES.md), [TECH_STACK.md](TECH_STACK.md) |
| Covers | §1 Backend modules and ownership. §2 Main flows (sequence diagrams). §3 Event catalog and delivery guarantees. Other views (containers, deployment) will be added in later sections. |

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

Solid arrow = exported service call. Dotted arrow = event (outbox + Redis Stream, see §3). Every controller uses the **Auth** guards; those arrows are left out to keep the diagram readable.

### 1.2 Module Ownership

| Module | Owns (data) | Responsibilities |
|---|---|---|
| **Identity** | `Users`, `Admin` (Mongo); OTPs, OTP rate counters, reset tokens (Redis) | All principals and credentials. Register, login, block check at login (FR-IDN-1…5, 7). Forget-password: request OTP, verify OTP, reset password (FR-IDN-6, flow §2.6). Sends the OTP through **Gateways**. Admin login (FR-IDN-8). Exports `isActive(userId)` for Ride, admin-account methods and user `block/unblock` for Admin. |
| **Profile** | `PassengerProfile`, `DriverProfile` (Mongo) | View/update own profile (FR-PRF-1…4). Creates the profile with the default level when Identity registers a user (FR-IDN-7). Exports `setAvailability(driverId, bool)` for Driver and `setLevel(...)` for Admin (FR-ADM-8). |
| **Driver** | Redis: GEO index of live locations, last-seen set, busy set | Location updates (FR-DRV-1), go online/offline (FR-DRV-2, 3), flow §2.3. Exports to Ride: `findNearbyDrivers` (online, recently seen, not busy), `reserve(driverId)` and `release(driverId)`, each an atomic Redis script. Consumes no events. |
| **Ride** | `Ride`, `RideOffer`, `RideStatusAudit`, `OutboxEvent` (Mongo); relay lock (Redis); producer of the `ride-events` stream | Request, offers, accept, status transitions, cancel, rate (FR-RID-*, FR-DRV-4…7), flows §2.1, §2.2, §2.4, §2.5. Writes a `RideStatusAudit` on every status change (FR-RID-14). Reserves the driver on accept and releases them when the ride completes or is cancelled. Publishes ride events for Invoice through its outbox and relay (§3). |
| **Invoice / Payment** | `Invoice`, `PaymentTransaction`, `processed_event` (MySQL); consumer group `invoice` and `ride-events.dlq` (Redis) | Draft / finalize / cancellation invoices from ride events (FR-INV-1…4, 10). Online payment, payment webhook, passenger pay (FR-INV-5…8). Driver settlement of cancellation invoices, with endpoints restricted to drivers (FR-INV-11, 12). Exports `hasUnpaidInvoices(userId)` for Ride (FR-RID-2). |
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

Channel names, payloads, idempotency keys and delivery guarantees are in the event catalog (§3).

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
- **Event bus** = Ride writes the event to its outbox **in the same Mongo transaction** as the status change and audit; a relay publishes it to the Redis Stream `ride-events`; Invoice consumes it in group `invoice` (§3). Delivery is at-least-once; consumers are idempotent (NFR-9) by `eventId` and by the unique key `(rideId, type)`.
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
    RID->>RID: status DriverArrived to Ongoing + audit + outbox ride.started, set extraWaitingMinute (one Mongo transaction)
    RID->>RT: pushToUser(passenger, ride.started)
    RID-->>BUS: relay publishes ride.started (pricing inputs)
    BUS->>INV: ride.started
    INV->>DB: insert Draft Ride invoice (unique rideId + type) + processed_event
    INV->>BUS: XACK
    D->>RID: POST /rides/:id/dropoff
    RID->>RID: status Ongoing to Arrived + audit
    D->>RID: POST /rides/:id/complete
    RID->>RID: status Arrived to Completed, active = false + audit + outbox ride.completed (one Mongo transaction)
    RID->>DRV: release(driverId)
    RID->>RT: pushToUser(passenger, ride.completed)
    RID-->>BUS: relay publishes ride.completed (pricing inputs)
    BUS->>INV: ride.completed
    alt cash
        INV->>DB: compute totals, invoice Paid + processed_event (one transaction)
        INV->>BUS: XACK
    else online
        INV->>DB: compute totals, invoice Pending, insert PaymentTransaction Pending + processed_event (one transaction)
        INV->>PG: createSession(transactionId, amount)
        PG->>PSP: create checkout session
        PSP-->>PG: gatewayReference, paymentUrl
        INV->>DB: save gatewayReference
        INV->>RT: pushToUser(passenger, payment.required with paymentUrl)
        RT-->>P: SSE payment.required
        INV->>BUS: XACK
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
- **Event handling** (idempotency, retries, the payment-session step after a crash) follows §3.5.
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
    RID->>RID: update where status in allowed set and caller is on the ride, set Cancelled, active = false + audit (actor) + outbox ride.cancelled (one Mongo transaction)
    break no match (already Ongoing, Cancelled, or not the caller's ride)
        RID-->>U: 409
    end
    alt a driver was assigned
        RID->>DRV: release(driverId)
        RID->>RT: pushToUser(other party, ride.cancelled)
    else still Pending
        RID->>RT: pushToUser(drivers who offered, ride.closed)
    end
    RID-->>BUS: relay publishes ride.cancelled (rideId, cancelling userId and role, driverAssigned, fee)
    RID-->>U: 200
    BUS->>INV: ride.cancelled
    opt driverAssigned
        INV->>DB: insert Cancellation invoice, Pending, online (unique rideId + type)
    end
    INV->>DB: processed_event (same MySQL transaction)
    INV->>BUS: XACK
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

---

## 3. Event Catalog and Delivery Guarantees

Domain events between backend modules (Report 2 A4). SSE pushes to clients are **not** domain events; they are covered in §2 and by SSE scaling (A6).

### 3.1 Decision: Transactional Outbox + Redis Streams

| Option | Verdict | Why |
|---|---|---|
| Redis pub/sub | Rejected | Fire-and-forget: a message is lost if no subscriber is connected at that moment or the subscriber crashes while handling it. A lost `ride.completed` or `ride.cancelled` means a missing invoice (breaks NFR-9 and the money path). |
| Publish to Redis Streams right after the Mongo commit | Rejected | A crash between the Mongo commit and `XADD` loses the event with no trace. |
| Invoice reads Ride's Mongo change stream directly | Rejected | Invoice would read a collection it does not own (§1 rule) and depend on Ride's internal document shape. |
| Kafka / RabbitMQ | Rejected for v1 | New infrastructure to run, for one producer and one consumer. Can replace the stream later behind the same publisher/consumer interfaces. |
| In-process NestJS `EventEmitter` | Rejected | Not durable; lost on crash; does not cross instances. |
| **Outbox in Mongo + relay + Redis Stream with consumer groups** | **Chosen** | The event is written in the **same Mongo transaction** as the status change, so it exists if and only if the change happened. The stream keeps entries until acknowledged, supports retries, and Redis is already in the stack. |

**Guarantee:** delivery is **at-least-once** end to end; effects are **exactly-once** because every consumer is idempotent (NFR-9). There is **no ordering guarantee** between events of the same ride; handlers are written so that any order gives the same result (§3.5).

### 3.2 Pipeline

```mermaid
flowchart LR
    subgraph RideMod["Ride module"]
        CMD["Status change<br/>(conditional update)"]
        subgraph MTX["one Mongo transaction"]
            RIDE[(Ride)]
            AUD[(RideStatusAudit)]
            OBX[(OutboxEvent)]
        end
        REL["Outbox relay<br/>(single active instance)"]
    end
    STR[["Redis Stream<br/>ride-events"]]
    DLQ[["Redis Stream<br/>ride-events.dlq"]]
    subgraph InvMod["Invoice module"]
        CON["Consumer group invoice<br/>(one consumer per instance)"]
        subgraph STX["one MySQL transaction"]
            PE[(processed_event)]
            INVT[(Invoice / PaymentTransaction)]
        end
    end

    CMD --> RIDE & AUD & OBX
    REL -- "poll unpublished, XADD, mark published" --> STR
    OBX -.-> REL
    STR -- "XREADGROUP" --> CON
    CON --> PE & INVT
    CON -- "XACK after commit" --> STR
    CON -- "after max deliveries or invalid payload" --> DLQ
```

1. **Write.** Ride performs the status change, the `RideStatusAudit` insert and the `OutboxEvent` insert in one Mongo transaction (replica set, already required by §2.2). SSE pushes and `release(driverId)` happen only after the commit.
2. **Relay.** A background worker inside Ride reads `OutboxEvent` documents with `publishedAt = null` in `_id` order (batch of 100, every 200 ms), `XADD`s each one to `ride-events`, then sets `publishedAt`. Only one relay runs at a time across instances: it holds the Redis lock `outbox:relay:lock` (`SET NX PX 10000`, renewed every 3 s); another instance takes over if the lock expires. A crash between `XADD` and setting `publishedAt` publishes the event twice; consumers drop the duplicate by `eventId`.
3. **Consume.** Each backend instance runs one consumer in the group `invoice` (consumer name `invoice-<host>-<pid>`), reading with `XREADGROUP ... BLOCK 5000 COUNT 10`. The handler runs the event's effects with an inbox insert in one MySQL transaction (§3.4), then `XACK`s. Nothing is acknowledged before the commit.
4. **Retry.** A failed handler does not `XACK`, so the entry stays in the group's pending list. Every 15 s each consumer runs `XAUTOCLAIM` for entries idle for more than 30 s and retries them. Once an entry has been delivered **10 times** (about 5 minutes), it is copied to `ride-events.dlq` with the last error, acknowledged on the main stream, logged at error level and counted in a metric (A15). A payload that fails schema validation goes to the DLQ at once, without retries.
5. **Replay.** An operator command re-adds DLQ entries to `ride-events` unchanged (same `eventId`), which is safe because handlers are idempotent.

Expected latency from commit to handler is under 500 ms, which keeps the `payment.required` SSE within NFR-2.

### 3.3 Channels and Envelope

| Name | Kind | Owner | Notes |
|---|---|---|---|
| `ride-events` | Redis Stream | Ride (producer) | All Ride domain events. Trimmed on `XADD` with `MINID ~` 7 days. |
| `ride-events.dlq` | Redis Stream | Invoice (consumer) | Dead letters with `error`, `deliveries`, `failedAt` fields. Not trimmed automatically. |
| `invoice` | Consumer group on `ride-events` | Invoice | Created with `XGROUP CREATE ride-events invoice $ MKSTREAM` at startup (ignore "already exists"). |
| `outbox:relay:lock` | Redis key | Ride | Relay leader lock. |

A future consumer (e.g. notifications, analytics) gets its own consumer group on the same stream and its own `consumer` value in its inbox; it does not affect Invoice.

Every event uses the same envelope. Stream entry fields are flat strings: `eventId`, `type`, `version`, `occurredAt`, `aggregateId`, `payload` (JSON string).

```json
{
  "eventId": "01JEXAMPLE7Q3Z8M2K4V6N9P0R",
  "type": "ride.completed",
  "version": 1,
  "occurredAt": "2026-12-05T10:15:30.123Z",
  "aggregateId": "6751a9c2e4b0f1a2b3c4d5e6",
  "payload": { }
}
```

| Field | Meaning |
|---|---|
| `eventId` | ULID created by Ride when it writes the outbox document; also the outbox `_id`. **Idempotency key** for every consumer. |
| `type` | Event name from §3.4. |
| `version` | Payload schema version. Adding an optional field keeps the version; removing or changing a field creates a new version, and consumers accept both until all producers are upgraded. |
| `occurredAt` | Time of the status change (same as the `RideStatusAudit.createdAt`). |
| `aggregateId` | `rideId`. Also used as the **correlation ID** in logs and traces (A15). |

Payload conventions: IDs are strings; **user IDs are `Users` IDs** (not profile IDs), the same ID the access token carries and `Invoice.userId` stores; money is a JSON number in the system currency (A4 assumption) with at most 2 decimals; times are ISO-8601 UTC.

### 3.4 Events

All events are produced by **Ride** and consumed by **Invoice** (group `invoice`).

#### `ride.started` (v1)
Raised by the transition `DriverArrived → Ongoing` (FR-DRV-6). Effect: create the Draft Ride invoice (FR-INV-1).

```json
{
  "rideId": "6751a9c2e4b0f1a2b3c4d5e6",
  "passengerUserId": "6751a0b1e4b0f1a2b3c4d001",
  "paymentMethod": "online",
  "acceptedPrice": 42.5,
  "extraWaitingMinute": 3,
  "extraWaitingMinutePrice": 0.5,
  "promotionSnapshot": { "code": "WELCOME10", "discountPercentage": 10, "cappedDiscount": 5 },
  "startedAt": "2026-12-05T09:50:12.000Z"
}
```
`promotionSnapshot` is `null` when the ride has no promotion.

#### `ride.completed` (v1)
Raised by the transition `Arrived → Completed` (FR-DRV-6). Effect: finalize the Ride invoice; cash → Paid, online → Pending + payment session (FR-INV-2…4).

Payload: the same fields as `ride.started`, plus `completedAt`. It repeats all pricing inputs on purpose, so the invoice can be built from this event alone if `ride.started` is late or lost.

#### `ride.cancelled` (v1)
Raised by any transition to `Cancelled` (FR-RID-9, FR-DRV-7). Effect: if a driver was assigned, create the Cancellation invoice for the cancelling user (FR-INV-10); otherwise nothing.

```json
{
  "rideId": "6751a9c2e4b0f1a2b3c4d5e6",
  "cancelledBy": { "userId": "6751a0b1e4b0f1a2b3c4d001", "role": "passenger" },
  "fromStatus": "WaitingDriver",
  "driverAssigned": true,
  "fee": 3,
  "cancelledAt": "2026-12-05T09:41:02.000Z"
}
```
`role` is `passenger` or `driver`. `fee` is `cancellationPassengerFees` or `cancellationDriverFees` from `rideTypeSnapshot`, chosen by `role`; it is `0` when `driverAssigned` is false.

### 3.5 Consumer Rules (Invoice)

Every handler runs as: **(1)** one MySQL transaction that inserts `processed_event (eventId, consumer = 'invoice')` and applies the effect; **(2)** any external follow-up step; **(3)** `XACK`. If the `processed_event` insert hits the primary key, step 1 is skipped (duplicate delivery) but step 2 still runs, so a crash after the commit is completed on redelivery. The unique key `(rideId, type)` on Invoice is a second guard that holds even if an event is republished with a new `eventId` (e.g. a manual fix).

| Event | Step 1 (MySQL transaction) | Step 2 (after commit) |
|---|---|---|
| `ride.started` | `INSERT IGNORE` the Ride invoice, status Draft, from the payload. If `(rideId, Ride)` already exists in any status (the `ride.completed` was handled first), this is a no-op. | None. |
| `ride.completed` | `INSERT IGNORE` a Draft `(rideId, Ride)` invoice (covers a late or lost `ride.started`), then `SELECT ... FOR UPDATE` it. Draft → compute totals (FR-INV-2); cash → Paid; online → Pending and insert a Pending `PaymentTransaction` linked to it. Already Pending or Paid → do nothing. | Online only: if the invoice's Pending transaction has no `gatewayReference`, call `createSession` with the transaction ID as the gateway's idempotency key, save the reference, push `payment.required` (SSE). Already has a reference → do nothing. |
| `ride.cancelled` | `driverAssigned = false` → only the inbox insert. Otherwise insert a Cancellation invoice (Pending, online, no discount, `userId = cancelledBy.userId`, amount = `fee`). If `(rideId, Cancellation)` exists, do nothing. | None. |

Order independence for one ride:
- `ride.started` and `ride.completed` may arrive in either order or with one of them missing; both orders end in one finalized Ride invoice.
- `ride.cancelled` never meets `ride.started` / `ride.completed` for the same ride, because the state machine allows cancelling only before `Ongoing` (§3.4.1 in the SRS, enforced by the conditional update in §2.5a).
- A duplicate of any event is a no-op by `eventId`, and by `(rideId, type)` if the `eventId` differs.

### 3.6 Storage and Operations

| Item | Rule |
|---|---|
| `OutboxEvent` (Mongo, Ride) | Fields in [DATA_MODEL.md](DATA_MODEL.md#outboxevent). Partial index on `_id` where `publishedAt = null` for the relay query. TTL index on `publishedAt` (7 days); unpublished documents have no `publishedAt` and are never deleted by it. |
| `processed_event` (MySQL, Invoice) | Primary key `(eventId, consumer)`. Rows older than 30 days may be purged; by then the stream no longer holds the event. |
| Redis persistence | AOF on, `appendfsync everysec`. At most about 1 s of stream writes can be lost if Redis crashes; such events are already marked published in the outbox, so the reconciliation job (A5) is the safety net. |
| Redis eviction | `maxmemory-policy volatile-lru`, and every cache key has a TTL. Streams, the relay lock and driver sets have no TTL, so memory pressure evicts only cache entries, never events. |
| Monitoring (A15) | Outbox backlog (count with `publishedAt = null`, oldest age), stream pending count per group, DLQ length (alert when > 0), handler errors by `type`. |

Still out of A4 and left to their own items: the reconciliation job that cross-checks rides and invoices (A5), payment timeouts and other timers (A10), and the full ADR write-ups for these decisions (A8).
