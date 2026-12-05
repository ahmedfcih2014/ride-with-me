# Architecture

| Item | Value |
|---|---|
| Version | 0.9 (Draft) |
| Related | [SRS](../SRS.md), [Data Model](../DATA_MODEL.md), [Functionalities](../FUNCTIONALITIES.md), [Tech Stack](../TECH_STACK.md) |
| Review | Written against [Review Report 2](../../reviews/REPORT_2.md) |

How **Ride With Me** is built: what runs where, how the backend is split into modules, how the main flows work, and how data stays correct across MongoDB, MySQL and Redis. The SRS says **what** the system does; these files say **how**.

## Reading Order

Each file is self-contained and links to the others by section number (`§N.M`). Read them in order the first time.

| # | File | What it answers | Report 2 item |
|---|---|---|---|
| 1 | [System Context and Containers](01-context-and-containers.md) | Who uses the system, which external services it calls, and what runs in production: the three React apps, the NestJS backend in `api` and `worker` roles, the data stores, instance counts. | A1 |
| 2 | [Backend Modules](02-backend-modules.md) | The NestJS modules, the data each one owns, the methods and events between them, and the dependency rules. | A2 |
| 3 | [Main Flows](03-main-flows.md) | Sequence diagrams: ride request, offer and accept, driver location, ride lifecycle with invoice and payment, cancellation and settlement, forget password. | A3 |
| 4 | [Event Catalog](04-event-catalog.md) | Domain events between modules: transactional outbox, Redis Stream, envelope, payloads, idempotent consumer rules, retries and dead letters. | A4 |
| 5 | [Cross-Store Consistency](05-cross-store-consistency.md) | Every action that writes to two stores, the invariants between them, and the reconciliation job that checks and repairs them. | A5 |
| 6 | [Real-Time Delivery (SSE)](06-realtime-sse.md) | SSE across several instances: per-user fan-out, replay buffer, reconnect with `Last-Event-ID`, client rules, SSE event catalog. | A6 |
| 7 | [Payment State Machines](07-payment-state-machines.md) | Invoice and payment transaction statuses and transitions, webhooks, session expiry, late payments and automatic refunds. | A7 |
| — | [Decision Records (ADRs)](adr/README.md) | Why each major decision was made, what else was considered, and its cost. | A8 |

## Key Decisions at a Glance

| Decision | Where | ADR |
|---|---|---|
| One NestJS **modular monolith**, deployed as an `api` role (HTTP, SSE, webhook) and a `worker` role (events, jobs). | [§1.3](01-context-and-containers.md#13-decisions) | [0001](adr/0001-modular-monolith-api-worker.md) |
| Each module owns its data; others use its exported methods or its events; no dependency cycles. | [§2](02-backend-modules.md) | [0001](adr/0001-modular-monolith-api-worker.md) |
| Ride state lives in MongoDB, money in MySQL, live driver state in Redis. | [§1.2](01-context-and-containers.md#12-containers-c4-level-2), [§2.2](02-backend-modules.md#22-module-ownership) | [0002](adr/0002-mongodb-and-mysql.md), [0004](adr/0004-driver-live-state-in-redis.md) |
| Every ride status change is a conditional update on the expected status (first write wins), plus an audit record. | [§3](03-main-flows.md) | [0005](adr/0005-conditional-status-updates.md) |
| Driver busy / free is a synchronous atomic Redis operation, not an event. | [§3.2](03-main-flows.md#32-driver-offer-and-passenger-accept) | [0004](adr/0004-driver-live-state-in-redis.md) |
| Ride → Invoice events go through a **transactional outbox** and a **Redis Stream**: at-least-once delivery, idempotent consumers. | [§4.1](04-event-catalog.md#41-decision-transactional-outbox--redis-streams) | [0012](adr/0012-outbox-and-redis-streams.md) |
| A **reconciliation job** checks rides, invoices and the driver busy set, and repairs by republishing events. | [§5.3](05-cross-store-consistency.md#53-reconciliation-job) | [0013](adr/0013-forward-only-saga-and-reconciliation.md) |
| SSE fan-out by per-user Redis pub/sub, with a per-user replay buffer; no sticky sessions. | [§6.1](06-realtime-sse.md#61-decisions) | [0003](adr/0003-sse-for-server-push.md), [0014](adr/0014-sse-fanout-and-replay-buffer.md) |
| A Paid invoice never changes; money captured but not applicable is refunded automatically. | [§7](07-payment-state-machines.md) | [0011](adr/0011-cancellation-fee-as-invoice.md), [0015](adr/0015-payment-attempt-lifecycle.md) |

## Conventions

- **Section numbers** (`§N.M`) are global across these files: the first number is the file. References to the SRS are written `SRS §N.M`.
- **Requirement IDs** (`FR-*`, `NFR-*`, `DR-*`) come from the [SRS](../SRS.md); entity and field names from the [Data Model](../DATA_MODEL.md).
- **Diagrams** are Mermaid, rendered by GitHub and most Markdown viewers.
- **Endpoint paths** are working names until the OpenAPI contract (A14) exists.

## Not Covered Yet

Still open from Report 2, to be added as new files here: auth and security design (A9), timers and background jobs (A10), a single concurrency summary (A11; the cases are covered today in §3.2, §5.4 and §7.6), deployment and infrastructure (A12), visual ERD (A13), OpenAPI (A14), observability (A15), repo and code structure (A16).
