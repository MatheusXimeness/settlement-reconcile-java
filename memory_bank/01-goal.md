# Goal

**Daily ACH reconciliation**: check that every payment in our ledger matches the money the bank actually moved.

- **Ledger** (`data/ledger.csv`) — what *we* think we paid. Amounts in **dollars**.
- **Bank settlement** (`data/bank_settlement.csv`) — what the bank says moved. Amounts in **cents**, one line per `trace_id`, type `CREDIT` or `RETURN`.
- **Output** — one line per payment: `matched` · `amount_mismatch` · `returned` · `missing_at_bank` · `not_in_ledger`.

Users: the **finance team**, every morning.

Context: timed (8 min) exercise — fix 3 bugs in `Reconcile.java`; `check/` and `data/` are read‑only. Status: all 3 fixed on `fix/reconcile-bugs` (3/3 in `Check`).
