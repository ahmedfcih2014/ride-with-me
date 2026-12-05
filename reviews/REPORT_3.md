# Review Report 3 — Architecture Review After the First Design Iteration

| Item | Value |
|---|---|
| Date | 2026-12-05 |
| Scope | [SRS.md](../docs/SRS.md), [DATA_MODEL.md](../docs/DATA_MODEL.md), [FUNCTIONALITIES.md](../docs/FUNCTIONALITIES.md), [TECH_STACK.md](../docs/TECH_STACK.md), [architecture/](../docs/architecture/README.md) (§1–§7 and ADR-0001…0016) at commit `9f2c616` |
| Replaces | [REPORT_2.md](REPORT_2.md). This report is self-contained; Report 2 is kept unchanged as history. |

## Summary
Large step forward. The docs now say **how** the system is built: containers and roles (§1), module ownership and interfaces (§2), six sequence diagrams (§3), an outbox + Redis Streams event pipeline (§4), cross-store reconciliation (§5), SSE at scale (§6), payment state machines (§7), and 16 ADRs.

Of the 16 architecture items in Report 2, **8 are closed, 4 are partly covered and 4 are still open** (deployment, ERD, observability, repo layout). Of the 13 findings (N1–N13), **8 are closed, 2 partly, 3 open**; VAT (N7) is the one that still touches money.

The new design is consistent overall. The new findings are mostly at the seams that the new detail exposes: the **unpaid-invoice block is eventually consistent** (a passenger can slip a new ride in before the invoice exists), a **user-initiated payment attempt can get stuck** with no session, and **driver profile IDs vs user IDs** on the hottest path (ride request → SSE to drivers) are not mapped by any declared interface.

Legend: ✅ closed · 🟡 partly covered · ❌ open

---

## 1. Status of the architecture items (carried over from Report 2)

### 1.1 Must-have
| # | Item | Status | Notes |
|---|---|---|---|
| A1 | Container / C4 diagram | ✅ | §1: C4 L1 + L2, modular monolith in `api` / `worker` roles, instance counts, webhook and SMS placement, ADR-0001. |
| A2 | Backend module diagram | ✅ | §2: ownership incl. Promotion, OTP, offers, audit, outbox; Ride → Invoice is read-only calls + events; dependency rules. One gap: Ride reads profile data it does not own (see **M3**). |
| A3 | Sequence diagrams | ✅ | §3.1–§3.6 cover all five flows from Report 2 plus pay/settle, with concurrency guards inline. |
| A4 | Event catalog & delivery guarantees | ✅ | §4: outbox in the same Mongo transaction, relay with leader lock, consumer group, inbox table, retries, DLQ, envelope, payloads, order independence. ADR-0012. |
| A5 | Consistency across Mongo / MySQL | ✅ | §5: every two-store write listed, invariants C1–C6, reconciliation job with false-positive guard and escalation. ADR-0013. |
| A6 | SSE scaling | ✅ | §6: per-user pub/sub poke + per-user replay stream, `Last-Event-ID`, `resync`, client rules, SSE catalog. ADR-0014. |
| A7 | Invoice & transaction state machines | ✅ | §7: both machines, guards, late success, automatic refund, resume rule, concurrency table. ADR-0015. One stuck-attempt hole, see **M2**. |

