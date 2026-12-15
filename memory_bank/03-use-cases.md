# Use cases

```mermaid
flowchart LR
  F((Finance)) --> UC1[Run daily reconciliation]
  F --> UC2[Spot problem payments]
  I((Interviewer)) --> UC3[Grade fixes with Check]
  UC1 --> UC2
```

| # | Use case | Actor | Trigger |
|---|---|---|---|
| UC1 | Run reconciliation | Finance | `java Reconcile.java` |
| UC2 | Read report, act on non-`matched` | Finance | output |
| UC3 | Verify fixes | Interviewer | `java check/Check.java` |

## Result rules (per payment)

```mermaid
flowchart TD
  A{In ledger?} -- no --> NIL[not_in_ledger]
  A -- yes --> B{Any bank CREDIT?}
  B -- no --> MAB[missing_at_bank]
  B -- yes --> C{Has RETURN line?}
  C -- yes --> RET[returned]
  C -- no --> D{ledger $ x100 == settled cents?}
  D -- yes --> M[matched]
  D -- no --> AM[amount_mismatch]
```

- Settled cents = sum of CREDIT lines, **each `trace_id` counted once**.
- Different `trace_id`s for one payment = partial settlements → **all count**.

## Expected report for today's data

| Payment | Result | Why |
|---|---|---|
| P-1001…1003, 1005, 1006, 1008 | matched | |
| P-1004 | returned | T-5011 RETURN |
| P-1007 | matched | T-5007 sent twice → dedupe |
| P-1009 | missing_at_bank | no bank line |
| P-1010 | not_in_ledger | bank only |
