# Architecture

| Item | Value |
|---|---|
| Version | 0.8 (Draft) |
| Related | [SRS.md](SRS.md), [DATA_MODEL.md](DATA_MODEL.md), [FUNCTIONALITIES.md](FUNCTIONALITIES.md), [TECH_STACK.md](TECH_STACK.md) |
| Covers | §1 Backend modules and ownership. §2 Main flows (sequence diagrams). §3 Event catalog and delivery guarantees. §4 Cross-store consistency and reconciliation. §5 Real-time delivery (SSE) at scale. §6 Invoice and payment transaction state machines. §7 System context and containers (**start here** for the big picture). The deployment view will be added in a later section. |

---

## 1. Backend Modules

The backend is one NestJS application (a modular monolith, run as `api` and `worker` roles: §7) made of NestJS modules. Each module **owns** its data and is the only one that reads or writes it. Other modules reach that data in only two ways:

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
    RID -- "findNearby / reserve / release, reconciliation" --> DRV
    RID -- "hasUnpaidInvoices(userId), reconciliation reads" --> INV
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
| **Driver** | Redis: GEO index of live locations, last-seen set, busy set | Location updates (FR-DRV-1), go online/offline (FR-DRV-2, 3), flow §2.3. Exports to Ride: `findNearbyDrivers` (online, recently seen, not busy), `reserve(driverId)` and `release(driverId)`, each an atomic Redis script; `listBusy` and `markBusy` for reconciliation (§4.5). Consumes no events. |
| **Ride** | `Ride`, `RideOffer`, `RideStatusAudit`, `OutboxEvent`, `ReconciliationIssue` (Mongo); relay and reconcile locks (Redis); producer of the `ride-events` stream | Request, offers, accept, status transitions, cancel, rate (FR-RID-*, FR-DRV-4…7), flows §2.1, §2.2, §2.4, §2.5. Writes a `RideStatusAudit` on every status change (FR-RID-14). Reserves the driver on accept and releases them when the ride completes or is cancelled. Publishes ride events for Invoice through its outbox and relay (§3). Runs the cross-store reconciliation job (§4). |
| **Invoice / Payment** | `Invoice`, `PaymentTransaction`, `processed_event` (MySQL); consumer group `invoice` and `ride-events.dlq` (Redis) | Draft / finalize / cancellation invoices from ride events (FR-INV-1…4, 10). Online payment, payment webhook, passenger pay (FR-INV-5…8). Driver settlement of cancellation invoices, with endpoints restricted to drivers (FR-INV-11, 12). Exports `hasUnpaidInvoices(userId)` for Ride (FR-RID-2) and the read-only `getInvoiceStates` / `listInvoices` for reconciliation (§4.5). |
| **Admin** | None (orchestration only) | All admin-facing endpoints and their RBAC (FR-ADM-7). Admin accounts and roles through Identity (FR-ADM-6); lookups and promotions CRUD through the shared sub-modules (FR-ADM-1, 2, 9); users, rides and reports through methods exported by Identity, Profile, Ride and Invoice (FR-ADM-3…5, 8). Exports nothing. |
| **Auth** (shared sub-module) | None (signing keys from config) | Signs and verifies access tokens; `AuthGuard` (valid token) and `RolesGuard` (admin roles, profile type) used by every controller (NFR-4, FR-ADM-7). The token carries `userId`, `profileType`, `profileId` (or `adminId`, `role`). It reads no module data. Token lifetime, refresh and revocation of blocked users' tokens are Report 2 A9. |
| **Promotion** (shared sub-module) | `Promotion` (Mongo) | CRUD service used by Admin (FR-ADM-9). Lookup by code used by Ride at request time to validate the code and build `promotionSnapshot` (FR-RID-1, DR-1h). No controllers of its own. |
| **Lookup** (shared sub-module) | `Country`, `CarType`, `CarMake`, `RideType`, `ProfileType`, `ProfileLevel` (Mongo) + Redis cache | CRUD service used by Admin; read-through cached reads used by every module (FR-ADM-1, 2, NFR-3). Public read endpoints (countries, ride types, car types, car makes) are served by this sub-module; write endpoints only through Admin. |
| **Realtime / SSE** (shared sub-module) | SSE connections; Redis: per-user event buffers `sse:buf:*`, channels `sse:notify:*` | SSE subscribe endpoint with `Last-Event-ID` resume; holds client streams and exports `pushToUser(userId, type, data)` and `pushToUsers(...)`. Ride and Invoice push through it (FR-DRV-4, FR-RID-5, 7, payment status). Cross-instance delivery, reconnect and the SSE event catalog: §5. |
| **Gateways** | None (adapters only) | Outbound adapters to third parties, each behind an interface so it can be swapped: **SmsGateway** `send(mobile, message)`, v1 binds the fake implementation that writes to the log (FR-IDN-6); **PaymentGateway** `createSession`, `verifyWebhook`, `getStatus`, `expireSession`, `refund` (FR-INV-4…6, §6); **MapsGateway** `routeDistanceMiles` (`distanceMile`). The payment webhook endpoint is handled by Invoice, which uses PaymentGateway to verify it. |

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
| Ride | Invoice | `getInvoiceStates(rideIds)`, `listInvoices(from, to)` | Reconciliation checks C1–C5, read-only (§4). |
| Ride | Driver | `listBusy()`, `markBusy(driverId)` | Reconciliation check C6 (§4). |
| Ride, Invoice | Realtime | `pushToUser(userId, type, data)`, `pushToUsers(userIds, type, data)` | SSE notifications (FR-DRV-4, FR-RID-5, 7, payment status), delivered to whichever instance holds the connection (§5). |
| Identity | Auth | `signToken(claims)` | Login and admin login (FR-IDN-4, 8). |
| Identity | Gateways (SmsGateway) | `send(mobile, message)` | Deliver the OTP (FR-IDN-6). |
| Identity | Profile | `createForUser(user, profileType)` | Profile with default level on register (FR-IDN-7). |
| Driver | Profile | `setAvailability(driverId, available)` | Online/offline (FR-DRV-2, 3). |
| Invoice | Gateways (PaymentGateway) | `createSession(...)`, `verifyWebhook(...)`, `getStatus(...)`, `expireSession(...)`, `refund(...)` | Online payment, status check and refunds (FR-INV-4…6, 8, 11, 13; §6). |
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

