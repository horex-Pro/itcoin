# itcoin: System Architecture

## 1. Shape of the system

itcoin is a **modular monolith**: one NestJS API, one Next.js frontend and one MongoDB database, all on the owner's computer (D-010, D-075). There are no microservices, queues, caches or workers beyond the backend process itself.

```mermaid
flowchart LR
  subgraph Owner's computer
    B[Browser] -->|pages| F[Next.js frontend :3000]
    B -->|JSON + httpOnly cookies| A[NestJS API :4000 /api/v1]
    A --> M[(MongoDB :27017\nsingle-node replica set\ninstalled locally)]
  end
  A -->|every 15 s| BN[Binance data-api]
  A -->|every 15 s| XS[xaus.com spot]
  A -->|every 15 s| WX[Wallex markets]
  A -->|SMTP| SM[Owner's SMTP account]
```

- The browser calls the API directly with TanStack Query (D-076). Next.js serves pages only; it does not proxy API calls.
- Cookies set by `localhost:4000` are sent to `localhost:4000` from pages on `localhost:3000`. Both are the same *site*, so SameSite=Lax cookies work. CORS allows only `http://localhost:3000`, with credentials.

## 2. Repository layout

```text
itcoin/
├── docs/                      ← this package
├── backend/                   ← NestJS (Nest CLI layout)
│   ├── src/
│   │   ├── main.ts            ← global prefix /api/v1, CORS, cookie parser, validation pipe, Swagger at /api/docs
│   │   ├── app.module.ts
│   │   ├── config/            ← env loading + validation
│   │   ├── common/            ← money helper, DomainError, exception filter, pagination, current-user decorator
│   │   ├── database/          ← Mongoose connection, runInTransaction helper
│   │   ├── auth/              ← register, OTP, login, refresh, logout, me, guards, sessions
│   │   ├── mail/              ← Nodemailer transport + test inbox
│   │   ├── users/             ← user model, queries, admin seed
│   │   ├── assets/            ← catalogue seed, enable/disable
│   │   ├── prices/            ← providers, scheduler, calculator, charts, metal snapshots
│   │   ├── wallet/            ← balances + ledger (only writer of both)
│   │   ├── transactions/      ← transactions collection (only writer) + history queries
│   │   ├── deposits/          ← deposit create, callback, expiry
│   │   ├── mock-gateway/      ← simulated external payment gateway
│   │   ├── trades/            ← preview + execute for Buy, Sell, Convert
│   │   ├── admin/             ← admin endpoints
│   │   └── audit/             ← audit log writer
│   └── test/                  ← integration tests (Jest + Supertest)
└── frontend/                  ← Next.js (App Router)
    ├── src/app/               ← routes (see 10 §4)
    ├── src/components/        ← ui/ (shadcn), layout/, prices/, trade/, wallet/, admin/
    ├── src/lib/               ← api client, query keys, formatters, digit conversion
    └── e2e/                   ← Playwright tests (D-083, D-087)
```

## 3. Backend modules and boundaries

| Module | Owns (writes) | Uses | Exposes |
|---|---|---|---|
| config | – | – | Typed config values |
| common | – | – | `Money` helper (decimal.js), `DomainError`, exception filter, pagination |
| database | – | Mongoose | `runInTransaction(fn)` |
| users | `users` | – | `UsersService` (find, create, status changes) |
| mail | – | Nodemailer | `MailService.sendOtp(email, code)`; test inbox when `NODE_ENV=test` |
| auth | `sessions`, `email_otps` | users, mail | Auth endpoints, `AuthGuard`, `RolesGuard`, `@CurrentUser()` |
| assets | `assets` | – | `AssetsService` (list, get, isEnabled) |
| prices | `price_sources`, `metal_price_snapshots` | assets | `PricesService.getCurrent(code)`, `getRate()`, chart service, public endpoints |
| wallet | `balances`, `ledger_entries` | – | `WalletService.credit(...)`, `debit(...)` (session-aware), balance queries |
| transactions | `transactions` | – | `TransactionsService.create(...)` (session-aware), history queries |
| mock-gateway | `mock_gateway_payments` | – | Gateway page endpoints, `MockGatewayService.verify(ref)` |
| deposits | – (writes through transactions + wallet) | mock-gateway, wallet, transactions | Deposit endpoints, expiry job |
| trades | `trade_previews` | prices, assets, wallet, transactions | Preview and execute endpoints |
| audit | `audit_logs` | – | `AuditService.record(...)` (session-aware) |
| admin | – | users, auth (revoke sessions), wallet, transactions, assets, audit | Admin endpoints |