### 1.2 Should-have
| # | Item | Status | What is still missing |
|---|---|---|---|
| A8 | ADRs | ✅ | 16 ADRs with alternatives and consequences, plus a process and template. Add one when the payment provider is chosen (**S6**). |
| A9 | Auth & security architecture | 🟡 | **Now covered:** OTP attempt and request limits, hashed OTP, single-use reset token (§3.6), webhook signature (§7.4), token claims and `AuthGuard` / `RolesGuard` (§2.2), no token in SSE URL (§6.1). **Still missing:** token format and lifetime, refresh tokens, revocation so a **blocked** user's token and open SSE streams stop working (FR-IDN-5; §6.3 defers it here), revoking sessions after a password reset, **login rate limiting** (only OTP is limited), how admin tokens are kept apart from user tokens, CORS for the three SPA origins, the NFR-6 ownership-check pattern (see **S8**), secrets handling. |
| A10 | Timers & background jobs | 🟡 | **Now covered:** TTL + `expiresAt > now` on accept (§3.2), waiting minutes from audit timestamps (§3.4), payment status check and refund retries (§7.4), reconciliation schedule (§5.3), stale-driver cleanup (§3.3). **Still missing:** one jobs catalog with schedule, lock key and TTL, batch size and failure behaviour for each job; the **payment job** and **stale-driver job** schedules are explicitly deferred to A10 (§7.4, §3.3). |
| A11 | Concurrency & locking | 🟡 | Every case listed in Report 2 now has a stated guard (§3.2, §5.4, §7.6). Missing: the single summary page the README promises, and the new races in **S2** and **S7**. |
| A12 | Deployment & infrastructure | ❌ | Inputs are collected (Mongo replica set, Redis AOF + eviction policy, LB settings for SSE, instance counts, Sentinel "in A12"), but there is no environment list, compose / container setup, network view, backups or CI/CD. |
| A13 | Visual ERD | ❌ | DATA_MODEL.md is still text only. More needed now: the model has 5 MySQL tables and 16 Mongo collections with cross-store string refs. |
| A14 | API contracts (OpenAPI) | 🟡 | FUNCTIONALITIES.md now lists every endpoint Report 2 found missing (offer, accept, cancel, rate, driver status actions, SSE, webhook, OTP split, settle), and §3 gives working paths. Still no OpenAPI spec, request/response shapes, error body format (409 vs 422 reasons are used in §3 but not defined), pagination, or admin endpoint list. |
| A15 | Observability | ❌ | Inputs are scattered (metrics lists in §4.6, §5.5, §6.6; `aggregateId` as correlation ID; DLQ and escalation alerts), but no logging format, tracing, dashboards, alert routing, or the production switch that disables the OTP log (ADR-0016). |
| A16 | Repo & code structure | ❌ | Not started. ADR-0001 adds a follow-up here: enforce module dependency rules with a lint rule or architecture test. |

---

## 2. Status of Report 2 findings

| # | Finding | Status | Notes |
|---|---|---|---|
| N1 | Failed attempts lose their invoice | ✅ | `invoice_payment_transaction` link table + `paidTransactionId`. |
| N2 | No timestamps on financial tables | ✅ | `createdAt`, `updatedAt`, `finalizedAt`, `paidAt`, `completedAt`; `payment_status_audit`. |
| N3 | "Start payment" undefined | ✅ | §3.4 / §4.5: session created by the consumer, link pushed by SSE, unpaid invoice blocks (FR-INV-4). |
| N4 | Webhook handling | ✅ | Signature, match by `transactionId`, amount check, out-of-order and late results (§7.3, §7.4). |
| N5 | Stale drivers in GEO | ✅ | `drivers:lastseen` + 60 s filter + cleanup job. See **S3** for a side effect. |
| N6 | Busy filter vs NFR-1 | ✅ | `drivers:busy` set, all in Redis. |
| N7 | VAT not defined | ❌ | Still open, and now explicitly deferred: §7.2 says "`grandTotal = fee` (+ VAT rule, N7)". No formula, no rule for Cancellation invoices, no `vatRate` snapshot on the invoice; C4 does not check `vat`. Must be fixed before the Invoice consumer is built. |
| N8 | `userId` meaning | 🟡 | Events, `Invoice.userId`, SSE and the token use **Users IDs** (§4.3). But Driver's Redis keys and `findNearbyDrivers` use **driver profile IDs**, and C6 uses profile IDs too. See **M3**. |
| N9 | Missing indexes | 🟡 | Added: partial unique `(passenger) where active`, `RideStatusAudit (toStatus, createdAt)`, outbox indexes, `ReconciliationIssue`, `processed_event` and link PKs, `Promotion.code` unique. Still missing: unique `(mobileCountry, mobile)` on Users (FR-IDN-2); unique `Admin.username`; **unique `(rideId, type)` on Invoice**, which §3–§5 rely on for NFR-9 but DATA_MODEL does not declare; `Invoice (userId, status)` for `hasUnpaidInvoices`; `Invoice (createdAt)` for reports and C5; `PaymentTransaction (status, sessionExpiresAt)` for the payment job; `RideOffer` TTL on `expiresAt` and `(ride)`; `Ride (driver, …)` / `(passenger, …)` for history lists. Add an "Indexes & constraints" section. |
| N10 | Ride timestamps | ❌ | Ride still has no `createdAt` / `updatedAt`; FR-ADM-4 filters by date. State the source (ObjectID time or audit) or add the fields. |
| N11 | Driver state while offering | ✅ | Offline with open offers → accept fails at `reserve`; drivers coming online do not get Pending rides (§3.1, §3.2, FR-RID-4). |
| N12 | Empty search | ✅ | Ride stays Pending, `ride.no_drivers` SSE (FR-RID-4). |
| N13 | Driver rating not kept | ❌ | No aggregate on DriverProfile and no statement that it is computed on read. |

