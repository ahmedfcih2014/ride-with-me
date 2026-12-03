# Architecture

| Item | Value |
|---|---|
| Version | 0.2 (Draft) |
| Related | [SRS.md](SRS.md), [DATA_MODEL.md](DATA_MODEL.md), [FUNCTIONALITIES.md](FUNCTIONALITIES.md), [TECH_STACK.md](TECH_STACK.md) |
| Covers | Backend module structure and ownership. Other views (containers, events, sequences, deployment) will be added in later sections. |

---

## 1. Backend Modules

The backend is a set of NestJS modules. Each module **owns** its data and is the only one that reads or writes it. Other modules reach that data in only two ways:

1. **Exported service method**: a synchronous, in-process call to a service the owning module exports (for queries and checks).
2. **Event**: the owning module publishes a domain event; interested modules subscribe (for side effects such as creating invoices).

No module queries another module's MongoDB collections, MySQL tables, or Redis keys directly.

### 1.1 Module Diagram

```mermaid
flowchart LR
    subgraph Shared["Shared sub-modules"]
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

    IDN -- "send OTP" --> GW
    IDN -- "create profile on register" --> PRF
    IDN -- "countries, profile types" --> LOOKUP
    PRF -- "car types, makes, levels" --> LOOKUP
    ADM -- "CRUD" --> PROMO
    ADM -- "CRUD" --> LOOKUP
    ADM -- "views, block/unblock, set level, reports" --> IDN & PRF & RID & INV
    RID -- "validate code + snapshot" --> PROMO
    RID -- "ride type snapshot" --> LOOKUP
    RID -- "find nearest drivers" --> DRV
    RID -- "hasUnpaidInvoices(userId)" --> INV
    RID -- "push to passenger / drivers" --> RT
    RID -. "ride.started / ride.completed / ride.cancelled" .-> INV
    RID -. "ride.assigned / ride.completed / ride.cancelled" .-> DRV
    DRV -- "availableForRides" --> PRF
    INV -- "create payment session" --> GW
```

Solid arrow = exported service call. Dotted arrow = event (transport is decided in the event catalog, Report 2 A4).

### 1.2 Module Ownership

| Module | Owns (data) | Responsibilities |
|---|---|---|
| **Identity** | `Users`, `Admin` (Mongo), OTPs (Redis, 5-min TTL) | All principals and credentials. Register, login, token issue, block check at login (FR-IDN-1…5, 7). Forget-password: request OTP, verify OTP, reset password (FR-IDN-6). Sends the OTP through **Gateways**; does not talk to the SMS provider itself. Admin login (FR-IDN-8). Exports admin-account methods (create, update, delete, list, set role) and user `block/unblock` for the Admin module. |
| **Profile** | `PassengerProfile`, `DriverProfile` (Mongo) | View/update own profile (FR-PRF-1…4). Creates the profile with the default level when Identity registers a user (FR-IDN-7). Exports `setAvailability(driverId, bool)` for Driver and `setLevel(...)` for Admin (FR-ADM-8). |
| **Driver** | Redis: GEO index of live locations, last-seen data, busy set | Location updates (FR-DRV-1), go online/offline (FR-DRV-2, 3). Exports `findNearbyDrivers(point, radiusMiles)` for Ride (FR-RID-4), which returns only drivers that are online and not busy. Keeps the busy set from Ride events (§1.4). |
| **Ride** | `Ride`, `RideOffer`, `RideStatusAudit` (Mongo) | Request, offers, accept, status transitions, cancel, rate (FR-RID-*, FR-DRV-4…7). Writes a `RideStatusAudit` on every status change (FR-RID-14). Publishes ride events for Invoice and Driver. |
| **Invoice / Payment** | `Invoice`, `PaymentTransaction` (MySQL) | Draft / finalize / cancellation invoices from ride events (FR-INV-1…4, 10). Online payment, webhook, passenger pay (FR-INV-5…8). Driver settlement of cancellation invoices, with endpoints restricted to drivers (FR-INV-11, 12). Exports `hasUnpaidInvoices(userId)` for Ride (FR-RID-2). |
| **Admin** | None (orchestration only) | All admin-facing endpoints and their RBAC (FR-ADM-7). Admin accounts and roles through Identity (FR-ADM-6); lookups and promotions CRUD through the shared sub-modules (FR-ADM-1, 2, 9); users, rides and reports through methods exported by Identity, Profile, Ride and Invoice (FR-ADM-3…5, 8). Exports nothing. |
| **Promotion** (shared sub-module) | `Promotion` (Mongo) | CRUD service used by Admin (FR-ADM-9). Lookup by code used by Ride at request time to validate the code and build `promotionSnapshot` (FR-RID-1, DR-1h). No controllers of its own. |
| **Lookup** (shared sub-module) | `Country`, `CarType`, `CarMake`, `RideType`, `ProfileType`, `ProfileLevel` (Mongo) + Redis cache | CRUD service used by Admin; read-through cached reads used by every module (FR-ADM-1, 2, NFR-3). Public read endpoints (e.g. countries, ride types, car types for the apps) are served by this sub-module; write endpoints only through Admin. |
| **Realtime / SSE** (shared sub-module) | SSE connections | SSE subscribe endpoint; holds client streams and exports `pushToUser(userId, event)`. Ride (and Invoice, for payment links) push through it instead of each module managing connections (FR-DRV-4, FR-RID-5, 7). Scaling is Report 2 A6. |
| **Gateways** | None (adapters only) | Outbound adapters to third parties, each behind an interface so it can be swapped: **SmsGateway** `send(mobile, message)`, v1 binds the fake implementation that writes to the log (FR-IDN-6); **PaymentGateway** create payment session and verify webhook (FR-INV-4…6); **MapsGateway** route distance (`distanceMile`). The payment webhook endpoint is handled by Invoice, which uses PaymentGateway to verify it. |

