# Agentic Layer

nano-bank lets AI agents act on a customer's behalf — safely. There are **two related
mechanisms** on `main`:

1. **The in-bank mandate plane** — a Rust surface in the [[Core-API]] (`/api/v1/agents`,
   `/mandates`, `/agent`, `/approvals` + the **agent-token**) that registers third-party
   agents under customer-granted mandates and enforces a **step-up approval** flow for
   over-cap actions. This is the path the **external mandated agent** uses.
2. **The personal manager (Phase 1)** — a Python LangGraph agent (`agent/`) that reaches
   the bank only through a **customer-scoped MCP gateway** with a **two-phase confirm
   gate** and **bi-temporal Qdrant memory**.

> The two are being converged: the personal manager's **Phase 2 (deferred)** swaps its
> simple service-token + seeded-customer-token for the mandate plane's agent-token and
> moves its reads/writes onto `/api/v1/agent/*`.

---

## 1 · In-bank mandate plane (Rust, in the API)

```mermaid
flowchart TB
    C[Customer] -->|register + authorize| REG[/api/v1/agents · /mandates/]
    REG --> DB[(agents · mandates · approvals)]
    AG[Third-party / external agent] -->|POST /auth/agent-token<br/>bound to a mandate| TOK[Agent JWT · role=Agent]
    TOK --> ACT[/api/v1/agent/*<br/>mandate-scoped]
    ACT -->|within cap| MOVE[transfer executes]
    ACT -->|over cap| APR[approval created]
    APR --> C2[Customer approves/declines<br/>/api/v1/approvals/:id]
    C2 -->|approved| MOVE
    MOVE --> FR[[Fraud gate · FraudAgentCtx]]
```

- **`/api/v1/agents`** — `register_agent`, `get_agent`. A customer registers an agent identity.
- **`/api/v1/mandates`** — `create` / `list` / `revoke` a mandate (what the agent may do,
  with caps), and `GET /:id/actions` to audit what it did. `/api/v1/auth/agent-mandates`
  lists an agent's mandates.
- **`/api/v1/auth/agent-token`** — mints an **`Agent`-role JWT bound to a mandate** (see
  [[Core-API|token planes]]); the agent never picks the customer — the binding is in the token.
- **`/api/v1/agent/*`** (`agent_api.rs`) — the mandate-scoped working surface:
  `GET /account`, `GET /transactions`, `POST /transfers`, `GET /approvals/:id`. Reads and
  writes are pinned to the mandate's customer.
- **`/api/v1/approvals`** (`approvals.rs`) — the **step-up flow**: an over-cap agent
  transfer is parked as an approval; the customer `approve`s or `decline`s it, and the
  action then proceeds. This is exactly the flow the [[Fraud-Gate|`FraudAgentCtx`]]
  `cap_override` / `approval_latency` fields describe.

```mermaid
sequenceDiagram
    autonumber
    participant Ag as Agent
    participant API as /api/v1/agent
    participant Appr as approvals
    participant Cust as Customer
    Ag->>API: POST /transfers (amount)
    alt within mandate cap
        API-->>Ag: executed
    else over cap
        API->>Appr: create approval (parked)
        API-->>Ag: pending approval id
        Cust->>Appr: POST /approvals/:id/approve
        Appr-->>API: proceed → transfer executes
    end
```

---

## 2 · Personal manager (Phase 1, Python)

An agentic **personal manager** for **one** nano-bank client — it knows the client's
profile/accounts/balances/transactions/cards, advises, and performs money movement on
explicit instruction behind a mandatory two-phase guardrail. Runs on **GLM via
Ollama-cloud**; consumed as an **agent-to-agent HTTP endpoint** with a Streamlit console.
Code: `agent/`.

