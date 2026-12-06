# bank-csv-stripe-pnl

## Goal
Reconcile a bank CSV against Stripe payouts and produce a P&L report PDF.

## Steps
1. `accounting/bank-reconciliation` (reconcile)
2. `accounting/financial-statements` (pnl)
3. `documents/report` (report)
4. Final checks: report-pdf, result.

Run: `logicpacks workflow run workflows-public/bank-csv-stripe-pnl --with name=value ...`

## Edge cases
- Stripe payouts CSV maps to the ledger columns date, amount, ref (payout id). Sending the PDF is a separate approved step (lp notify / email-send).

## Don'ts
- Don't email financials without approval.