### 1.3 Cross-Module Interfaces

#### Exported service methods (synchronous)
| Caller | Provider | Method | Used for |
|---|---|---|---|
| Ride | Invoice | `hasUnpaidInvoices(userId): boolean` | Reject a ride request when the passenger has any unpaid invoice (FR-RID-2). |
| Ride | Promotion | `findByCode(code): Promotion \| null` | Validate the code and take the snapshot (FR-RID-1). |
| Ride | Driver | `findNearbyDrivers(point, radiusMiles): driverId[]` | Nearest-driver search (FR-RID-4). |
| Ride | Lookup | `getRideType(id)` | Build `rideTypeSnapshot` (FR-RID-3). |
| Ride | Gateways (MapsGateway) | `routeDistanceMiles(pickup, dropoff)` | Set `distanceMile` at request time. |
| Ride, Invoice | Realtime | `pushToUser(userId, event)` | SSE notifications (FR-DRV-4, FR-RID-5, 7). |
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
| `ride.assigned` | Ride | Driver | Add the driver to the busy set, so they are left out of searches and cannot go offline (FR-DRV-3, FR-RID-4). |
| `ride.started` | Ride | Invoice | Create Draft Ride invoice (FR-INV-1). |
| `ride.completed` | Ride | Invoice | Finalize invoice; cash → Paid, online → start payment (FR-INV-2…4). |
| `ride.completed` | Ride | Driver | Remove the driver from the busy set. |
| `ride.cancelled` | Ride | Invoice | If a driver was assigned: create a Cancellation invoice for the cancelling user (FR-INV-10). |
| `ride.cancelled` | Ride | Driver | If a driver was assigned: remove the driver from the busy set. |

Driver frees a driver on the existing `ride.completed` and `ride.cancelled` events, so no separate "ride ended" event is needed.

Ride never calls Invoice to create or change invoices; it only publishes events. Its only synchronous call into Invoice is the read-only `hasUnpaidInvoices` check.

Channel names, payloads, idempotency keys and delivery guarantees belong to the event catalog (Report 2 A4).

### 1.4 Dependency Rules

1. **No cycles.** Allowed call directions follow §1.1. In particular:
   - Ride → Driver (nearest-driver search) is a call, so Driver must **not** call Ride. Driver knows whether a driver is on an active ride from its Redis **busy set**, kept from `ride.assigned` (add) and `ride.completed` / `ride.cancelled` (remove). This answers FR-DRV-3 (no going offline while busy) and keeps the FR-RID-4 search inside Redis for NFR-1.
   - Ride → Invoice is one read method plus events; Invoice never calls Ride. Anything Invoice needs from the ride (prices, snapshots, payment method, user) travels in the event payload.
   - Admin is a pure consumer: it calls Identity, Profile, Ride, Invoice, Promotion and Lookup, and nothing calls Admin. Admin account data lives in Identity with the other credentials, so admin login needs no call into Admin.
2. **Shared sub-modules depend on nothing domain-specific.** Promotion, Lookup and Realtime must not import Ride, Admin or any other domain module.
3. **Gateways depend on nothing in the domain.** Domain modules depend on the gateway **interface**; the implementation (fake or real) is chosen by module configuration.
