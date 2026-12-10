# Review Report 4 — Re-review of the Simple v1 Architecture

| Item | Value |
|---|---|
| Date | 2026-12-09 |
| Scope | [SRS.md](../docs/SRS.md), [DATA_MODEL.md](../docs/DATA_MODEL.md), [FUNCTIONALITIES.md](../docs/FUNCTIONALITIES.md), [TECH_STACK.md](../docs/TECH_STACK.md), [ARCHITECTURE.md](../docs/ARCHITECTURE.md) at commit `ef4407a` (branch `feat/simple-arch`) |
| Follows | [REPORT_3_SIMPLE_ARCH.md](REPORT_3_SIMPLE_ARCH.md) |
| Yardstick | Same as Report 3: **small** project, one backend instance, one developer. Scale concerns stay on `feat/fix-arch`. |

## Summary
Every Report 3 fix is in the docs, and the docs agree with each other: **B1–B8, the minor items and A13 are closed**.

The re-review found **no must-fix items**. It found **4 should-fix items** and a few minor ones. Two of the should-fix items come from the new fixes themselves: the force-close Draft deletion (B2) and the payment-retry rules (B5). Each one is a one-to-three-line doc change. None needs a new component or job.

**Implementation can start now** (Report 3 §3 step 2). The items below can be fixed in the docs alongside it, because none of them changes the module boundaries.

Legend: ✅ closed · 🟡 partly · ❌ open

---

## 1. Status of Report 3

| # | Status | Verified in |
|---|---|---|
| B1 Ride stuck in `Created` | ✅ | ARCH §5.3; SRS FR-RID-9, §3.4.1 diagram; FUNCTIONALITIES |
| B2 Ride stuck after pickup | ✅ | ARCH §2.1, §5.3, §6.1, §9; SRS FR-ADM-10, FR-RID-14, OI-11; DATA_MODEL `Ride.cancelledBy`, `RideStatusAudit.actor/actorId` |
| B3 Webhook `200` drops a result | ✅ | ARCH §6.4 step 3, §10 logging; SRS FR-INV-14 |
| B4 Stale offers | ✅ | ARCH §4 offline, §5.1 offer/accept, §7 `ride.offer_withdrawn`; SRS FR-DRV-5; DATA_MODEL index (`driver`, `expiresAt`) |
| B5 Double click opens two sessions | ✅ | ARCH §6.3 step 2 (60 s) and step 4 (30 s timeout). See C2 for a case left out. |
| B6 Sweep window | ✅ | ARCH §5.2, §5.3; DATA_MODEL `Ride.invoiceSynced` + partial index; SRS DR-16 |
| B7 Bootstrap data | ✅ | ARCH §10 seed; DATA_MODEL ProfileType enum, `isDefault` unique index, soft delete; SRS FR-ADM-1, FR-ADM-6, DR-15 |
| B8 Money precision | ✅ | ARCH §6.1 money rule; DATA_MODEL; SRS DR-14 (see the DR-2 editorial item) |
| Minor items | ✅ | `grandTotal` in complete (§5.2), block removes from GEO (§2.1, §4), refund owed filter (§9), register transaction + mobile normalisation (§8.1), vanished driver (§5.3), NFR-4 |
| A13 ERD | ✅ | DATA_MODEL Mermaid `erDiagram` |

---

## 2. New findings

### 2.1 Must fix
None.

