# Architecture

**Style:** single-file batch script (procedural pipeline). Java 17, no build tool, no deps.
`Load → Aggregate → Compare → Print`, with pure static functions.

```mermaid
flowchart LR
  L[(ledger.csv<br/>dollars)] --> LD[load]
  B[(bank_settlement.csv<br/>cents)] --> LD2[load]
  LD2 --> S[settledCents<br/>sum CREDIT per payment]
  LD --> R[reconcile]
  S --> R
  LD2 --> R
  R --> O[/stdout<br/>payment_id  result/]
```

## Components

| Unit | Role |
|---|---|
| `load(name)` | CSV → `List<Map<col,value>>` (naive `split(",")`) |
| `settledCents(bank)` | `{payment_id → cents}` from CREDIT lines, each `trace_id` once |
| `reconcile(ledger, bank)` | `{payment_id → result}` (sorted `TreeMap`); RETURN check first, amounts compared in cents |
| `main` | wires it and prints |
| `check/Check.java` | grader: compiles `Reconcile.java`, calls the 2 methods via reflection |

```mermaid
flowchart LR
  C[Check.java] -- javac in-memory --> RJ[Reconcile.class]
  C -- reflection --> SC[settledCents]
  C -- reflection --> RC[reconcile]
  C --> OUT[/3 fix checks + today's report yes/no/]
```

⚠️ Contract: `Check` needs `static settledCents(List)` and `static reconcile(List, List)` signatures to stay as-is.
