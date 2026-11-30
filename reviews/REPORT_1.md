# Review Report 1 — Missing Architecture Docs & Diagrams

| Item | Value |
|---|---|
| Date | 2026-11-30 |
| Scope | [SRS.md](SRS.md), [DATA_MODEL.md](DATA_MODEL.md), [FUNCTIONALITIES.md](FUNCTIONALITIES.md), [TECH_STACK.md](TECH_STACK.md) |
| Assumption | Open items (OI-2, OI-9, OI-10) are closed and not-fulfilled items (OI-4, OI-6, OI-7, OI-8) are fulfilled |

## Summary
The current docs describe **what** the system does (requirements, data, features, stack), but barely **how it is built**. The only architecture visuals are the ASCII context sketch (SRS §2.1) and the ride state machine (SRS §3.4.1).

---

## 1. Must-have

| # | Missing doc / diagram | Why it matters |
|---|---|---|
| 1 | **Container / C4 diagram** | §2.1 lists boxes but not the runtime shape: one NestJS app (modular monolith) or several services? A separate worker for events/timers? Number of instances? Where the payment webhook enters? |
| 2 | **Backend module diagram** | NFR-11 names the modules but not what each owns or how they talk (e.g. does Ride call Invoice directly or only through events? Who owns `User` vs driver location?). |
| 3 | **Sequence diagrams for the main flows** | The hard parts live here: <br>• Request ride → nearby-driver search (Redis GEO) → SSE to drivers → offers → accept (race when two accepts arrive at once) <br>• Driver location updates and online/offline <br>• Ride start → Draft invoice → complete → finalize → cash or online payment → gateway webhook <br>• Cancellation and fee carried to the next trip (OI-4) <br>• Forget password / OTP (OI-6) |
| 4 | **Event catalog & delivery guarantees** | No list of channels, payload schemas, or idempotency keys. **Redis pub/sub is fire-and-forget**: if the Invoice consumer is down when "ride started" is published, the event is lost. That breaks NFR-9 and FR-INV-1 on the money path. Decide and document: Redis Streams with consumer groups, a real broker, or an outbox pattern. |
| 5 | **Consistency across MongoDB and MySQL** | A ride lives in Mongo and its invoice in MySQL, so no single transaction covers both. Document how they stay consistent (outbox / saga) and how drift is reconciled. |
| 6 | **SSE scaling** | With more than one backend instance, each SSE connection lives on only one of them. Needs a connection registry plus cross-instance fan-out (e.g. Redis), and the reconnect behaviour NFR-10 asks for. |
| 7 | **Invoice & PaymentTransaction state machines** | Only the ride has one. Define invoice statuses (Draft → Pending → Paid), transaction statuses (Pending, Paid, Rejected, Refunded), and how they interact. |

## 2. Should-have

| # | Missing doc / diagram | Notes |
|---|---|---|
| 8 | **ADRs (architecture decision records)** | Record decisions already made: Mongo vs MySQL split, SSE vs WebSocket, Redis pub/sub vs Streams, modular monolith vs microservices, ULIDs. The README calls the project "evolvable", so ADRs are the natural place to track how it evolves. |
| 9 | **Auth & security architecture** | JWT or other token type, refresh tokens, separate admin vs user login, RBAC guards, payment-webhook signature checks, OTP rate limiting. |
| 10 | **Timers & background jobs** | Offer expiry (OI-9), waiting-minutes timer (FR-RID-8), payment retries. No component currently runs these. |
| 11 | **Concurrency & locking** | Stop a driver being assigned two rides at once, double-accept, double-pay. |
| 12 | **Deployment & infrastructure diagram** | Environments, Docker/compose, database topology, CI/CD. |
| 13 | **Visual ERD** | DATA_MODEL.md is text only. Show references across both stores (Mongo ObjectIDs held as strings in MySQL). |
| 14 | **API contracts (OpenAPI)** | Request/response shapes, errors, pagination. FUNCTIONALITIES.md is also missing endpoints the SRS requires: submit offer, accept offer, cancel, rate, and the driver's status-change actions. |
| 15 | **Observability** | Logging, metrics, tracing, correlation IDs that follow a request through events. Nothing on this exists yet. |
| 16 | **Repo & code structure** | Monorepo or not, and how the 3 React apps and the backend are laid out. |

---

## 3. Recommendation
If only three are added first: **#1 C4 container diagram**, **#3 sequence diagrams for the ride → invoice → payment flow**, and **#4 an ADR plus event catalog covering pub/sub reliability**. These expose the real design risks; the rest is supporting detail.
