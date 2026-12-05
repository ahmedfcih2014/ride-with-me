# ADR-0007: Store Coordinates as Strings

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-01 (`26fa7b2`, OI-10) |
| Related | DR-1d, [Data Model: Point](../../DATA_MODEL.md#point) |

## Context
Pickup and drop-off points come from the client map. Floating-point storage and JSON round-trips can change the last digits of a coordinate.

## Decision
`Point.lat` and `Point.lng` are stored as **strings** exactly as received, and converted to numbers only for calculations (distance, GEO search).

## Alternatives Considered
| Option | Why not |
|---|---|
| Numbers (double) | Possible precision changes on round-trips. |
| GeoJSON `Point` with a 2dsphere index | Not needed: ride points are never searched geographically; live driver search is in Redis ([ADR-0004](0004-driver-live-state-in-redis.md)). |

## Consequences
- **Good:** what the user picked is stored unchanged.
- **Bad:** every calculation must parse and validate; no geospatial queries on ride points without adding a GeoJSON field later.