### Minor / editorial from Report 2
| Item | Status |
|---|---|
| Invoice Draft comment ("before arrived") | ✅ Fixed. |
| `Refunded` status with no source | ✅ FR-INV-13 and §7.3 define it. |
| FUNCTIONALITIES typos ("Nesrest", "Paid invoice online") | ✅ Fixed. |
| `distanceMile`: who computes it | ✅ `MapsGateway.routeDistanceMiles` at request time (§2.3, §3.1). |
| Ride `driver`, `acceptedPrice`, `extraWaitingMinute` not nullable | ❌ Still not marked. |
| SRS §4 rule numbering out of order | ❌ Worse now: DR-1 … 1c, 1i, 1j, 2, 1d … 1h, 2a, 2b, 3. Renumber. |
| TECH_STACK.md missing items | ❌ Still no TypeScript, ODM/ORM, SSE client library (`fetch-event-source`, §6.1), payment provider, SMS interface, versions. |

---

## 3. New findings in the current docs

### 3.1 Must fix (money path / correctness)
| # | Finding | Where | Suggested fix |
|---|---|---|---|
| M1 | **The unpaid-invoice block is eventually consistent.** FR-RID-9 says a passenger who cancels after assignment must pay the fee before the next ride, and FR-INV-4 says an unpaid online invoice blocks the next request. But both invoices are created **asynchronously** by `ride.cancelled` / `ride.completed`. Until Invoice has handled the event, `hasUnpaidInvoices` returns false, and the active-ride index no longer stops the passenger (`active = false` is set in the same transaction). The window is normally under 0.5 s, but up to ~5 min during retries, ~25 min until reconciliation, and unbounded if the event is in the DLQ. Also: if `ride.completed` is stuck and the invoice stays **Draft**, it is not clear whether `hasUnpaidInvoices` counts Draft. | FR-RID-2, FR-RID-9, FR-INV-4, §3.1, §4.5 | Close the gap or accept it on purpose. Recommended: (a) `hasUnpaidInvoices` counts **Draft and Pending**; (b) at request time Ride also looks at the passenger's own rides closed in the last ~30 min that should have produced a payable invoice (online `Completed`, or `Cancelled` by the passenger after assignment) and checks them with the existing `getInvoiceStates`; a missing invoice → 409 "invoice being prepared". If the gap is accepted instead, record it in an ADR. |
| M2 | **A user-started payment attempt can get stuck with no session.** In §3.5b the Pending transaction is committed first, then `createSession` is called. A crash (or gateway timeout) in between leaves a Pending transaction with no `gatewayReference` and no `paymentUrl`. The status check (§7.4) calls `getStatus(gatewayReference)` (null), and it is not stated when `sessionExpiresAt` is set; if it is set only after `createSession`, the job never picks the row up. The resume rule only covers "a session that has not expired", so the invoices stay locked and the passenger is blocked (FR-RID-2) with no way out. §4.5 step 2 repairs this only for the automatic first attempt of an online ride. | §3.5b, §7.4, §7.5, DATA_MODEL PaymentTransaction | Set `sessionExpiresAt` at insert. On a pay/settle request for the **same set** whose Pending transaction has no reference, call `createSession` again with `transactionId` as the idempotency key (same rule as §4.5 step 2). In the status check, query by client reference (`transactionId`) when `gatewayReference` is null, or move such rows to Expired. Mark `gatewayReference` nullable. |
| M3 | **Driver profile ID vs user ID on the ride-request path, and undeclared reads.** `findNearbyDrivers` returns **driver profile IDs** (Redis is keyed by them, DR-1c), but `pushToUser` needs **Users IDs** (§6). No declared interface maps one to the other. In the same way, the `ride.offer` SSE carries the driver's name, picture, car make/type/year, and `ride.assigned` carries the passenger's name and picture. That data is owned by Identity and Profile, but §2.3 has no Ride → Profile or Ride → Identity method for it. As written, Ride would either read data it does not own (breaking §2 rules) or add an unplanned lookup on the NFR-1 / NFR-2 path. | §2.1, §2.3, §3.1, §3.2, §6.5, DR-1c | Pick one: key Driver's Redis state by **Users ID** (simplest; also makes C6 and the token match), or add `Profile.getDriverCards(profileIds) → { profileId, userId, name, pictureUrl, car… }` and a passenger equivalent, cached, to §2.3 and the diagram. State the choice in DR-1c and close N8. |

