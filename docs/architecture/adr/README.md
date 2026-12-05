# Architecture Decision Records

[Architecture index](../README.md)

Each ADR records one significant decision: the problem, what was decided, what else was considered, and what it costs. ADRs explain **why**; the architecture files (§1 to §7) explain **how**.

## Index

| ADR | Decision | Status | Date |
|---|---|---|---|
| [0001](0001-modular-monolith-api-worker.md) | Modular monolith deployed as `api` and `worker` roles | Accepted | 2026-12-05 |
| [0002](0002-mongodb-and-mysql.md) | MongoDB for documents, MySQL for money | Accepted | 2026-11-30 |
| [0003](0003-sse-for-server-push.md) | Server-Sent Events for server-to-client push | Accepted | 2026-11-30 |
| [0004](0004-driver-live-state-in-redis.md) | Driver live state in Redis, reserved and released synchronously | Accepted | 2026-12-03 |
| [0005](0005-conditional-status-updates.md) | Ride status changes as conditional updates with an audit record | Accepted | 2026-12-03 |
| [0006](0006-ride-snapshots.md) | Snapshot the ride type and promotion on the ride | Accepted | 2026-11-30 |
| [0007](0007-coordinates-as-strings.md) | Store coordinates as strings | Accepted | 2026-12-01 |
| [0008](0008-ulids-for-financial-ids.md) | ULIDs for financial records and event IDs | Accepted | 2026-11-30 |
| [0009](0009-offer-expiry-by-ttl.md) | Offer expiry by MongoDB TTL index, checked again on accept | Accepted | 2026-12-01 |
| [0010](0010-no-automatic-ride-timeout.md) | No automatic ride timeout in v1 | Accepted | 2026-12-01 |
| [0011](0011-cancellation-fee-as-invoice.md) | Cancellation fee as a Cancellation invoice | Accepted | 2026-12-01 |
| [0012](0012-outbox-and-redis-streams.md) | Transactional outbox and Redis Streams for domain events | Accepted | 2026-12-05 |
| [0013](0013-forward-only-saga-and-reconciliation.md) | Forward-only saga with a reconciliation job owned by Ride | Accepted | 2026-12-05 |
| [0014](0014-sse-fanout-and-replay-buffer.md) | SSE fan-out by per-user poke and replay buffer | Accepted | 2026-12-05 |
| [0015](0015-payment-attempt-lifecycle.md) | Payment attempts: Paid is final, late payments honoured, the rest refunded | Accepted | 2026-12-05 |
| [0016](0016-sms-gateway-interface.md) | SMS through a gateway interface, log-only fake in v1 | Accepted | 2026-12-01 |

Dates are when the decision was made, with the commit that introduced it in each ADR. All ADRs above were written down on 2026-12-05 (Report 2 A8).

## Process

- **When to write one:** a decision that is hard to reverse, affects more than one module, or was chosen over a real alternative.
- **Numbering:** next free four-digit number; file name `NNNN-short-title.md`.
- **Status:** `Proposed` → `Accepted`; later `Deprecated`, or `Superseded by ADR-NNNN`. An accepted ADR is never rewritten: a change of mind is a new ADR that supersedes it, and the old one gets its status updated and a link.
- **Links:** each ADR links the architecture sections and requirements it affects; those sections link back where the decision is described.

## Template

```markdown
# ADR-NNNN: Title

| Item | Value |
|---|---|
| Status | Proposed |
| Date | YYYY-MM-DD |
| Related | sections, requirement IDs |

## Context
The problem and the forces at play.

## Decision
What we do.

## Alternatives Considered
| Option | Why not |
|---|---|

## Consequences
- **Good:**
- **Bad:**
- **Follow-ups:**
```
