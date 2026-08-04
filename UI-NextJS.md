# UI (Next.js)

A **Next.js (App Router)** customer web app for nano-bank, on `:3000`. Its defining trait
is that **auth logic never lives in the browser** — sign-up, sign-in, logout, and token
refresh are all **server actions** that call the [[Core-API]] and store tokens in
`httpOnly` cookies. Code: `ui/` (TypeScript). Requires Node ≥ 20.9.

---

## Architecture

```mermaid
flowchart TB
    subgraph browser[Browser]
        PAGES["/ splash · /auth/signup · /auth/signin<br/>/dashboard + /dashboard/accounts + /dashboard/credit (protected)<br/>/privacy · /terms · /health"]
        HF[Header/Footer<br/>auth-aware]
        TC[TokenCountdown<br/>client component]
    end
    subgraph server[Next.js server · :3000]
        PROXY["proxy.ts<br/>edge gate on /dashboard/:path*<br/>(cookie-presence check only)"]
        ACT["actions/auth.ts (server actions)<br/>signup · signin · logout · refresh"]
        JWTLIB["lib/jwt.ts<br/>decode exp claim server-side"]
        COOKIE[(httpOnly cookies<br/>access_token · refresh_token)]
    end
    API[nano-bank API · :8081<br/>/api/v1/auth/* · /customers · /accounts]

    PAGES --> PROXY
    PAGES --> ACT
    PAGES -->|/dashboard · /accounts · /credit<br/>server-side fetch| API
    ACT --> API
    ACT --> COOKIE
    PAGES -->|/dashboard load| JWTLIB
    JWTLIB --> TC
    TC -->|exp hits 0| ACT
```

---

## Auth flow

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant P as proxy.ts (edge)
    participant S as Server action
    participant API as nano-bank API :8081
    B->>P: GET /dashboard
    P-->>B: no access_token cookie → bounce to /auth/signin
    B->>S: signin(email, password)
    S->>API: POST /api/v1/auth/login
    API-->>S: access_token + refresh_token
    S->>B: set httpOnly cookies; redirect /dashboard
    B->>S: /dashboard load → verify server-side
    S->>API: GET /api/v1/customers/profile (with access token)
    API-->>S: 200 → render; decode exp → TokenCountdown
    Note over B,S: countdown hits 0 → refreshSessionAction()<br/>POST /api/v1/auth/refresh → rotate cookies
    B->>S: logout → POST /api/v1/auth/logout; clear cookies
```

---

## Components in detail

### Pages
`/` splash · `/auth/signup` + `/auth/signin` (registration/login forms) · `/dashboard`
(protected; shows a `loading.tsx` skeleton during the session check) · `/privacy` +
`/terms` (static) · `/health` (pings the API's `/health`).

### Account & credit dashboards (PR #42)
`/dashboard` and its children render the customer's accounts by calling
**`GET /api/v1/accounts`** server-side (Bearer token pulled from the session cookie), then
splitting the result by `account_type` (`chequing` / `savings` / `credit_card` — snake_case,
matching the API's serde enums). Every one of these pages calls `requireSession()` first, so
**the three-layer gate applies unchanged**. Money fields arrive as JSON **strings**
(`rust_decimal`) and are parsed with `parseFloat(x || "0")`.

- **`/dashboard`** — snapshot with two linked cards: *Cash & Savings* (summed
  `chequing`+`savings` balances + active-account count) and *Credit Cards* (total used
  balance + card count).
- **`/dashboard/accounts`** — Cash & Savings list; per-account balance, type, and a `status`
  badge (`active` / `frozen`).
- **`/dashboard/credit`** — Credit-card list. `GET /api/v1/accounts` returns the lightweight
  `AccountSummary` (no limit/available fields), so this page **fans out one
  `GET /api/v1/accounts/:id` per card** to read `overdraft_limit` (which doubles as the credit
  limit) and available balance — an **N+1 fetch**, accepted as a known cost for now.
- **`/dashboard/accounts/create` · `/dashboard/accounts/[id]` · `/dashboard/credit/[id]`** —
  **placeholder templates** (back-link + heading/ID only); forms and detail views are not yet
  wired to the API.

### Server-side auth (`src/actions/auth.ts`)
Sign-up, sign-in, logout, refresh are **Next server actions** calling
`/api/v1/auth/*` + `/api/v1/customers` directly. On sign-in the API's `access_token` /
`refresh_token` are stored as **`httpOnly` cookies** — never exposed to client JS.

### The three-layer gate
1. **`src/proxy.ts`** — a cheap **edge-level** gate on `/dashboard/:path*`: bounces
   requests with *no* `access_token` cookie before they reach the page. **Presence check
   only, not authoritative.**
2. **`/dashboard` server verify** — on every load, verifies the access token server-side
   against `GET /api/v1/customers/profile`, redirecting to `/auth/signin` if missing or
   rejected.
3. **`TokenCountdown`** — `/dashboard` decodes the token's `exp` claim server-side
   (`src/lib/jwt.ts`) and hands it to this client component, which ticks down every second
   and, at zero, calls `refreshSessionAction` to silently rotate the pair. If the refresh
   token itself is invalid/expired, the user goes back to `/auth/signin`.

### Shared UI
`Header` / `Footer` (`src/components/`) are shared; `Header` is auth-aware ("Sign In" when
signed out; "Dashboard" + "Log out" when a session is active).

### Config & run
`NEXT_PUBLIC_API_BASE_URL=http://localhost:8081` in `ui/.env`. Dev: `npm install &&
npm run dev`, open `http://localhost:3000`, `/health` to confirm API reachability.

## Known gaps (from `ui/README.md`)
- **Multi-tab is silently broken:** two dashboard tabs race on refresh — whichever
  refreshes first invalidates the token the other is about to send, bouncing the second to
  sign-in.
- **Zero tests** yet — Playwright golden-path (signup → signin → countdown → logout) is the
  intended next step.
- `lucide-react` is added but unused; "Learn More" on the splash is a dead link.
- **Account/credit detail + create pages are placeholders** — `/dashboard/accounts/create`,
  `/dashboard/accounts/[id]`, `/dashboard/credit/[id]` render only chrome; no forms or
  per-account data yet.
- **Credit dashboard is N+1** — one `GET /api/v1/accounts/:id` per card to fetch limits.
- **Fetch errors conflate 401 and infra failures** — the account snapshot/list fetches set a
  single `fetchError` flag for any non-OK response and show one generic "make sure the API
  server is running" message, rather than distinguishing "unauthorized" from "error" the way
  `lib/session.ts`'s `verifySession` does. Low impact (a token would have to expire in the
  window just after `requireSession()`), but it reverses that deliberate distinction.

## Where to go next
- The auth endpoints it drives: **[[Core-API]]**
- How it's deployed alongside the API: **[[Platform-k8s-and-Testing]]**