Rules:
- **Only `wallet` writes balances and ledger entries.** Every credit or debit writes both in the caller's transaction session.
- **Only `transactions` writes the `transactions` collection.**
- A module uses another only through its exported service, never through its Mongoose model.

## 4. Key flows

### 4.1 Price pipeline (09)

```mermaid
sequenceDiagram
  participant S as Scheduler (15 s)
  participant P as PricesService
  participant DB as MongoDB
  S->>P: tick
  par
    P->>Binance: GET ticker/price?symbols=[17 pairs]
    P->>xaus: GET /api/v1/spot
    P->>Wallex: GET /v1/markets
  end
  P->>P: validate + normalise each response (failed source keeps its last data)
  P->>DB: upsert price_sources (one doc per successful source, with fetchedAt)
  P->>P: recompute in-memory Toman prices + stale flags
  Note over P: every 20th tick (5 min): save gold/silver snapshot
```

### 4.2 Login and silent refresh (07)

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as API
  B->>A: POST /auth/login {email, password}
  A-->>B: Set-Cookie access_token (15 min), refresh_token (30 d, path /api/v1/auth)
  B->>A: GET /wallet (cookie)
  A-->>B: 401 TOKEN_EXPIRED (after 15 min)
  B->>A: POST /auth/refresh (refresh cookie)
  A-->>B: new access + new refresh cookies (old refresh hash replaced)
  B->>A: retry GET /wallet
