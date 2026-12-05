# ADR-0014: SSE Fan-Out by Per-User Poke and Replay Buffer

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-05 (`1c6de67`) |
| Related | [§6](../06-realtime-sse.md), NFR-2, NFR-10 |

## Context
With several `api` instances, a user's SSE stream lives on one instance while the push may come from any `api` or `worker` instance. Mobile connections drop often, and some pushes (ride requests) are sent only once.

## Decision
- Each push is appended to a per-user Redis Stream **`sse:buf:<userId>`** (about 100 entries, 10-minute TTL) and announced on the per-user pub/sub channel **`sse:notify:<userId>`**, in one Lua script.
- An instance subscribes to a user's channel while it holds that user's connection; on a poke it reads the buffer from the last ID it sent.
- The buffer entry ID is the SSE `id`. Clients resume with `Last-Event-ID`; if the buffer no longer covers it, the server sends `resync` and the client reloads state over REST.
- No sticky sessions.

## Alternatives Considered
| Option | Why not |
|---|---|
| Redis pub/sub only | A short disconnect during a broadcast loses the ride request. |
| Broadcast every push to every instance | Work grows with instances × pushes; each instance filters out almost everything. |
| Sticky sessions + an explicit connection registry | Extra state to keep in step; a registry can go stale on crash. Per-user subscriptions are the registry. |
| Always reload over REST on reconnect | Simple, but missed one-time pushes (ride requests) cannot be rebuilt from REST. |

## Consequences
- **Good:** in-order, gap-free delivery per user across instances; short drops and deploys lose nothing; no stickiness at the load balancer.
- **Bad:** Redis memory per active user; a disconnect longer than 10 minutes loses ride requests (by then close to the 15-minute offer window); a cluster setup needs sharded pub/sub.
