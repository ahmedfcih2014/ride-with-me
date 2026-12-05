# ADR-0003: Server-Sent Events for Server-to-Client Push

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-11-30 (`efb0b16`) |
| Related | [§6](../06-realtime-sse.md), FR-DRV-4, FR-RID-5, FR-RID-7, NFR-2, NFR-10 |

## Context
Apps need live updates: ride requests to drivers, offers to passengers, ride status changes, payment results. Everything the client **sends** is an ordinary action (offer, accept, location update every 10 s) that fits REST.

## Decision
Use **SSE** over HTTPS for server → client push, and REST for every client → server action.

## Alternatives Considered
| Option | Why not |
|---|---|
| WebSocket | Two-way channel not needed; needs its own protocol handling, auth at upgrade, and custom reconnect and resume logic. |
| Polling | Wasteful at this frequency and too slow for NFR-2 without very short intervals. |
| Mobile push notifications | Apps are browser-based (React); can complement SSE later for background delivery. |

## Consequences
- **Good:** plain HTTP through the same load balancer and auth guard; built-in event IDs and `Last-Event-ID` resume; simple server code.
- **Bad:** one-way only; each open stream holds a connection on one `api` instance, so delivery across instances needs a fan-out design ([ADR-0014](0014-sse-fanout-and-replay-buffer.md)). The browser `EventSource` cannot send an `Authorization` header, so clients use a fetch-based SSE client. HTTP/2 is needed so streams do not exhaust the browser's per-host connection limit.
