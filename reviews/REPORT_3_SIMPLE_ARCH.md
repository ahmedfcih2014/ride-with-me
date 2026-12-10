# Review Report 3 — Review of the Simple v1 Architecture

| Item | Value |
|---|---|
| Date | 2026-12-05 |
| Scope | [SRS.md](../docs/SRS.md), [DATA_MODEL.md](../docs/DATA_MODEL.md), [FUNCTIONALITIES.md](../docs/FUNCTIONALITIES.md), [TECH_STACK.md](../docs/TECH_STACK.md), [ARCHITECTURE.md](../docs/ARCHITECTURE.md) at commit `22d9b7a` (branch `feat/simple-arch`) |
| Replaces | [REPORT_2.md](REPORT_2.md). This report is self-contained. |
| Yardstick | The project is **small**: one backend instance, one developer. Findings are judged against that. Anything that only matters at scale is left to `feat/fix-arch` and is **not** raised here. |

## Summary
Report 2 is answered. The new [ARCHITECTURE.md](../docs/ARCHITECTURE.md) replaces the message bus with in-process calls + an idempotent sweep, lets MongoDB unique indexes decide "driver busy", and specifies the payment path end to end. That is the right size for this project: of the 29 items in Report 2, **28 are closed** and 1 is left as optional (visual ERD).

The review found **3 must-fix gaps** (a ride that can get stuck forever, and a webhook rule that can drop a payment result), **5 should-fix** items and a few editorial ones. All of them are **one-to-three-line doc changes**; none needs a new component, job or store. Once they are fixed, implementation can start.

Legend: ✅ closed · 🟡 partly / optional · ❌ open

---

## 1. Status of Report 2

### 1.1 Architecture items
| # | Item | Status | Where / note |
|---|---|---|---|
| A1 | Container diagram | ✅ | ARCH §1.2 |
| A2 | Module diagram & ownership | ✅ | ARCH §2, §2.1 (no cycles; Invoice never calls Ride) |
| A3 | Sequence diagrams | ✅ | ARCH §5.1, §5.2. Cancel, driver online/offline and forget password are written as rules (§4, §5.3, §8.2), which is enough here. |
| A4 | Event catalog & delivery | ✅ | No bus. In-process calls after commit + sweep (ARCH §3, §5.3); SSE event table (§7). |
| A5 | Mongo ↔ MySQL consistency | ✅ | Idempotent calls on unique `(rideId, type)` + sweep. See B6 for the 24 h window. |
| A6 | SSE scaling | ✅ | Out of scope by design (one instance); reconnect = reload over REST (§7). |
| A7 | Invoice & transaction state machines | ✅ | ARCH §6.1, §6.2 |
| A8 | ADRs | ✅ | "Key Decisions" table (§3) — the right weight for this project. |
| A9 | Auth & security | ✅ | ARCH §8 (JWT, guards, block within 60 s, OTP limits, reset token, webhook signature). |
| A10 | Timers & jobs | ✅ | `expiresAt > now` on accept, waiting minutes from audit, lazy payment expiry, one sweep. |
| A11 | Concurrency | ✅ | Conditional updates + partial unique indexes (§5.1). See B4 and B5 for two small leftovers. |
| A12 | Deployment | ✅ | ARCH §10 |
| A13 | Visual ERD | 🟡 | Still text only. Optional: one Mermaid `erDiagram` in DATA_MODEL.md would do. |
| A14 | API contracts | ✅ | Endpoint list (§9) + Swagger from DTOs. |
| A15 | Observability | ✅ | ARCH §10 (pino, request ID, warn/error list, health). |
| A16 | Repo layout | ✅ | ARCH §10 (pnpm workspace, `packages/shared`). |

### 1.2 Findings N1–N13 and editorial
All closed: join table (N1), timestamps (N2), checkout session + SSE link (N3), webhook rules (N4), last-seen + lazy cleanup (N5), busy check by indexed Mongo query (N6), VAT formula and snapshot (N7), profile ID everywhere (N8), indexes section (N9), ride timestamps (N10), offline withdraws offers (N11), `ride.no_drivers` (N12), rating computed on read (N13). Editorial items from Report 2 are fixed.

---

## 2. New findings

