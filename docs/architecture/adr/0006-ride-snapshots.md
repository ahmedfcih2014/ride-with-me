# ADR-0006: Snapshot the Ride Type and Promotion on the Ride

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-11-30 (`efb0b16`, ride type); 2026-12-01 (`26fa7b2`, promotion) |
| Related | DR-1, DR-1h, FR-RID-3, FR-INV-2 |

## Context
Admins can change ride type prices and promotions at any time. A ride in progress, and its invoice, must use the prices and discount that applied when the passenger requested it.

## Decision
At request time, copy the ride type pricing into `Ride.rideTypeSnapshot` and the promotion into `Ride.promotionSnapshot`. Offer validation, waiting charges, cancellation fees and the invoice read only the snapshots. Events carry the values they need, so Invoice never reads lookups or promotions.

## Alternatives Considered
| Option | Why not |
|---|---|
| Reference the current ride type / promotion | A price change would alter rides already in progress and their invoices. |
| Versioned lookup records | More machinery (version history, queries by version) for the same result. |

## Consequences
- **Good:** a ride is priced consistently from request to invoice; Invoice depends only on event payloads.
- **Bad:** duplicated data per ride; a corrected price does not reach rides already created (intended).
