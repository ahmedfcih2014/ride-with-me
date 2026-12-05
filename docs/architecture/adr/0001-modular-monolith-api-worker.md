# ADR-0001: Modular Monolith Deployed as `api` and `worker` Roles

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-05 (modules `c78abbe` 2026-12-03; roles `d4a1f88`) |
| Related | [§1.3](../01-context-and-containers.md#13-decisions), [§2](../02-backend-modules.md), NFR-1, NFR-2, NFR-11 |

## Context
One team builds the backend. Accepting an offer, reserving a driver and changing a ride's status must happen in one request, with tight latency (nearest-driver search within 1 s, SSE within 2 s). Background work also exists: relaying events, consuming them, reconciliation and payment checks. That work should not slow down requests or SSE streams.

## Decision
- One NestJS codebase and one container image: a **modular monolith**. Module rules from [§2](../02-backend-modules.md) apply: each module owns its data, others use its exported methods or its events, and there are no dependency cycles.
- The image runs in two roles chosen by `APP_ROLE`:
  - `api` (2 or more instances): every HTTP controller, SSE streams, the payment webhook.
  - `worker` (2 instances): outbox relay, event consumers, scheduled jobs.
- A job that must run once at a time takes a Redis lock.

## Alternatives Considered
| Option | Why not |
|---|---|
| Microservices from day one | Network calls and distributed transactions inside the accept and status-change paths; several deployables and pipelines for one team; no benefit at v1 scale. |
| Monolith with background work in the same process | Relay polling, retries and reconciliation batches would compete with request latency and with long-lived SSE connections; one cannot scale or restart them separately. |
| A separate codebase for the worker | Duplicates domain code and models; the module boundaries already separate concerns. |

## Consequences
- **Good:** in-process calls and local transactions where they matter; one build and release; `api` and `worker` scale and restart independently; an API deploy does not pause event handling.
- **Bad:** one shared runtime: a memory leak or a bad dependency affects every module in that role. Module boundaries are enforced by convention and review, not by the network.
- **Follow-ups:** enforce the dependency rules with a lint rule or architecture test (A16). Invoice is the first candidate to extract later, since it already talks to the rest only through events and two read methods.