### 2.1 Must fix
| # | Finding | Where | Suggested fix |
|---|---|---|---|
| B1 | **A ride can be stuck in `Created` forever.** The request inserts the ride as `Created` (`active = true`), then searches drivers, then moves it to `Pending` in a second write. If Redis or the process fails in between, the ride stays `Created`. The passenger cannot cancel it (cancel is allowed only from `Pending`, `WaitingDriver`, `DriverArrived`) and cannot request a new one (unique active ride per passenger). They are locked out for good. The SRS state machine does allow `Created → Cancelled`, so the docs also disagree. | ARCH §5.1, §5.3 line 237; SRS §3.4.1 | Simplest: allow the passenger to cancel from `Created` too (free, like `Pending`). Alternatively, search drivers **before** the insert and write the ride directly as `Pending` with both audit records in one transaction. |
| B2 | **A ride can be stuck after pickup forever.** From `Ongoing` or `Arrived` nobody can cancel, and only the driver can move it on. If the driver loses their phone, is blocked by an admin (the guard then rejects their calls), or just leaves, the ride never closes and the passenger can never request another ride. There is no admin action on rides (FR-ADM-4 is view only), and `RideStatusAudit.actor` has no `Admin` value. | ARCH §5.3; SRS FR-ADM-4; DATA_MODEL `RideStatusAudit` | Add one admin action: `POST /admin/rides/:id/close` (Manager, Content) that **cancels** an active ride from any status, with no fee, `actor = Admin` + `actorId`. If the ride was `Ongoing`/`Arrived` and a Draft invoice exists, the Draft is left for the admin to finalize or void manually — or simply say "a Draft invoice of a force-closed ride is deleted". Pick one and write it down. |
| B3 | **"Always answer 200" can drop a payment result.** The webhook answers `200` for any valid signature, so if MySQL is down or the handler throws, the provider stops retrying and the success is lost. For a passenger the lazy resolution (§6.3 step 2) recovers it only after the session window and only if they pay again; for a driver who never settles again, the captured money is never applied. | ARCH §6.4 step 3, line 304 | Answer `200` only after the MySQL transaction commits (or for a no-op / duplicate). On any internal error answer `500`, so the provider retries. One sentence. |

### 2.2 Should fix
| # | Finding | Where | Suggested fix |
|---|---|---|---|
| B4 | **Offers from drivers who are busy or offline stay visible.** A driver notified on rides X and Y can offer on both. When Y's passenger accepts, the offer on X is still shown to X's passenger for up to 15 min, and accepting it only returns `409`. The same happens when a driver offers after going offline (offer submit does not check online). | ARCH §5.1, §4 | (1) Offer submit requires the driver to be in `drivers:lastseen` and to have no active ride. (2) Inside the accept transaction, delete the driver's other open offers (`expiresAt` exists) and push `ride.offer_withdrawn {rideId, offerId}` to those passengers. |
| B5 | **Double-click on "pay" can open two checkout sessions.** §6.3 step 2 treats a Pending transaction with "no session ever created" as abandoned **at once**. A second request that arrives while the first is still inside `createSession` (step 4) marks it `Rejected` and opens a second session, so the user may pay twice (the refund path then repairs it, but it is avoidable). | ARCH §6.3 line 289 | Treat "no session" as abandoned only when the transaction is older than the gateway call timeout (e.g. 60 s); before that, answer `409 PAYMENT_STARTING` and let the app retry. |
| B6 | **The sweep only looks back 24 hours.** If MySQL is down longer than that, or the process is down over a weekend, closed rides fall out of the window and never get an invoice. The sweep also re-calls Invoice for **every** ride closed in the last 24 h, every 5 min. | ARCH §5.3 line 243 | Add `Ride.invoiceSynced: Boolean` (false on close, true after the Invoice call succeeds). The sweep picks `closedAt != null AND invoiceSynced = false` (index on it). No window, and it only touches rides that need it. |
| B7 | **No bootstrap data.** Admin CRUD needs a Manager, but nothing creates the first one. Registration needs the `passenger`/`driver` ProfileTypes and a default ProfileLevel, but they are ordinary editable lookups. An admin can delete or rename them and break registration (FR-ADM-1). | DATA_MODEL ProfileType / ProfileLevel; ARCH §10 | (1) A seed script (run by `mongo-init` or on first start) creates the first Manager from env vars, the two ProfileTypes and a default ProfileLevel. (2) Make ProfileType a fixed enum (remove it from admin CRUD) or mark seeded rows as non-deletable. (3) Lookups referenced by rides/profiles are soft-deleted (`isActive = false`), not removed. |
| B8 | **Money precision in MongoDB is not defined.** `lat/lng` are Strings so no precision is lost, but `milePrice`, `acceptedPrice`, `RideOffer.price`, fees and `cappedDiscount` are plain `Number` (a double). `milePrice × distanceMile` can give `12.3450000001`, so an offer of `12.35` may be rejected or accepted inconsistently, and `discount` has no rounding rule. | DATA_MODEL RideType, Ride, RideOffer, Promotion; ARCH §6.1 | One rule: all money is rounded to 2 decimals at the boundary (`minOffer = ceil2(milePrice × distanceMile)`, offers must have ≤ 2 decimals, `discount = round2(...)`). Store as `Number` with this rule, or as `Decimal128`; state which. |

