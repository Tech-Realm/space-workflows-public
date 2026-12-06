# Evidence: bank-csv-stripe-pnl

Recorded by `lp pack check` in the TechRealm sandbox (lp 1.0.7). Re-run it yourself: `logicpacks pack check bank-csv-stripe-pnl`.

## Checks

```yaml
checks:
  - name: report-pdf
    run: "test -s ../../documents-public/report/outcome/out/report.pdf && echo ok"
    expect_regex: "ok"
  - name: result
    run: "echo \"RESULT pdf=$(cd ../../documents-public/report/outcome/out && pwd)/report.pdf net_income=$(cd ../../accounting-public/financial-statements && python3 code/statements.py ${LP_IN_TRIAL_BALANCE_CSV:-outcome/fixtures/tb.csv} | awk '/^net_income/{print $2}')\""
    expect_regex: "RESULT pdf=/.+report\\.pdf net_income=-?[0-9.]+"
```

## Version 1.0.0: 6 of 6 recorded runs passed

| when | route | inputs | env | result | secs |
|---|---|---|---|---|---|
| 2026-12-04T10:30:08 | lp-workflow | default | darwin-a8f040c2 | PASS | 0.01 |
| 2026-12-04T10:35:53 | lp-workflow | default | darwin-a8f040c2 | PASS | 0.01 |
| 2026-12-04T10:35:53 | lp-workflow | default | darwin-a8f040c2 | PASS | 0.01 |
| 2026-12-04T18:15:10 | lp-workflow | default | darwin-a8f040c2 | PASS | 0.19 |
| 2026-12-04T18:15:10 | lp-workflow | default | darwin-a8f040c2 | PASS | 0.18 |
| 2026-12-04T18:15:11 | lp-workflow | default | darwin-a8f040c2 | PASS | 0.67 |

