# 6. Real-Time Delivery (SSE) at Scale

[Architecture index](README.md) · Previous: [5. Cross-Store Consistency](05-cross-store-consistency.md) · Next: [7. Payment State Machines](07-payment-state-machines.md)

How the **Realtime** sub-module delivers SSE when the backend runs on more than one instance (Report 2 A6). Each SSE connection lives on one **api** instance ([§1](01-context-and-containers.md)), but the push (`pushToUser`) can come from any api or worker instance.

## 6.1 Decisions

Recorded in [ADR-0003](adr/0003-sse-for-server-push.md) (SSE itself) and [ADR-0014](adr/0014-sse-fanout-and-replay-buffer.md) (fan-out and replay).

| Concern | Decision | Why |
|---|---|---|
| Routing a push to the right instance | **Redis pub/sub, one channel per user** (`sse:notify:<userId>`). An instance subscribes to a user's channel while it holds at least one connection of that user, and unsubscribes when the last one closes. | Redis delivers only to instances that hold the user, so the subscription list **is** the connection registry; nothing else needs to be kept in step. No sticky sessions are needed at the load balancer. |
| Not losing pushes, keeping their order | Every push is also appended to a short **per-user Redis Stream** (`sse:buf:<userId>`). Its entry ID is the SSE `id`. The pub/sub message is only a **poke**: the instance then reads the buffer from the last ID it sent. | Pub/sub is fire-and-forget, which is fine for a poke because the content is in the buffer. Reading by ID sends events in order with no gaps, even when pushes for one user come from different instances. |
| Reconnect (NFR-10) | The client resumes with **`Last-Event-ID`**; the server replays from the buffer. If the buffer no longer covers that ID, the server sends **`resync`** and the client reloads its state over REST. | Short drops (mobile network, instance restart, deploy) lose nothing, which matters for ride requests that are pushed only once (FR-RID-4). Long drops fall back to REST, the source of truth. |
| Client library | `fetch`-based SSE client (e.g. `@microsoft/fetch-event-source`) instead of the browser's `EventSource`. | `EventSource` cannot send an `Authorization` header, and putting the token in the URL leaks it into logs. The fetch client sends `Authorization: Bearer` and `Last-Event-ID`, and lets the app control retries. |

Why not Redis pub/sub alone (fire-and-forget)? A driver whose connection drops for 3 s during a broadcast would never see the ride request. Why not a broker? SSE pushes are short-lived hints, not records; the database already holds the state, so a small Redis buffer is enough.

## 6.2 Push and Delivery Path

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

## 6.3 Connection Lifecycle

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

## 6.4 Client Rules

