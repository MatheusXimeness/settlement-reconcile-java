# Issues

## Fixed (branch `fix/reconcile-bugs`)

| # | Symptom | Root cause | Fix | Commit |
|---|---|---|---|---|
| 1 | Everything was `amount_mismatch` | Compared **dollars** (`double`) to **cents** (`long`) | Ledger dollars → cents exactly with `BigDecimal.movePointRight(2).longValueExact()` | `8186a92` |
| 2 | P-1004 not `returned` | `RETURN` lines were ignored | Collect payment_ids with a `RETURN` line; check them first in `reconcile` | `b41abb9` |
| 3 | P-1007 counted twice | No dedupe by `trace_id` | `Set<String> seen` in `settledCents`; skip a repeated `trace_id` | `4516d26` |

```mermaid
flowchart LR
  B[bank line] --> T{type}
  T -- RETURN --> RS[returned set]
  T -- CREDIT --> D{trace_id seen?}
  D -- yes --> X[skip]
  D -- no --> SUM[add cents to payment]
```

Result: `java check/Check.java` → **3/3**, today's report as finance expects: **yes**.

## Still open (out of scope)

- Naive CSV split: breaks on quoted values or commas inside a field.
- `status` column in the ledger is unused.
- An amount with more than 2 decimals throws (`longValueExact`) instead of being reported.