Ride never calls Invoice to create or change invoices; it only publishes events. Its synchronous calls into Invoice are read-only: the `hasUnpaidInvoices` check and the reconciliation reads (§4.5). A missing invoice is repaired by republishing the ride event, never by a call.

Channel names, payloads, idempotency keys and delivery guarantees are in the event catalog (§3).

### 1.4 Dependency Rules

1. **No cycles.** Allowed call directions follow §1.1. In particular:
   - Ride → Driver (search, reserve, release); Driver never calls Ride. Driver knows who is on an active ride from its Redis **busy set**, which Ride keeps through `reserve` / `release`. This answers FR-DRV-3 (no going offline while busy) and keeps the FR-RID-4 search inside Redis for NFR-1.
   - Ride → Invoice is read-only methods plus events; Invoice never calls Ride. Anything Invoice needs from the ride (prices, snapshots, payment method, user) travels in the event payload.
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
- **SSE events** used below: `ride.requested`, `ride.offer`, `ride.no_drivers`, `ride.assigned`, `ride.closed`, `ride.driver_arrived`, `ride.started`, `ride.completed`, `ride.cancelled`, `payment.required`, `payment.succeeded`, `payment.failed`, `payment.refunded`. Payloads and delivery: §5.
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
        INV->>PG: createSession(transactionId, amount, expires in 30 min)
        PG->>PSP: create checkout session
        PSP-->>PG: gatewayReference, paymentUrl
        INV->>DB: save gatewayReference, paymentUrl
        INV->>RT: pushToUser(passenger, payment.required with paymentUrl)
        RT-->>P: SSE payment.required
        INV->>BUS: XACK
        P->>PSP: pays on the provider page
        PSP->>INV: POST /payments/webhook
        INV->>PG: verifyWebhook(signature)
        INV->>DB: lock transaction by transactionId (client reference), apply §6.3
        alt duplicate, or no transition from the current status
            INV-->>PSP: 200, ignored
        else success, amount matches, all linked invoices Pending
            INV->>DB: transaction Paid, linked invoices Paid + audit (one transaction)
            INV->>RT: pushToUser(passenger, payment.succeeded)
        else success, but amount mismatch or an invoice already Paid
            INV->>DB: transaction Refunding + audit
            INV->>PG: refund(gatewayReference, capturedAmount)
            INV->>RT: pushToUser(passenger, payment.refunded)
        else failure
            INV->>DB: transaction Rejected + audit, invoices stay Pending
            INV->>RT: pushToUser(passenger, payment.failed)
        end
        INV-->>PSP: 200
    end
```

- **Waiting minutes (FR-RID-8)** are computed once, at start, from audit timestamps: `extraWaitingMinute = max(0, ceil(minutes(DriverArrived to Ongoing)) − waitingMinutesIncluded)`. No live timer is needed.
- **Event handling** (idempotency, retries, the payment-session step after a crash) follows §3.5.
- **Pricing inputs in both events:** `ride.started` and `ride.completed` both carry `rideId`, the passenger `userId`, `paymentMethod`, `acceptedPrice`, `extraWaitingMinute`, `extraWaitingMinutePrice` and `promotionSnapshot`. If `ride.started` is lost or arrives late, `ride.completed` creates the invoice instead (an upsert on `(rideId, type)`), so a ride never gets two invoices and never ends up without one.
- The external gateway call happens **outside** any MySQL transaction: the transaction row is committed as Pending first, then the session is created.
- **A payment that never arrives:** the session expires after 30 minutes and the transaction becomes Expired (§6.4); the invoice stays Pending, so the passenger cannot request another ride (FR-RID-2) until they pay it through flow §2.5b.
- **Rejected or expired attempt:** the invoice stays **Pending**; a new attempt creates a new transaction (§6.5). All statuses and transitions: §6.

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
    break any invoice not owned by caller or not Pending
        INV->>DB: rollback
        INV-->>U: 409
    end
    opt same invoice set already in a Pending transaction with a live session
        INV->>DB: rollback
        INV-->>U: 200 existing paymentUrl (resume)
    end
    break any invoice in a different Pending transaction
        INV->>DB: rollback
        INV-->>U: 409
    end
    INV->>DB: insert PaymentTransaction Pending (amount = sum of grandTotal), link invoices, commit
    INV->>PG: createSession(transactionId, amount, expires in 30 min)
    PG->>PSP: create checkout session
    PSP-->>PG: gatewayReference, paymentUrl
    INV->>DB: save gatewayReference, paymentUrl
    INV-->>U: 200 paymentUrl
    Note over U,PSP: Result arrives by webhook, handled as in §2.4. On success all linked invoices become Paid in one MySQL transaction.
```

- A passenger with any unpaid invoice is rejected at ride request (§2.1, step 3) until it is paid here.
- An invoice may belong to only **one Pending transaction at a time**; the row lock plus this check stops double payment from two tabs or a settle racing a single pay. Asking again for the same invoice(s) resumes the existing session (§6.5).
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

Domain events between backend modules (Report 2 A4). SSE pushes to clients are **not** domain events; they are covered in §2 and §5.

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
2. **Relay.** A background job of Ride, running in the **worker** role (§7), reads `OutboxEvent` documents with `publishedAt = null` in `_id` order (batch of 100, every 200 ms), `XADD`s each one to `ride-events`, then sets `publishedAt`. Only one relay runs at a time across instances: it holds the Redis lock `outbox:relay:lock` (`SET NX PX 10000`, renewed every 3 s); another instance takes over if the lock expires. A crash between `XADD` and setting `publishedAt` publishes the event twice; consumers drop the duplicate by `eventId`.
3. **Consume.** Each **worker** instance (§7) runs one consumer in the group `invoice` (consumer name `invoice-<host>-<pid>`), reading with `XREADGROUP ... BLOCK 5000 COUNT 10`. The handler runs the event's effects with an inbox insert in one MySQL transaction (§3.4), then `XACK`s. Nothing is acknowledged before the commit.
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
| Redis persistence | AOF on, `appendfsync everysec`. At most about 1 s of stream writes can be lost if Redis crashes; such events are already marked published in the outbox, so the reconciliation job (§4) is the safety net. |
| Redis eviction | `maxmemory-policy volatile-lru`, and every cache key has a TTL. Streams, the relay lock and driver sets have no TTL, so memory pressure evicts only cache entries, never events. |
| Monitoring (A15) | Outbox backlog (count with `publishedAt = null`, oldest age), stream pending count per group, DLQ length (alert when > 0), handler errors by `type`. |