```

The frontend keeps **one shared in-flight refresh promise**, so many parallel 401s cause only one refresh call.

### 4.3 Deposit (08 §5)

```mermaid
sequenceDiagram
  participant B as Browser
  participant D as Deposits
  participant G as MockGateway
  participant W as Wallet
  B->>D: POST /deposits {amount}
  D->>G: create payment (ref, amount, expiresAt)
  D-->>B: {redirectUrl: /mock-gateway/<ref>}
  B->>G: Pay / Cancel / Fail
  G-->>B: {returnUrl: /wallet/deposit/result?ref=<ref>}
  B->>D: POST /deposits/callback {ref}
  D->>G: verify(ref)  (server side; the browser's word is ignored)
  D->>W: in one transaction: PENDING→SUCCESS, credit TMN, ledger DEPOSIT
  D-->>B: {status: SUCCESS}
```

### 4.4 Trade (08 §6)

```mermaid
sequenceDiagram
  participant B as Browser
  participant T as Trades
  B->>T: POST /trades/preview {type, assets, amount}
  T-->>B: {previewId, pay, fee, receive, prices}
  B->>T: POST /trades/execute {previewId, prices}
  alt prices differ from current
    T-->>B: 409 PRICE_CHANGED {new prices, new amounts}
    B->>T: POST /trades/execute {previewId, new prices}  (user confirmed again)
  end
  T->>T: one transaction: consume preview, debit, credit, ledger, transaction record
  T-->>B: 201 {transaction}
```

## 5. Consistency, idempotency and concurrency

| Concern | Design |
|---|---|
| Atomic money movement | `runInTransaction` opens a Mongoose session and runs all writes of one operation in a MongoDB transaction (D-042). |
| No read-modify-write | A debit is one conditional update: match `{userId, assetCode, amount ≥ x}`, `$inc amount by −x`, return the new document. No match = `INSUFFICIENT_BALANCE`, and the whole transaction aborts. A credit is an upsert with `$inc`. MongoDB supports `$inc` on Decimal128. |
| Balance after | The ledger entry stores `balanceAfter` from the document returned by the same update. |
| Transient errors | `TransientTransactionError` is retried, up to 3 attempts in total, with the whole function. `UnknownTransactionCommitResult` retries only the commit. |
| Duplicate deposit credit | Inside the transaction, the deposit's status changes with a conditional update `status: PENDING → SUCCESS`. A second callback finds no PENDING record and returns the current status without crediting. |
| Duplicate trade | Executing consumes the preview with a conditional update (`consumedAt: null` → now) inside the transaction. A repeat or concurrent request finds it consumed and gets the **original transaction back with HTTP 200** (idempotent replay). `transactions.previewId` is unique as a final guard. |
| Concurrent trades on one balance | Two transactions touching the same balance document conflict. MongoDB aborts one with a transient error; it is retried and then sees the updated balance. |
| Partial failures | Any error inside the function aborts the transaction, so nothing is written. Provider calls never happen inside a transaction. |

## 6. Error handling

- Domain errors are thrown as `DomainError(code, httpStatus, persianMessage, details?)`.
- A global exception filter turns every error into `{"error": {"code", "message", "details"}}` (06 §2).
- Validation errors become `VALIDATION_ERROR` (400), with `details.fields` listing field names and reasons.
- Anything unexpected becomes `INTERNAL_ERROR` (500). It is logged with a stack trace on the server and never sent to the client.

## 7. Configuration

All configuration comes from `backend/.env` (validated at startup; the app refuses to start if a required value is missing) and `frontend/.env.local`. The variables are listed in `15-deployment-and-delivery.md` §3. Business constants (spread 0.01, Convert fee 0.02, stale 300 s, refresh 15 s, minimum trade 100,000) live in one typed config file in `backend/src/config/` (D-060). They are not editable at runtime.

## 8. Scheduled jobs (@nestjs/schedule, D-079)

| Job | Interval | Work |
|---|---|---|
| Price fetch | 15 s | Fetch 3 sources and recompute prices (09 §4) |
| Metal snapshot | 5 min (every 20th price tick) | Save gold and silver USD per gram for the 24 h chart (D-081) |
| Deposit expiry | 1 min | Mark PENDING deposits past `expiresAt` as EXPIRED (D-039) |

Old previews, OTPs, sessions and snapshots are removed by MongoDB TTL indexes (05). No job is needed for them. Jobs are disabled in test mode; tests trigger the work directly.

## 9. Caching

In-memory only, in the single backend process. No Redis (B-013).
- Latest computed prices: replaced on each tick and reloaded from `price_sources` on startup.
- Chart data: 60 s per (asset, range).

## 10. API conventions

- Prefix `/api/v1`. A breaking change would get `/api/v2` (not needed in the MVP).
- JSON only. Money and prices are **decimal strings**, never JSON numbers. Times are ISO 8601 in UTC; the frontend formats them as Jalali in Tehran time.
- Swagger UI at `/api/docs`, generated from DTO decorators (D-080).

## 11. Frontend data layer

| Concern | Rule |
|---|---|
| HTTP client | One `apiFetch` wrapper: base URL from env, `credentials: 'include'`, JSON, typed errors from the error envelope. |
| 401 handling | On `TOKEN_EXPIRED`, call the shared refresh once and retry once. If the refresh fails, clear cached user data and go to `/login`. |
| Query keys | Central `queryKeys` object, e.g. `['prices']`, `['wallet']`, `['transactions', filters]`, `['chart', code, range]`, `['me']`. |
| Polling | `prices` and `wallet` refetch every 15 s while the page is visible (D-022). Charts do not poll. |
| Mutations | Trades, deposits and admin actions use `useMutation`. On success they invalidate `wallet`, `transactions` and, for admin actions, the affected admin queries. |
| Forms | React Hook Form with schema validation matching the backend rules. The server remains the authority. |
| Route protection | `useMe()` on protected layouts. 401 → `/login`. Wrong role → the user's home page (`/dashboard` or `/admin`). The backend enforces all access. |

## 12. Extension points (not built in the MVP)

- `PriceProvider` interface per source, so a provider can be replaced without touching the calculator.
- A gateway adapter interface in `deposits`, so the mock gateway could be swapped for a real one later.