```mermaid
flowchart TB
    subgraph clients[Callers]
        CONS[Streamlit console · :8505]
        A2A[A2A HTTP · :8086<br/>Bearer BRANCH_SERVICE_TOKEN]
    end
    subgraph agent[agent/ · LangGraph on GLM]
        NM[nano_manager<br/>LLM loop]
        PROP[propose_* tools<br/>LLM-callable · record PENDING only]
        EXEC[execute_action<br/>NON-LLM · runs only on /confirm]
    end
    MCP[[MCP gateway<br/>customer-scoped tools]]
    subgraph data[Data]
        PGRO[(Postgres — read only)]
        API8081[nano-bank API · :8081<br/>authenticated writes]
        MEM[(Qdrant memory<br/>nano_manager_memory · bi-temporal)]
    end

    CONS --> NM
    A2A --> NM
    NM --> PROP
    NM -.-> MCP
    MCP --> PGRO
    MCP --> MEM
    PROP -->|/confirm| EXEC --> API8081
```

### Key guarantees
- **The agent cannot pick the customer.** Every data/RAG/act tool is served by one MCP
  server; **no tool takes a `customer_id` or a token**. The bound customer + the
  customer's nano-bank JWT come only from trusted transport headers (`X-Nano-Customer` /
  `X-Nano-Token`) the LLM never sees.
- **Confirmation is a protocol property.** Money movement is two-phase: LLM-callable
  **`propose_*`** tools only record a *pending* action (no money moves); a separate,
  **non-LLM `execute_action`** runs only via an explicit `…/confirm` request — identical
  for console and A2A callers. **The model can propose but never self-confirm.**
- **Writes go through the authenticated API** (`:8081`), never direct DB — so ledger
  invariants hold. **Reads** come straight from Postgres (read-only).
- **Interac to saved payees:** register / list / remove saved recipients, then a
  confirm-gated `propose_interac_transfer(...)` that, on confirm, sends over the **real
  Interac rail** (`POST /api/v1/interac/etransfers`) → [[Payment-Rails|Interac]].
- **Memory is a dedicated local Qdrant** (`nano_manager_memory`), per-customer and
  **bi-temporal** (superseded facts are invalidated, not deleted). It is **not** ragu.

### Two-phase confirm

```mermaid
sequenceDiagram
    autonumber
    participant U as Console / A2A caller
    participant M as nano_manager (LLM)
    participant P as propose_* tool
    participant X as execute_action (non-LLM)
    participant API as nano-bank API :8081
    U->>M: "transfer 25 from A to B"
    M->>P: propose_transfer(...)
    P-->>U: pending_action { id }  (no money moved)
    U->>X: POST .../actions/{id}/confirm
    X->>API: authenticated transfer
    API-->>U: executed; panels refresh
    Note over U,X: /cancel discards the pending action
```

### A2A endpoints (`:8086`, all `Bearer $BRANCH_SERVICE_TOKEN`)
- `POST /branch/clients/{customer_id}/message` → `{ answer, thread_id, pending_action? }`
- `POST /branch/clients/{customer_id}/actions/{action_id}/confirm` → executes
- `POST /branch/clients/{customer_id}/actions/{action_id}/cancel`
- `GET  /branch/clients/{customer_id}/{profile,accounts,transactions}`, `GET /health`

### External mandated agent
`agent/external_agent/` models a **third-party** agent driving the in-bank mandate plane
(mechanism 1) end to end — register → agent-token → scoped act → approval — the
counterpart to the first-party personal manager.

---

## Deployment
The agent stack runs **in-cluster** (its own manifests under `agent/k8s/`):
`agent-qdrant` and `agent-mcp` are **ClusterIP-only** (never published); reach the console
(`:8505`) and A2A API (`:8086`) via `kubectl port-forward`. Secrets are generated on apply
from a gitignored `.env` (`OLLAMA_API_KEY`, `BRANCH_SERVICE_TOKEN`). → [[Platform-k8s-and-Testing]].

## Where to go next
- The token planes both mechanisms rely on: **[[Core-API]]**
- The screen that sees `FraudAgentCtx`: **[[Fraud-Gate]]**
- The rails a confirmed action drives: **[[Payment-Rails]]**