Still out of A4 and left to their own items: the reconciliation job that cross-checks rides and invoices (§4), payment timeouts and other timers (A10), and the full ADR write-ups for these decisions (A8).

---

## 4. Cross-Store Consistency

Consistency between MongoDB, MySQL and Redis (Report 2 A5). No transaction spans two stores, so each place where one action writes to two stores says how the stores reach agreement, and a reconciliation job checks that they did.

### 4.1 Where an Action Writes to Two Stores

| Action | Stores | Pattern | Normal path | If a step is lost (crash, lost message) |
|---|---|---|---|---|
| Ride status change → invoice (start, complete, cancel) | Mongo (Ride) → MySQL (Invoice) | **Choreographed saga, forward recovery only**, through the outbox (§3) | Outbox in the same Mongo transaction, at-least-once delivery, idempotent consumer. | Retries and DLQ (§3.2); then reconciliation checks C1, C2 republish the event. |
| Accept an offer | Redis (Driver busy set) + Mongo (Ride) | **Reserve, then commit, compensate on failure** (§2.2) | `reserve` before the Mongo transaction; `release` if the transaction aborts. | Crash between `reserve` and commit leaves the driver busy with no ride → check C6. |
| Complete or cancel a ride | Mongo (Ride) + Redis (Driver busy set) | Commit, then `release` | `release` right after the commit. | Crash before `release` leaves the driver busy forever → check C6. |
| Online payment (session, webhook) | MySQL (Invoice) + payment provider | Commit Pending, then call the gateway (§2.4, §2.5b) | Webhook updates the transaction. | Missing session is repaired by event redelivery (§3.5). A Pending transaction with no webhook is a payment timeout (A10), not part of this section. |
| Go online / offline | Mongo (Profile `availableForRides`) + Redis (Driver GEO) | Redis is the **source of truth** for search; the profile flag is for display only | Both written in the same request (§2.3). | A mismatch never affects matching. The stale-driver job (A10) also sets `availableForRides = false` for every driver it removes. |

**Why the ride → invoice saga has no compensating steps.** Ride's step is committed first and is never undone by Invoice. Invoice's steps cannot be rejected for a business reason: the event already carries everything needed, and a failed or missing payment does not change the ride; it only leaves the invoice Pending, which blocks the passenger (FR-RID-2). The only failures are technical (database down, bug, lost message), and the answer to those is always to **retry forward** until the invoice exists, never to roll the ride back.

### 4.2 Invariants

| # | Invariant | Stores | Auto-repair |
|---|---|---|---|
| C1 | Every `Completed` or `Rated` ride has exactly one `Ride` invoice, and it is not `Draft`; if the ride is `online` and the invoice `Pending`, its Pending transaction has a `gatewayReference`. | Mongo ↔ MySQL | Yes: republish `ride.completed`. |
| C2 | Every `Cancelled` ride that had a driver has exactly one `Cancellation` invoice for the cancelling user, amount = the fee from `rideTypeSnapshot`. | Mongo ↔ MySQL | Yes: republish `ride.cancelled`. |
| C3 | A `Cancelled` ride that had no driver has no invoice. A ride that was never `Ongoing` has no `Ride` invoice. | Mongo ↔ MySQL | No: report only. |
| C4 | Invoice values match the ride: `userId` (passenger for `Ride`, canceller for `Cancellation`), `paymentMethod`, and `total = acceptedPrice + extraWaitingMinute × extraWaitingMinutePrice`. | Mongo ↔ MySQL | No: report only. Money is never changed automatically. |
| C5 | Every invoice references a ride that exists. | MySQL → Mongo | No: report only. |
| C6 | `drivers:busy` equals the set of drivers on rides in `WaitingDriver`, `DriverArrived`, `Ongoing` or `Arrived`. | Mongo ↔ Redis | Yes, after two runs in a row (§4.4): busy with no such ride → `release`; such ride but not busy → `markBusy`. |

Not checked here: invoice ↔ transaction consistency, which lives in one MySQL database and is kept by its ACID transactions (FR-INV-9, state machines in §6). A `Ride` invoice in `Draft` for a ride still in `Ongoing` or `Arrived` is not an error, and a missing one is not either: `ride.completed` creates it (§3.5).

### 4.3 Reconciliation Job

```mermaid
flowchart TD
    START(["Every 15 min, holder of reconcile:lock"]) --> WIN["Window: rides closed between now − 24 h and now − 10 min<br/>(RideStatusAudit toStatus Completed or Cancelled)"]
    WIN --> INVQ["Invoice.getInvoiceStates(rideIds)"]
    INVQ --> CHK["Check C1 to C4 per ride"]
    START --> ORPH["Invoice.listInvoices(created in window) → check C5"]
    START --> BUSY["Driver.listBusy() vs active assigned rides → check C6"]
    CHK & ORPH & BUSY --> ISS["Upsert ReconciliationIssue per failure;<br/>resolve open issues that now pass"]
    ISS --> REP{"Auto-repairable,<br/>attempts < 3?"}
    REP -- yes --> FIX["Republish event via outbox,<br/>or release / markBusy"]
    REP -- no --> ESC["Status Escalated, error log, alert"]
```