### 2.2 Should fix
| # | Finding | Where | Suggested fix |
|---|---|---|---|
| C1 | **A late `createDraft` can lock a passenger out for good.** `createDraft` runs after the `Ongoing` commit. If an admin force-closes the ride while that call is still in flight, `deleteDraft` finds nothing (no-op, `invoiceSynced = true`), and then the Draft is inserted. `hasUnpaidInvoices` counts `Draft`, a Draft cannot be paid, and no admin action removes invoices. The passenger can never request again. The window is narrow, but the result is the same permanent lockout that B1/B2 fixed. | ARCH §2.1 (`hasUnpaidInvoices` counts Draft), §5.3 force close, §6.1 | **Void instead of delete.** `deleteDraft(rideId)` → `voidDraft(rideId)`. It **upserts** the `(rideId, Ride)` row to a new status `Void` (inserting it if missing). A later `createDraft` then hits the unique `(rideId, type)` key and becomes a no-op. `Void` is not counted as unpaid and is final. Changes needed: the `Invoice.status` enum, the §6.1 state diagram (`Draft → Void`, `[*] → Void`), SRS FR-ADM-10. |
| C2 | **A payment retry inside the 5-minute grace is not defined.** §6.3 step 2 handles "session still open", "no session < 60 s", and "window passed (`sessionExpiresAt` + 5 min)". It does not cover a session that has **expired but is still within the 5 min**. A passenger who comes back at minute 32 hits a case with no rule. | ARCH §6.3 step 2 | Pick one rule and write it down. **Recommended:** drop the grace and resolve as soon as `sessionExpiresAt` has passed. `getStatus` is authoritative once the session is expired, and a late webhook is already handled (`Rejected → Paid` or refund). Alternative: answer `409 PAYMENT_PENDING` during the grace. |
| C3 | **A deleted or demoted admin keeps their rights for 24 h.** The admin JWT carries `role`, and only the app guard checks the database (`isActive`, 60 s cache). The admin guard trusts the token, so a removed Manager can still manage admins until the token expires. Also, nothing stops someone from deleting or demoting the **last Manager**. The seed then does nothing, because "an admin exists". | ARCH §8.1; SRS FR-ADM-6, FR-ADM-7 | (1) `AdminAuthGuard` loads the admin through the same 60 s cache (evicted on update/delete) and checks the **stored** role. A missing admin gets `401`. (2) The last Manager cannot be deleted or demoted (`409`). |
| C4 | **No way out for a driver when the passenger does not show up.** In `DriverArrived` the driver can only wait, with no limit, or cancel and pay `cancellationDriverFees`. This mirrors the vanished-driver case that Report 3 fixed for passengers. | ARCH §5.3 cancel; SRS FR-DRV-7 | One rule: a driver who cancels in `DriverArrived` after `waitingMinutesIncluded` has passed (from the `DriverArrived` audit time) pays **no fee** (`invoiceSynced = true`). Optional: charge the passenger `cancellationPassengerFees` instead (`createCancellation` for the passenger). This is a product choice; write down which one. |

### 2.3 Minor / editorial
- **Inactive lookups on new writes.** Soft delete is defined, but nothing says that new writes reject inactive entries. State once that a ride request with an inactive RideType, a register with an inactive Country, and a driver profile with an inactive CarMake or CarType all get `422`. Existing references are kept.
- **Request racing a cancel from `Created`.** Now that `Created` can be cancelled (B1), say in §5.1 that `Created → Pending` is conditional. If it does not match (the passenger cancelled), notify no driver and answer `409`.
- **Duplicate success webhook after a failed refund.** A repeated `success` for a `Rejected` (`captured_not_applicable`) transaction runs the refund branch again. That is fine as a retry, but pass `transactionId` as the refund **idempotency key** so it can never refund twice.
- **`payment.refunded` push.** §6.4 reads as if it is pushed even when the refund fails. Push it only on success.
- **Clearing "refund owed".** After the accountant refunds by hand at the provider, the row stays "refund owed" forever. Add `POST /admin/payments/:id/mark-refunded` (Accountant, Manager), which sets `Refunded` and `refundedAt`.
- **SRS DR-2** still says `≥ milePrice × distanceMile`. Align it with `minOffer = ceil2(...)` (DR-14, FR-DRV-5).

---

## 3. Next step
1. **Start implementation now** with the order in Report 3 §3 step 2 (workspace + compose → Account/Lookup/seed/guards → driver availability + request/offer/accept → lifecycle + Invoice + sweep → payments + webhook → SSE + apps + Admin).
2. Apply C1–C4 and the minor items to the docs before the matching implementation step:
   - C3 before step 2 (Account + guards).
   - C4 before step 4 (cancel rules).
   - C1 before step 4 (Invoice + force close).
   - C2 before step 5 (payments).

---

## 4. Resolution (2026-12-10)
All findings are applied in the docs and were re-checked against them. Where the report offered a choice, the decision is noted.

| # | Status | Applied in | Decision |
|---|---|---|---|
| C1 | ✅ | ARCH §2.1, §5.3, §6.1; SRS FR-ADM-10, DR-11; DATA_MODEL `Invoice.status` | `voidDraft` upserts a final `Void` row; `Void` is never unpaid and excluded from report totals. |
| C2 | ✅ | ARCH §6.3 step 2 | **No grace period**: resolve with `getStatus` as soon as `sessionExpiresAt` has passed. |
| C3 | ✅ | ARCH §3, §8.1; SRS FR-ADM-6, FR-ADM-7 | Admin guard checks the stored role through the 60 s cache (evicted on change); `409 LAST_MANAGER` behind an in-process lock. |
| C4 | ✅ | ARCH §5.3; SRS FR-DRV-7, FR-INV-10; DATA_MODEL `Ride.cancellationFeePayer` | **The passenger pays** `cancellationPassengerFees` on a no-show; the driver pays nothing. `noShowCancelAt` in `GET /rides/active`. |
| Minor | ✅ | ARCH §2, §5.1, §6.2, §6.4, §7, §9; SRS FR-RID-1, FR-ADM-1, FR-ADM-5, FR-INV-13, DR-2, DR-15; DATA_MODEL | Inactive lookups `422`; conditional `Created → Pending`; refund idempotency key; `payment.refunded` only on success; `mark-refunded`; DR-2 aligned. |

The simple v1 architecture is settled.
