# 7. Invoice and Payment Transaction State Machines

[Architecture index](README.md) · Previous: [6. Real-Time Delivery (SSE)](06-realtime-sse.md)

Statuses, transitions, guards and who triggers each one (Report 2 A7). Both machines live in MySQL and are owned by Invoice; every transition below is one MySQL transaction (FR-INV-9).

Recorded in [ADR-0015](adr/0015-payment-attempt-lifecycle.md); the cancellation fee model in [ADR-0011](adr/0011-cancellation-fee-as-invoice.md).

## 7.1 Rules for Every Transition

- **Conditional update:** `UPDATE ... SET status = :to WHERE id = :id AND status = :from` after `SELECT ... FOR UPDATE`. Zero rows changed means another request already moved it: the caller treats it as a duplicate (webhooks, events) or returns 409 (user requests).
- **Audit:** every status change of an invoice or a transaction inserts a `payment_status_audit` row (entity, from, to, reason, time) in the same MySQL transaction (NFR-13).
- **Links:** an invoice ↔ transaction link is a row in `invoice_payment_transaction`; one row per attempt, so failed and expired attempts stay traceable. `Invoice.paidTransactionId` points only to the transaction that paid it.
- **No partial outcome:** a transaction succeeds or fails for **all** of its invoices together (FR-INV-11).
- **External calls** (create session, refund, status query) happen **outside** MySQL transactions: the row is committed first, then the gateway is called, then the result is saved.

## 7.2 Invoice

```mermaid
stateDiagram-v2
    [*] --> Draft: ride.started (type Ride)
    [*] --> Pending: ride.cancelled with driver (type Cancellation)
    Draft --> Paid: ride.completed, cash
    Draft --> Pending: ride.completed, online
    Pending --> Paid: linked transaction succeeds
    Paid --> [*]
```