- **Owner: Ride**, running in the **worker** role (§7). The job needs ride data, and the only allowed repair for invoices is a ride event, which only Ride may publish. It reads Invoice and Driver through new **read-only** exported methods (§4.5), in the same directions Ride already calls them, so no dependency cycle is added (§1.4). Invoice still never calls Ride.
- **Schedule:** every 15 minutes over closed rides in `[now − 24 h, now − 10 min]`, and a nightly full pass over the last 30 days. The 10-minute grace is longer than the full retry period of an event (about 5 minutes, §3.2), so the job does not race normal delivery. Only one instance runs it, holding the Redis lock `reconcile:lock`. Batches of 500 rides.
- **Finding closed rides** uses `RideStatusAudit` (`toStatus` in `Completed`, `Cancelled`, by `createdAt`), so no new field is needed on Ride. Index: `RideStatusAudit (toStatus, createdAt)`.
- **Republish** builds the event from the Ride document and its audit with the **same builder** the normal path uses, writes it to the outbox with a new `eventId`, and lets the relay deliver it. The new `eventId` is safe because Invoice also dedupes on `(rideId, type)` (§3.5). This also repairs a missing payment session, since a duplicate `ride.completed` still runs step 2. For `ride.cancelled`, the canceller comes from the `Cancelled` audit record (`actor`, `actorId` = Users ID) and `fee` from `rideTypeSnapshot`.
- **Limits:** at most **3** repair attempts per issue, one per run. After that the issue is `Escalated`: error log, metric, alert (A15), and a person looks at it (e.g. the event is in the DLQ for a bug). An open issue that passes on a later run becomes `Resolved`.
- **Report-only checks** (C3, C4, C5) are never repaired: they mean a bug or a manual data change, and fixing money automatically could hide it.

### 4.4 Avoiding False Positives

The job reads Mongo, MySQL and Redis one after another, so it can see a state that is changing under it:
- **Invoices (C1–C5):** rides closed in the last 10 minutes are skipped, so events still being delivered or retried are not counted as missing.
- **Busy set (C6):** a driver is reserved before the accept transaction commits, and released just after a ride closes, so one read of both stores can disagree for a moment. A C6 issue is repaired only if the **same** mismatch (same driver, same direction) is found again on the next run, 15 minutes later; an accept or a release never takes that long. A mismatch seen once is recorded and dropped if it is gone next run.

### 4.5 New Interfaces and Data

Exported methods added for the job (all called by Ride):

| Provider | Method | Used for |
|---|---|---|
| Invoice | `getInvoiceStates(rideIds): { rideId, type, status, userId, paymentMethod, total, grandTotal, hasPendingTransactionWithoutReference }[]` | C1–C4. Read-only. |
| Invoice | `listInvoices(createdFrom, createdTo): { id, rideId, type }[]` | C5. Read-only, paged. Needs `Invoice.createdAt` (Report 2 N2). |
| Driver | `listBusy(): driverId[]` | C6. |
| Driver | `markBusy(driverId)` | C6 repair only: `SADD drivers:busy`, no online / fresh check (unlike `reserve`). |

