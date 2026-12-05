# 2. Backend Modules

[Architecture index](README.md) · Previous: [1. System Context and Containers](01-context-and-containers.md) · Next: [3. Main Flows](03-main-flows.md)

The backend is one NestJS application (a modular monolith, run as `api` and `worker` roles: [§1](01-context-and-containers.md)) made of NestJS modules. Each module **owns** its data and is the only one that reads or writes it. Other modules reach that data in only two ways:

1. **Exported service method**: a synchronous, in-process call to a service the owning module exports (for queries, checks, and anything that must be atomic with the caller's request).
2. **Event**: the owning module publishes a domain event; interested modules subscribe (for side effects that may happen later, such as creating invoices).

No module queries another module's MongoDB collections, MySQL tables, or Redis keys directly.

## 2.1 Module Diagram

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

Solid arrow = exported service call. Dotted arrow = event (outbox + Redis Stream, see [§4](04-event-catalog.md)). Every controller uses the **Auth** guards; those arrows are left out to keep the diagram readable.

## 2.2 Module Ownership

| Module | Owns (data) | Responsibilities |
|---|---|---|
| **Identity** | `Users`, `Admin` (Mongo); OTPs, OTP rate counters, reset tokens (Redis) | All principals and credentials. Register, login, block check at login (FR-IDN-1…5, 7). Forget-password: request OTP, verify OTP, reset password (FR-IDN-6, flow [§3.6](03-main-flows.md#36-forget-password-otp)). Sends the OTP through **Gateways**. Admin login (FR-IDN-8). Exports `isActive(userId)` for Ride, admin-account methods and user `block/unblock` for Admin. |
| **Profile** | `PassengerProfile`, `DriverProfile` (Mongo) | View/update own profile (FR-PRF-1…4). Creates the profile with the default level when Identity registers a user (FR-IDN-7). Exports `setAvailability(driverId, bool)` for Driver and `setLevel(...)` for Admin (FR-ADM-8). |
| **Driver** | Redis: GEO index of live locations, last-seen set, busy set | Location updates (FR-DRV-1), go online/offline (FR-DRV-2, 3), flow [§3.3](03-main-flows.md#33-driver-online-location-updates-offline). Exports to Ride: `findNearbyDrivers` (online, recently seen, not busy), `reserve(driverId)` and `release(driverId)`, each an atomic Redis script; `listBusy` and `markBusy` for reconciliation ([§5.5](05-cross-store-consistency.md#55-new-interfaces-and-data)). Consumes no events. |
| **Ride** | `Ride`, `RideOffer`, `RideStatusAudit`, `OutboxEvent`, `ReconciliationIssue` (Mongo); relay and reconcile locks (Redis); producer of the `ride-events` stream | Request, offers, accept, status transitions, cancel, rate (FR-RID-*, FR-DRV-4…7), flows [§3.1](03-main-flows.md#31-request-a-ride-and-notify-nearest-drivers), [§3.2](03-main-flows.md#32-driver-offer-and-passenger-accept), [§3.4](03-main-flows.md#34-ride-lifecycle-invoice-and-online-payment), [§3.5](03-main-flows.md#35-cancellation-and-settling-invoices). Writes a `RideStatusAudit` on every status change (FR-RID-14). Reserves the driver on accept and releases them when the ride completes or is cancelled. Publishes ride events for Invoice through its outbox and relay ([§4](04-event-catalog.md)). Runs the cross-store reconciliation job ([§5](05-cross-store-consistency.md)). |
| **Invoice / Payment** | `Invoice`, `PaymentTransaction`, `processed_event` (MySQL); consumer group `invoice` and `ride-events.dlq` (Redis) | Draft / finalize / cancellation invoices from ride events (FR-INV-1…4, 10). Online payment, payment webhook, passenger pay (FR-INV-5…8). Driver settlement of cancellation invoices, with endpoints restricted to drivers (FR-INV-11, 12). Exports `hasUnpaidInvoices(userId)` for Ride (FR-RID-2) and the read-only `getInvoiceStates` / `listInvoices` for reconciliation ([§5.5](05-cross-store-consistency.md#55-new-interfaces-and-data)). |
| **Admin** | None (orchestration only) | All admin-facing endpoints and their RBAC (FR-ADM-7). Admin accounts and roles through Identity (FR-ADM-6); lookups and promotions CRUD through the shared sub-modules (FR-ADM-1, 2, 9); users, rides and reports through methods exported by Identity, Profile, Ride and Invoice (FR-ADM-3…5, 8). Exports nothing. |
| **Auth** (shared sub-module) | None (signing keys from config) | Signs and verifies access tokens; `AuthGuard` (valid token) and `RolesGuard` (admin roles, profile type) used by every controller (NFR-4, FR-ADM-7). The token carries `userId`, `profileType`, `profileId` (or `adminId`, `role`). It reads no module data. Token lifetime, refresh and revocation of blocked users' tokens are Report 2 A9. |
| **Promotion** (shared sub-module) | `Promotion` (Mongo) | CRUD service used by Admin (FR-ADM-9). Lookup by code used by Ride at request time to validate the code and build `promotionSnapshot` (FR-RID-1, DR-1h). No controllers of its own. |
| **Lookup** (shared sub-module) | `Country`, `CarType`, `CarMake`, `RideType`, `ProfileType`, `ProfileLevel` (Mongo) + Redis cache | CRUD service used by Admin; read-through cached reads used by every module (FR-ADM-1, 2, NFR-3). Public read endpoints (countries, ride types, car types, car makes) are served by this sub-module; write endpoints only through Admin. |
| **Realtime / SSE** (shared sub-module) | SSE connections; Redis: per-user event buffers `sse:buf:*`, channels `sse:notify:*` | SSE subscribe endpoint with `Last-Event-ID` resume; holds client streams and exports `pushToUser(userId, type, data)` and `pushToUsers(...)`. Ride and Invoice push through it (FR-DRV-4, FR-RID-5, 7, payment status). Cross-instance delivery, reconnect and the SSE event catalog: [§6](06-realtime-sse.md). |
| **Gateways** | None (adapters only) | Outbound adapters to third parties, each behind an interface so it can be swapped: **SmsGateway** `send(mobile, message)`, v1 binds the fake implementation that writes to the log (FR-IDN-6); **PaymentGateway** `createSession`, `verifyWebhook`, `getStatus`, `expireSession`, `refund` (FR-INV-4…6, [§7](07-payment-state-machines.md)); **MapsGateway** `routeDistanceMiles` (`distanceMile`). The payment webhook endpoint is handled by Invoice, which uses PaymentGateway to verify it. |

## 2.3 Cross-Module Interfaces

### Exported service methods (synchronous)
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
| Ride | Invoice | `getInvoiceStates(rideIds)`, `listInvoices(from, to)` | Reconciliation checks C1–C5, read-only ([§5](05-cross-store-consistency.md)). |
| Ride | Driver | `listBusy()`, `markBusy(driverId)` | Reconciliation check C6 ([§5](05-cross-store-consistency.md)). |
| Ride, Invoice | Realtime | `pushToUser(userId, type, data)`, `pushToUsers(userIds, type, data)` | SSE notifications (FR-DRV-4, FR-RID-5, 7, payment status), delivered to whichever instance holds the connection ([§6](06-realtime-sse.md)). |
| Identity | Auth | `signToken(claims)` | Login and admin login (FR-IDN-4, 8). |
| Identity | Gateways (SmsGateway) | `send(mobile, message)` | Deliver the OTP (FR-IDN-6). |
| Identity | Profile | `createForUser(user, profileType)` | Profile with default level on register (FR-IDN-7). |
| Driver | Profile | `setAvailability(driverId, available)` | Online/offline (FR-DRV-2, 3). |
| Invoice | Gateways (PaymentGateway) | `createSession(...)`, `verifyWebhook(...)`, `getStatus(...)`, `expireSession(...)`, `refund(...)` | Online payment, status check and refunds (FR-INV-4…6, 8, 11, 13; [§7](07-payment-state-machines.md)). |
| Admin | Promotion | `create / update / delete / list` | Promotion CRUD (FR-ADM-9). |
| Admin | Lookup | `create / update / delete / list` (invalidates cache) | Lookup CRUD (FR-ADM-1, 2). |
| Admin | Identity | Admin accounts: `create / update / delete / list / setRole` | Admin management (FR-ADM-6). |
| Admin | Identity, Profile, Ride, Invoice | Read-only list/detail/report methods; `block/unblock` (Identity), `setLevel` (Profile) | Admin views and actions (FR-ADM-3…5, 8). |

### Events (asynchronous)
| Event | Publisher | Consumer | Effect |
|---|---|---|---|
| `ride.started` | Ride | Invoice | Create Draft Ride invoice (FR-INV-1). |
| `ride.completed` | Ride | Invoice | Finalize invoice; cash → Paid, online → start payment (FR-INV-2…4). |
| `ride.cancelled` | Ride | Invoice | If a driver was assigned: create a Cancellation invoice for the cancelling user (FR-INV-10). |

Driver availability (reserve / release) uses **synchronous** calls, not events: two passengers may accept offers from the same driver at the same moment, and only an atomic check-and-set inside the accept request can stop both from winning (flow [§3.2](03-main-flows.md#32-driver-offer-and-passenger-accept)).

Ride never calls Invoice to create or change invoices; it only publishes events. Its synchronous calls into Invoice are read-only: the `hasUnpaidInvoices` check and the reconciliation reads ([§5.5](05-cross-store-consistency.md#55-new-interfaces-and-data)). A missing invoice is repaired by republishing the ride event, never by a call.

Channel names, payloads, idempotency keys and delivery guarantees are in the event catalog ([§4](04-event-catalog.md)).

## 2.4 Dependency Rules

1. **No cycles.** Allowed call directions follow [§2.1](#21-module-diagram). In particular:
   - Ride → Driver (search, reserve, release); Driver never calls Ride. Driver knows who is on an active ride from its Redis **busy set**, which Ride keeps through `reserve` / `release`. This answers FR-DRV-3 (no going offline while busy) and keeps the FR-RID-4 search inside Redis for NFR-1.
   - Ride → Invoice is read-only methods plus events; Invoice never calls Ride. Anything Invoice needs from the ride (prices, snapshots, payment method, user) travels in the event payload.
   - Ride → Identity (`isActive`) and Identity → Profile; neither Profile nor Identity calls Ride.
   - Admin is a pure consumer: it calls Identity, Profile, Ride, Invoice, Promotion and Lookup, and nothing calls Admin. Admin account data lives in Identity with the other credentials, so admin login needs no call into Admin.
2. **Shared sub-modules depend on nothing domain-specific.** Auth, Promotion, Lookup and Realtime must not import any domain module. Auth guards rely only on the token, never on a call into Identity.
3. **Gateways depend on nothing in the domain.** Domain modules depend on the gateway **interface**; the implementation (fake or real) is chosen by module configuration.

---

[Architecture index](README.md) · Previous: [1. System Context and Containers](01-context-and-containers.md) · Next: [3. Main Flows](03-main-flows.md)
