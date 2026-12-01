# Review Report 2 — Final Review of the Current Docs

| Item | Value |
|---|---|
| Date | 2026-12-01 |
| Scope | [SRS.md](../docs/SRS.md), [DATA_MODEL.md](../docs/DATA_MODEL.md), [FUNCTIONALITIES.md](../docs/FUNCTIONALITIES.md), [TECH_STACK.md](../docs/TECH_STACK.md) at commit `a26002d` |
| Replaces | [REPORT_1.md](REPORT_1.md). This report is self-contained; Report 1 can be ignored from now on. |

## Summary
Since Report 1, all SRS open issues (OI-1 … OI-10) are closed and the functional side is in good shape: cancellation invoices, promotions, OTP, offer expiry, ride audit, and payment method are now specified and consistent across SRS, data model, and functionalities.

The architecture side has not moved. The docs still describe **what** the system does, not **how it is built**. Of the 16 items in Report 1, **none is fully closed and 4 are partly covered** (they are now better specified as requirements, but no design exists). The OI fixes also add a few new gaps, mostly on the money path (invoice ↔ transaction link, timestamps, how online payment actually starts).

Legend: ✅ closed · 🟡 partly covered · ❌ open

---

## 1. Status of the architecture items (carried over from Report 1)

### 1.1 Must-have
| # | Item | Status | What is still missing |
|---|---|---|---|
| A1 | **Container / C4 diagram** | ❌ | Only the ASCII sketch in SRS §2.1. Still unknown: one NestJS app (modular monolith) or several services, a separate worker for events and jobs, number of instances, where the payment webhook and the SMS gateway sit. |
| A2 | **Backend module diagram** | ❌ | NFR-11 lists Identity, Profile, Ride, Driver, Invoice/Payment, Admin. New parts have no owner: **Promotion** (Admin? Ride?), **OTP / SMS gateway**, **RideOffer**, **RideStatusAudit**. Still undefined: who owns driver location, and whether Ride calls Invoice directly or only through events. FR-RID-2 (ride blocked by any unpaid invoice) means Ride must read MySQL data that Invoice owns: say through which interface. |
| A3 | **Sequence diagrams for the main flows** | ❌ | The flows are now well specified in text, so they are ready to be drawn: <br>• Request ride → GEO search → SSE to drivers → offers → accept (incl. two accepts at once) <br>• Driver location updates and online/offline <br>• Ride start → Draft invoice → complete → finalize → cash / online payment → webhook <br>• Cancellation → Cancellation invoice → passenger blocked / driver settles many invoices in one payment (FR-INV-11) <br>• Forget password: request OTP → verify → reset |
| A4 | **Event catalog & delivery guarantees** | ❌ | SRS §3.7 now lists 3 events, but still no channel names, payload schemas, idempotency keys, or ordering rules. **Redis pub/sub is fire-and-forget**: a lost `ride.cancelled` means no Cancellation invoice, so the passenger is never blocked and the fee is never collected; a lost `ride.started` means `ride.completed` has no invoice to finalize. Both break NFR-9 and the money path. Decide and record: Redis Streams with consumer groups, a real broker, or an outbox. |
| A5 | **Consistency across MongoDB and MySQL** | ❌ | Ride lives in Mongo, invoices in MySQL; no transaction spans both. Document the outbox / saga and a reconciliation job (e.g. every `Completed` ride has exactly one finalized Ride invoice; every cancelled ride with a driver has one Cancellation invoice). |
| A6 | **SSE scaling** | ❌ | With more than one instance, each SSE connection lives on one instance. Needs a connection registry, cross-instance fan-out (e.g. Redis), and the reconnect behaviour in NFR-10 (event IDs / `Last-Event-ID`, or always reload state by REST). |
| A7 | **Invoice & PaymentTransaction state machines** | 🟡 | Statuses are now defined (Invoice: Draft, Pending, Paid; Transaction: Pending, Paid, Rejected, Refunded). Transitions are not. Open: invoice status after a **Rejected** attempt (stays Pending?), who creates the next attempt, what makes a transaction **Refunded** (no requirement produces a refund), and whether an invoice can be paid while another attempt for it is still Pending. |

