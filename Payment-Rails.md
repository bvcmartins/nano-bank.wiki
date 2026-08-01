# Payment Rails

Four Canadian payment rails, all served by the [[Core-API]] on `:8081` and posting their
economic effect to the general-ledger core through the [[Accounting-Core-Kernel-Split|Ledger port]].
Three of them (Interac, AFT, Lynx) share a small **`Rail` port**; the **Cards/Visa**
issuer rails predate it and post through the Ledger port directly.

Code: `api/src/rails/` (port + adapters), `api/src/handlers/{cards,interac,aft,lynx}.rs`,
message codecs in `api/src/{aft/cpa005.rs, lynx/iso20022.rs}`.

---

## Architecture

```mermaid
flowchart TB
    subgraph handlers[Handlers · :8081]
        CH[cards.rs]
        IH[interac.rs + interac_payees.rs]
        AH[aft.rs]
        LH[lynx.rs]
    end

    RP{{"Rail port (api/src/rails/mod.rs)<br/>hold · release · refund · accept_inbound<br/>each takes &mut PgTx<br/>Destination = Internal(acct) | External(inst)"}}
    IH --> RP
    AH --> RP
    LH --> RP

    subgraph sys[System accounts — one synthetic customer each · $1T overdraft]
        VS["system@nano.bank<br/>VISA_CLEARING · BANK_SETTLEMENT"]
        IS["interac@nano.bank<br/>INTERAC_CLEARING · INTERAC_SETTLEMENT"]
        AS["aft@nano.bank<br/>AFT_CLEARING · AFT_SETTLEMENT"]
        LS["lynx@nano.bank<br/>LYNX_CLEARING · LYNX_SETTLEMENT"]
    end

    LP[[Ledger port → GL core]]
    CH -->|post_two_legged + aggregate GL| LP
    RP -->|aggregate GL, same PgTx| LP
    CH --> VS
    RP --> IS & AS & LS

    subgraph codecs[Wire formats]
        CPA[CPA-005 fixed-width · aft/cpa005.rs]
        ISO[ISO 20022 pacs/camt · lynx/iso20022.rs]
    end
    AH --- CPA
    LH --- ISO

    subgraph sims[Network simulators · testing/]
        VSIM[visa_simulator]
        ISIM[interac_simulator]
        ASIM[aft_simulator]
        LSIM[lynx_simulator]
    end
    VSIM -.-> CH
    ISIM -.network.-> IH
    ASIM -.network.-> AH
    LSIM -.network.-> LH
```

### The `Rail` port
```rust
pub trait Rail: Send + Sync {
    async fn hold(&self, tx: &mut PgTx, ...) -> ...;      // reserve into CLEARING
    async fn release(&self, tx: &mut PgTx, ...) -> ...;   // CLEARING → SETTLEMENT
    async fn refund(&self, tx: &mut PgTx, ...) -> ...;    // return held funds
    async fn accept_inbound(&self, tx: &mut PgTx, ...) -> ...; // credit a customer
}
```
Every verb takes a live `&mut PgTx`, so the **local double-entry and the aggregate GL
post commit or roll back together** (a core outage → `503`, nothing drifts). A
`Destination` is `Internal(account)` (a nano-bank customer) or `External(institution)`
(settles via the settlement account).

### Why each rail owns distinct system accounts
GL accounts are keyed by `(customer, account_type)` (see [[Ledger-and-Schema]]), so each
rail uses a **separate synthetic customer** with a **CLEARING** (chequing, holds
in-flight funds) and a **SETTLEMENT** (savings, the interbank position) account, both on
a $1T overdraft. **`available_balance`** is hand-recomputed around rail posts on
*customer* accounts; the system accounts intentionally stay at 0 (they float on the
overdraft).

---

## Cards / Visa — issuer rail

