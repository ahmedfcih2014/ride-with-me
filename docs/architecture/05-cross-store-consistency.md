# 5. Cross-Store Consistency

[Architecture index](README.md) · Previous: [4. Event Catalog](04-event-catalog.md) · Next: [6. Real-Time Delivery (SSE)](06-realtime-sse.md)

Consistency between MongoDB, MySQL and Redis (Report 2 A5). No transaction spans two stores, so each place where one action writes to two stores says how the stores reach agreement, and a reconciliation job checks that they did.

## 5.1 Where an Action Writes to Two Stores

The approach is recorded in [ADR-0013](adr/0013-forward-only-saga-and-reconciliation.md).

| Action | Stores | Pattern | Normal path | If a step is lost (crash, lost message) |
|---|---|---|---|---|
| Ride status change → invoice (start, complete, cancel) | Mongo (Ride) → MySQL (Invoice) | **Choreographed saga, forward recovery only**, through the outbox ([§4](04-event-catalog.md)) | Outbox in the same Mongo transaction, at-least-once delivery, idempotent consumer. | Retries and DLQ ([§4.2](04-event-catalog.md#42-pipeline)); then reconciliation checks C1, C2 republish the event. |
| Accept an offer | Redis (Driver busy set) + Mongo (Ride) | **Reserve, then commit, compensate on failure** ([§3.2](03-main-flows.md#32-driver-offer-and-passenger-accept)) | `reserve` before the Mongo transaction; `release` if the transaction aborts. | Crash between `reserve` and commit leaves the driver busy with no ride → check C6. |
| Complete or cancel a ride | Mongo (Ride) + Redis (Driver busy set) | Commit, then `release` | `release` right after the commit. | Crash before `release` leaves the driver busy forever → check C6. |
| Online payment (session, webhook) | MySQL (Invoice) + payment provider | Commit Pending, then call the gateway ([§3.4](03-main-flows.md#34-ride-lifecycle-invoice-and-online-payment), [§3.5b](03-main-flows.md#35b-pay-one-invoice-passenger-or-settle-many-driver)) | Webhook updates the transaction. | Missing session is repaired by event redelivery ([§4.5](04-event-catalog.md#45-consumer-rules-invoice)). A Pending transaction with no webhook is a payment timeout (A10), not part of this section. |
| Go online / offline | Mongo (Profile `availableForRides`) + Redis (Driver GEO) | Redis is the **source of truth** for search; the profile flag is for display only | Both written in the same request ([§3.3](03-main-flows.md#33-driver-online-location-updates-offline)). | A mismatch never affects matching. The stale-driver job (A10) also sets `availableForRides = false` for every driver it removes. |

**Why the ride → invoice saga has no compensating steps.** Ride's step is committed first and is never undone by Invoice. Invoice's steps cannot be rejected for a business reason: the event already carries everything needed, and a failed or missing payment does not change the ride; it only leaves the invoice Pending, which blocks the passenger (FR-RID-2). The only failures are technical (database down, bug, lost message), and the answer to those is always to **retry forward** until the invoice exists, never to roll the ride back.

## 5.2 Invariants

| # | Invariant | Stores | Auto-repair |
|---|---|---|---|
| C1 | Every `Completed` or `Rated` ride has exactly one `Ride` invoice, and it is not `Draft`; if the ride is `online` and the invoice `Pending`, its Pending transaction has a `gatewayReference`. | Mongo ↔ MySQL | Yes: republish `ride.completed`. |
| C2 | Every `Cancelled` ride that had a driver has exactly one `Cancellation` invoice for the cancelling user, amount = the fee from `rideTypeSnapshot`. | Mongo ↔ MySQL | Yes: republish `ride.cancelled`. |
| C3 | A `Cancelled` ride that had no driver has no invoice. A ride that was never `Ongoing` has no `Ride` invoice. | Mongo ↔ MySQL | No: report only. |
| C4 | Invoice values match the ride: `userId` (passenger for `Ride`, canceller for `Cancellation`), `paymentMethod`, and `total = acceptedPrice + extraWaitingMinute × extraWaitingMinutePrice`. | Mongo ↔ MySQL | No: report only. Money is never changed automatically. |
| C5 | Every invoice references a ride that exists. | MySQL → Mongo | No: report only. |
| C6 | `drivers:busy` equals the set of drivers on rides in `WaitingDriver`, `DriverArrived`, `Ongoing` or `Arrived`. | Mongo ↔ Redis | Yes, after two runs in a row ([§5.4](#54-avoiding-false-positives)): busy with no such ride → `release`; such ride but not busy → `markBusy`. |

Not checked here: invoice ↔ transaction consistency, which lives in one MySQL database and is kept by its ACID transactions (FR-INV-9, state machines in [§7](07-payment-state-machines.md)). A `Ride` invoice in `Draft` for a ride still in `Ongoing` or `Arrived` is not an error, and a missing one is not either: `ride.completed` creates it ([§4.5](04-event-catalog.md#45-consumer-rules-invoice)).

## 5.3 Reconciliation Job

```mermaid
flowchart TD
    START(["Every 15 min, holder of reconcile:lock"]) --> WIN["Window: rides closed between now − 24 h and now − 10 min<br/>(RideStatusAudit toStatus Completed or Cancelled)"]
    WIN --> INVQ["Invoice.getInvoiceStates(rideIds)"]
    INVQ --> CHK["Check C1 to C4 per ride"]
    START --> ORPH["Invoice.listInvoices(created in window) → check C5"]
    START --> BUSY["Driver.listBusy() vs active assigned rides → check C6"]
    CHK & ORPH & BUSY --> ISS["Upsert ReconciliationIssue per failure;<br/>resolve open issues that now pass"]
    ISS --> REP{"Auto-repairable,<br/>attempts < 3?"}
    REP -- yes --> FIX["Republish event via outbox,<br/>or release / markBusy"]
    REP -- no --> ESC["Status Escalated, error log, alert"]
```

- **Owner: Ride**, running in the **worker** role ([§1](01-context-and-containers.md)). The job needs ride data, and the only allowed repair for invoices is a ride event, which only Ride may publish. It reads Invoice and Driver through new **read-only** exported methods ([§5.5](#55-new-interfaces-and-data)), in the same directions Ride already calls them, so no dependency cycle is added ([§2.4](02-backend-modules.md#24-dependency-rules)). Invoice still never calls Ride.
- **Schedule:** every 15 minutes over closed rides in `[now − 24 h, now − 10 min]`, and a nightly full pass over the last 30 days. The 10-minute grace is longer than the full retry period of an event (about 5 minutes, [§4.2](04-event-catalog.md#42-pipeline)), so the job does not race normal delivery. Only one instance runs it, holding the Redis lock `reconcile:lock`. Batches of 500 rides.
- **Finding closed rides** uses `RideStatusAudit` (`toStatus` in `Completed`, `Cancelled`, by `createdAt`), so no new field is needed on Ride. Index: `RideStatusAudit (toStatus, createdAt)`.
- **Republish** builds the event from the Ride document and its audit with the **same builder** the normal path uses, writes it to the outbox with a new `eventId`, and lets the relay deliver it. The new `eventId` is safe because Invoice also dedupes on `(rideId, type)` ([§4.5](04-event-catalog.md#45-consumer-rules-invoice)). This also repairs a missing payment session, since a duplicate `ride.completed` still runs step 2. For `ride.cancelled`, the canceller comes from the `Cancelled` audit record (`actor`, `actorId` = Users ID) and `fee` from `rideTypeSnapshot`.
- **Limits:** at most **3** repair attempts per issue, one per run. After that the issue is `Escalated`: error log, metric, alert (A15), and a person looks at it (e.g. the event is in the DLQ for a bug). An open issue that passes on a later run becomes `Resolved`.
- **Report-only checks** (C3, C4, C5) are never repaired: they mean a bug or a manual data change, and fixing money automatically could hide it.

## 5.4 Avoiding False Positives

The job reads Mongo, MySQL and Redis one after another, so it can see a state that is changing under it:
- **Invoices (C1–C5):** rides closed in the last 10 minutes are skipped, so events still being delivered or retried are not counted as missing.
- **Busy set (C6):** a driver is reserved before the accept transaction commits, and released just after a ride closes, so one read of both stores can disagree for a moment. A C6 issue is repaired only if the **same** mismatch (same driver, same direction) is found again on the next run, 15 minutes later; an accept or a release never takes that long. A mismatch seen once is recorded and dropped if it is gone next run.

## 5.5 New Interfaces and Data

Exported methods added for the job (all called by Ride):

| Provider | Method | Used for |
|---|---|---|
| Invoice | `getInvoiceStates(rideIds): { rideId, type, status, userId, paymentMethod, total, grandTotal, hasPendingTransactionWithoutReference }[]` | C1–C4. Read-only. |
| Invoice | `listInvoices(createdFrom, createdTo): { id, rideId, type }[]` | C5. Read-only, paged. Needs `Invoice.createdAt` (Report 2 N2). |
| Driver | `listBusy(): driverId[]` | C6. |
| Driver | `markBusy(driverId)` | C6 repair only: `SADD drivers:busy`, no online / fresh check (unlike `reserve`). |

`ReconciliationIssue` (Mongo, owned by Ride) keeps one record per open issue, so attempts can be counted and the two-run rule of [§5.4](#54-avoiding-false-positives) applied: fields in [DATA_MODEL.md](../DATA_MODEL.md#reconciliationissue).

Metrics (A15): issues opened, repaired and escalated per check; job duration; rides checked per run. Any `Escalated` issue raises an alert.

---

[Architecture index](README.md) · Previous: [4. Event Catalog](04-event-catalog.md) · Next: [6. Real-Time Delivery (SSE)](06-realtime-sse.md)
