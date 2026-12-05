# ADR-0012: Transactional Outbox and Redis Streams for Domain Events

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-05 (`9148fc6`) |
| Related | [§4](../04-event-catalog.md), NFR-9, NFR-14 |

## Context
Ride (MongoDB) tells Invoice (MySQL) when a ride starts, completes or is cancelled. A lost event means a missing invoice: a fee never collected, a passenger never blocked. The original plan was Redis pub/sub, which drops a message if no subscriber is connected or the subscriber crashes.

## Decision
- Ride writes each event to an **`OutboxEvent`** collection in the **same MongoDB transaction** as the status change.
- A relay in the worker role publishes unpublished outbox events to the Redis Stream **`ride-events`**.
- Invoice reads it as consumer group **`invoice`**, applies the effect together with an inbox row (`processed_event`) in one MySQL transaction, and only then acknowledges.
- Failures are retried; after 10 deliveries the event moves to `ride-events.dlq`.
- Delivery is at-least-once; effects are exactly-once through `eventId` and the `(rideId, type)` unique key.

## Alternatives Considered
| Option | Why not |
|---|---|
| Redis pub/sub | Fire-and-forget; loses events on disconnect or crash. |
| Publish to the stream after the MongoDB commit | A crash between commit and publish loses the event with no trace. |
| Invoice reads Ride's change stream | Breaks module data ownership; couples Invoice to Ride's document shape. |
| Kafka / RabbitMQ | New infrastructure for one producer and one consumer in v1. |
| In-process event emitter | Not durable; does not cross instances. |

## Consequences
- **Good:** an event exists if and only if the change happened; events survive crashes and deploys; retries and dead letters are visible.
- **Bad:** more moving parts (outbox, relay, inbox, DLQ); no ordering guarantee, so handlers must be order-independent; Redis must run with AOF and an eviction policy that never evicts streams. The broker can be swapped later behind the same publisher and consumer interfaces.
