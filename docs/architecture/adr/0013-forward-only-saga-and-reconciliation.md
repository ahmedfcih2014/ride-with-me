# ADR-0013: Forward-Only Saga with a Reconciliation Job Owned by Ride

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-05 (`f27fb44`) |
| Related | [§5](../05-cross-store-consistency.md), NFR-15 |

## Context
Rides (MongoDB), invoices (MySQL) and the driver busy set (Redis) can drift apart after crashes, a Redis data loss within the AOF window, or bugs. The outbox makes loss unlikely but not impossible.

## Decision
- The ride → invoice flow is a **choreographed saga with forward recovery only**: Ride's step is never undone; Invoice's steps can only fail for technical reasons and are retried until they succeed.
- A **reconciliation job** in the worker role, owned by **Ride**, checks six invariants every 15 minutes (plus a nightly 30-day pass):
  - Missing or unfinished invoices are repaired by **republishing the ride event** through the outbox.
  - Busy-set mismatches are repaired with `release` / `markBusy`, only after the same mismatch is seen on two runs in a row.
  - Value mismatches and orphan invoices are only reported.
- Each issue is recorded in `ReconciliationIssue`, with at most 3 repair attempts before it is escalated.

## Alternatives Considered
| Option | Why not |
|---|---|
| Compensating steps (undo the ride) | No business failure exists to compensate; undoing a finished ride makes no sense. |
| Reconciliation owned by Invoice or Admin | Invoice calling Ride would create a dependency cycle; Admin cannot publish ride events. Only Ride may raise ride events. |
| A distributed transaction (2PC) | Not supported across MongoDB, MySQL and Redis in practice; heavy. |
| Automatic correction of amounts | Would hide bugs in money handling. |

## Consequences
- **Good:** one safety net for every cross-store gap; repairs reuse the normal, idempotent event path.
- **Bad:** inconsistencies can exist for up to about 25 minutes before repair; Ride gains read-only dependencies on Invoice and Driver; needs `Invoice.createdAt` (Report 2 N2).
