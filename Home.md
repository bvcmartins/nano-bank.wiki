# nano-bank — System Overview

> A toy, production-shaped Canadian challenger-bank core, built to explore what a
> real banking backend looks like end to end. **Learning/experimental — not for real money.**

nano-bank is not one program but a small constellation of services: a **Rust API**
over a **double-entry PostgreSQL ledger**, posting through a backend-agnostic
**accounting core** (a modern Rust core or a legacy ERP-style Java core), fronting a
set of **Canadian payment rails** (Cards/Visa, Interac, AFT, Lynx), with an
**agentic layer** (an in-bank mandated-agent plane plus a personal-manager agent, an
MCP gateway, and Qdrant memory), a **finance / NIM engine**, a **fraud gate**, and a
**Next.js UI** on top. Everything runs on local **Kind (Kubernetes-in-Docker)** clusters.

This page is the map. Each system gets a paragraph and a status; the per-system
deep-dive pages (see the sidebar) carry the architectural + functional diagrams and
component-by-component detail.

> **Scope of this wiki:** it documents the **`main`** branch. Work still on feature
> branches (the autonomous C-suite agents — CFO/COO — and the Python finance/reporting
> subsystem) is *not* described here yet; it lands when it merges.

---

## Full system architecture

![nano-bank — full system architecture](nano-bank-architecture.png)

