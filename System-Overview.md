# nano-bank — System Overview

> A toy, production-shaped Canadian challenger-bank core, built to explore what a
> real banking backend looks like end to end. **Learning/experimental — not for real money.**

nano-bank is not one program but a small constellation of services: a **Rust API**
over a **double-entry PostgreSQL ledger**, posting through a backend-agnostic
**accounting core** (a modern Rust core or a legacy ERP-style Java core), fronting a
set of **Canadian payment rails** (Cards/Visa, Interac, AFT, Lynx), with an
**agentic layer** (a personal-manager agent, an MCP gateway, and a RAG service) and a
**finance** subsystem (reporting, interest/NIM) on top. Everything runs on local
**Kind (Kubernetes-in-Docker)** clusters.

This page is the map. Each system gets a paragraph and a status; deeper per-system
pages link out from here.

---

## System map

```mermaid
flowchart TB
    subgraph clients[Clients & Agents]
        UI[Streamlit consoles / Bruno / demos]
        EXT[External mandated agent]
    end

    subgraph core[Core banking — repo: nano-bank]
        API[Core API · Rust/axum · :8081<br/>auth · customers · accounts · transactions]
        RAILS[Payment rails<br/>Cards/Visa · Interac · AFT · Lynx]
        PG[(PostgreSQL 16<br/>double-entry ledger · :5432)]
        API --- RAILS
        API --> PG
    end

    subgraph ledgerport[Ledger port · CORE_BACKEND]
        MC[Modern core · Rust · :8091<br/>repo: nano-bank-modern-core]
        LC[Legacy core · Java/Spring · :8090<br/>ERP-style FI · Postgres :5434<br/>repo: nano-bank-legacy-core]
    end

    subgraph agentic[Agentic layer]
        AG[Personal-manager agent<br/>LangGraph/GLM · A2A :8086]
        MCP[MCP gateway · :8087<br/>customer-scoped tools]
        RAG[(RAG · ragu<br/>airig.local:8600)]
        AG --> MCP
        AG --> RAG
    end

    subgraph fin[Finance]
        FIN[Reporting · Interest/NIM · NAV snapshots<br/>MCP :8088]
    end

    UI --> API
    EXT --> API
    API -->|Ledger port| MC
    API -->|Ledger port| LC
    MCP --> API
    FIN --> API
    FIN --> LC
```

The **Ledger port** (`api/src/ledger/`) is the key seam: the app posts semantic
journal entries (`bank`, `receivable`, `revenue`, …) and the actual general ledger
lives in whichever core `CORE_BACKEND` selects — the two cores are interchangeable
peers.

---

## Systems at a glance

| System | Role | Tech | Port | Repo | Status |
|--------|------|------|------|------|--------|
| **Core API** | HTTP entrypoint: auth, customers, accounts, transactions | Rust · axum 0.7 · sqlx · JWT | `:8081` | `nano-bank` | 🚧 partial |
| **Ledger schema** | Double-entry bookkeeping, triggers, Canadian compliance | PostgreSQL 16 | `:5432` | `nano-bank` | ✅ done |
| **Ledger port** | Backend-agnostic GL posting seam (`CORE_BACKEND`) | Rust trait + HTTP adapters | — | `nano-bank` | ✅ done |
| **Modern core** | GL of record (Rust) | Rust · axum | `:8091` | `nano-bank-modern-core` | ✅ done |
| **Legacy core** | GL of record (ERP-style FI) | Java · Spring Boot · Postgres | `:8090` / `:5434` | `nano-bank-legacy-core` | ✅ done |
| **Cards / Visa** | Issuer rails: authorize → capture → settle, subledger + aggregate GL | Rust | `:8081` | `nano-bank` | ✅ done |
| **Interac** | e-Transfer rail + payee registry | Rust | `:8081` | `nano-bank` | ✅ done |
| **AFT / EFT** | Pre-authorized debit/credit batches | Rust | `:8081` | `nano-bank` | ✅ done |
| **Lynx** | High-value wire rail | Rust | `:8081` | `nano-bank` | ✅ done |
| **Agent** | Personal-manager agent (confirm-gated actions), A2A endpoint | Python · LangGraph · GLM/Ollama-cloud | `:8086` | `nano-bank/agent` | ✅ phase 1 |
| **MCP gateway** | Customer-scoped tool gateway (DB + RAG + writes) | Python · MCP | `:8087` | `nano-bank/agent` | ✅ done |
| **External agent** | Third-party mandated agent flow | Python | — | `nano-bank/agent/external_agent` | ✅ done |
| **RAG (ragu)** | Multi-project retrieval / bi-temporal memory | FastAPI · Qdrant | `:8600` | `ragu` (external) | ✅ done |
| **Finance** | Reporting, interest/NIM engine, NAV snapshots | Python · MCP | `:8088` | `nano-bank/finance` | ✅ done |
| **k8s platform** | Two isolated Kind clusters (bank+agent / modern-core) | Kind · kubectl | — | `nano-bank/k8s` | ✅ done |
| **Test harness** | Seed generator, Visa simulator, live dashboard | Python · Streamlit | `:8504` | `nano-bank/testing` | ✅ done |
| **Bruno / demos** | API collection + guided demos | Bruno · shell | — | `nano-bank` | ✅ done |
| **CRM** | Contact history, cases, segmentation | — | — | — | 📋 planned |
| **Fraud** | Risk scoring, rules engine, alerts | — | — | — | 📋 planned |
| **Agentic Governance** | Policy enforcement, human-in-loop, action audit | — | — | — | 📋 planned |

