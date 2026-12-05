# ADR-0008: ULIDs for Financial Records and Event IDs

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-11-30 (`efb0b16`, DR-2); event IDs 2026-12-05 (`9148fc6`) |
| Related | DR-2, [§4.3](../04-event-catalog.md#43-channels-and-envelope), [Data Model: Tables](../../DATA_MODEL.md#tables) |

## Context
Invoice and transaction IDs are shown to users, sent to the payment provider as a client reference, and used across stores. Event IDs must be unique across instances and sortable for the outbox relay.

## Decision
Use **ULIDs** for `Invoice`, `PaymentTransaction`, `payment_status_audit` and `OutboxEvent` / `eventId`. MongoDB documents keep ObjectIDs; references to them in MySQL are strings.

## Alternatives Considered
| Option | Why not |
|---|---|
| Auto-increment integers | Guessable and expose volumes; need a database round trip to know the ID before calling the gateway. |
| UUID v4 | Random order fragments the InnoDB primary key index; not sortable by time. |
| UUID v7 | Equivalent properties; ULID was chosen first and has a shorter text form. |

## Consequences
- **Good:** IDs generated in the application before insert; time-ordered, so index-friendly and naturally sorted; not guessable.
- **Bad:** 26-character strings (or `BINARY(16)` with conversion) instead of integers; the creation time is visible in the ID.
