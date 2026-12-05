# 4. Event Catalog and Delivery Guarantees

[Architecture index](README.md) · Previous: [3. Main Flows](03-main-flows.md) · Next: [5. Cross-Store Consistency](05-cross-store-consistency.md)

Domain events between backend modules (Report 2 A4). SSE pushes to clients are **not** domain events; they are covered in [§3](03-main-flows.md) and [§6](06-realtime-sse.md).

## 4.1 Decision: Transactional Outbox + Redis Streams

Recorded in [ADR-0012](adr/0012-outbox-and-redis-streams.md).

| Option | Verdict | Why |
|---|---|---|
| Redis pub/sub | Rejected | Fire-and-forget: a message is lost if no subscriber is connected at that moment or the subscriber crashes while handling it. A lost `ride.completed` or `ride.cancelled` means a missing invoice (breaks NFR-9 and the money path). |
| Publish to Redis Streams right after the Mongo commit | Rejected | A crash between the Mongo commit and `XADD` loses the event with no trace. |
| Invoice reads Ride's Mongo change stream directly | Rejected | Invoice would read a collection it does not own ([§2](02-backend-modules.md) rule) and depend on Ride's internal document shape. |
| Kafka / RabbitMQ | Rejected for v1 | New infrastructure to run, for one producer and one consumer. Can replace the stream later behind the same publisher/consumer interfaces. |
| In-process NestJS `EventEmitter` | Rejected | Not durable; lost on crash; does not cross instances. |
| **Outbox in Mongo + relay + Redis Stream with consumer groups** | **Chosen** | The event is written in the **same Mongo transaction** as the status change, so it exists if and only if the change happened. The stream keeps entries until acknowledged, supports retries, and Redis is already in the stack. |

