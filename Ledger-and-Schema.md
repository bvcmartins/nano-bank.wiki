# Ledger & Schema

The **most mature part of the system**: a PostgreSQL 16 schema that enforces
double-entry bookkeeping in the database itself, with a Canadian-compliance flavour and
full audit/security tables. DDL lives in `src/core/tables/` and is loaded by the Kind
`init-db` Job. The [[Core-API]] treats this schema — not any application code — as the
domain model.

---

## Architecture — the DDL groups

```mermaid
flowchart TB
    subgraph identity[Identity & compliance]
        C[customers · customer_credentials<br/>SIN/postal/KYC]
        EN[enums: account_type, kyc_status, …]
    end
    subgraph money[Money]
        A[accounts · account_limits · account_holds]
        T[transactions]
        TE[transaction_entries<br/>the double-entry legs]
        IA[interest_accruals<br/>accrual_runs · capitalisation_runs]
    end
    subgraph rails[Rail state]
        R[rails common]
        IN[interac · interac_recipients · interac_notifications]
        AF[aft · pad_mandates · batches]
        LY[lynx · lynx_messages]
    end
    subgraph agentic[Agent plane]
        AG[agents · mandates · approvals]
    end
    subgraph sec[Security & audit]
        S[sessions · devices · failed_login_attempts<br/>audit_logs · monitoring rules]
    end
    subgraph trig[Triggers 06_triggers.sql]
        TR1[validate_transaction_balance]
        TR2[update_account_balance]
        TR3[generate_account_number]
    end

    EN --> C --> A --> T --> TE
    A --> IA
    A --> R --> IN & AF & LY
    C --> AG
    C --> S
    TE -. AFTER INSERT .-> TR1
    TE -. BEFORE INSERT .-> TR2
    A -. BEFORE INSERT .-> TR3
```

### File order (`src/core/tables/`)

| File | Contents |
|------|----------|
| `00_init.sql` | DB init + extensions |
| `01_enums.sql` | enum types (`account_type`, `kyc_status`, …) |
| `02_customers.sql` | customers + identity, `customer_credentials` |
| `03_accounts.sql` | accounts, `account_limits`, `account_holds`, interest rate |
| `04_transactions.sql` | `transactions` + `transaction_entries` (double-entry) |
| `05_security.sql` | sessions, devices, `failed_login_attempts`, audit logs, monitoring rules |
| `06_triggers.sql` | the three critical triggers + helper functions |
| `07_rails.sql` | shared rail state |
| `08_interac.sql` | e-Transfer state + notification outbox |
| `09_aft.sql` | AFT batches + `pad_mandates` |
| `10_lynx.sql` | wires + `lynx_messages` outbox |
| `11_agents.sql` | agents, mandates, approvals |
| `12_interac_recipients.sql` | saved Interac payees |
| `13_interest_accruals.sql` | `interest_accruals` + `accrual_runs` + `capitalisation_runs` |

---

## The double-entry invariant (critical)

Both legs of every transaction **must be inserted in a single multi-row `INSERT`**. The
reason is a trigger, not app discipline:

```mermaid
sequenceDiagram
    autonumber
    participant H as Handler
    participant TE as transaction_entries
    participant T2 as update_account_balance (BEFORE)
    participant T1 as validate_transaction_balance (AFTER)
    participant ACC as accounts

    H->>TE: INSERT both legs in ONE statement<br/>(debit leg, credit leg)
    loop per row, BEFORE INSERT
        TE->>T2: fire
        T2->>ACC: update balance; fill balance_before / balance_after
    end
    Note over TE,T1: AFTER the statement completes
    TE->>T1: fire
    T1->>TE: SUM(debits) == SUM(credits) for this transaction?
    alt balanced
        T1-->>H: commit OK
    else unbalanced
        T1-->>H: RAISE EXCEPTION → statement rolls back
    end
```

Insert the legs one at a time and `validate_transaction_balance` trips *between*
inserts. The canonical helper is `post_two_legged()` in `handlers/cards.rs`.

### The three triggers (`06_triggers.sql`)

| Trigger | Timing | Effect |
|---------|--------|--------|
| **`trigger_validate_transaction_balance`** | AFTER INSERT on `transaction_entries` | Rejects the statement unless `SUM(debits) = SUM(credits)` for the transaction. |
| **`trigger_update_account_balance`** | BEFORE INSERT on `transaction_entries` | Updates `accounts.balance` and fills `balance_before` / `balance_after`. **Never update balances directly.** |
| **`trigger_generate_account_number`** | BEFORE INSERT on `accounts` | Overwrites `account_number` with a random 12-digit value. |

> **Consequence:** GL/system accounts can't be found by account number — they're keyed
> by **`(customer_id, account_type)`**. This is why every system account (VISA_CLEARING,
> INTERAC_SETTLEMENT, …) belongs to a distinct synthetic customer.

---

## Components in detail

### Customers & compliance
`customers` carries Canadian-specific validation — **SIN**, **postal code**, provincial
codes — plus a `kyc_status`. Login credentials live in a separate `customer_credentials`
table (argon2 hash), joined on `customer_id` by [[Core-API|auth]].

### Accounts, limits & holds
`accounts` has flexible types (`chequing`, `savings`, `credit_card`) and an
`overdraft_limit`. `account_limits` tracks daily/monthly/annual counters (enforced by
handlers, updated via `daily_transaction_summaries`). `account_holds` reserve funds for
in-flight authorizations, so `available = overdraft_limit − balance − holds`.

### Transactions & entries
`transactions` is the header (reference number, status, metadata, idempotency key);
`transaction_entries` are the balanced legs. Reversals are first-class
(`POST /transactions/:id/reverse`). Every posting can be **tagged** (`product`,
`cost_centre`, `economic_event_id`) for the finance/reporting specs.

### System / GL accounts
Internal accounts (per rail) carry a **$1 trillion overdraft limit** so their balances
can float negative, and are bootstrapped idempotently at startup (e.g.
`cards::ensure_system_accounts()`). A `testing/cleanup.sh` run truncates customer data;
the system accounts self-heal on the next start, so handlers re-resolve their UUIDs per
request rather than caching them.

### Interest subledger
`interest_accruals` records per-account daily accruals; `accrual_runs` /
`capitalisation_runs` make the finance batches idempotent per date/period → see
[[Finance-NIM-Engine]].

### Security & audit
`sessions` + `devices` (fingerprinting), `failed_login_attempts` (feeds login lockout),
`audit_logs` for table changes, and configurable monitoring rules with risk scoring.
Indexed for customer lookups (email/phone/SIN), account ops, transaction references, and
security queries.

---

## Where to go next
- Who reads/writes this schema and how: **[[Core-API]]**
- Where the *aggregate* GL for these entries actually lives: **[[Accounting-Core-Kernel-Split]]**
- Rail-specific state tables: **[[Payment-Rails]]**
