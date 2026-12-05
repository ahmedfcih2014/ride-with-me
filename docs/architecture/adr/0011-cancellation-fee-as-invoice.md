# ADR-0011: Cancellation Fee as a Cancellation Invoice

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-01 (`26fa7b2`, OI-4) |
| Related | FR-RID-9, FR-DRV-7, FR-INV-10, FR-INV-11, FR-INV-12, DR-2a |

## Context
A passenger or driver who cancels after a driver was assigned owes a fee from the ride type snapshot. The fee must be tracked until paid, and an unpaid passenger fee must block new ride requests.

## Decision
A cancellation after assignment creates an **Invoice** with `type = Cancellation`, status Pending, `paymentMethod = online`, no discount, owed by the cancelling user. It uses the same payment flow as ride invoices. A passenger's unpaid invoice blocks new requests; a driver's never blocks them, and drivers settle one, several or all in one payment.

## Alternatives Considered
| Option | Why not |
|---|---|
| A "pending fees" balance on the profile | A second money model outside MySQL, with its own payment and audit logic. |
| Add the fee to the user's next ride invoice | Couples unrelated rides; the fee might never be paid if there is no next ride. |

## Consequences
- **Good:** one financial model for every amount owed; full audit and reporting for free; the blocking rule is one query (`hasUnpaidInvoices`).
- **Bad:** invoices without a completed ride; settlement of many invoices in one payment needed the invoice ↔ transaction link table ([ADR-0015](0015-payment-attempt-lifecycle.md)).
