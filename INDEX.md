<!-- lp:generated:start -->
# Workflows (public packs): pack index

Space `workflows-public` · category agents-ai · visibility public-approved · owner waleed

## workflows

### bank-csv-stripe-pnl 1.0.0

Reconcile a bank CSV against Stripe payouts and produce a P&L report PDF

Goal: Reconcile a bank CSV against Stripe payouts and produce a P&L report PDF.

- path: `bank-csv-stripe-pnl/`
- keys: none
- tools: python3
- tested with: claude-opus-4
- checks: L2 test-verified · 2/2 via lp-workflow · reliability 6/6
- workflow steps: accounting-public/bank-reconciliation@1.0.0 → accounting-public/financial-statements@1.0.0 → documents-public/report@1.0.0
<!-- lp:generated:end -->