**Guarantee:** delivery is **at-least-once** end to end; effects are **exactly-once** because every consumer is idempotent (NFR-9). There is **no ordering guarantee** between events of the same ride; handlers are written so that any order gives the same result ([§4.5](#45-consumer-rules-invoice)).

## 4.2 Pipeline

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

1. **Write.** Ride performs the status change, the `RideStatusAudit` insert and the `OutboxEvent` insert in one Mongo transaction (replica set, already required by [§3.2](03-main-flows.md#32-driver-offer-and-passenger-accept)). SSE pushes and `release(driverId)` happen only after the commit.
2. **Relay.** A background job of Ride, running in the **worker** role ([§1](01-context-and-containers.md)), reads `OutboxEvent` documents with `publishedAt = null` in `_id` order (batch of 100, every 200 ms), `XADD`s each one to `ride-events`, then sets `publishedAt`. Only one relay runs at a time across instances: it holds the Redis lock `outbox:relay:lock` (`SET NX PX 10000`, renewed every 3 s); another instance takes over if the lock expires. A crash between `XADD` and setting `publishedAt` publishes the event twice; consumers drop the duplicate by `eventId`.
3. **Consume.** Each **worker** instance ([§1](01-context-and-containers.md)) runs one consumer in the group `invoice` (consumer name `invoice-<host>-<pid>`), reading with `XREADGROUP ... BLOCK 5000 COUNT 10`. The handler runs the event's effects with an inbox insert in one MySQL transaction ([§4.5](#45-consumer-rules-invoice)), then `XACK`s. Nothing is acknowledged before the commit.
4. **Retry.** A failed handler does not `XACK`, so the entry stays in the group's pending list. Every 15 s each consumer runs `XAUTOCLAIM` for entries idle for more than 30 s and retries them. Once an entry has been delivered **10 times** (about 5 minutes), it is copied to `ride-events.dlq` with the last error, acknowledged on the main stream, logged at error level and counted in a metric (A15). A payload that fails schema validation goes to the DLQ at once, without retries.
5. **Replay.** An operator command re-adds DLQ entries to `ride-events` unchanged (same `eventId`), which is safe because handlers are idempotent.

Expected latency from commit to handler is under 500 ms, which keeps the `payment.required` SSE within NFR-2.

## 4.3 Channels and Envelope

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
| `type` | Event name from [§4.4](#44-events). |
| `version` | Payload schema version. Adding an optional field keeps the version; removing or changing a field creates a new version, and consumers accept both until all producers are upgraded. |
| `occurredAt` | Time of the status change (same as the `RideStatusAudit.createdAt`). |
| `aggregateId` | `rideId`. Also used as the **correlation ID** in logs and traces (A15). |

Payload conventions: IDs are strings; **user IDs are `Users` IDs** (not profile IDs), the same ID the access token carries and `Invoice.userId` stores; money is a JSON number in the system currency (A4 assumption) with at most 2 decimals; times are ISO-8601 UTC.

## 4.4 Events

All events are produced by **Ride** and consumed by **Invoice** (group `invoice`).

### `ride.started` (v1)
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

### `ride.completed` (v1)
Raised by the transition `Arrived → Completed` (FR-DRV-6). Effect: finalize the Ride invoice; cash → Paid, online → Pending + payment session (FR-INV-2…4).

Payload: the same fields as `ride.started`, plus `completedAt`. It repeats all pricing inputs on purpose, so the invoice can be built from this event alone if `ride.started` is late or lost.

### `ride.cancelled` (v1)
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

## 4.5 Consumer Rules (Invoice)

Every handler runs as: **(1)** one MySQL transaction that inserts `processed_event (eventId, consumer = 'invoice')` and applies the effect; **(2)** any external follow-up step; **(3)** `XACK`. If the `processed_event` insert hits the primary key, step 1 is skipped (duplicate delivery) but step 2 still runs, so a crash after the commit is completed on redelivery. The unique key `(rideId, type)` on Invoice is a second guard that holds even if an event is republished with a new `eventId` (e.g. a manual fix).

| Event | Step 1 (MySQL transaction) | Step 2 (after commit) |
|---|---|---|
| `ride.started` | `INSERT IGNORE` the Ride invoice, status Draft, from the payload. If `(rideId, Ride)` already exists in any status (the `ride.completed` was handled first), this is a no-op. | None. |
| `ride.completed` | `INSERT IGNORE` a Draft `(rideId, Ride)` invoice (covers a late or lost `ride.started`), then `SELECT ... FOR UPDATE` it. Draft → compute totals (FR-INV-2); cash → Paid; online → Pending and insert a Pending `PaymentTransaction` linked to it. Already Pending or Paid → do nothing. | Online only: if the invoice's Pending transaction has no `gatewayReference`, call `createSession` with the transaction ID as the gateway's idempotency key, save the reference, push `payment.required` (SSE). Already has a reference → do nothing. |
| `ride.cancelled` | `driverAssigned = false` → only the inbox insert. Otherwise insert a Cancellation invoice (Pending, online, no discount, `userId = cancelledBy.userId`, amount = `fee`). If `(rideId, Cancellation)` exists, do nothing. | None. |

Order independence for one ride:
- `ride.started` and `ride.completed` may arrive in either order or with one of them missing; both orders end in one finalized Ride invoice.
- `ride.cancelled` never meets `ride.started` / `ride.completed` for the same ride, because the state machine allows cancelling only before `Ongoing` ([SRS §3.4.1](../SRS.md#341-ride-state-machine), enforced by the conditional update in [§3.5a](03-main-flows.md#35a-cancel-a-ride)).
- A duplicate of any event is a no-op by `eventId`, and by `(rideId, type)` if the `eventId` differs.

## 4.6 Storage and Operations

| Item | Rule |
|---|---|
| `OutboxEvent` (Mongo, Ride) | Fields in [DATA_MODEL.md](../DATA_MODEL.md#outboxevent). Partial index on `_id` where `publishedAt = null` for the relay query. TTL index on `publishedAt` (7 days); unpublished documents have no `publishedAt` and are never deleted by it. |
| `processed_event` (MySQL, Invoice) | Primary key `(eventId, consumer)`. Rows older than 30 days may be purged; by then the stream no longer holds the event. |
| Redis persistence | AOF on, `appendfsync everysec`. At most about 1 s of stream writes can be lost if Redis crashes; such events are already marked published in the outbox, so the reconciliation job ([§5](05-cross-store-consistency.md)) is the safety net. |
| Redis eviction | `maxmemory-policy volatile-lru`, and every cache key has a TTL. Streams, the relay lock and driver sets have no TTL, so memory pressure evicts only cache entries, never events. |
| Monitoring (A15) | Outbox backlog (count with `publishedAt = null`, oldest age), stream pending count per group, DLQ length (alert when > 0), handler errors by `type`. |

Still out of A4 and left to their own items: the reconciliation job that cross-checks rides and invoices ([§5](05-cross-store-consistency.md)), payment timeouts and other timers (A10), and the full ADR write-ups for these decisions (A8).

---

[Architecture index](README.md) · Previous: [3. Main Flows](03-main-flows.md) · Next: [5. Cross-Store Consistency](05-cross-store-consistency.md)