The most complete rail. Full `authorize → capture → settle` loop; keeps a **per-card
subledger locally** (per-card balances drive `available = overdraft_limit − balance −
holds`) and posts the **aggregate GL** through the Ledger port. System accounts under
`system@nano.bank`: `VISA_CLEARING` (issuer obligation to the network, negative) +
`BANK_SETTLEMENT` (funding).

```mermaid
sequenceDiagram
    autonumber
    participant M as Merchant / Visa sim
    participant API as cards.rs
    participant Hold as account_holds
    participant GL as Ledger port → core
    M->>API: POST /cards/authorize
    API->>Hold: place hold (local only — no money moves)
    M->>API: POST /cards/capture
    API->>GL: Dr CardReceivable / Cr Payable (aggregate)
    Note over API,GL: + inline interchange: Dr CashReserves / Cr InterchangeIncome (150 bps)
    M->>API: POST /cards/settle
    API->>GL: Dr Payable / Cr Bank
    Note right of API: GL post is inside the capture/settle DB tx,<br/>before commit — core failure fails the op
```

---

## Interac — e-Transfer rail

`handlers/interac.rs` (+ `rails/interac.rs`, `interac_payees.rs`). Per-message retail
push. System customer `interac@nano.bank`.

- **Lifecycle:** send → funds **held in `INTERAC_CLEARING`** → recipient
  **autodeposit** (registered handle, fast-path `accept_inbound`) or **claim** (security
  Q&A, argon2-hashed, 3-strike lock) or **decline** / **cancel** / **expire** (admin
  sweep). Inbound mirrors this (`/network/inbound`).
- **Payee registry** (`interac_payees.rs`): a JWT-scoped address book of saved recipients
  (`/api/v1/customers/interac-recipients`), distinct from the rail — sending still goes
  through `/etransfers`.
- **Notifications outbox:** no real email/SMS. Events land in `interac_notifications`; an
  admin-plane **drainer** (`POST /admin/flush-notifications`, a k8s CronJob) claims
  undelivered rows race-safely (`FOR UPDATE SKIP LOCKED`, atomic `delivery_attempts += 1`),
  hands each to a stubbed delivery seam, and dead-letters past a retry cap.
- **Fee:** the e-transfer fee is recognised inline on send (Dr customer / Cr `FeeIncome`,
  default $1.50) → [[Finance-NIM-Engine]].

```mermaid
sequenceDiagram
    autonumber
    participant S as Sender
    participant API as interac.rs
    participant CLR as INTERAC_CLEARING
    participant R as Recipient
    S->>API: POST /interac/etransfers (+ security Q&A)
    API->>CLR: hold funds (Rail::hold)
    alt recipient has autodeposit
        API->>R: accept_inbound → credited immediately
    else claim
        R->>API: POST /etransfers/:id/claim (answer)
        API->>R: release → credited (3-strike lock on wrong answers)
    end
    Note over API: unclaimed → /admin/sweep-expired refunds the sender
```

---

## AFT / EFT — batch rail

`handlers/aft.rs` (+ `rails/aft.rs`, `aft/cpa005.rs`). Canada's file-based batch rail
(Automated Funds Transfer over ACSS). System customer `aft@nano.bank`.

- **Two products:** direct-deposit **credits** and **pre-authorized debits (PAD)**, PAD
  gated by a `pad_mandates` record (payer authorizes a biller, amount cap, revocable).
- **Lifecycle:** originate → entries accrue in the single open outbound batch →
  `POST /aft/batches/:id/submit` cuts a real **CPA-005 fixed-width file** (round-trippable)
  → `POST /aft/network/settle/:batch` applies per-entry legs + the **settlement sweep**
  (external direct-deposit cash → `Bank`) → NSF entries `rejected`; settled entries can be
  **returned** (`/aft/network/returns`, reverses them).
- **Inbound:** `/aft/network/inbound-batch` ingests a CPA-005 file targeting nano-bank
  customers (credits `accept_inbound`; external PAD debits `hold`+`release`).

