# Accounting Core — the Kernel Split

nano-bank's general-ledger posting is **backend-agnostic**. The app never talks to a GL
directly; it posts semantic journal entries through a small **`Ledger` port**, and the
real ledger lives in one of **two interchangeable core services**, chosen at startup by
an environment variable. This is the single most important architectural seam in the
project.

Code: `api/src/ledger/` (`mod.rs` = the port, `modern.rs` / `legacy.rs` = the adapters),
`api/src/handlers/ledger.rs` (the HTTP surface).

---

## Architecture

```mermaid
flowchart LR
    subgraph app[nano-bank app · :8081]
        H1[handlers/ledger.rs<br/>POST /ledger/journal<br/>GET /ledger/balances]
        H2[handlers/cards.rs · rails · finance]
        PORT{{"Ledger port (trait)<br/>post_entry · balances<br/>semantic: Account · Direction · Decimal"}}
        H1 --> PORT
        H2 --> PORT
    end

    SEL[["CORE_BACKEND=modern|legacy<br/>picks the adapter at startup"]]
    SEL -.selects.-> PORT

    subgraph adapters[Adapters]
        MA[ModernLedger<br/>maps role → GL code BANK/AR/…]
        LA[LegacyLedger<br/>maps role → 0000xxxxxx + S/H]
    end
    PORT --> MA
    PORT --> LA

    subgraph cores[Core services — separate repos, peers]
        MC["Modern core · Rust/axum · :8091<br/>nano-bank-modern-core"]
        LC["Legacy core · Java/Spring · :8090<br/>ERP-style FI · Postgres :5434<br/>nano-bank-legacy-core"]
    end
    MA --HTTP--> MC
    LA --HTTP--> LC
```

### The port speaks *semantics*, adapters speak *backends*

The trait (`api/src/ledger/mod.rs`):

```rust
#[async_trait]
pub trait Ledger: Send + Sync {
    async fn post_entry(&self, entry: NewEntry) -> Result<PostedEntry, LedgerError>;
    async fn balances(&self) -> Result<Vec<AccountBalance>, LedgerError>;
}
```

- **`Account`** — a semantic *role*, not a number: `bank`, `receivable`, `revenue`,
  `payable`, `customer_deposits`, `interest_expense`, … .
- **`Direction`** — `debit` / `credit`.
- **`EntryLine` / `NewEntry`** — money as `Decimal`; a `NewEntry` is a balanced set of lines.
- **`PostedEntry`** — the core's own document identity echoed back.

Each adapter maps roles to its backend's numbering, so nano-bank **never needs to know
either backend's account scheme**:

| Semantic role | Modern core | Legacy core |
|---------------|-------------|-------------|
| `bank` | `BANK` | `0000100000` + indicator `S` |
| `receivable` | `AR` | `0000140000` + `S` |
| `revenue` | `REV` | `0000800000` + `H` |

(Modern uses mnemonic GL codes; the legacy core uses cryptic `0000xxxxxx` account numbers
with an `S`/`H` debit-credit indicator — authentic ERP-style identifiers, treated as
neutral names.)

---

## Functional flow — one journal post, either backend

```mermaid
sequenceDiagram
    autonumber
    participant Caller as Handler (cards / rails / finance / ledger)
    participant Port as Ledger port
    participant Ad as Adapter (Modern|Legacy)
    participant Core as GL core (:8091 | :8090)
    participant DB as nano-bank Postgres

    Note over Caller,DB: inside ONE local DB transaction
    Caller->>DB: write local subledger legs (double-entry)
    Caller->>Port: post_entry(balanced NewEntry, semantic roles)
    Port->>Ad: dispatch (chosen by CORE_BACKEND)
    Ad->>Ad: map roles → backend account codes
    Ad->>Core: HTTP post document
    alt core records it
        Core-->>Ad: document id (modern entry id / legacy belnr)
        Ad-->>Caller: PostedEntry
        Caller->>DB: store gl_entry id in transactions.metadata; COMMIT
    else core down / rejects
        Core-->>Ad: error
        Ad-->>Caller: LedgerError → 503
        Caller->>DB: ROLLBACK (local + GL never drift)
    end
```

**The GL post happens *before* the local commit.** If the core can't record the entry,
the whole operation fails rather than letting the local subledger and the GL drift.

---

## Components in detail

### `handlers/ledger.rs` — the raw GL surface
- `POST /api/v1/ledger/journal` — post an arbitrary balanced journal (used for demos and
  by internal callers).
- `GET /api/v1/ledger/balances` — read trial-balance totals from the active core.

### The two cores (separate repos, run as peers)
- **`nano-bank-modern-core`** — a clean Rust/axum GL service on `:8091`. Mnemonic GL
  codes.
- **`nano-bank-legacy-core`** — a **cleanroom ERP-style financial core** (Java/Spring
  Boot) on `:8090` with its own Postgres `:5434`. Exposes document-posting contracts
  (REST / SOAP / OData / IDoc) with authentic, cryptic technical field names. FI posting,
  reversal, period control, FX, tax, clearing, dunning. Its account numbering + `S/H`
  indicator are treated as neutral identifiers.

### Choosing the backend
At startup, `CORE_BACKEND=modern|legacy` selects the adapter; `MODERN_CORE_URL` /
`LEGACY_CORE_URL` point at the service. Defaults: `modern`,
`http://localhost:8091` / `http://localhost:8090`.

```bash
# the SAME request posts to whichever core is configured
curl -X POST localhost:8081/api/v1/ledger/journal -H 'content-type: application/json' -d '{
  "lines":[{"account":"bank","direction":"debit","amount":250.00},
           {"account":"revenue","direction":"credit","amount":250.00}]}'
curl localhost:8081/api/v1/ledger/balances
```

Restart with the other `CORE_BACKEND` and the same call lands in the other core, with a
new backend document id. The two cores live in a **separate Kind cluster** for total
isolation → [[Platform-k8s-and-Testing]].

### Subledger vs general ledger
Callers keep **per-entity subledger** detail locally (e.g. per-card balances for
credit-limit checks) and post only the **aggregate** economic effect through the port.
The card rails are the reference example → see [[Payment-Rails]].

---

## Where to go next
- The callers that post through this port: **[[Payment-Rails]]**, **[[Finance-NIM-Engine]]**
- The local subledger tables: **[[Ledger-and-Schema]]**
- How the two cores are deployed in isolation: **[[Platform-k8s-and-Testing]]**
