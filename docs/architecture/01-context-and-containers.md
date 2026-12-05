# 1. System Context and Containers

[Architecture index](README.md) · Next: [2. Backend Modules](02-backend-modules.md)

The runtime shape of the system (C4 levels 1 and 2, Report 2 A1). Read this first for the big picture; [§2](02-backend-modules.md) zooms into the backend modules.

## 1.1 System Context (C4 level 1)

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

## 1.2 Containers (C4 level 2)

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
        API["api role, 2+ instances<br/>REST, SSE streams, payment webhook<br/>all controllers of §2"]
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
| Passenger App, Driver App, Admin Portal | React SPAs, static builds | UI. Talk to the backend only through REST and SSE ([§6](06-realtime-sse.md)); load Google Maps with a browser key restricted to their origins. | Static files; no server. |
| Static hosting / CDN | Any static host (CDN or nginx) | Serves the three builds on their own origins: `passenger.<domain>`, `driver.<domain>`, `admin.<domain>`. | Managed. |
| Load balancer / reverse proxy | Cloud LB or nginx | TLS, HTTP/2, routes `api.<domain>` to **api** instances with no stickiness; SSE settings from [§6.3](06-realtime-sse.md#63-connection-lifecycle); optional IP allow-list for the payment webhook path. | Managed / 2. |
| **api** | NestJS, `APP_ROLE=api` | Every HTTP controller: REST for all modules, `GET /realtime/stream` (SSE), `POST /payments/webhook`. Synchronous work only: requests, accept, status changes (with outbox writes), pushes to Realtime, OTP sending. | **2 or more**, stateless except open SSE streams; scale on CPU and open streams. |
| **worker** | NestJS, `APP_ROLE=worker` | No public HTTP (health endpoint only). Outbox relay ([§4.2](04-event-catalog.md#42-pipeline)), `invoice` consumer group ([§4.5](04-event-catalog.md#45-consumer-rules-invoice)), reconciliation ([§5.3](05-cross-store-consistency.md#53-reconciliation-job)), payment job: status check and refund retries ([§7.4](07-payment-state-machines.md#74-webhook-and-status-check)), stale-driver cleanup ([§3.3](03-main-flows.md#33-driver-online-location-updates-offline)). | **2**: lock-protected jobs run on one at a time and fail over; both consume `ride-events`. |
| MongoDB | Replica set, 3 members | Ride-side and identity data; replica set required for multi-document transactions ([§3.2](03-main-flows.md#32-driver-offer-and-passenger-accept), [§4.2](04-event-catalog.md#42-pipeline)). | 3 nodes. |
| MySQL | InnoDB | Financial data (NFR-8). | 1 primary (+ replica for reports later). |
| Redis | Single primary, AOF `everysec`, `volatile-lru` | Cache, driver live state, OTP, event stream, SSE buffers and fan-out, locks ([§4.6](04-event-catalog.md#46-storage-and-operations), [§6.6](06-realtime-sse.md#66-redis-keys-owned-by-realtime)). | 1 (+ replica / Sentinel in A12). |

## 1.3 Decisions

Recorded in [ADR-0001](adr/0001-modular-monolith-api-worker.md).

| Question | Decision | Why |
|---|---|---|
| One app or several services? | **Modular monolith**: one NestJS codebase and image, with the module boundaries of [§2](02-backend-modules.md) (own data, exported methods or events only, no cycles). | One team, one release; accept, reserve and status changes need in-process calls and shared transactions with tight latency (NFR-1, NFR-2). The boundaries keep extraction possible later: **Invoice** is the first candidate, since it already talks to the rest only through events and two read methods. |
| Separate worker? | **Yes, same image, `worker` role.** Each module registers its controllers only in `api` and its consumers and schedulers only in `worker` (e.g. `AppModule.forRole(process.env.APP_ROLE)`). | Background work (relay polling, retries, reconciliation batches) does not compete with request latency or SSE; the two roles scale and restart independently; an API deploy does not pause event handling. |
| How many instances? | api ≥ 2, worker 2. | No single point of failure; rolling deploys without downtime (SSE clients resume, [§6.3](06-realtime-sse.md#63-connection-lifecycle)). Jobs that must run once take a Redis lock (`outbox:relay:lock`, `reconcile:lock`, `payments:job:lock`, `drivers:stale:lock`). |
| Where does the payment webhook sit? | Public endpoint `POST /payments/webhook` on **api**, behind the LB; handled by Invoice ([§7.4](07-payment-state-machines.md#74-webhook-and-status-check)). | The provider needs a stable public URL. Authentication is the signature check, not a token; the handler is short (verify, lock, update) and idempotent. |
| Where does the SMS gateway sit? | Outbound adapter in **api**, called by Identity during the OTP request ([§3.6](03-main-flows.md#36-forget-password-otp)). | The OTP must go out while the user waits; v1's fake gateway only logs. If a real provider proves slow, the send can move to the worker behind the same `SmsGateway` interface. |
| Where do Google Maps calls happen? | Server: `routeDistanceMiles` in **api** (ride request). Browser: map tiles and place search from the SPAs. | Two separate keys: a server key kept secret, a browser key restricted by origin. |
| Who pushes SSE from the worker? | Worker modules call `pushToUser` like api modules do (e.g. `payment.required` from the invoice consumer). | Pushes go through Redis ([§6.2](06-realtime-sse.md#62-push-and-delivery-path)), so the pushing process does not need to hold the connection. |

## 1.4 Main Paths Through the Containers

| Path | Containers |
|---|---|
| Ride request → drivers notified | Passenger App → LB → api (Mongo write, Redis GEO search, Redis push) → api instance holding each driver's stream → Driver App. |
| Ride completed → payment link | Driver App → LB → api (Mongo: status + outbox) → worker relay → Redis stream → worker consumer (MySQL, payment provider) → Redis push → api → Passenger App. |
| Payment result | Payment provider → LB → api webhook (MySQL) → Redis push → api → payer's app. |
| Forget password | App → LB → api (Redis OTP) → SMS provider (log in v1). |

Environments, networks, CI/CD and how each store is provisioned belong to the deployment view (A12).

---

[Architecture index](README.md) · Next: [2. Backend Modules](02-backend-modules.md)
