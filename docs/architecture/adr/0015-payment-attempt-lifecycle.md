# ADR-0015: Payment Attempts: Paid Is Final, Late Payments Honoured, the Rest Refunded

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-05 (`0d6cb57`) |
| Related | [§7](../07-payment-state-machines.md), FR-INV-5, FR-INV-13, NFR-13 |

## Context
The payment provider reports results asynchronously and may retry, reorder or delay webhooks. Users may abandon a checkout, open two tabs, or pay an old link after a newer attempt succeeded. A driver may settle several invoices in one payment. Every attempt must stay traceable.

## Decision
- One **PaymentTransaction per attempt**, linked to its invoices through `invoice_payment_transaction`. An invoice is in at most one Pending attempt; asking again for the same invoices resumes that session.
- Sessions expire after **30 minutes**; a silent Pending attempt is resolved by asking the gateway (status check).
- A transaction succeeds or fails for **all** its invoices together. A **Paid invoice is final**.
- Money captured after an attempt was Rejected or Expired is **applied** if the invoices are still unpaid; otherwise (invoice already paid, or wrong amount) it is **refunded automatically** (Refunding → Refunded).
- Every transition is a locked conditional update plus a `payment_status_audit` row. Webhooks are matched by our `transactionId` and verified by signature.

## Alternatives Considered
| Option | Why not |
|---|---|
| A single `paymentTransaction` field on Invoice | Loses failed attempts; cannot express one payment for many invoices. |
| Reject late payments | The customer's money was taken; refusing it means a refund anyway, and leaves the invoice unpaid. |
| Partial application to some invoices of a settlement | Complex partial refunds for little benefit. |
| Let users cancel an open attempt | A payment in progress at the provider could be orphaned. |

## Consequences
- **Good:** no double charge stays unrefunded; full audit of every attempt; idempotent webhook handling.
- **Bad:** more statuses (Expired, Refunding) and a periodic payment job; an abandoned checkout locks the invoice for up to about 35 minutes; the gateway must support client references, status queries, session expiry and refunds.
