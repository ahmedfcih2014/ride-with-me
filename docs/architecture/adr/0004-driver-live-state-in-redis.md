# ADR-0004: Driver Live State in Redis, Reserved and Released Synchronously

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-03 (`c78abbe`, `67f6095`) |
| Related | [§3.2](../03-main-flows.md#32-driver-offer-and-passenger-accept), [§3.3](../03-main-flows.md#33-driver-online-location-updates-offline), DR-1c, DR-1i, FR-RID-4, FR-DRV-3, NFR-1 |

## Context
Nearest-driver search must answer within 1 s and exclude offline, stale and busy drivers. A driver may offer on several Pending rides, so two passengers can accept the same driver at the same moment. Driver locations change every 10 s per driver.

## Decision
- Live driver state lives only in **Redis**, owned by the Driver module: `drivers:geo` (GEO index, membership = online), `drivers:lastseen` (sorted set; drivers not seen for 60 s are ignored), `drivers:busy` (set).
- Ride calls Driver **synchronously**: `reserve(driverId)` on accept (one Lua script: check online and fresh, then add to busy; fails otherwise) and `release(driverId)` when the ride completes or is cancelled.
- Search and the go-offline check read only these Redis keys, never the Ride collection.

## Alternatives Considered
| Option | Why not |
|---|---|
| Locations in MongoDB (geospatial index) | Write load of one update every 10 s per driver; slower search; history not needed. |
| Busy / free through events | Two accepts for the same driver could both succeed before an event is processed; only an atomic check-and-set inside the accept request prevents it. |
| Busy derived from active rides in MongoDB at search time | Extra query per candidate; breaks the 1 s target and module ownership. |

## Consequences
- **Good:** search fully in Redis; double assignment of a driver is impossible; Driver never depends on Ride.
- **Bad:** busy state lives in a different store from the ride, so a crash between the ride commit and `release` (or between `reserve` and the commit) leaves them out of step. Reconciliation check C6 repairs it ([§5.2](../05-cross-store-consistency.md#52-invariants)). Location history is not kept.
