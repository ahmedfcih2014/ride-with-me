# ADR-0009: Offer Expiry by MongoDB TTL Index, Checked Again on Accept

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-01 (`26fa7b2`, OI-9); accept check 2026-12-03 (`67f6095`) |
| Related | DR-1e, FR-DRV-5, FR-RID-6, [§3.2](../03-main-flows.md#32-driver-offer-and-passenger-accept) |

## Context
A driver's offer is valid for 15 minutes. Expired offers must not be accepted and should not pile up. The accepted offer must be kept forever.

## Decision
- `RideOffer.expiresAt = createdAt + 15 min`, with a MongoDB **TTL index** that deletes expired offers.
- Accept updates the offer only `where expiresAt > now`, because the TTL monitor runs only about once a minute.
- Accepting unsets `expiresAt`, so the TTL index never deletes the accepted offer.

## Alternatives Considered
| Option | Why not |
|---|---|
| Scheduled cleanup job | More code and another job to run for what the database does natively. |
| Redis keys with TTL | Offers would live apart from the ride they belong to; the accept transaction could not cover both. |

## Consequences
- **Good:** no job to maintain; the accepted offer is kept as a record.
- **Bad:** deletion can lag by about a minute (covered by the `expiresAt` check); expired offers leave no trace for analytics.
