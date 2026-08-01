# Platform: k8s & Testing

Everything in nano-bank runs on **Kind (Kubernetes-in-Docker)**, deliberately split
across **two isolated clusters** with no shared state — a hard infrastructure-isolation
rule that keeps the bank and its general-ledger core as independent, reproducible-from-repo
services. Alongside it is a Python **test harness** that seeds data and plays each payment
network. Code: `k8s/`, each subsystem's `k8s/`, `scripts/`, `testing/`.

---

## Architecture — two isolated clusters

```mermaid
flowchart TB
    subgraph c1[Kind cluster: nano-bank]
        direction TB
        NS[(namespace: nano-bank)]
        PGD[postgres · :5432<br/>NodePort 30432]
        INIT[init-db Job<br/>runs DDL 00→13]
        BANK[bank-api · :8081]
        DRAIN[interac-notification-drainer<br/>CronJob]
        subgraph agentstack[agent stack]
            QD[agent-qdrant · ClusterIP]
            MCP[agent-mcp · ClusterIP]
            AAPI[agent-api · :8086]
            ACON[agent-console · :8505]
        end
        PGD --- INIT
        BANK --> PGD
        DRAIN --> BANK
        MCP --> BANK
        MCP --> QD
        AAPI --> MCP
    end

    subgraph c2[Kind cluster: modern-core]
        MC[modern core · :8091]
        MCPG[core Postgres]
        MC --> MCPG
    end

    BANK -->|Ledger port · endpoints tmpl| MC
    UIsvc[Next.js UI · NodePort 30300→3000] --> BANK

    classDef iso fill:#eef,stroke:#88a;
    class c1,c2 iso;
```

The `modern-core` cluster is fully separate from `nano-bank`; the bank reaches it through
the [[Accounting-Core-Kernel-Split|Ledger port]], wired by
`k8s/modern-core-endpoints.yaml.tmpl`.

---

## Manifests (`k8s/`)

| Manifest | Role |
|----------|------|
| `kind-cluster-config.yaml` | Kind node + port mappings |
| `postgres-namespace.yaml` | the `nano-bank` namespace |
| `postgres-secret.yaml` | DB credentials |
| `postgres-configmap.yaml` | tuned PostgreSQL config + the DDL scripts |
| `postgres-pvc.yaml` | 10 GB persistent volume |
| `postgres-deployment.yaml` / `postgres-service.yaml` | PostgreSQL 16 + ClusterIP/NodePort (`30432`) |
| `init-db-job.yaml` | runs all DDL (`00_init` → `13_interest_accruals`) in order |
| `bank-api-deployment.yaml` | the Rust API |
| `interac-notification-drainer-cronjob.yaml` | drains the Interac notification outbox → [[Payment-Rails|Interac]] |
| `modern-core-endpoints.yaml.tmpl` | points the bank at the core in the other cluster |

PostgreSQL is banking-tuned (256 MB shared_buffers, WAL, audit logging, Toronto timezone,
SCRAM-SHA-256), non-root, with health checks and a PVC.

---

## Deploy flow

```mermaid
sequenceDiagram
    autonumber
    participant Dev
    participant Kind
    participant K as kubectl
    participant Job as init-db Job
    Dev->>Kind: kind create cluster (nano-bank + modern-core configs)
    Dev->>K: ./k8s/deploy.sh  (or scripts/deploy-all.sh for the whole stack)
    K->>K: apply secret · configmap · pvc · postgres
    K->>Job: run DDL 00→13
    Job-->>K: schema ready
    K->>K: apply bank-api · drainer cronjob · agent stack · UI
    Note over Dev,K: agent/k8s/deploy.sh mints nano-agent-secrets from a gitignored .env
```

- **`scripts/deploy-all.sh`** brings up the whole thing across both clusters.
- **`k8s/deploy.sh`** does Postgres + the DDL init Job.
- **`agent/k8s/deploy.sh`** builds+loads the agent images and mints secrets from `.env`.
- DB host on the developer machine is **`::1:5432`** (IPv6) after `port-forward` — *not*
  `127.0.0.1` (dead docker-proxy). The UI is reachable via NodePort `30300→3000`.

---

## Test harness (`testing/`)

Not Rust tests — a set of **Python containers** that drive the live API:

| Component | Role |
|-----------|------|
| `generator/generate_customers.py` | seeds fake Canadian customers + accounts via the API |
| `visa/visa_simulator.py` | drives the card `authorize → capture → settle` loop |
| `interac/interac_simulator.py` | plays the Interac network (inbound / settle) |
| `aft/aft_simulator.py` | plays the bank cutoff + ACSS batch settlement |
| `lynx/lynx_simulator.py` | plays the Lynx RTGS network |
| `viewer/app.py` | **Streamlit live dashboard** on `:8504`, with a tab per rail |

Helper scripts: `run-testing.sh` / `stop-testing.sh`, `cleanup.sh` (TRUNCATE customers
CASCADE — system GL accounts self-heal), `demo.sh`, and cross-backend smoke tests
`verify-gl-expansion.sh` / `verify-nim-engine.sh` (run once per `CORE_BACKEND`). An
in-cluster **E2E** (`testing/e2e/e2e_test.sh`) runs seed → ask → propose → confirm against
the [[Agentic-Layer|agent]].

## Bruno & demos
- **`bruno/`** — a full API collection grouped by area (Health, Customers, Accounts,
  Cards, Transactions, Agents, Interac, AFT, Lynx). `.bru` files need `body: json` +
  `auth: inherit` declared **inside the `post {}` block**.
- **`demos/`** — guided walkthroughs: `01-onboarding`, `02-simulator`, `03-manager-chat`,
  `04-external-agent`.

## Where to go next
- The two GL cores this platform isolates: **[[Accounting-Core-Kernel-Split]]**
- What the drainer cronjob services: **[[Payment-Rails]]**
- The agent stack deployed here: **[[Agentic-Layer]]**