### 3.2 Should fix
| # | Finding | Where | Suggested fix |
|---|---|---|---|
| S1 | **Passenger live tracking has no design.** SRS §5.1 promises "live ride tracking" in the Passenger App, but no requirement, endpoint or SSE event sends the driver's location to the passenger. Driver knows the location but not the passenger (Driver never calls Ride). | SRS §5.1, §3.3, §6.5 | Either drop it from §5.1 for v1, or add an FR and a design. For example, `reserve(driverId, passengerUserId)` stores the passenger in Redis, and a location update while busy pushes a throttled `ride.driver_location` to that passenger. |
| S2 | **Offer submission rules are thin.** §3.2 checks only that the ride is Pending and the price ≥ minimum. Not stated: the driver must be online and not busy; the driver should have been among those notified (or within range), since otherwise any driver can offer on any Pending ride by ID; and whether one driver may have several live offers on one ride (no unique key, and the client keys offers by `offerId`). | FR-DRV-5, §3.2, DATA_MODEL RideOffer | Add the guards. Add a unique `(ride, driver)` key on live offers (or "a new offer replaces the old one"). Record the notified driver set per ride (see S4) and check it. |
| S3 | **Stale-driver cleanup vs drivers on a ride.** A busy driver whose app is silent for 60 s (tunnel, app in background) is removed from `drivers:geo` and set `availableForRides = false`. The next location update then gets **409 "go online first" mid-ride**, and after the ride the driver is silently offline. | §3.3, §5.1 | Skip members of `drivers:busy` in the cleanup, or let a location update from a busy driver re-add them. State what the Driver App does on that 409. |
| S4 | **Notified drivers who did not offer never get `ride.closed`.** It goes only to drivers who **offered** (§3.2, §3.5a), because the notified set is not stored. The others keep seeing a request that is already accepted or cancelled, and their offers fail with 409. | §3.1, §3.2, §3.5a, §6.5 | Store the notified driver IDs per ride (Redis set with a 15-min TTL, owned by Ride) and send `ride.closed` to all of them. This also gives S2 its "was notified" check. |
| S5 | **Redis failure breaks the driver guard.** The only guard against a driver on two rides is `drivers:busy`. After a Redis restart with data loss (the AOF window, or a failover before Sentinel exists), the busy set is empty, and C6 repairs it only after **two** runs (15–30 min). Mongo has a unique active-ride index for passengers but none for drivers. | ADR-0004, §5.2 C6, DR-1j | Add a Mongo partial unique index on `(driver)` where `active = true` and `driver` exists. A double assignment then fails at commit even if Redis is wrong. Optionally rebuild `drivers:busy` from Mongo at worker start. |
| S6 | **Payment provider not chosen, but §7 depends on its features.** The design needs: a client reference on sessions, an idempotency key on `createSession`, a status query, session expiry, refunds, and refund webhooks. | TECH_STACK, §7.4, ADR-0015 | Pick the provider (or a short list), confirm each feature, and record it in TECH_STACK and an ADR. |
| S7 | **Maps failure on ride request.** `routeDistanceMiles` is a synchronous external call in §3.1, and it sets the minimum offer price. No timeout, retry or fallback is stated. | §3.1, §2.3 | Set a timeout and decide: fail the request (503) or fall back to straight-line distance × a factor. Cache by rounded coordinates if cost matters. |
| S8 | **Ownership checks are implicit.** Flows do not show that accept requires the caller to be the ride's passenger and the offer to belong to that ride, or that arrived/start/dropoff/complete require the assigned driver. NFR-6 states the rule only in general. | §3.2, §3.4, NFR-6 | Add these as conditions in the conditional updates (e.g. `where _id, status, driver = caller`) and name the pattern once in A9. |
| S9 | **OTP verify reveals whether a mobile has a code.** For an unknown mobile, verify always answers "400 request a new code", but for a registered one with a live code it answers "400 invalid code". That breaks the non-disclosure rule of FR-IDN-6. The request limit is per mobile only, so one client can still spray many numbers (SMS cost once a real provider exists). | §3.6, FR-IDN-6 | Return one message for "no code" and "wrong code". Add a per-IP (or per-client) limit on OTP requests and on login. |