Legend: ✅ done · 🚧 partial · 📋 planned

---

## The subsystems

### Core banking

The **Core API** (`api/`, Rust/axum on `:8081`) is the front door. Its routing,
middleware (CORS, compression, timeout, tracing), config, and database layers are
fully wired; business logic is implemented for customers, accounts, transactions,
cards, and all rails, while **auth** (`login`/`refresh`/`logout`) and some `GET`
endpoints are still TODO stubs — hence 🚧. Under it sits the **ledger schema**
(`src/core/tables/`, PostgreSQL 16): double-entry bookkeeping enforced by triggers
(`SUM(debits) = SUM(credits)` per transaction, balance maintenance, account-number
generation), with a Canadian-compliance flavor (CAD, SIN/postal validation,
KYC/AML) and audit/security tables. The schema is the most mature part of the system.

### Accounting core — the kernel split

General-ledger posting is **backend-agnostic**. The app posts through the **`Ledger`
port** (`api/src/ledger/`), a Rust trait speaking neutral semantic accounts, and the
real GL lives in one of two interchangeable core services chosen at startup by
`CORE_BACKEND`: the **modern core** (Rust, `:8091`, repo `nano-bank-modern-core`) or
the **legacy core** (Java/Spring Boot, `:8090`, its own Postgres `:5434`, repo
`nano-bank-legacy-core`) — a cleanroom ERP-style financial core (FI posting, reversal,
period control, FX, tax, clearing, dunning). Cards route their **aggregate** GL effect
through the port while keeping the **per-card subledger** local. `transactions.rs`
(deposit/transfer/withdrawal) is the one flow **not yet routed through the port** 🚧.

### Payment rails

Four Canadian rails, all served by the Core API and posting through the ledger:

- **Cards / Visa** (`cards.rs`) — issuer rails with the full `authorize → capture → settle` loop, double-entry postings, and system GL clearing/settlement accounts.
- **Interac** (`interac.rs`, `interac_payees.rs`) — e-Transfer send/claim/decline/cancel, autodeposit, a network inbound path, and a JWT-scoped payee registry.
- **AFT / EFT** (`aft.rs`) — pre-authorized debit/credit mandates, batch submission and settlement, returns.
- **Lynx** (`lynx.rs`) — high-value wire transfers with recall and stale-rejection admin paths.

### Agentic layer

An AI agent can act on a customer's behalf under explicit, confirm-gated mandates.
The **personal-manager agent** (`agent/`, Python + LangGraph on GLM/Ollama-cloud)
exposes an A2A FastAPI endpoint (`:8086`) and a Streamlit console; it reaches the bank
only through the **MCP gateway** (`:8087`), a customer-scoped tool surface (DB reads,
RAG search, confirm-gated writes). An **external mandated-agent** flow models a
third-party agent. Retrieval is provided by **ragu**, an external multi-project RAG
service (`airig.local:8600`). Action safety rests on a two-phase confirm gate and the
one-open-ask invariant (see PR #25).

### Finance

The **finance** subsystem (`finance/`, Python, MCP on `:8088`) produces reporting off
the GL, runs an **interest / NIM engine**, and maintains **NAV-style snapshots**. It
reads the Core API and posts/reads accrued-interest GL accounts in the accounting core.

### Platform & tooling

- **Kubernetes** — everything runs on **Kind**, split across **two isolated clusters** (bank + agent in one, modern core in the other) as a hard infrastructure-isolation rule; manifests in `k8s/` and each subsystem's `k8s/`.
- **Test harness** (`testing/`) — a Python seed generator (fake Canadian customers), a Visa simulator driving the card loop, and a Streamlit live dashboard (`:8504`).
- **Bruno** (`bruno/`) — a full API collection; **demos** (`demos/`) — guided onboarding/simulator/manager/external-agent walkthroughs.

### Planned

Not yet started, tracked for later: **CRM** (contact/case history, segmentation),
**Fraud** (risk scoring, rules engine, alerts/cases), and **Agentic Governance**
(policy enforcement, human-in-the-loop, action audit and explainability).

---

## Key design principles

- **Double-entry is sacred.** Both legs of every transaction are inserted in a single multi-row `INSERT`; a trigger rejects anything that doesn't balance. Never update balances directly.
- **Backend-agnostic ledger.** The app never talks to a GL directly — only through the `Ledger` port — so the modern and legacy cores are swappable at startup.
- **Agents act under confirm-gated mandates.** No agent writes to the bank except through the MCP gateway, scoped to one customer, with a two-phase confirm gate and a single-open-ask invariant.
- **Total infrastructure isolation.** The k8s deployment keeps bank and core in separate Kind clusters with no shared state — self-contained and reproducible from the repo.

---

## Where to go next

Per-system deep-dive pages will link from here (Core API · Ledger & schema · Kernel
split · Payment rails · Agentic layer · Finance · k8s). Until they exist, the
authoritative in-repo docs are:

- `README.md` — quickstart and service list
- `CLAUDE.md` (root and `api/`) — architecture notes and invariants
- `src/core/tables/README.md` — full schema documentation
- `docs/specs/` and `docs/superpowers/specs/` — design specs per subsystem
- `k8s/README.md`, `agent/README.md`, `mcp/README.md`, `testing/README.md`

_Status reflects the repo as of this page's last edit. Update the status column as
subsystems land._