```mermaid
flowchart LR
    O[customer: credits / debits] --> B[(open outbound batch)]
    B -->|submit| F[CPA-005 file]
    F -->|network settle| SET[per-entry legs + sweep → Bank]
    SET --> RET[returns → reverse]
    IN[inbound CPA-005] -->|accept_inbound / hold+release| CUST[nano-bank customers]
```

---

## Lynx — high-value wire rail (RTGS)

`handlers/lynx.rs` (+ `rails/lynx.rs`, `lynx/iso20022.rs`). Canada's RTGS system: each
wire settles **individually, in real time, with settlement finality**. System customer
`lynx@nano.bank`. High-value floor (`NANO_BANK__LYNX__MIN_AMOUNT`, default $10,000),
bypasses retail `account_limits`.

- **Two-step settlement:** `POST /lynx/wires` reserves funds in `LYNX_CLEARING` + emits
  **pacs.008** (`status=sent`); `POST /lynx/network/wires/:id/settle` moves
  `CLEARING → SETTLEMENT` and marks it `settled` — **final** (a guarded `sent→settled`
  transition makes a concurrent double-settle 409).
- **Finality + recall (no reversal):** a settled wire is irrevocable. Sender may
  `POST /lynx/wires/:id/recall` (**camt.056**); the beneficiary side answers via
  `/network/recalls/:id/resolve` (**camt.029** — accept→refund / reject). An external
  sender can recall a wire we received (`/network/inbound-recall`): accept→claw back
  (reject if already spent) or reject.
- **GL distinction (vs Interac/AFT):** settle posts **Dr Payable / Cr Bank** (money
  leaves); inbound posts **Dr Bank / Cr Payable** (central-bank money arrives immediately,
  where Interac/AFT inbound is a `Receivable` until ACSS settles).
- **ISO 20022:** `lynx/iso20022.rs` encodes/decodes pacs.008/pacs.009/camt.056/camt.029
  (authentic-shape, round-trippable, unit-tested; every message stored in the
  `lynx_messages` outbox).

```mermaid
sequenceDiagram
    autonumber
    participant S as Sender
    participant API as lynx.rs
    participant N as Lynx network (sim)
    S->>API: POST /lynx/wires (≥ $10k) → pacs.008, status=sent
    N->>API: POST /network/wires/:id/settle → CLEARING→SETTLEMENT, settled (FINAL)
    opt recall
        S->>API: POST /wires/:id/recall → camt.056
        N->>API: /network/recalls/:id/resolve → camt.029 accept→refund / reject
    end
```

---

## Auth planes (all rails)

The enforced boundary is **customer vs service token** (`AuthenticatedService` checks
`role == Service`). Within the service token, **network** (`/network/*`, driven by the
`testing/*` simulators) and **admin** (`/admin/*`, sweeps/flush) are a routing/naming
convention over the *same* secret, not separate credentials. Splitting them would need a
distinct admin credential. See [[Core-API|token planes]].

| Plane | Interac | AFT | Lynx |
|-------|---------|-----|------|
| customer | `/etransfers`, `/autodeposit` | `/mandates`, `/credits`, `/debits`, `GET /entries` | `/wires`, `/wires/:id/recall` |
| service · network | `/network/inbound`, `/network/etransfers/:id/settle` | `/network/settle|inbound-batch|returns`, `/batches*` | `/network/*` |
| service · admin | `/admin/sweep-expired`, `/admin/flush-notifications` | — | `/admin/reject-stale` |

The `testing/viewer` Streamlit dashboard has a tab per rail → [[Platform-k8s-and-Testing]].

---

## Where to go next
- Where the aggregate GL lands: **[[Accounting-Core-Kernel-Split]]**
- Fees & interchange recognised alongside these posts: **[[Finance-NIM-Engine]]**
- The rail state tables: **[[Ledger-and-Schema]]**