### 3.3 Minor / editorial
- §5.1 still says a Pending transaction with no webhook "is a payment timeout (A10), not part of this section"; §7.4 now resolves it. Point to §7.4. §4.6 still lists "full ADR write-ups (A8)" as open.
- §7.3 sets `refundedAt`, but DATA_MODEL PaymentTransaction has no such field (only `completedAt`). Add it or use `completedAt`.
- DATA_MODEL `PaymentTransaction.gatewayReference` should be nullable (null until the session is created; see M2).
- §6.3 limits a user to 3 streams, but the count is per instance. With no stickiness, a user can hold 3 per instance. Count in Redis, or state that the limit is per instance.
- SRS §2.1 ASCII sketch is out of date: Redis also holds OTPs, SSE buffers and driver sets; Mongo also holds offers, audit and outbox.
- Architecture README header still says "Written against Report 2"; update it to Report 3 when the next iteration starts.

---

## 4. Recommended next iteration
In this order:

1. **Money-path fixes** (M1, M2, N7): close or accept the blocking gap, fix the stuck attempt, define VAT. These change the Invoice consumer and `hasUnpaidInvoices`, so do them before that code exists.
2. **Identity of drivers on the hot path** (M3, N8) together with **S1, S2, S4**: they all change Driver's Redis keys and the ride-request / offer flows in §3.1–§3.2.
3. **Data model pass** (N9 indexes, N10, N13, S5 index, nullables, `refundedAt`) and the **visual ERD** (A13).
4. **Auth & security** (A9, S8, S9).
5. **Jobs catalog and concurrency summary** (A10, A11), adding S3.
6. **OpenAPI** (A14), then **deployment** (A12, incl. Redis Sentinel for S5), **observability** (A15), **repo layout** (A16), and the payment provider ADR (S6).

After steps 1–3, the ride → invoice → payment path is ready to implement. Steps 4–6 can run alongside the first implementation work.