A single high-resolution map of every service and how it's wired: the Core API and
its Ledger / Rail / FraudCheck ports, the two peer ledger backends (modern + legacy
core), the C-suite officer agents (**CFO, COO, CTO merged to `main`; CXO and CEO
still open PRs — #77, #78**), the personal-manager agent stack, and the two sibling
repos this page's table doesn't yet cover — **`nano-bank-crm`** (a working
metadata-driven CRM, reading the bank over the back-office service-token API) and
**`nano-bank-fraud-engine`** (a working rules-based decisioning service wired
through the FraudCheck port). Solid = live on `main`; dashed = an external process,
an offline tool, or an open PR not yet merged. Click through to view at full
resolution — it's built to be read zoomed in.

*Generated 2026-08-24 from `origin/main` plus each sibling repo's current state.
The table and prose below this point predate it and still describe CRM and the
fraud engine as "planned" — see the diagram for what's actually running.*

---

## System map

```mermaid
flowchart TB
    subgraph clients[Clients & Agents]
        UI[Next.js UI · :3000<br/>cookie-session auth]
        CONS[Streamlit consoles / Bruno / demos]
        EXT[External mandated agent]
    end

    subgraph core[Core banking — repo: nano-bank]
        API[Core API · Rust/axum · :8081<br/>auth · customers · accounts · transactions]
        FRAUD[[Fraud gate<br/>FraudCheck port]]
        RAILS[Payment rails<br/>Cards/Visa · Interac · AFT · Lynx]
        FIN[Finance / NIM engine<br/>accrue · capitalise]
        PG[(PostgreSQL 16<br/>double-entry ledger · :5432)]
        API --- RAILS
        API --- FIN
        API -.screen.-> FRAUD
        API --> PG
    end

    subgraph ledgerport[Ledger port · CORE_BACKEND]
        MC[Modern core · Rust · :8091<br/>repo: nano-bank-modern-core]
        LC[Legacy core · Java/Spring · :8090<br/>ERP-style FI · Postgres :5434<br/>repo: nano-bank-legacy-core]
    end

    subgraph agentic[Agentic layer]
        PLANE[In-bank mandate plane<br/>agents · mandates · approvals · agent-token]
        AG[Personal-manager agent<br/>LangGraph/GLM · A2A :8086]
        MCP[MCP gateway · customer-scoped tools]
        MEM[(Qdrant memory<br/>bi-temporal, per-customer)]
        AG --> MCP
        AG --> MEM
    end

    UI --> API
    CONS --> API
    EXT --> PLANE
    PLANE --> API
    MCP --> API
    API -->|Ledger port| MC
    API -->|Ledger port| LC
    FIN -->|Ledger port| MC
    RAILS -->|Rail + Ledger ports| MC
```

The **Ledger port** (`api/src/ledger/`) is the key seam: the app posts semantic
journal entries (`bank`, `receivable`, `revenue`, …) and the actual general ledger
lives in whichever core `CORE_BACKEND` selects — the two cores are interchangeable
peers. The **Rail port** (`api/src/rails/`) sits beside it for external payment rails,
and the **FraudCheck port** (`api/src/fraud/`) is the screen-before-act seam to an
external fraud engine.

---

## Systems at a glance

| System | Role | Tech | Port | Repo | Status |
|--------|------|------|------|------|--------|
| **Core API** | HTTP entrypoint: auth, customers, accounts, transactions | Rust · axum 0.7 · sqlx · JWT | `:8081` | `nano-bank` | ✅ auth + core flows done |
| **Ledger schema** | Double-entry bookkeeping, triggers, Canadian compliance | PostgreSQL 16 | `:5432` | `nano-bank` | ✅ done |
| **Ledger port** | Backend-agnostic GL posting seam (`CORE_BACKEND`) | Rust trait + HTTP adapters | — | `nano-bank` | ✅ done |
| **Modern core** | GL of record (Rust) | Rust · axum | `:8091` | `nano-bank-modern-core` | ✅ done |
| **Legacy core** | GL of record (ERP-style FI) | Java · Spring Boot · Postgres | `:8090` / `:5434` | `nano-bank-legacy-core` | ✅ done |
| **Cards / Visa** | Issuer rails: authorize → capture → settle, subledger + aggregate GL | Rust | `:8081` | `nano-bank` | ✅ done |
| **Interac** | e-Transfer rail + payee registry | Rust | `:8081` | `nano-bank` | ✅ done |
| **AFT / EFT** | Pre-authorized debit/credit batches (CPA-005) | Rust | `:8081` | `nano-bank` | ✅ done |
| **Lynx** | High-value RTGS wire rail (ISO 20022) | Rust | `:8081` | `nano-bank` | ✅ done |
| **Finance / NIM** | Interest accrual + capitalisation, fee/interchange recognition | Rust | `:8081` | `nano-bank` | ✅ done |
| **Fraud gate** | Screen-before-act port to an external fraud engine | Rust trait + HTTP/noop | `:8081` | `nano-bank` | ✅ port + wiring (engine external) |
| **Mandate plane** | In-bank mandated-agent surface: agents, mandates, agent-token, step-up approvals | Rust | `:8081` | `nano-bank` | ✅ done |
| **Personal manager** | Customer-scoped LangGraph agent, confirm-gated actions, A2A + console | Python · LangGraph · GLM/Ollama-cloud | `:8086` / `:8505` | `nano-bank/agent` | ✅ phase 1 |
| **MCP gateway** | Customer-scoped tool surface (DB reads + writes via API + Qdrant memory) | Python · MCP | — | `nano-bank/agent` | ✅ done |
| **External agent** | Third-party mandated-agent flow | Python | — | `nano-bank/agent/external_agent` | ✅ done |
| **Next.js UI** | Customer web app: sign-up/in, dashboard, cookie-session auth | TypeScript · Next.js (App Router) | `:3000` | `nano-bank/ui` | ✅ auth + dashboard |
| **k8s platform** | Two isolated Kind clusters (bank+agent / modern-core) | Kind · kubectl | — | `nano-bank/k8s` | ✅ done |
| **Test harness** | Seed generator, rail simulators, live dashboard | Python · Streamlit | `:8504` | `nano-bank/testing` | ✅ done |
| **Bruno / demos** | API collection + guided demos | Bruno · shell | — | `nano-bank` | ✅ done |
| **CRM** | Contact history, cases, segmentation | — | — | — | 📋 planned |
| **Fraud engine** | The risk-scoring service behind the gate | — | — | — | 📋 external / planned |

Legend: ✅ done · 🚧 partial · 📋 planned

---

## The subsystems

### Core banking

The **Core API** (`api/`, Rust/axum on `:8081`) is the front door. Its routing,
middleware (tracing, gzip, 30s timeout, 10 MB body limit, CORS), layered config, and
database layer are fully wired. **Authentication is implemented** — `login`
(with per-email lockout and argon2 verification), `refresh`, `logout`,
`service-token`, and `agent-token` — alongside customers, accounts, transactions,
cards, all four rails, and the finance engine. A few handlers (`security`, some `GET`
endpoints) remain TODO stubs. Under it sits the **ledger schema**
(`src/core/tables/`, PostgreSQL 16): double-entry bookkeeping enforced by triggers
(`SUM(debits) = SUM(credits)` per transaction, balance maintenance, account-number
generation), with a Canadian-compliance flavour (CAD, SIN/postal validation, KYC/AML)
and audit/security tables. → **[[Core-API]]**, **[[Ledger-and-Schema]]**

### Accounting core — the kernel split

General-ledger posting is **backend-agnostic**. The app posts through the **`Ledger`
port** (`api/src/ledger/`), a Rust trait speaking neutral semantic accounts, and the
real GL lives in one of two interchangeable core services chosen at startup by
`CORE_BACKEND`: the **modern core** (Rust, `:8091`) or the **legacy core** (Java/Spring
Boot, `:8090`, its own Postgres `:5434`) — a cleanroom ERP-style financial core.
→ **[[Accounting-Core-Kernel-Split]]**

### Payment rails

The **Rail port** (`api/src/rails/`) — `hold` / `release` / `refund` / `accept_inbound`,
each taking a live DB transaction so the local double-entry and the aggregate GL post
commit or roll back together — fronts three external rails, and the **Cards/Visa** issuer
rails post through the Ledger port directly:

- **Cards / Visa** (`cards.rs`) — `authorize → capture → settle`, per-card subledger + aggregate GL.
- **Interac** (`interac.rs`) — e-Transfer send/claim/decline/cancel, autodeposit, network inbound, payee registry.
- **AFT / EFT** (`aft.rs`) — pre-authorized debit/credit mandates, CPA-005 batch files, settlement, returns.
- **Lynx** (`lynx.rs`) — real-time high-value wires with settlement finality, ISO 20022 messages, recall.

→ **[[Payment-Rails]]**

### Finance / NIM engine

The **finance engine** (`handlers/finance.rs`, `api/src/finance/`) turns balances ×
rates into GL postings over time: a daily **`accrue`** batch (ACT/365 interest) and a
monthly **`capitalise`** batch (reclass accruals into balances + maintenance fee), plus
inline **interchange** (at card capture) and **e-transfer fee** recognition. Idempotent
per date/period, cron-driven. → **[[Finance-NIM-Engine]]**

### Fraud gate

A **`FraudCheck` port** (`api/src/fraud/`) is the screen-before-act seam: an
`EngineFraudCheck` HTTP adapter calls an external fraud engine, a `NoopFraudCheck`
default fails open, and a `FraudDecision` (`Allow` / `Block` / `HoldReview` /
`Challenge` / `DelayAndWarn`) gates the action. The engine itself is an external
service. → **[[Fraud-Gate]]**

### Agentic layer

Two layers cooperate. In-bank, a **mandate plane** (`/api/v1/agents`, `/mandates`,
`/agent`, `/approvals` + the agent-token) registers third-party agents under
customer-granted mandates and enforces a step-up approval flow for over-cap actions.
On top, the **personal-manager agent** (`agent/`, Python + LangGraph on GLM/Ollama-cloud)
serves an A2A endpoint (`:8086`) and a Streamlit console (`:8505`); it reaches the bank
only through a customer-scoped **MCP gateway** (DB reads + confirm-gated writes via the
API), with **bi-temporal Qdrant memory**. An **external mandated-agent** flow models a
third party. → **[[Agentic-Layer]]**

### Customer UI

A **Next.js** App-Router frontend (`ui/`, `:3000`): splash, sign-up / sign-in, a
protected dashboard with a live access-token countdown and silent refresh, and static
policy pages. Auth is entirely server-side (Next server actions + `httpOnly` cookies +
an edge proxy gate). → **[[UI-NextJS]]**

### Platform & tooling

- **Kubernetes** — everything runs on **Kind**, split across **two isolated clusters** (bank + agent in one, modern core in the other) as a hard infrastructure-isolation rule.
- **Test harness** (`testing/`) — a Python seed generator, per-rail network simulators (Visa/Interac/AFT/Lynx), and a Streamlit live dashboard (`:8504`).
- **Bruno** (`bruno/`) — a full API collection; **demos** (`demos/`) — guided walkthroughs.

→ **[[Platform-k8s-and-Testing]]**

### Planned

Not yet started, tracked for later: **CRM** (contact/case history, segmentation), the
external **fraud engine** behind the gate, and — on feature branches, not `main` — the
autonomous **C-suite agents** (CFO/COO) and a Python **finance/reporting** subsystem.

---

## Key design principles

- **Double-entry is sacred.** Both legs of every transaction are inserted in a single multi-row `INSERT`; a trigger rejects anything that doesn't balance. Never update balances directly.
- **Backend-agnostic ledger.** The app never talks to a GL directly — only through the `Ledger` port — so the modern and legacy cores are swappable at startup.
- **Local + GL commit together.** Rail and finance posts wrap the local double-entry and the aggregate GL post in one DB transaction; a core outage rolls the whole thing back (503) rather than letting the subledger and GL drift.
- **Agents act under confirm-gated mandates.** No agent writes to the bank except through a customer-scoped surface, with a two-phase confirm gate the model can propose to but never self-confirm.
- **Total infrastructure isolation.** The k8s deployment keeps bank and core in separate Kind clusters with no shared state — self-contained and reproducible from the repo.

---

## Where to go next

Per-system deep-dive pages (also in the sidebar):

- **[[Core-API]]** — the axum service: request lifecycle, middleware, config, errors, JWT & token planes
- **[[Ledger-and-Schema]]** — the double-entry PostgreSQL schema and its triggers
- **[[Accounting-Core-Kernel-Split]]** — the `Ledger` port and the two swappable cores
- **[[Payment-Rails]]** — the `Rail` port and the four Canadian rails
- **[[Finance-NIM-Engine]]** — interest accrual, capitalisation, fees
- **[[Fraud-Gate]]** — the screen-before-act `FraudCheck` port
- **[[Agentic-Layer]]** — the mandate plane and the personal-manager agent
- **[[UI-NextJS]]** — the Next.js customer app
- **[[Platform-k8s-and-Testing]]** — Kind clusters, manifests, the test harness

Authoritative in-repo docs: `README.md`, `CLAUDE.md` (root + `api/`),
`src/core/tables/README.md`, `docs/specs/` and `docs/superpowers/specs/`, and each
subsystem's `README.md`.

_Status reflects `origin/main` as of this page's last edit. Update the status column as
subsystems land._
