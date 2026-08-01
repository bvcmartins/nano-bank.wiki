# Finance / NIM Engine

The finance engine turns **balances × rates into GL postings over time** — the bank's net
interest margin (NIM) machinery. It is a **Rust module inside the [[Core-API]]**
(`handlers/finance.rs` + `api/src/finance/`), *not* a separate service. Two
service-authenticated batch endpoints (meant to be cron-driven) plus two inline
recognitions.

> Note: a broader Python finance/reporting subsystem exists on feature branches but is
> **not on `main`** and is out of scope for this page.

---

## Architecture

```mermaid
flowchart TB
    subgraph cron[Cron / service caller]
        CR1["daily 02:00 → POST /finance/accrue {as_of}"]
        CR2["monthly 1st 03:00 → POST /finance/capitalise {period}"]
    end
    subgraph fin[finance engine · handlers/finance.rs + finance/]
        ACC[accrue: ACT/365 one day]
        CAP[capitalise: reclass + maintenance fee]
        IDEMP[(accrual_runs · capitalisation_runs<br/>idempotency guards)]
    end
    subgraph sub[Subledger]
        IA[(interest_accruals<br/>per-account rows)]
    end
    LP[[Ledger port → GL core]]
    subgraph inline[Inline recognition, in other handlers]
        IC[card capture → interchange]
        EF[interac send → e-transfer fee]
    end

    CR1 --> ACC --> IA
    CR2 --> CAP
    ACC --> IDEMP
    CAP --> IDEMP
    CAP --> IA
    ACC -->|aggregate GL| LP
    CAP -->|aggregate GL + balances| LP
    IC -->|Dr CashReserves / Cr InterchangeIncome| LP
    EF -->|Dr customer / Cr FeeIncome| LP
```

Every batch posts **one balanced GL document *before*** committing the local writes, so a
core failure rolls back cleanly (the same "commit together" rule as the rails).

---

## The two batches

### `POST /api/v1/finance/accrue` `{ "as_of": "YYYY-MM-DD" }`
One day's **ACT/365** interest on all eligible balances:
- **Deposits (expense):** Dr `InterestExpense` / Cr `AccruedInterestPayable`.
- **Credit cards (income):** Dr `AccruedInterestReceivable` / Cr `InterestIncome`.

Writes per-account rows to the `interest_accruals` subledger and posts the aggregate GL.
**Idempotent per date** via `accrual_runs`.

### `POST /api/v1/finance/capitalise` `{ "period": "YYYY-MM" }`
Reclasses the month's uncapitalised accruals **into customer balances** (deposit interest
credited, card interest owed) and charges the **monthly maintenance fee** (default $4,
waived at balance ≥ $3000). **Idempotent per period** via `capitalisation_runs`.

```mermaid
sequenceDiagram
    autonumber
    participant Cron
    participant F as finance engine
    participant IA as interest_accruals
    participant GL as Ledger port → core
    participant ACC as accounts
    Cron->>F: POST /finance/accrue {as_of}
    F->>F: guard accrual_runs (skip if already run)
    F->>IA: per-account ACT/365 rows
    F->>GL: aggregate Dr/Cr document (before commit)
    Note over Cron,ACC: monthly ────────────────
    Cron->>F: POST /finance/capitalise {period}
    F->>F: guard capitalisation_runs
    F->>IA: read uncapitalised accruals
    F->>ACC: credit deposit interest / debit card interest + maintenance fee
    F->>GL: aggregate reclass document (before commit)
```

---

## Inline recognitions
Recognised in the flow that earns them, not in a batch:
- **Interchange** — at card `capture`: Dr `CashReserves` / Cr `InterchangeIncome`
  (default **150 bps**). → [[Payment-Rails|Cards]]
- **E-transfer fee** — inline on Interac send: Dr customer / Cr `FeeIncome` (default
  **$1.50**). → [[Payment-Rails|Interac]]

## Tunables & tagging
Rates come from config (`NANO_BANK__FINANCE__*`): `interchange_bps`, `etransfer_fee`,
`maintenance_fee`, `maintenance_waiver`. Every posting is **tagged** (`product`,
`cost_centre`, `economic_event_id`) on `transactions` / `interest_accruals` so downstream
reporting can slice it.

## Auth & operations
Both batch endpoints require a **service token** (minted from the network client secret).
Cross-backend smoke test: `testing/verify-nim-engine.sh` (run once per `CORE_BACKEND`).
Sample cron:

```cron
0 2 * * *  curl -fsS -XPOST "$API/api/v1/finance/accrue"    -H "authorization: Bearer $SVC" -H 'content-type: application/json' -d "{\"as_of\":\"$(date +\%F)\"}"
0 3 1 * *  curl -fsS -XPOST "$API/api/v1/finance/capitalise" -H "authorization: Bearer $SVC" -H 'content-type: application/json' -d "{\"period\":\"$(date -d 'last month' +\%Y-\%m)\"}"
```

---

## Where to go next
- Where the postings land: **[[Accounting-Core-Kernel-Split]]**
- The `interest_accruals` / run-guard tables: **[[Ledger-and-Schema]]**
- The fee-earning flows: **[[Payment-Rails]]**
