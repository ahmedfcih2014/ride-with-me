# ADR-0010: No Automatic Ride Timeout in v1

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-01 (`26fa7b2`, OI-9) |
| Related | FR-RID-4, FR-RID-9, [§3.1](../03-main-flows.md#31-request-a-ride-and-notify-nearest-drivers) |

## Context
A ride can stay Pending with no offers (no driver nearby, or no driver offers). While it is Pending the passenger cannot request another ride (one active ride per passenger).

## Decision
A Pending ride never expires on its own in v1. The passenger is told when no driver was found (`ride.no_drivers`) and may cancel at any time; cancelling before a driver is assigned costs nothing.

## Alternatives Considered
| Option | Why not |
|---|---|
| Cancel Pending rides after N minutes | Needs a timer per ride and a system-cancel path; the right N is unknown before real usage. |
| Re-broadcast with a wider radius | Changes the 3-mile rule (FR-RID-4); deferred. |

## Consequences
- **Good:** no timer infrastructure; the passenger stays in control.
- **Bad:** abandoned Pending rides stay active until the passenger cancels; drivers who come online later do not see them. Revisit with usage data (candidate for A10).
