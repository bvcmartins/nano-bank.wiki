# Core API

The **front door** of nano-bank: a Rust [`axum 0.7`](https://github.com/tokio-rs/axum)
service on `:8081`, over a PostgreSQL 16 double-entry ledger, talking to a general-ledger
core through the [[Accounting-Core-Kernel-Split|Ledger port]]. Repo: `nano-bank`, code
under `api/`.

> **Design stance.** There is deliberately **no ORM, no repository layer, no service
> layer** — those modules exist as empty placeholders. All SQL is inline in the
> handlers via `sqlx::query_as`. The database (schema + triggers) is treated as the
> real domain model; handlers are thin.

---

## Architecture

```mermaid
flowchart TB
    subgraph client[Client]
        C[HTTP request]
    end

    subgraph app[api/ · Rust · axum · :8081]
        direction TB
        MW["Middleware stack (tower)<br/>Trace · Compression · Timeout 30s · BodyLimit 10MB · CORS"]
        R[Router<br/>main.rs · nested route groups]
        subgraph H[handlers/*]
            AUTH[auth]
            CUST[customers]
            ACCT[accounts]
            TXN[transactions]
            CARDS[cards]
            RAILS[interac · aft · lynx]
            FIN[finance]
            AGENTS[agents · mandates · agent_api · approvals]
        end
        STATE["AppState { PgPool, Settings }"]
        ERR["AppError → JSON { error: { code, message, details } }"]
        UTILS[utils: jwt · password argon2 · validation]
        PORTS[Ledger port · Rail port · FraudCheck port]
    end

    subgraph data[Data & cores]
        PG[(PostgreSQL 16<br/>ledger · :5432)]
        CORE[GL core<br/>:8091 / :8090]
        FE[Fraud engine<br/>external]
    end

    C --> MW --> R --> H
    H -->|State extractor| STATE
    H -->|inline sqlx| PG
    H --> PORTS
    PORTS --> CORE
    PORTS -.screen.-> FE
    H -.errors.-> ERR
    H --> UTILS
```

### Module map (`api/src/`)

| Module | Responsibility |
|--------|----------------|
| `main.rs` | Builds `Settings`, the `PgPool`, the router (nested route groups), and the middleware stack; binds `:8081`. |
| `handlers/` | One file per resource. Each exposes a `*_routes()` `Router` and handler fns `(State<AppState>, Json<Req>) -> Result<(StatusCode, Json<Resp>), AppError>`. |
| `handlers/mod.rs` | Defines **`AppState`** — a cloned `PgPool` + `Settings`, injected via axum's `State` extractor. |
| `models/` | Request/response and `FromRow` types. |
| `middleware/` | Auth extractors (customer / service / agent token guards). |
| `ledger/` | The **`Ledger` port** + modern/legacy adapters → [[Accounting-Core-Kernel-Split]]. |
| `rails/` | The **`Rail` port** + adapters → [[Payment-Rails]]. |
| `fraud/` | The **`FraudCheck` port** → [[Fraud-Gate]]. |
| `finance/` | The **NIM engine** internals → [[Finance-NIM-Engine]]. |
| `errors/` | `AppError` + `IntoResponse`. |
| `config/` | `Settings` structs + `default.toml`. |
| `utils/` | `jwt`, password hashing (argon2), input validation. |
| `services/`, `repositories/` | **Intentionally empty** placeholders. |

---

## Request lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant MW as Middleware (tower)
    participant Guard as Auth extractor
    participant H as Handler
    participant PG as PostgreSQL
    participant Trig as Triggers
    participant Core as GL core (port)

    Client->>MW: HTTP request
    MW->>MW: Trace · gunzip · 30s timeout · 10MB cap · CORS
    MW->>Guard: (protected routes) verify JWT, extract role/customer
    Guard-->>Client: 401/403 on bad or wrong-plane token
    Guard->>H: State<AppState> + typed Json body
    H->>H: payload.validate()
    H->>PG: inline sqlx query_as (bind params)
    PG->>Trig: INSERT fires balance/validate triggers
    Trig-->>PG: reject if unbalanced / constraint hit
    opt money crosses the GL
        H->>Core: post_entry() through Ledger/Rail port
        Core-->>H: posted doc id (or 503 → whole tx rolls back)
    end
    PG-->>H: rows
    H-->>Client: (StatusCode, Json<Resp>)
    Note over H,Client: on error → AppError::into_response()<br/>{ "error": { code, message, details } }
```

---

## Components in detail

### Middleware stack
Applied in `main.rs` as a `tower` `ServiceBuilder`: **`TraceLayer`** (structured request
tracing), **`CompressionLayer`** (gzip responses), **`TimeoutLayer`** (30s), a **10 MB
`DefaultBodyLimit`**, and **CORS**. `ConnectInfo<SocketAddr>` is enabled so handlers such
as `login` can see the client IP for lockout/audit.

### AppState & the database pattern
`AppState { pool: PgPool, settings: Settings }` is cloned into every handler. There is no
repository indirection: handlers run raw SQL and **map Postgres error codes to HTTP
statuses** directly — `23505` → `409 Conflict` (unique), `23503` → `400` (FK),
`23514` → `400` (CHECK). The double-entry invariant is enforced in the database, not the
app: both legs are inserted in one multi-row `INSERT` (see [[Ledger-and-Schema]]).

### Error model
`AppError` (in `errors/`) is the single error type. Variants include `Database`,
`Authentication`, `RateLimit`, `Conflict`, `BadRequest`, `NotFound`. `IntoResponse`
serialises every error uniformly as `{ "error": { "code", "message", "details" } }`, so
clients get one predictable envelope.

### Configuration
Layered, in order: `config/default.toml` → `config/{RUN_MODE}.toml` → `config/local.toml`
→ environment. Env overrides use the prefix **`NANO_BANK__`** with `__` as the nesting
separator (e.g. `NANO_BANK__DATABASE__HOST`, `NANO_BANK__SERVER__PORT=8082` to run a
second instance). **Gotcha:** the local DB host is **`::1`** (IPv6 loopback), *not*
`127.0.0.1` — a dead docker-proxy listens on the IPv4 side after `kubectl port-forward`.

### Authentication & the three token planes
One HMAC signing key, one `Claims` shape, **three `TokenRole`s** — the plane is a claim,
not a separate key:

| Token | Minted by | Role | Used by |
|-------|-----------|------|---------|
| **Access (customer)** | `POST /api/v1/auth/login` (+ `refresh`) | `Customer` | end users / the UI, scoped to their own `customer_id` |
| **Service** | `POST /api/v1/auth/service-token` | `Service` | back-office / network simulators / cron (rail `network/*` + `admin/*`, finance batches) |
| **Agent** | `POST /api/v1/auth/agent-token` | `Agent` | third-party agents acting under a **mandate** → [[Agentic-Layer]] |

`login` enforces a **per-email lockout** (count of recent `failed_login_attempts` vs
`security.max_login_attempts` over `lockout_duration`), verifies the password with
**argon2**, and records every failure with IP + user-agent. `refresh` rotates the
access/refresh pair; `logout` invalidates the session.

### Route groups (nested in `main.rs`)

| Prefix | Handler | Purpose |
|--------|---------|---------|
| `/health`, `/docs`, `/app` | health / docs / app | liveness, API docs, agent-consent page |
| `/api/v1/auth` | auth | login / refresh / logout / service-token / agent-token / agent-mandates |
| `/api/v1/customers` | customers | create, profile (get/put), KYC document upload |
| `/api/v1/accounts` | accounts | create/list, get, balance |
| `/api/v1/transactions` | transactions | deposit / withdrawal / transfer / history / get / reverse |
| `/api/v1/cards` | cards | authorize / capture / settle → [[Payment-Rails]] |
| `/api/v1/interac`, `/aft`, `/lynx` | rails | the three external rails → [[Payment-Rails]] |
| `/api/v1/finance` | finance | accrue / capitalise → [[Finance-NIM-Engine]] |
| `/api/v1/ledger` | ledger | journal post / balances → [[Accounting-Core-Kernel-Split]] |
| `/api/v1/agents`, `/mandates`, `/agent`, `/approvals` | agent plane | mandated-agent surface → [[Agentic-Layer]] |
| `/api/v1/security` | security | sessions / devices (**stub**) |

### What is / isn't implemented
**Done:** auth (login/refresh/logout/service-token/agent-token), customers, accounts,
transactions (deposit/withdrawal/transfer/history/reverse), cards, all rails, finance,
ledger, the agent plane. **Still stubbed:** `security` (sessions/devices) and a few `GET`
endpoints that return a static `"… endpoint - TODO: implement"` string.

---

## Where to go next
- The data model and triggers underneath: **[[Ledger-and-Schema]]**
- How GL posts leave the app: **[[Accounting-Core-Kernel-Split]]**
- The rails, finance, fraud, and agent surfaces each have their own page (sidebar).