| From | Trigger | Guard | To | Side effects |
|---|---|---|---|---|
| — | `ride.started` ([§4.5](04-event-catalog.md#45-consumer-rules-invoice)) | No invoice `(rideId, Ride)` yet | Draft | Values from the event; not payable, not shown as owed. |
| — | `ride.cancelled`, `driverAssigned = true` ([§4.5](04-event-catalog.md#45-consumer-rules-invoice)) | No invoice `(rideId, Cancellation)` yet | Pending | `paymentMethod = online`, no discount, `grandTotal = fee` (+ VAT rule, N7). |
| Draft | `ride.completed`, `cash` | — | Paid | Totals computed and frozen (FR-INV-2); `paidAt`; no transaction (cash is collected by the driver). |
| Draft | `ride.completed`, `online` | — | Pending | Totals computed and frozen; first transaction created ([§7.3](#73-payment-transaction)). |
| Pending | A linked transaction moves to **Paid** ([§7.3](#73-payment-transaction)) | Invoice still Pending | Paid | `paidTransactionId`, `paidAt`. |

- **Paid is final.** No transition leaves it. Refunds ([§7.3](#73-payment-transaction)) apply only to money that never paid an invoice, so a Paid invoice never goes back to Pending.
- **Amounts are frozen** once an invoice leaves Draft; nothing changes `total`, `discount`, `vat` or `grandTotal` afterwards (reconciliation C4 only reports).
- **Rejected or expired attempts do not change the invoice**: it stays Pending and keeps blocking the passenger (FR-RID-2) until a later attempt succeeds.
- **"In payment"** is not a status: an invoice is locked when it is linked to a transaction in Pending. This is computed from the link table, so it can never drift from the transaction.

## 7.3 Payment Transaction

```mermaid
stateDiagram-v2
    [*] --> Pending: pay / settle / online ride completed
    Pending --> Paid: success, amount ok, all invoices Pending
    Pending --> Rejected: failure
    Pending --> Expired: session expired
    Pending --> Refunding: success, amount mismatch or an invoice already Paid
    Rejected --> Paid: late success, amount ok, all invoices Pending
    Expired --> Paid: late success, amount ok, all invoices Pending
    Rejected --> Refunding: late success, otherwise
    Expired --> Refunding: late success, otherwise
    Refunding --> Refunded: refund confirmed
    Paid --> [*]
    Refunded --> [*]
```

| Status | Meaning |
|---|---|
| Pending | Session created (or being created); the payer may still pay. Its invoices are locked. |
| Paid | Money captured and applied: all linked invoices are Paid. Final. |
| Rejected | The gateway reported a failed payment. No money captured. |
| Expired | The session ended with no payment (gateway expiry, or the status check in [§7.4](#74-webhook-and-status-check)). No money captured. |
| Refunding | Money was captured but could not be applied; a refund is requested and retried until confirmed. |
| Refunded | The refund is confirmed. Final. |

| From | Trigger | Guard | To | Side effects |
|---|---|---|---|---|
| — | Online ride completed ([§4.5](04-event-catalog.md#45-consumer-rules-invoice)), `POST /invoices/:id/pay`, `POST /invoices/settle` ([§3.5b](03-main-flows.md#35b-pay-one-invoice-passenger-or-settle-many-driver)) | Every invoice: owned by the caller, Pending, not locked ([§7.5](#75-starting-a-new-attempt)) | Pending | Link rows; `amount = Σ grandTotal`; then `createSession` with `sessionExpiresAt = now + 30 min`; save `gatewayReference`, `paymentUrl`; SSE `payment.required`. |
| Pending | Webhook **success** | `capturedAmount = amount` and all linked invoices Pending | Paid | All invoices → Paid in the same MySQL transaction; SSE `payment.succeeded`. |
| Pending | Webhook **success** | Otherwise (amount mismatch, or an invoice already Paid) | Refunding | `capturedAmount`, `failureReason`; then `refund`; SSE `payment.refunded`. Invoices unchanged. |
| Pending | Webhook **failure** | — | Rejected | `failureReason`; SSE `payment.failed` (`reason = rejected`). |
| Pending | Webhook **session expired**, or status check after `sessionExpiresAt` + 5 min returns "not paid" ([§7.4](#74-webhook-and-status-check)) | — | Expired | SSE `payment.failed` (`reason = expired`). |
| Rejected, Expired | **Late** webhook success, or status check returns "paid" | Same as Pending → Paid | Paid | As Pending → Paid. The money was taken, so it is honoured if the invoices are still unpaid. |
| Rejected, Expired | Late success | Otherwise | Refunding | As Pending → Refunding. |
| Refunding | Refund confirmed (sync answer or webhook) | — | Refunded | `refundedAt`; SSE `payment.refunded` (`status = done`). |
| Refunding | Refund call fails | — | Refunding | `refundAttempts + 1`; retried by the payment job ([§7.4](#74-webhook-and-status-check)); after 5 attempts, alert (A15) and handle manually. |
| Paid, Refunded | Any webhook | — | (no change) | Duplicate or out-of-order delivery; ignored with 200. |
| Rejected, Expired | Failure or expiry webhook | — | (no change) | Ignored with 200. |

`Refunded` therefore has one source in v1: **money captured that cannot be applied** (double payment from an old session, a late success after a newer attempt paid, or a wrong amount). Customer-requested refunds are out of scope.

## 7.4 Webhook and Status Check

- **Finding the transaction:** `createSession` passes our `transactionId` as the gateway's client reference, and the webhook is matched on it (and checked against `gatewayReference` when saved). This still works if the process crashed before `gatewayReference` was stored.
- **Verify, then lock:** `PaymentGateway.verifyWebhook` checks the signature and returns a normalized result `{ kind: success | failure | expired | refund_succeeded | refund_failed, transactionId, gatewayReference, capturedAmount }`. An invalid signature gets 401 and changes nothing. Then the transaction row is locked and the tables above apply. The endpoint always answers 200 for a valid but no-op webhook, so the gateway stops retrying.
- **Status check for silent sessions:** a transaction still Pending 5 minutes after `sessionExpiresAt` is resolved with `PaymentGateway.getStatus(gatewayReference)`: paid → as a success webhook; failed / expired / unknown → Expired (and `expireSession` best-effort). A transaction in Refunding is retried with `refund`. Both run in the periodic payment job, whose schedule belongs to timers and jobs (A10).

New PaymentGateway methods: `getStatus(gatewayReference)`, `expireSession(gatewayReference)`, `refund(gatewayReference, amount)`, next to `createSession` and `verifyWebhook`.

## 7.5 Starting a New Attempt

| Request | Rule |
|---|---|
| Passenger pays one invoice (FR-INV-8) | If the invoice is locked by a Pending transaction **for exactly this invoice** whose session has not expired, return its `paymentUrl` again (resume, no new session). If locked by any other Pending transaction → 409. Otherwise create a new Pending transaction. |
| Driver settles one, several or all (FR-INV-11) | Same, for the set: an existing Pending transaction with **exactly the same set** is resumed; any overlap with a different Pending transaction → 409. `all` means every Pending, unlocked Cancellation invoice of the driver at that moment. |
| Online ride completes ([§4.5](04-event-catalog.md#45-consumer-rules-invoice)) | The first attempt is created automatically; later attempts are started by the passenger as above. |

Since a session lives at most 30 minutes (plus the 5-minute check), an abandoned checkout locks an invoice for at most about 35 minutes. A Pending transaction is never cancelled by the user; it ends only by webhook or the status check, so a payment already in progress at the gateway is never orphaned.

## 7.6 Concurrency Cases

| Race | Outcome |
|---|---|
| Two tabs pay the same invoice | Row lock on the invoice: the second request sees it locked and gets the same `paymentUrl` (resume) or 409. |
| A driver settles `all` while also paying one of those invoices | Both lock the invoice rows; whichever commits second sees the invoice locked by a different Pending transaction → 409. |
| Success webhook delivered twice | The second finds the transaction Paid → ignored. |
| Failure webhook, then success for the same session (out of order) | Rejected → Paid (late success, money honoured). |
| Old expired session paid after a new attempt paid the invoice | Old transaction: Expired → Refunding → Refunded. Invoice stays Paid once. |
| Webhook and status check at the same moment | Both lock the transaction row; the second sees the new status and does nothing. |

---

[Architecture index](README.md) · Previous: [6. Real-Time Delivery (SSE)](06-realtime-sse.md)