- **Open the stream first, then load state over REST**, so nothing that happens during the load is missed.
- **Ride events only move forward.** The client applies a ride SSE event only if its `status` is later in the state machine ([SRS §3.4.1](../SRS.md#341-ride-state-machine)) than the status it shows; an older one (e.g. after a REST reload) is ignored. `ride.cancelled` and `ride.closed` always win over earlier statuses.
- **Offers** are a set keyed by `offerId`; a repeat replaces the earlier one. Offers past `expiresAt` are hidden by the client.
- **Payment events** are keyed by `transactionId`; on `payment.succeeded`, `payment.failed` or `payment.refunded` the client reloads the invoice.
- On **`resync`**, the client drops its local state and reloads: passenger → active ride (FR-RID-10), its offers, unpaid invoices; driver → active ride and unpaid Cancellation invoices. Ride requests older than the 10-minute buffer are not restored; they are close to their offer window anyway (15 min, FR-DRV-5).

## 6.5 SSE Event Catalog

Wire format: `id: <buffer entry ID>`, `event: <type>`, `data: <JSON>`. Every `data` has `occurredAt`. These names share a prefix with the domain events of [§4](04-event-catalog.md) but are a separate, client-facing contract: they travel only from Realtime to apps, never between modules.

| Event | To | Pushed by | `data` |
|---|---|---|---|
| `ride.requested` | Nearest drivers | Ride ([§3.1](03-main-flows.md#31-request-a-ride-and-notify-nearest-drivers)) | `rideId`, `pickupPoint`, `dropoffPoint`, `distanceMile`, `rideTypeName`, `minOffer` (`milePrice × distanceMile`) |
| `ride.no_drivers` | Passenger | Ride ([§3.1](03-main-flows.md#31-request-a-ride-and-notify-nearest-drivers)) | `rideId` |
| `ride.offer` | Passenger | Ride ([§3.2](03-main-flows.md#32-driver-offer-and-passenger-accept)) | `rideId`, `offerId`, `price`, `expiresAt`, `driver` (`name`, `pictureUrl`, `carMake`, `carType`, `carManufacturerYear`) |
| `ride.assigned` | Assigned driver | Ride ([§3.2](03-main-flows.md#32-driver-offer-and-passenger-accept)) | `rideId`, `status`, `pickupPoint`, `dropoffPoint`, `acceptedPrice`, `passenger` (`name`, `pictureUrl`) |
| `ride.closed` | Other offering drivers, or drivers who offered on a cancelled Pending ride | Ride ([§3.2](03-main-flows.md#32-driver-offer-and-passenger-accept), [§3.5a](03-main-flows.md#35a-cancel-a-ride)) | `rideId` |
| `ride.driver_arrived`, `ride.started`, `ride.completed` | Passenger | Ride ([§3.4](03-main-flows.md#34-ride-lifecycle-invoice-and-online-payment)) | `rideId`, `status` |
| `ride.cancelled` | The other party | Ride ([§3.5a](03-main-flows.md#35a-cancel-a-ride)) | `rideId`, `status`, `cancelledByRole` |
| `payment.required` | Payer | Invoice ([§3.4](03-main-flows.md#34-ride-lifecycle-invoice-and-online-payment)) | `transactionId`, `invoiceIds`, `amount`, `paymentUrl` |
| `payment.succeeded` | Payer | Invoice ([§7.3](07-payment-state-machines.md#73-payment-transaction)) | `transactionId`, `invoiceIds` |
| `payment.failed` | Payer | Invoice ([§7.3](07-payment-state-machines.md#73-payment-transaction)) | `transactionId`, `invoiceIds`, `reason` (`rejected`, `expired`) |
| `payment.refunded` | Payer | Invoice ([§7.3](07-payment-state-machines.md#73-payment-transaction)) | `transactionId`, `amount`, `status` (`requested`, `done`) |
| `resync` | One connection | Realtime ([§6.3](#63-connection-lifecycle)) | none |

Only the user the event is addressed to receives it (NFR-6); payloads hold no data about other users beyond what the flow needs (no mobile numbers). The admin portal has no SSE in v1.

## 6.6 Redis Keys (owned by Realtime)

| Key | Type | Rule |
|---|---|---|
| `sse:buf:<userId>` | Stream | `MAXLEN ~ 100`, TTL 10 min from the last push. It has a TTL, so under memory pressure it may be evicted (`volatile-lru`, [§4.6](04-event-catalog.md#46-storage-and-operations)); the client then gets `resync`, which is safe. |
| `sse:notify:<userId>` | Pub/sub channel | Not stored. Subscribed by each instance that holds a connection of that user. |

Each instance keeps **one** dedicated Redis connection for subscriptions (a subscribed connection cannot run other commands) and uses its normal pool for `XADD` / `XRANGE`. If Redis later runs as a cluster, the channels move to sharded pub/sub (`SSUBSCRIBE` / `SPUBLISH`) with the same names.

Metrics (A15): open streams per instance, pushes per type, pushes with no subscriber (`PUBLISH` returned 0), replays vs `resync`s on reconnect, push-to-write latency.

---

[Architecture index](README.md) · Previous: [5. Cross-Store Consistency](05-cross-store-consistency.md) · Next: [7. Payment State Machines](07-payment-state-machines.md)