`ReconciliationIssue` (Mongo, owned by Ride) keeps one record per open issue, so attempts can be counted and the two-run rule of §4.4 applied: fields in [DATA_MODEL.md](DATA_MODEL.md#reconciliationissue).

Metrics (A15): issues opened, repaired and escalated per check; job duration; rides checked per run. Any `Escalated` issue raises an alert.

---

## 5. Real-Time Delivery (SSE) at Scale

How the **Realtime** sub-module delivers SSE when the backend runs on more than one instance (Report 2 A6). Each SSE connection lives on one **api** instance (§7), but the push (`pushToUser`) can come from any api or worker instance.

### 5.1 Decisions

| Concern | Decision | Why |
|---|---|---|
| Routing a push to the right instance | **Redis pub/sub, one channel per user** (`sse:notify:<userId>`). An instance subscribes to a user's channel while it holds at least one connection of that user, and unsubscribes when the last one closes. | Redis delivers only to instances that hold the user, so the subscription list **is** the connection registry; nothing else needs to be kept in step. No sticky sessions are needed at the load balancer. |
| Not losing pushes, keeping their order | Every push is also appended to a short **per-user Redis Stream** (`sse:buf:<userId>`). Its entry ID is the SSE `id`. The pub/sub message is only a **poke**: the instance then reads the buffer from the last ID it sent. | Pub/sub is fire-and-forget, which is fine for a poke because the content is in the buffer. Reading by ID sends events in order with no gaps, even when pushes for one user come from different instances. |
| Reconnect (NFR-10) | The client resumes with **`Last-Event-ID`**; the server replays from the buffer. If the buffer no longer covers that ID, the server sends **`resync`** and the client reloads its state over REST. | Short drops (mobile network, instance restart, deploy) lose nothing, which matters for ride requests that are pushed only once (FR-RID-4). Long drops fall back to REST, the source of truth. |
| Client library | `fetch`-based SSE client (e.g. `@microsoft/fetch-event-source`) instead of the browser's `EventSource`. | `EventSource` cannot send an `Authorization` header, and putting the token in the URL leaks it into logs. The fetch client sends `Authorization: Bearer` and `Last-Event-ID`, and lets the app control retries. |

Why not Redis pub/sub alone (fire-and-forget)? A driver whose connection drops for 3 s during a broadcast would never see the ride request. Why not a broker? SSE pushes are short-lived hints, not records; the database already holds the state, so a small Redis buffer is enough.

### 5.2 Push and Delivery Path

```mermaid
flowchart LR
    subgraph IA["Instance A (any module)"]
        PUSH["pushToUser(userId, type, data)"]
    end
    subgraph R["Redis (Realtime keys)"]
        BUF[["sse:buf:userId<br/>Stream, MAXLEN ~100, TTL 10 min"]]
        CH(("sse:notify:userId<br/>pub/sub channel"))
    end
    subgraph IB["Instance B (holds the user's connection)"]
        SUB["Subscriber connection<br/>(one per instance)"]
        CONN["Local map userId → connections<br/>each with lastSentId"]
    end
    APP["Passenger / Driver app"]

    PUSH -- "one Lua script: XADD + PEXPIRE + PUBLISH" --> BUF
    PUSH -.-> CH
    CH -- "poke" --> SUB
    SUB --> CONN
    CONN -- "XRANGE (lastSentId, +]" --> BUF
    CONN -- "id: entryId<br/>event: type<br/>data: json" --> APP
```

1. **Push.** `pushToUser(userId, type, data)` runs one Lua script: `XADD sse:buf:<userId> MAXLEN ~ 100 * type … data …`, `PEXPIRE` 10 min, `PUBLISH sse:notify:<userId> <entryId>`. `pushToUsers(userIds, …)` pipelines the same script for a broadcast (e.g. `ride.requested` to all nearest drivers). It is called only after the caller's database commit, so a client never sees an event for a change that was rolled back.
2. **Route.** Only instances subscribed to `sse:notify:<userId>` get the poke. `PUBLISH` returns 0 when the user has no open connection; the event still waits in the buffer for a reconnect within 10 minutes.
3. **Deliver.** For each local connection of that user, the instance reads `XRANGE sse:buf:<userId> (lastSentId +` and writes the entries in order, then updates `lastSentId`. Pokes for one user are handled one at a time per connection, so a late poke finds nothing new and sends nothing twice.
4. **Redis reconnect.** If the subscriber connection to Redis drops, the instance resubscribes every local user's channel and runs step 3 for every connection, so pokes lost during the drop are caught up from the buffer.

Latency: one Redis round trip to push, one to read; well inside NFR-2 (2 s).

### 5.3 Connection Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor C as Passenger or Driver App
    participant LB as Load balancer
    participant RT as Realtime (any instance)
    participant R as Redis
    participant API as REST endpoints

    C->>LB: GET /realtime/stream, Authorization: Bearer, Last-Event-ID?
    LB->>RT: route to any instance (no stickiness)
    RT->>RT: AuthGuard, userId from token, close oldest if user has 3 connections
    RT->>R: SUBSCRIBE sse:notify:userId (if first local connection)
    alt Last-Event-ID given and buffer exists and its first ID ≤ Last-Event-ID
        RT->>R: XRANGE sse:buf:userId (Last-Event-ID +
        RT-->>C: missed events, in order
    else first connection, or buffer expired or trimmed past it
        RT-->>C: event resync
        C->>API: GET active ride, its offers, unpaid invoices
    end
    loop while open
        RT-->>C: events as they are pushed
        RT-->>C: comment ": ping" every 15 s
    end
    Note over C,RT: Client reconnects with Last-Event-ID if no data or ping for 45 s, on network error, or when the server closes the stream
```

- **Heartbeat:** a `: ping` comment every 15 s keeps proxies from closing idle streams; the client treats 45 s of silence as a dead connection.
- **Limits:** at most **3** open streams per user (several tabs or devices all receive every event); a fourth closes the oldest. A per-instance connection cap (config) makes the load balancer send new streams elsewhere when an instance is full.
- **Token expiry:** the stream is closed when the access token expires; the client reconnects with a fresh token and `Last-Event-ID`, so nothing is lost. Closing streams of a blocked user belongs to token revocation (A9).
- **Deploys and shutdown:** on `SIGTERM` an instance stops accepting streams and closes the open ones; clients reconnect to another instance and replay from the buffer.
- **Load balancer / proxy requirements** (configured in A12): no response buffering (`X-Accel-Buffering: no`, `Cache-Control: no-cache`), idle timeout above 60 s, HTTP/2 to clients so streams do not use up the browser's six connections per host under HTTP/1.1.

### 5.4 Client Rules

- **Open the stream first, then load state over REST**, so nothing that happens during the load is missed.
- **Ride events only move forward.** The client applies a ride SSE event only if its `status` is later in the state machine (SRS §3.4.1) than the status it shows; an older one (e.g. after a REST reload) is ignored. `ride.cancelled` and `ride.closed` always win over earlier statuses.
- **Offers** are a set keyed by `offerId`; a repeat replaces the earlier one. Offers past `expiresAt` are hidden by the client.
- **Payment events** are keyed by `transactionId`; on `payment.succeeded`, `payment.failed` or `payment.refunded` the client reloads the invoice.
- On **`resync`**, the client drops its local state and reloads: passenger → active ride (FR-RID-10), its offers, unpaid invoices; driver → active ride and unpaid Cancellation invoices. Ride requests older than the 10-minute buffer are not restored; they are close to their offer window anyway (15 min, FR-DRV-5).

### 5.5 SSE Event Catalog

Wire format: `id: <buffer entry ID>`, `event: <type>`, `data: <JSON>`. Every `data` has `occurredAt`. These names share a prefix with the domain events of §3 but are a separate, client-facing contract: they travel only from Realtime to apps, never between modules.

| Event | To | Pushed by | `data` |
|---|---|---|---|
| `ride.requested` | Nearest drivers | Ride (§2.1) | `rideId`, `pickupPoint`, `dropoffPoint`, `distanceMile`, `rideTypeName`, `minOffer` (`milePrice × distanceMile`) |
| `ride.no_drivers` | Passenger | Ride (§2.1) | `rideId` |
| `ride.offer` | Passenger | Ride (§2.2) | `rideId`, `offerId`, `price`, `expiresAt`, `driver` (`name`, `pictureUrl`, `carMake`, `carType`, `carManufacturerYear`) |
| `ride.assigned` | Assigned driver | Ride (§2.2) | `rideId`, `status`, `pickupPoint`, `dropoffPoint`, `acceptedPrice`, `passenger` (`name`, `pictureUrl`) |
| `ride.closed` | Other offering drivers, or drivers who offered on a cancelled Pending ride | Ride (§2.2, §2.5a) | `rideId` |
| `ride.driver_arrived`, `ride.started`, `ride.completed` | Passenger | Ride (§2.4) | `rideId`, `status` |
| `ride.cancelled` | The other party | Ride (§2.5a) | `rideId`, `status`, `cancelledByRole` |
| `payment.required` | Payer | Invoice (§2.4) | `transactionId`, `invoiceIds`, `amount`, `paymentUrl` |
| `payment.succeeded` | Payer | Invoice (§6.3) | `transactionId`, `invoiceIds` |
| `payment.failed` | Payer | Invoice (§6.3) | `transactionId`, `invoiceIds`, `reason` (`rejected`, `expired`) |
| `payment.refunded` | Payer | Invoice (§6.3) | `transactionId`, `amount`, `status` (`requested`, `done`) |
| `resync` | One connection | Realtime (§5.3) | none |

Only the user the event is addressed to receives it (NFR-6); payloads hold no data about other users beyond what the flow needs (no mobile numbers). The admin portal has no SSE in v1.

### 5.6 Redis Keys (owned by Realtime)

| Key | Type | Rule |
|---|---|---|
| `sse:buf:<userId>` | Stream | `MAXLEN ~ 100`, TTL 10 min from the last push. It has a TTL, so under memory pressure it may be evicted (`volatile-lru`, §3.6); the client then gets `resync`, which is safe. |
| `sse:notify:<userId>` | Pub/sub channel | Not stored. Subscribed by each instance that holds a connection of that user. |

Each instance keeps **one** dedicated Redis connection for subscriptions (a subscribed connection cannot run other commands) and uses its normal pool for `XADD` / `XRANGE`. If Redis later runs as a cluster, the channels move to sharded pub/sub (`SSUBSCRIBE` / `SPUBLISH`) with the same names.

Metrics (A15): open streams per instance, pushes per type, pushes with no subscriber (`PUBLISH` returned 0), replays vs `resync`s on reconnect, push-to-write latency.

---

## 6. Invoice and Payment Transaction State Machines

Statuses, transitions, guards and who triggers each one (Report 2 A7). Both machines live in MySQL and are owned by Invoice; every transition below is one MySQL transaction (FR-INV-9).

### 6.1 Rules for Every Transition

- **Conditional update:** `UPDATE ... SET status = :to WHERE id = :id AND status = :from` after `SELECT ... FOR UPDATE`. Zero rows changed means another request already moved it: the caller treats it as a duplicate (webhooks, events) or returns 409 (user requests).
- **Audit:** every status change of an invoice or a transaction inserts a `payment_status_audit` row (entity, from, to, reason, time) in the same MySQL transaction (NFR-13).
- **Links:** an invoice ↔ transaction link is a row in `invoice_payment_transaction`; one row per attempt, so failed and expired attempts stay traceable. `Invoice.paidTransactionId` points only to the transaction that paid it.
- **No partial outcome:** a transaction succeeds or fails for **all** of its invoices together (FR-INV-11).
- **External calls** (create session, refund, status query) happen **outside** MySQL transactions: the row is committed first, then the gateway is called, then the result is saved.

### 6.2 Invoice

```mermaid
stateDiagram-v2
    [*] --> Draft: ride.started (type Ride)
    [*] --> Pending: ride.cancelled with driver (type Cancellation)
    Draft --> Paid: ride.completed, cash
    Draft --> Pending: ride.completed, online
    Pending --> Paid: linked transaction succeeds
    Paid --> [*]
```

| From | Trigger | Guard | To | Side effects |
|---|---|---|---|---|
| — | `ride.started` (§3.5) | No invoice `(rideId, Ride)` yet | Draft | Values from the event; not payable, not shown as owed. |
| — | `ride.cancelled`, `driverAssigned = true` (§3.5) | No invoice `(rideId, Cancellation)` yet | Pending | `paymentMethod = online`, no discount, `grandTotal = fee` (+ VAT rule, N7). |
| Draft | `ride.completed`, `cash` | — | Paid | Totals computed and frozen (FR-INV-2); `paidAt`; no transaction (cash is collected by the driver). |
| Draft | `ride.completed`, `online` | — | Pending | Totals computed and frozen; first transaction created (§6.3). |
| Pending | A linked transaction moves to **Paid** (§6.3) | Invoice still Pending | Paid | `paidTransactionId`, `paidAt`. |

- **Paid is final.** No transition leaves it. Refunds (§6.3) apply only to money that never paid an invoice, so a Paid invoice never goes back to Pending.
- **Amounts are frozen** once an invoice leaves Draft; nothing changes `total`, `discount`, `vat` or `grandTotal` afterwards (reconciliation C4 only reports).
- **Rejected or expired attempts do not change the invoice**: it stays Pending and keeps blocking the passenger (FR-RID-2) until a later attempt succeeds.
- **"In payment"** is not a status: an invoice is locked when it is linked to a transaction in Pending. This is computed from the link table, so it can never drift from the transaction.

### 6.3 Payment Transaction

```mermaid
stateDiagram-v2
    [*] --> Pending: pay / settle / online ride completed
    Pending --> Paid: success, amount ok, all invoices Pending
    Pending --> Rejected: failure
    Pending --> Expired: session expired
    Pending --> Refunding: success, amount mismatch or an invoice already Paid
    Rejected --> Paid: late success, amount ok, all invoices Pending
    Expired --> Paid: late success, amount ok, all invoices Pending
    Rejected --> Refunding: late success, otherwise
    Expired --> Refunding: late success, otherwise
    Refunding --> Refunded: refund confirmed
    Paid --> [*]
    Refunded --> [*]
```

| Status | Meaning |
|---|---|
| Pending | Session created (or being created); the payer may still pay. Its invoices are locked. |
| Paid | Money captured and applied: all linked invoices are Paid. Final. |
| Rejected | The gateway reported a failed payment. No money captured. |
| Expired | The session ended with no payment (gateway expiry, or the status check in §6.4). No money captured. |
| Refunding | Money was captured but could not be applied; a refund is requested and retried until confirmed. |
| Refunded | The refund is confirmed. Final. |

| From | Trigger | Guard | To | Side effects |
|---|---|---|---|---|
| — | Online ride completed (§3.5), `POST /invoices/:id/pay`, `POST /invoices/settle` (§2.5b) | Every invoice: owned by the caller, Pending, not locked (§6.5) | Pending | Link rows; `amount = Σ grandTotal`; then `createSession` with `sessionExpiresAt = now + 30 min`; save `gatewayReference`, `paymentUrl`; SSE `payment.required`. |
| Pending | Webhook **success** | `capturedAmount = amount` and all linked invoices Pending | Paid | All invoices → Paid in the same MySQL transaction; SSE `payment.succeeded`. |
| Pending | Webhook **success** | Otherwise (amount mismatch, or an invoice already Paid) | Refunding | `capturedAmount`, `failureReason`; then `refund`; SSE `payment.refunded`. Invoices unchanged. |
| Pending | Webhook **failure** | — | Rejected | `failureReason`; SSE `payment.failed` (`reason = rejected`). |
| Pending | Webhook **session expired**, or status check after `sessionExpiresAt` + 5 min returns "not paid" (§6.4) | — | Expired | SSE `payment.failed` (`reason = expired`). |
| Rejected, Expired | **Late** webhook success, or status check returns "paid" | Same as Pending → Paid | Paid | As Pending → Paid. The money was taken, so it is honoured if the invoices are still unpaid. |
| Rejected, Expired | Late success | Otherwise | Refunding | As Pending → Refunding. |
| Refunding | Refund confirmed (sync answer or webhook) | — | Refunded | `refundedAt`; SSE `payment.refunded` (`status = done`). |
| Refunding | Refund call fails | — | Refunding | `refundAttempts + 1`; retried by the payment job (§6.4); after 5 attempts, alert (A15) and handle manually. |
| Paid, Refunded | Any webhook | — | (no change) | Duplicate or out-of-order delivery; ignored with 200. |
| Rejected, Expired | Failure or expiry webhook | — | (no change) | Ignored with 200. |

`Refunded` therefore has one source in v1: **money captured that cannot be applied** (double payment from an old session, a late success after a newer attempt paid, or a wrong amount). Customer-requested refunds are out of scope.

### 6.4 Webhook and Status Check

- **Finding the transaction:** `createSession` passes our `transactionId` as the gateway's client reference, and the webhook is matched on it (and checked against `gatewayReference` when saved). This still works if the process crashed before `gatewayReference` was stored.
- **Verify, then lock:** `PaymentGateway.verifyWebhook` checks the signature and returns a normalized result `{ kind: success | failure | expired | refund_succeeded | refund_failed, transactionId, gatewayReference, capturedAmount }`. An invalid signature gets 401 and changes nothing. Then the transaction row is locked and the tables above apply. The endpoint always answers 200 for a valid but no-op webhook, so the gateway stops retrying.
- **Status check for silent sessions:** a transaction still Pending 5 minutes after `sessionExpiresAt` is resolved with `PaymentGateway.getStatus(gatewayReference)`: paid → as a success webhook; failed / expired / unknown → Expired (and `expireSession` best-effort). A transaction in Refunding is retried with `refund`. Both run in the periodic payment job, whose schedule belongs to timers and jobs (A10).

New PaymentGateway methods: `getStatus(gatewayReference)`, `expireSession(gatewayReference)`, `refund(gatewayReference, amount)`, next to `createSession` and `verifyWebhook`.

### 6.5 Starting a New Attempt

| Request | Rule |
|---|---|
| Passenger pays one invoice (FR-INV-8) | If the invoice is locked by a Pending transaction **for exactly this invoice** whose session has not expired, return its `paymentUrl` again (resume, no new session). If locked by any other Pending transaction → 409. Otherwise create a new Pending transaction. |
| Driver settles one, several or all (FR-INV-11) | Same, for the set: an existing Pending transaction with **exactly the same set** is resumed; any overlap with a different Pending transaction → 409. `all` means every Pending, unlocked Cancellation invoice of the driver at that moment. |
| Online ride completes (§3.5) | The first attempt is created automatically; later attempts are started by the passenger as above. |

Since a session lives at most 30 minutes (plus the 5-minute check), an abandoned checkout locks an invoice for at most about 35 minutes. A Pending transaction is never cancelled by the user; it ends only by webhook or the status check, so a payment already in progress at the gateway is never orphaned.

### 6.6 Concurrency Cases

| Race | Outcome |
|---|---|
| Two tabs pay the same invoice | Row lock on the invoice: the second request sees it locked and gets the same `paymentUrl` (resume) or 409. |
| A driver settles `all` while also paying one of those invoices | Both lock the invoice rows; whichever commits second sees the invoice locked by a different Pending transaction → 409. |
| Success webhook delivered twice | The second finds the transaction Paid → ignored. |
| Failure webhook, then success for the same session (out of order) | Rejected → Paid (late success, money honoured). |
| Old expired session paid after a new attempt paid the invoice | Old transaction: Expired → Refunding → Refunded. Invoice stays Paid once. |
| Webhook and status check at the same moment | Both lock the transaction row; the second sees the new status and does nothing. |

---

## 7. System Context and Containers

The runtime shape of the system (C4 levels 1 and 2, Report 2 A1). Read this first for the big picture; §1 zooms into the backend modules.

### 7.1 System Context (C4 level 1)

```mermaid
flowchart TB
    PAS(["Passenger<br/>(mobile browser)"])
    DRVU(["Driver<br/>(mobile browser)"])
    ADMU(["Admin: Manager, Content, Accountant"])

    SYS["Ride With Me<br/>Matches passengers with nearby drivers,<br/>runs rides, invoices and collects payment"]

    MAPS["Google Maps Platform<br/>maps, geocoding, route distance"]
    PSP["Payment provider<br/>checkout, webhooks, refunds"]
    SMS["SMS provider<br/>OTP delivery (fake in v1)"]

    PAS -- "requests rides, accepts offers, pays" --> SYS
    DRVU -- "goes online, shares location, offers, runs rides" --> SYS
    ADMU -- "manages lookups, users, promotions; reports" --> SYS
    SYS -- "route distance" --> MAPS
    PAS & DRVU -.->|"map tiles, place search (browser SDK)"| MAPS
    SYS -- "create session, status, refund" --> PSP
    PSP -- "payment result webhook" --> SYS
    PAS & DRVU -.->|"pays on provider checkout page"| PSP
    SYS -- "send OTP" --> SMS
```

### 7.2 Containers (C4 level 2)

```mermaid
flowchart TB
    subgraph Clients["Browsers"]
        PA["Passenger App<br/>React SPA"]
        DA["Driver App<br/>React SPA"]
        AP["Admin Portal<br/>React SPA"]
    end

    STATIC["Static hosting / CDN<br/>serves the 3 SPA builds"]
    LB["Load balancer / reverse proxy<br/>TLS, HTTP/2, no buffering on SSE"]

    subgraph Backend["Backend: one NestJS image, two roles"]
        API["api role, 2+ instances<br/>REST, SSE streams, payment webhook<br/>all controllers of §1"]
        WRK["worker role, 2 instances<br/>outbox relay, invoice consumer,<br/>reconciliation, periodic jobs"]
    end

    MONGO[("MongoDB replica set<br/>users, profiles, rides, offers,<br/>audit, outbox, lookups")]
    MYSQL[("MySQL<br/>invoices, transactions,<br/>links, audit, inbox")]
    REDIS[("Redis (AOF)<br/>cache, driver GEO and sets, OTP,<br/>ride-events stream, SSE buffers and channels, locks")]

    MAPS["Google Maps"]
    PSP["Payment provider"]
    SMS["SMS provider<br/>(v1: log only)"]

    PA & DA & AP -- "HTTPS: load app" --> STATIC
    PA & DA & AP -- "HTTPS JSON + SSE" --> LB
    PSP -- "HTTPS webhook" --> LB
    LB --> API
    API --> MONGO & MYSQL & REDIS
    WRK --> MONGO & MYSQL & REDIS
    API -- "route distance" --> MAPS
    API -- "create session, verify" --> PSP
    WRK -- "create session, status, refund" --> PSP
    API -- "OTP" --> SMS
```

| Container | Technology | Responsibilities | Instances (v1) |
|---|---|---|---|
| Passenger App, Driver App, Admin Portal | React SPAs, static builds | UI. Talk to the backend only through REST and SSE (§5); load Google Maps with a browser key restricted to their origins. | Static files; no server. |
| Static hosting / CDN | Any static host (CDN or nginx) | Serves the three builds on their own origins: `passenger.<domain>`, `driver.<domain>`, `admin.<domain>`. | Managed. |
| Load balancer / reverse proxy | Cloud LB or nginx | TLS, HTTP/2, routes `api.<domain>` to **api** instances with no stickiness; SSE settings from §5.3; optional IP allow-list for the payment webhook path. | Managed / 2. |
| **api** | NestJS, `APP_ROLE=api` | Every HTTP controller: REST for all modules, `GET /realtime/stream` (SSE), `POST /payments/webhook`. Synchronous work only: requests, accept, status changes (with outbox writes), pushes to Realtime, OTP sending. | **2 or more**, stateless except open SSE streams; scale on CPU and open streams. |
| **worker** | NestJS, `APP_ROLE=worker` | No public HTTP (health endpoint only). Outbox relay (§3.2), `invoice` consumer group (§3.5), reconciliation (§4.3), payment job: status check and refund retries (§6.4), stale-driver cleanup (§2.3). | **2**: lock-protected jobs run on one at a time and fail over; both consume `ride-events`. |
| MongoDB | Replica set, 3 members | Ride-side and identity data; replica set required for multi-document transactions (§2.2, §3.2). | 3 nodes. |
| MySQL | InnoDB | Financial data (NFR-8). | 1 primary (+ replica for reports later). |
| Redis | Single primary, AOF `everysec`, `volatile-lru` | Cache, driver live state, OTP, event stream, SSE buffers and fan-out, locks (§3.6, §5.6). | 1 (+ replica / Sentinel in A12). |

### 7.3 Decisions

| Question | Decision | Why |
|---|---|---|
| One app or several services? | **Modular monolith**: one NestJS codebase and image, with the module boundaries of §1 (own data, exported methods or events only, no cycles). | One team, one release; accept, reserve and status changes need in-process calls and shared transactions with tight latency (NFR-1, NFR-2). The boundaries keep extraction possible later: **Invoice** is the first candidate, since it already talks to the rest only through events and two read methods. |
| Separate worker? | **Yes, same image, `worker` role.** Each module registers its controllers only in `api` and its consumers and schedulers only in `worker` (e.g. `AppModule.forRole(process.env.APP_ROLE)`). | Background work (relay polling, retries, reconciliation batches) does not compete with request latency or SSE; the two roles scale and restart independently; an API deploy does not pause event handling. |
| How many instances? | api ≥ 2, worker 2. | No single point of failure; rolling deploys without downtime (SSE clients resume, §5.3). Jobs that must run once take a Redis lock (`outbox:relay:lock`, `reconcile:lock`, `payments:job:lock`, `drivers:stale:lock`). |
| Where does the payment webhook sit? | Public endpoint `POST /payments/webhook` on **api**, behind the LB; handled by Invoice (§6.4). | The provider needs a stable public URL. Authentication is the signature check, not a token; the handler is short (verify, lock, update) and idempotent. |
| Where does the SMS gateway sit? | Outbound adapter in **api**, called by Identity during the OTP request (§2.6). | The OTP must go out while the user waits; v1's fake gateway only logs. If a real provider proves slow, the send can move to the worker behind the same `SmsGateway` interface. |
| Where do Google Maps calls happen? | Server: `routeDistanceMiles` in **api** (ride request). Browser: map tiles and place search from the SPAs. | Two separate keys: a server key kept secret, a browser key restricted by origin. |
| Who pushes SSE from the worker? | Worker modules call `pushToUser` like api modules do (e.g. `payment.required` from the invoice consumer). | Pushes go through Redis (§5.2), so the pushing process does not need to hold the connection. |

### 7.4 Main Paths Through the Containers

| Path | Containers |
|---|---|
| Ride request → drivers notified | Passenger App → LB → api (Mongo write, Redis GEO search, Redis push) → api instance holding each driver's stream → Driver App. |
| Ride completed → payment link | Driver App → LB → api (Mongo: status + outbox) → worker relay → Redis stream → worker consumer (MySQL, payment provider) → Redis push → api → Passenger App. |
| Payment result | Payment provider → LB → api webhook (MySQL) → Redis push → api → payer's app. |
| Forget password | App → LB → api (Redis OTP) → SMS provider (log in v1). |

Environments, networks, CI/CD and how each store is provisioned belong to the deployment view (A12).
