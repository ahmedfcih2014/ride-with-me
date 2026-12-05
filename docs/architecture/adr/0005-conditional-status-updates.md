# ADR-0005: Ride Status Changes as Conditional Updates with an Audit Record

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-03 (`67f6095`); audit from `26fa7b2` (2026-12-01) |
| Related | [§3](../03-main-flows.md), SRS §3.4.1, FR-RID-13, FR-RID-14, DR-1f |

## Context
Several actors change the same ride concurrently: two accepts, a driver starting the ride while the passenger cancels, a retried request. The ride state machine must never be broken, and every change must be timestamped with its actor.

## Decision
- Every status change is `update Ride where _id = :id and status = <expected from>`, plus a `RideStatusAudit` insert (and an outbox insert when an event is raised), in one MongoDB transaction.
- If no document matched, the change is rejected with **409**: the first write wins.
- Waiting minutes are computed from audit timestamps, not from a live timer.

## Alternatives Considered
| Option | Why not |
|---|---|
| Distributed lock per ride (Redis) | Extra round trips and lock expiry edge cases; the database already gives an atomic compare-and-set. |
| Version field with optimistic locking | Equivalent, but the status itself is the natural guard and needs no extra field. |
| Status timestamps as fields on Ride | One field per status; cancellations and actors would need more fields; the audit collection covers all of it. |

## Consequences
- **Good:** races resolve deterministically with no locks; a full, append-only history per ride; waiting time needs no timer.
- **Bad:** clients must handle 409 and reload the ride; every change writes at least two documents.