### 2.3 Minor / editorial
- **Driver needs the cash amount.** On a cash ride the driver collects `grandTotal`, but only the passenger gets `ride.completed`. Return `grandTotal` in the `POST /rides/:id/complete` response (computed from the ride, so it works even if `finalize` failed).
- **Blocked driver keeps being notified** for up to 60 s. `block` of a driver should also `ZREM` them from `drivers:geo` / `drivers:lastseen`.
- **Refund failures are only in the log.** Add a filter in the admin report: `Rejected` with `capturedAmount` set and `refundedAt` null = "refund owed". No schema change.
- **Register writes two documents** (User + profile). Say they are written in one Mongo transaction, and that `mobile` is normalised (digits only, no leading 0) before the unique check.
- **Passenger fee when the driver vanishes.** A passenger who cancels in `WaitingDriver` pays the fee even if the driver has been silent for minutes. Optional rule: no fee if the driver was not seen in the last 60 s.
- **NFR-4** lists only register/login/forget-password as public; add the payment webhook, `GET /health` and admin login.
- **A13**: optional Mermaid `erDiagram` in DATA_MODEL.md.

---

## 3. Next step
1. Apply B1–B3 (must) and B4–B8 (should) as small edits to ARCHITECTURE.md / DATA_MODEL.md / SRS.md.
2. Then start implementation. Nothing above changes the module boundaries, so the skeleton can start in parallel with step 1:
   1. pnpm workspace, `docker-compose.yml` (Mongo replica set, MySQL, Redis), NestJS app with config, pino, health.
   2. Account + Lookup (with seed, B7) + auth guards.
   3. Driver availability + ride request → offer → accept (with its concurrency tests).
   4. Ride lifecycle + Invoice (draft / finalize / cancellation) + sweep.
   5. Payments with the fake gateway, then the webhook.
   6. SSE, then the three React apps, then Admin.

---

## 4. Resolution (2026-12-09)
All suggested fixes were reviewed and accepted, and are applied in the docs. Where the report offered a choice, the decision is noted.

| # | Status | Applied in | Decision |
|---|---|---|---|
| B1 | ✅ | ARCH §5.3; SRS FR-RID-9 | The passenger may cancel from `Created`, for free. |
| B2 | ✅ | ARCH §5.3, §6.1, §9; SRS FR-ADM-10, §3.4.1; DATA_MODEL `Ride.cancelledBy`, `RideStatusAudit.actor` | `POST /admin/rides/:id/close`, with no fee. **The Draft invoice of a force-closed ride is deleted** (`Invoice.deleteDraft`, repeated by the sweep). |
| B3 | ✅ | ARCH §6.4; SRS FR-INV-14 | `200` only after commit or for a no-op; `500` on internal error. |
| B4 | ✅ | ARCH §4, §5.1, §7; SRS FR-DRV-5 | Offer requires online + not busy; accept and offline withdraw the driver's open offers (`ride.offer_withdrawn`). |
| B5 | ✅ | ARCH §6.3 | `409 PAYMENT_STARTING` under 60 s; `createSession` timeout 30 s. |
| B6 | ✅ | ARCH §5.2, §5.3; DATA_MODEL `Ride.invoiceSynced` + partial index | No time window. |
| B7 | ✅ | ARCH §10; DATA_MODEL; SRS FR-ADM-1, FR-ADM-6 | Startup seed (first Manager from env, default ProfileLevel). **ProfileType is a fixed enum.** Lookups are soft-deleted. |
| B8 | ✅ | ARCH §6.1; DATA_MODEL; SRS DR-14 | **`Number` + one rounding rule** (`round2` / `ceil2` in integer cents), not `Decimal128`. |
| Minor | ✅ | ARCH §5.2, §5.3, §8, §9; SRS NFR-4, FR-ADM-3, FR-ADM-5, FR-IDN-1/2 | `grandTotal` in the complete response; block removes driver from GEO; "refund owed" report filter; register in one transaction + mobile normalisation; no fee for a vanished driver; NFR-4 public endpoints. |
| A13 | ✅ | DATA_MODEL | Mermaid `erDiagram` added. |

Implementation can start (§3 step 2).
