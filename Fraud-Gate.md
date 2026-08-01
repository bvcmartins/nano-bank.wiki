# Fraud Gate

A **screen-before-act seam** built as a port, mirroring the Ledger and Rail ports. The
[[Core-API]] asks an external **fraud engine** for a decision before committing a risky
action; a `FraudDecision` then gates the flow. The engine itself is an external service —
what lives on `main` is the **port, the HTTP adapter, a fail-open default, and the
wiring**. Code: `api/src/fraud/` (`mod.rs` = port/types, `engine.rs` = HTTP adapter,
`noop.rs` = default, `gate.rs` = the call site helper).

---

## Architecture

```mermaid
flowchart TB
    subgraph app[nano-bank · :8081]
        H[Handler about to act<br/>transfer · e-transfer · agent transfer]
        GATE["gate.rs<br/>Screening · FraudLink"]
        PORT{{"FraudCheck port (trait)<br/>fn check(FraudRequest) -> FraudDecision"}}
        H --> GATE --> PORT
        subgraph adapters[Adapters]
            ENG["EngineFraudCheck<br/>HTTP · base_url · token · timeout_ms"]
            NOOP["NoopFraudCheck<br/>default · fails open"]
        end
        PORT --> ENG
        PORT --> NOOP
    end
    FE[[External fraud engine<br/>risk scoring — not in this repo]]
    ENG --HTTP--> FE
```

### The port and its decision (`api/src/fraud/mod.rs`)

```rust
pub trait FraudCheck: Send + Sync {
    async fn check(&self, req: FraudRequest) -> Result<FraudDecision, FraudCheckError>;
}

pub enum FraudAction { Allow, Block, HoldReview, Challenge, DelayAndWarn }

pub struct FraudDecision {
    pub decision_id: Uuid,
    pub action: FraudAction,
    pub engine_mode: String,
    pub message_for_customer: Option<String>,
}
```

- **`FraudAction`** — the five outcomes: `Allow` (proceed), `Block` (refuse),
  `HoldReview` (park for a human), `Challenge` (step-up), `DelayAndWarn` (proceed but
  flag).
- **`FraudRequest`** carries the action context; **`FraudSessionCtx`** and
  **`FraudAgentCtx`** attach who's acting. `FraudAgentCtx` includes `cap_override` /
  `approval_latency` — describing the one agent flow that carries a session: a parked,
  over-cap agent transfer the customer approved later → [[Agentic-Layer]].
- **`FraudCheckError`** — `Timeout`, `Transport(..)`, or `Backend { status, body }` (a 4xx
  from the engine is a bank-side contract bug, logged loudly and treated like an outage by
  the failure matrix).

---

## Functional flow

```mermaid
sequenceDiagram
    autonumber
    participant H as Handler
    participant Gate as gate.rs (Screening)
    participant Port as FraudCheck
    participant Eng as Engine adapter
    participant FE as Fraud engine

    H->>Gate: build FraudRequest (+ session / agent ctx)
    Gate->>Port: check(req)
    Port->>Eng: (engine mode) HTTP with base_url + bearer token, timeout
    Eng->>FE: score
    alt engine replies
        FE-->>Eng: decision
        Eng-->>Gate: FraudDecision
    else timeout / transport / backend error
        Eng-->>Gate: FraudCheckError → fail-open per failure matrix
    end
    Gate-->>H: FraudLink (decision_id + metadata to persist)
    alt Allow / DelayAndWarn
        H->>H: proceed (record decision on the transaction)
    else Block / HoldReview / Challenge
        H-->>H: refuse / park / step-up (customer message)
    end
```

`FraudLink` (`gate.rs`) is what the handler persists: a `decision_id` + `metadata()` blob
recorded on the action so every screened operation is auditable back to the engine's
verdict. `Screening::customer(session_id)` builds the customer-side screening context.

---

## Components in detail

| Component | Role |
|-----------|------|
| **`FraudCheck` (trait)** | The port. One method: `check(FraudRequest) -> FraudDecision`. |
| **`EngineFraudCheck`** | HTTP adapter to the external engine — constructed with `base_url`, service `token`, and a `timeout_ms`. |
| **`NoopFraudCheck`** | Default when no engine is configured — **fails open** (allows), so the bank keeps working without the engine. |
| **`Screening` / `FraudLink`** (`gate.rs`) | Call-site helpers: build the request context, carry the decision id + persistable metadata back to the handler. |
| **Failure matrix** | Timeouts / transport / backend errors are treated uniformly as an outage and fail open, rather than blocking legitimate customers on an engine hiccup. |

---

## Status
The **port, adapters, gate, and decision model are on `main`**; the risk-scoring **engine
is an external service** (not in this repo) and is listed as planned/external on the
[[Home|overview]].

## Where to go next
- The agent step-up flow that feeds `FraudAgentCtx`: **[[Agentic-Layer]]**
- The actions being screened: **[[Payment-Rails]]**, **[[Core-API]]**