### 1.2 Should-have
| # | Item | Status | What is still missing |
|---|---|---|---|
| A8 | **ADRs** | ❌ | Record the decisions already taken: Mongo/MySQL split, SSE vs WebSocket, pub/sub vs Streams, monolith vs services, ULIDs, `lat/lng` as String (OI-10), offer expiry via Mongo TTL (OI-9), cancellation fee as an invoice (OI-4), no automatic ride timeout (OI-9). |
| A9 | **Auth & security architecture** | 🟡 | Now covered: separate admin login (FR-IDN-8), OTP in Redis with 5-min TTL, single-use (FR-IDN-6). Still missing: token type (JWT?), lifetime, refresh tokens, logout / revocation (needed so a **blocked** user's existing token stops working, FR-IDN-5), RBAC guard design, **OTP attempt limits and request rate limits** (a 6-digit OTP can be brute-forced in 5 minutes without them), what proves the OTP was verified before reset (short-lived reset token?), payment-webhook signature check. |
| A10 | **Timers & background jobs** | 🟡 | Offer expiry is solved by the Mongo TTL index (DR-1e). Still missing: <br>• Mongo's TTL monitor runs about once a minute, so accept must also check `expiresAt > now`, not only that the offer exists. <br>• Waiting minutes (FR-RID-8): say whether they are computed from `RideStatusAudit` timestamps (`DriverArrived` → `Ongoing`) or by a live timer. <br>• Payment timeouts: what happens to a transaction stuck in Pending when no webhook arrives. <br>• Reconciliation job (A5). |
| A11 | **Concurrency & locking** | ❌ | More concrete now: a driver may send offers on several Pending rides, so two passengers can accept the **same driver** at the same time → driver on two rides. Also: two accepts on the same ride, accept racing the TTL delete, a status change racing a cancel, double webhook delivery, a driver settling invoices that are already part of a Pending transaction. State the guard for each (atomic conditional update, Redis lock, unique key). |
| A12 | **Deployment & infrastructure diagram** | ❌ | Environments, Docker/compose, Mongo replica set (also needed for Mongo transactions / change streams), MySQL, Redis, CI/CD. |
| A13 | **Visual ERD** | ❌ | DATA_MODEL.md is still text only. Show refs across both stores (Mongo ObjectIDs as strings in MySQL) and the new many-to-many Invoice ↔ PaymentTransaction (see N1). |
| A14 | **API contracts (OpenAPI)** | 🟡 | FUNCTIONALITIES.md gained driver settlement, promotions, profile level, OTP. Still missing endpoints the SRS requires: **submit offer** (FR-DRV-5), **list offers / accept offer** (FR-RID-6), **cancel ride** for passenger and driver (FR-RID-9, FR-DRV-7), **rate ride** (FR-RID-12), **driver status actions** arrived / start / arrived drop-off / complete (FR-DRV-6), **SSE subscribe** endpoints, **payment webhook**, forget-password split into request / verify / reset. No request/response shapes, error format, or pagination. |
| A15 | **Observability** | ❌ | Logging, metrics, tracing, correlation IDs that follow a ride through events. Note: in v1 the OTP is written to the log on purpose (FR-IDN-6), so log access must be restricted and this must be off in production. |
| A16 | **Repo & code structure** | ❌ | Monorepo or not; layout of the 3 React apps and the backend; shared types. |

---

## 2. New findings in the current docs

### 2.1 Must fix (money path / data integrity)
| # | Finding | Where | Suggested fix |
|---|---|---|---|
| N1 | **Failed payment attempts lose their invoice.** Invoice holds a single `paymentTransaction` FK, but FR-INV-5 keeps a transaction per attempt and FR-INV-11 lets one transaction cover many invoices. After a Rejected attempt and a retry, the first transaction is no longer linked to anything, so reports and audits cannot trace it. | DATA_MODEL Invoice, FR-INV-5, FR-INV-11 | Add a join table `invoice_payment_transaction (invoiceId, transactionId)`; keep `Invoice.paidTransactionId` only for the successful one if needed. |
| N2 | **No timestamps on financial tables.** Invoice and PaymentTransaction have no `createdAt`, `updatedAt`, `paidAt`. FR-ADM-5 reports "by date range" and NFR-13 needs payment status changes timestamped. | DATA_MODEL tables | Add timestamps, and a `payment_transaction_status_audit` table (or equivalent) like `RideStatusAudit`. |
| N3 | **"Start payment" for online rides is undefined.** FR-INV-4 publishes an event that "starts payment" on completion, but no card data is stored (NFR-7) and nothing says how the passenger takes part. Is a payment link / gateway session created and pushed by SSE? What if the passenger never pays? | FR-INV-4, §5.2 | Specify the flow: create gateway session → push link to passenger → webhook → Paid / Rejected. An unpaid online ride invoice then blocks the passenger via FR-RID-2 (say so explicitly). |
| N4 | **Webhook handling.** No idempotency (gateways retry webhooks), no signature check, no handling of a late success after a Rejected status, and no rule for the amount check (`amount` vs sum of `grandTotal`). | §5.2, FR-INV-6 | Add a requirement: verify signature, dedupe on `gatewayReference`, compare amount, ignore or reconcile out-of-order results. |
| N5 | **Stale drivers in the GEO index.** Redis GEO members never expire. A driver who closes the app without going offline keeps receiving requests forever. | FR-DRV-1, DR-1c | Keep a last-seen timestamp per driver (e.g. sorted set or key with TTL), drop drivers not seen for N seconds from search results, and remove them from GEO on offline. |

### 2.2 Should fix
| # | Finding | Where | Suggested fix |
|---|---|---|---|
| N6 | **"Not on an active ride" filter vs NFR-1 (1 s).** GEO search returns candidates; checking each for an active ride in Mongo adds latency. | FR-RID-4, NFR-1 | Remove the driver from GEO (or add to a Redis `busy` set) when assigned, put back when the ride ends. |
| N7 | **VAT is not defined.** A3 makes the rate a config value, but no formula says what it applies to (`total − discount`?), nor whether Cancellation invoices carry VAT, nor whether the rate is snapshotted on the invoice. | FR-INV-2, FR-INV-10, DR-3 | Add `vat = (total − discount) × vatRate` (or the intended rule), apply/skip for Cancellation, and store `vatRate` on the invoice. |
| N8 | **`userId` meaning is unclear.** Invoice.userId is "the user", but Ride references PassengerProfile/DriverProfile and the GEO index is keyed by driver **profile** ID. | DATA_MODEL Invoice, DR-1c, DR-2 | Pick one (User ID is simpler for auth checks, NFR-6) and state it everywhere. |
| N9 | **Missing indexes.** Mobile unique per country (FR-IDN-2) needs a compound unique index; `Promotion.code` unique; Ride by passenger/driver + status (active ride checks); Invoice by `userId + status` (FR-RID-2 check); unique `(rideId, type)` on Invoice to enforce NFR-9 at DB level. | DATA_MODEL | Add an "Indexes & constraints" section. |
| N10 | **Ride timestamps.** Ride has no `createdAt`; FR-ADM-4 filters rides by date. Possible from the ObjectID or `RideStatusAudit`, but should be explicit. | DATA_MODEL Ride | Add `createdAt` / `updatedAt` or document the source. |
| N11 | **Driver state while offering.** Not stated: can a driver go offline with open offers, do their offers then become void, and does a driver who comes online receive rides already in Pending? | FR-DRV-3, FR-DRV-4, FR-DRV-5 | Add the rules (links to A11). |
| N12 | **`Created` → `Pending` and empty search.** What happens when no driver is within 3 miles: stays Pending, passenger notified, or radius retried? With no ride timeout (OI-9) this ride blocks the passenger until they cancel. | §3.4.1, FR-RID-4 | State the behaviour; at least notify the passenger "no drivers nearby". |
| N13 | **Driver rating not kept.** `rateDriver` is stored per ride, but no aggregate exists on DriverProfile for display or ranking. | DATA_MODEL DriverProfile | Add `ratingAvg` / `ratingCount`, or state it is computed on read. |

### 2.3 Minor / editorial
- DATA_MODEL Invoice status comment "Draft (Ride before arrived)" conflicts with FR-INV-1/2 (Draft from ride **started** until **completed**).
- Ride fields `driver`, `acceptedPrice`, `extraWaitingMinute` are not marked nullable, though they are empty before acceptance / start.
- `Refunded` transaction status exists, but no requirement produces a refund; remove it or add a refund requirement.
- SRS §4 rule numbering is out of order (DR-2 appears between DR-1c and DR-1d).
- FUNCTIONALITIES.md: typo "Nesrest", and "Paid invoice online" → "Pay invoice online".
- TECH_STACK.md: add TypeScript, ODM/ORM (e.g. Mongoose, TypeORM/Prisma), SSE, payment gateway, SMS gateway interface, and versions.
- `distanceMile`: say who computes it and when (Google Maps route distance at request time), versus the straight-line 3-mile GEO radius.

---

## 3. Recommended next iteration
In this order, since each builds on the one before:

1. **ADR set + event catalog** (A8, A4): decide the event transport (Streams / outbox), write channels, payloads, idempotency keys. This unblocks A5, A10, N3, N4.
2. **C4 container + module diagram** (A1, A2): runtime shape, module ownership incl. Promotion, OTP, offers, audit.
3. **Data model fixes** (N1, N2, N7, N8, N9, N10) and a **visual ERD** (A13).
4. **Invoice & transaction state machines** (A7) with the online payment flow (N3, N4).
5. **Sequence diagrams** (A3) for the five flows, each showing its concurrency guards (A11) and timers (A10).
6. **OpenAPI** (A14) for all endpoints, then auth (A9), SSE scaling (A6), deployment (A12), observability (A15), repo layout (A16).

When items 1–5 are done, the design is complete enough to start implementation of the ride → invoice → payment path.
