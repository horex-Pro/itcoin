# itcoin: Development Tasks

One builder agent works through the subtasks in order (D-093). The 20 tasks are split into **80 small subtasks**. No work subtask is longer than 0.30 h, and most take 0.10–0.20 h (the 0.80 h reserve in T-20.2 is not a work item). Every subtask names its **model and effort** (D-099) and a check that says when it is done (D-100).

- **Total: 12.65 agent-hours**, against a limit of about 12.7 h (D-092). The split does not change any task total.
- **Checklist:** `TASKS.md` in the project root lists every subtask with a checkbox. The builder ticks it and writes the hours used (14 §6).
- **Commit:** one commit per subtask, `T-xx.y: <short title>`.
- **Sessions:** run consecutive subtasks of the same task and the same model in one session; start a fresh session when the task or the model changes (14 §9).

## 1. Order of work

```mermaid
flowchart LR
  T01[T-01 Setup] --> T06[T-06 Wallet core] --> T04[T-04 Prices] --> T02[T-02 Auth 1] --> T03[T-03 Auth 2]
  T03 --> T05[T-05 Charts] --> T07[T-07 Deposits] --> T08[T-08 Trades] --> T09[T-09 Admin API]
  T09 --> T16[T-16 Unit tests] --> T17[T-17 Integration tests]
  T17 --> T10[T-10 FE foundation] --> T11[T-11 Public+auth] --> T12[T-12 Dashboard+Market]
  T12 --> T13[T-13 Trade page] --> T14[T-14 Wallet+history] --> T15[T-15 Admin pages] --> T18[T-18 E2E] --> T19[T-19 README]
```

Inside each task, subtasks run in number order. T-20.1 (money-core review) runs right after T-08.3. T-20.2 is spent wherever it is needed.

| Checkpoint | After | The owner sees |
|---|---|---|
| CP-1 | T-04.6 | `GET /api/v1/prices` with 20 assets and real Toman prices; which providers answered |
| CP-2 | T-05.3 | Whether xaus.com has silver daily history (F-008); the owner decides if not |
| CP-3 | T-17.5 | Backend complete, all unit and integration tests green, Swagger at `/api/docs` |
| CP-4 | T-15.4 | All pages in both themes at desktop and phone width |
| CP-5 | T-19.2 | Delivery checklist (15 §9) complete |

## 2. Subtasks

### T-01 Setup — 0.50 h

**Features:** – · **Docs:** 04 §2–§10, 06 §1–2, 15 · **Starts after:** none

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-01.1 | Repo skeleton: `git init`, `backend/` and `frontend/` folders, root `.gitignore` (ignores `.env*` except examples) | 0.05 | Haiku 5.5 · low | – | `git status` is clean; `.env` files are ignored |
| T-01.2 | Backend scaffold: Nest CLI app, `@nestjs/config` with env validation (app refuses to start on a missing value), `backend/.env.example` from 15 §5 | 0.15 | Sonnet 5.5 · medium | T-01.1 | Starting without `JWT_ACCESS_SECRET` fails with a clear message |
| T-01.3 | Backend core wiring: prefix `/api/v1`, CORS for `FRONTEND_ORIGIN` with credentials, cookie-parser, validation pipe (whitelist + forbid unknown), `DomainError`, exception filter with the error envelope, Swagger at `/api/docs`, Mongoose connection to the replica set | 0.20 | Sonnet 5.5 · medium | T-01.2 | Swagger loads; an unknown body field returns `VALIDATION_ERROR` in the envelope; `rs.status()` shows PRIMARY and the backend connects |
| T-01.4 | Frontend scaffold: create-next-app (TypeScript, Tailwind, App Router, `src/`), shadcn/ui init, Vazirmatn, root layout `lang="fa" dir="rtl"`, `frontend/.env.local.example` | 0.10 | Sonnet 5.5 · medium | T-01.1 | `npm run dev` serves an RTL page in Vazirmatn; lint passes in both apps |

### T-02 Auth part 1: register, OTP, verify, resend, mail — 0.45 h

**Features:** AUTH-001, AUTH-002 · **Docs:** 07 §1–2, 05 §2.1–2.2, 06 §3 and §9 · **Starts after:** T-01

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-02.1 | `users` model and `UsersService`; `POST /auth/register` with username/email/password rules, bcrypt, case-insensitive uniqueness | 0.15 | Sonnet 5.5 · high | T-01 | New user is PENDING_VERIFICATION; duplicates give EMAIL_TAKEN / USERNAME_TAKEN |
| T-02.2 | Mail module: Nodemailer from `SMTP_*`, Persian OTP email, development-mode log line, in-memory test inbox and `GET /test/inbox/latest` (test mode only) | 0.10 | Sonnet 5.5 · medium | T-02.1 | Development mode logs the code; in test mode the endpoint returns it; outside test mode the endpoint does not exist |
| T-02.3 | `email_otps` model; code generation (crypto random, SHA-256 stored, newest supersedes older); `POST /auth/verify-email` (10 min, 5 wrong tries) | 0.12 | Sonnet 5.5 · high | T-02.2 | Right code → ACTIVE; 5 wrong → OTP_EXPIRED; after 10 min → OTP_EXPIRED |
| T-02.4 | `POST /auth/otp/resend`: ≥ 60 s apart, ≤ 5 per hour, same answer for any email | 0.08 | Sonnet 5.5 · high | T-02.3 | Within 60 s → OTP_RESEND_TOO_SOON; 6th in an hour → OTP_RESEND_LIMIT |

### T-03 Auth part 2: login, tokens, refresh, logout, guards, limits, admin seed — 0.50 h

**Features:** AUTH-003 to AUTH-006 · **Docs:** 07 §3–§11, 05 §2.3, 06 §3 · **Starts after:** T-02

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-03.1 | `sessions` model; `POST /auth/login`: password check, status errors, access JWT (15 min) + opaque refresh (stored hashed), both httpOnly cookies with the flags in 07 §5 | 0.15 | Opus 5.5 · medium | T-02 | Cookies have the right flags; unverified → EMAIL_NOT_VERIFIED; blocked → ACCOUNT_BLOCKED; wrong password or deleted → INVALID_CREDENTIALS |
| T-03.2 | AuthGuard (JWT → TOKEN_EXPIRED/UNAUTHENTICATED; session not revoked/expired; user ACTIVE on every request), RolesGuard, `@CurrentUser()`, `GET /auth/me` | 0.15 | Opus 5.5 · medium | T-03.1 | Expired access → TOKEN_EXPIRED; a USER on an admin route → FORBIDDEN; an ADMIN on a wallet route → FORBIDDEN |
| T-03.3 | `POST /auth/refresh` (rotation, 30 days from login, no reuse detection) and `POST /auth/logout` (revoke + clear cookies) | 0.10 | Opus 5.5 · medium | T-03.2 | After refresh the old token gives INVALID_REFRESH; after logout the next request is rejected |
| T-03.4 | Throttler limits from 07 §8; admin seed from `.env` (create once, never overwrite) | 0.10 | Sonnet 5.5 · medium | T-03.3 | 11th login in a minute → RATE_LIMITED; a second start leaves the admin unchanged |

### T-04 Assets and prices — 1.00 h

**Features:** ASSET-001, PRICE-001, PRICE-002 · **Docs:** 09, 05 §2.4–2.5, 06 §4 · **Starts after:** T-01 · **Checkpoint:** CP-1 after T-04.6

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-04.1 | Asset catalogue data file: the 20 rows of 09 §2 (code, names, kind, source, symbol, decimals, unit, order) | 0.05 | Haiku 5.5 · low | T-01 | Matches 09 §2 exactly (main model reviews) |
| T-04.2 | `assets` model, startup seed (upsert by code, never overwrites `enabled`), `AssetsService` | 0.10 | Sonnet 5.5 · medium | T-04.1 | 20 assets after start; toggling `enabled` survives a restart |
| T-04.3 | Provider clients for Binance (one batched call), xaus.com and Wallex: 5 s timeout, response validation, normalisation; fake provider for test mode | 0.30 | Opus 5.5 · medium | T-04.2 | Each client returns normalised numbers; a bad or missing field counts as a failed fetch |
| T-04.4 | `price_sources` persistence, startup reload with original `fetchedAt`, 15 s scheduler (off in test mode) | 0.15 | Opus 5.5 · medium | T-04.3 | After a restart prices return with their old timestamps |
| T-04.5 | Calculator (M, B, S, gold 18k, silver, USDT = rate) with 8-dp half-up; staleness (300 s per source; stale rate → all stale); `PricesService` for other modules | 0.30 | Opus 5.5 · medium | T-04.4 | 09 worked example matches to the last digit; staleness rules behave as in 09 §5 |
| T-04.6 | `GET /prices` in the PriceBoard shape (enabled assets only, `sources` block) | 0.10 | Sonnet 5.5 · medium | T-04.5 | Within 30 s of start, 20 items with Toman prices; a disabled asset is absent |

### T-05 Charts and metal snapshots — 0.50 h

**Features:** PRICE-003 · **Docs:** 09 §6–7, 05 §2.6, 06 §4 · **Starts after:** T-04 · **Checkpoint:** CP-2 after T-05.3

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-05.1 | Crypto charts from Binance klines (24h 15m×96, 7d 1h×168, 30d 4h×180), 60 s cache, `GET /prices/:code/chart` | 0.20 | Sonnet 5.5 · medium | T-04 | BTC returns 96/168/180 points; a repeat within 60 s makes no provider call |
| T-05.2 | Gold/silver snapshot every 20th tick (skipped while xaus is stale); metals' 24 h chart from snapshots | 0.15 | Sonnet 5.5 · medium | T-05.1 | A snapshot is stored every 5 min; the 24 h chart reads them |
| T-05.3 | Metals' 7 d / 30 d from xaus.com daily history (confirm the endpoint; stop and ask if silver is missing, F-008); USDT → CHART_NOT_AVAILABLE; `unavailable` flag | 0.15 | Sonnet 5.5 · medium | T-05.2 | Gold 7d/30d return points; USDT → CHART_NOT_AVAILABLE; provider failure with no cache → `unavailable: true` |

### T-06 Wallet core — 0.60 h

**Features:** WALLET-001 · **Docs:** 08 §1–4, 05 §2.7–2.9, 06 §5 · **Starts after:** T-01

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-06.1 | `Money` helper on decimal.js: parse from strings only, floorTo / ceilTo / halfUpTo, Decimal128 conversion | 0.15 | Opus 5.5 · high | T-01 | Helper unit checks pass; no `Number` used for money |
| T-06.2 | `runInTransaction` with retry on TransientTransactionError (3 attempts) and commit retry | 0.10 | Opus 5.5 · high | T-06.1 | A forced error inside rolls everything back |
| T-06.3 | `balances` and `ledger_entries` models; `WalletService.credit` (upsert $inc) and `debit` (conditional match, $inc −x, return new doc), each writing a ledger entry with `balanceAfter` | 0.20 | Opus 5.5 · high | T-06.2 | Overdraw → INSUFFICIENT_BALANCE with nothing written; ledger `balanceAfter` always equals the balance |
| T-06.4 | `transactions` model and `TransactionsService.create` (session-aware); `GET /wallet` with valuation | 0.15 | Opus 5.5 · medium | T-06.3 | `GET /wallet` lists TMN + enabled assets; `totalValueToman` uses non-stale prices only |

### T-07 Deposits and mock gateway — 0.60 h

**Features:** WALLET-002 · **Docs:** 08 §5, 05 §2.9 and §2.11, 06 §6 · **Starts after:** T-06, T-03

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-07.1 | `mock_gateway_payments` model; gateway endpoints: get payment, pay / cancel / fail (refuse after expiry) | 0.15 | Sonnet 5.5 · high | T-06, T-03 | Each action sets its status once; a second action → PAYMENT_NOT_WAITING |
| T-07.2 | `POST /deposits` (whole Toman, 100,000–1,000,000,000; creates PENDING transaction + gateway payment with 30-min expiry) and `GET /deposits/:id` | 0.15 | Opus 5.5 · medium | T-07.1 | Out-of-range or decimal amounts are rejected; response has `redirectUrl` |
| T-07.3 | `POST /deposits/callback`: server-side verify, one transaction (PENDING→SUCCESS, credit TMN, ledger DEPOSIT); PAID before expiry is credited even if late (D-096) | 0.20 | Opus 5.5 · medium | T-07.2 | Pay → balance up by exactly the amount; a repeat callback credits nothing; cancel/fail change no balance |
| T-07.4 | Expiry job every minute: PAID → complete, otherwise EXPIRED | 0.10 | Opus 5.5 · medium | T-07.3 | An unpaid deposit after 30 min → EXPIRED; a paid one → SUCCESS |

### T-08 Trades and history API — 0.90 h

**Features:** TRADE-001, TRADE-002, CONVERSION-001, WALLET-003 · **Docs:** 08 §6, 05 §2.9–2.10, 06 §5 and §7 · **Starts after:** T-04, T-06, T-03

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-08.1 | Pure quote functions: Buy / Sell / Convert formulas, rounding directions, minimum (Toman spent for Buy, D-097), Max rules (08 §6.5) | 0.25 | Opus 5.5 · high | T-06 | All 08 §6.3 worked examples and both Max examples match exactly |
| T-08.2 | `trade_previews` model; `POST /trades/preview` with the 08 §6.1 check order | 0.15 | Opus 5.5 · high | T-08.1 | Each failed check returns its error code; success returns a Quote with `previewId` |
| T-08.3 | `POST /trades/execute`: exact price compare → PRICE_CHANGED (fresh quote, same preview, nothing saved); one transaction: consume preview, debits, credits, ledger entries, transaction record with prices and revenue; replay → 200 original | 0.30 | Opus 5.5 · high | T-08.2 | Changed prices → PRICE_CHANGED, then the new prices succeed; executing twice → one transaction |
| T-08.4 | `GET /transactions`: newest first, 20 per page, filters by type and asset (`assetCodes`) | 0.20 | Sonnet 5.5 · medium | T-08.3 | Filters and pagination return the right rows |

### T-09 Admin API — 0.60 h

**Features:** ADMIN-001 to ADMIN-005 · **Docs:** 11, 06 §8, 08 §7 · **Starts after:** T-03, T-06, T-04, T-08

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-09.1 | Users list (search by prefix, status filter, pagination; deleted hidden unless filtered) and user detail with balances | 0.12 | Sonnet 5.5 · medium | T-08 | Search finds by email or username prefix, any case |
| T-09.2 | Block / unblock / soft delete with session revocation, CANNOT_MODIFY_ADMIN, audit records | 0.15 | Sonnet 5.5 · high | T-09.1 | Blocked user's next request → ACCOUNT_BLOCKED; deleted user can't log in; data unchanged |
| T-09.3 | Toman top-up: one transaction with ADMIN_CREDIT transaction, credit, ledger entry and audit record; limits and reason length | 0.15 | Opus 5.5 · medium | T-09.2 | 1,000,000,000.01 → AMOUNT_OUT_OF_RANGE; a valid top-up writes all four records |
| T-09.4 | Assets list and enable/disable (with audit); all-transactions list with type/status/asset/user/date filters | 0.13 | Sonnet 5.5 · medium | T-09.3 | A disabled asset → ASSET_DISABLED on preview; filters work |
| T-09.5 | Swagger decorators on the admin DTOs | 0.05 | Haiku 5.5 · low | T-09.4 | Admin endpoints are documented in `/api/docs` (main model reviews) |

### T-10 Frontend foundation — 1.00 h

**Features:** UI-001, UI-005 · **Docs:** 10 §1–3, §6–8, §10, 04 §11 · **Starts after:** T-01

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-10.1 | Design tokens and glass utilities for both themes (colours, blur + fallback, radius, spacing, shadows), Vazirmatn weights | 0.20 | Sonnet 5.5 · high | T-01 | Token values match 10 §2; text on glass meets AA contrast in both themes |
| T-10.2 | Theme: follow system first, header toggle, remembered (next-themes), no flash | 0.08 | Sonnet 5.5 · medium | T-10.1 | Reload keeps the chosen theme with no flash |
| T-10.3 | Layout shells: public, app (sidebar ≥ 1024 px, icon sidebar 768–1023, bottom nav < 768), admin, gateway | 0.20 | Sonnet 5.5 · high | T-10.2 | Correct navigation at 375, 768 and 1280 px; no horizontal page scroll at 375 |
| T-10.4 | `apiFetch` (credentials, envelope errors), shared single refresh on TOKEN_EXPIRED + one retry, query keys, `useMe` | 0.20 | Sonnet 5.5 · high | T-10.3 | Many parallel 401s cause one refresh call; failed refresh goes to `/login` |
| T-10.5 | Formatters (Latin digits, Toman 2 dp, crypto ≤ 8, metals ≤ 6, USD, Jalali Tehran dates, relative age) and Persian→Latin digit input conversion, with unit tests | 0.15 | Sonnet 5.5 · medium | T-10.1 | TS-66 and the other formatter scenarios in 12 pass |
| T-10.6 | Persian messages file: labels and every API error code from 10 §8 | 0.05 | Haiku 5.5 · low | T-10.1 | Every code in 06 §2 has a message (main model reviews) |
| T-10.7 | UI state components: skeleton, empty state, toasts (sonner), StaleBadge | 0.12 | Sonnet 5.5 · medium | T-10.4 | Each state renders in both themes |

### T-11 Public and auth pages — 0.70 h

**Features:** UI-002, AUTH-001 to AUTH-005 (UI) · **Docs:** 10 §4–5, 07 · **Starts after:** T-10, T-03, T-04

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-11.1 | Landing page: hero, live mini price list (first 6 assets), simulation notice, calls to action | 0.15 | Sonnet 5.5 · medium | T-10 | Mini list refreshes every 15 s |
| T-11.2 | `/prices`: full board with buy / sell / USD / age, stale greyed | 0.12 | Sonnet 5.5 · medium | T-11.1 | 20 items; stale rows greyed with their age |
| T-11.3 | Register page (React Hook Form, rules matching the backend, error messages) | 0.12 | Sonnet 5.5 · medium | T-11.2 | Each validation and conflict error shows its Persian message |
| T-11.4 | Verify page: 6-box OTP input, 60 s resend countdown, errors | 0.13 | Sonnet 5.5 · medium | T-11.3 | Code entry and resend work; errors show their messages |
| T-11.5 | Login, logout, protected layouts, role redirects (USER → `/dashboard`, ADMIN → `/admin`) | 0.18 | Sonnet 5.5 · high | T-11.4 | Full sign-up → verify → login journey works; wrong role is redirected |

### T-12 Dashboard and Market — 0.55 h

**Features:** UI-003, PRICE-003 (UI) · **Docs:** 10 §5 · **Starts after:** T-10, T-04, T-05, T-06

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-12.1 | Dashboard: total value in Toman, holdings list, quick links | 0.15 | Sonnet 5.5 · medium | T-11 | Total equals `GET /wallet` `totalValueToman` |
| T-12.2 | Market list: buy, sell, USD, age, stale state; links to detail | 0.15 | Sonnet 5.5 · medium | T-12.1 | Stale items are greyed with their age |
| T-12.3 | Asset detail with PriceChart (react-chartjs-2, USD, 24h/7d/30d tabs; USDT note; unavailable state) | 0.25 | Sonnet 5.5 · medium | T-12.2 | Charts render for 19 assets; USDT shows the note |

### T-13 Trade page — 0.60 h

**Features:** TRADE-001, TRADE-002, CONVERSION-001 (UI) · **Docs:** 10 §5, 08 §6 · **Starts after:** T-10, T-08

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-13.1 | Trade page shell and Buy tab: asset picker, Toman input, validation, Max | 0.20 | Sonnet 5.5 · high | T-12 | Max fills the TMN balance; invalid input is blocked |
| T-13.2 | Sell and Convert tabs (source/target pickers, Max = balance ÷ 1.02 rule, TMN not offered in Convert) | 0.15 | Sonnet 5.5 · high | T-13.1 | Convert Max matches 08 §6.5 |
| T-13.3 | Review → Confirm, PRICE_CHANGED dialog (old vs new, confirm again), double-click guard, error and stale/disabled states, success toast | 0.25 | Sonnet 5.5 · high | T-13.2 | A forced price change needs a second confirm; a double click creates one trade |

### T-14 Wallet, deposit, gateway page and history — 0.45 h

**Features:** WALLET-002, WALLET-003, UI-003 · **Docs:** 10 §5, 08 §5 · **Starts after:** T-10, T-07, T-08

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-14.1 | Wallet page (balances incl. TMN) and deposit form with redirect | 0.12 | Sonnet 5.5 · medium | T-13 | Amount rules enforced; redirect goes to the gateway page |
| T-14.2 | Mock gateway page (outside the app shell): amount, Pay / Cancel / Fail | 0.08 | Sonnet 5.5 · medium | T-14.1 | Each button returns to the result page |
| T-14.3 | Deposit result page: calls the callback, shows SUCCESS / FAILED / CANCELLED / EXPIRED | 0.10 | Sonnet 5.5 · medium | T-14.2 | Reloading the page doesn't credit twice |
| T-14.4 | History page: one list, filters (type, asset), pagination by 20 | 0.15 | Sonnet 5.5 · medium | T-14.3 | Filters and pages match the API |

### T-15 Admin pages — 0.55 h

**Features:** UI-004, ADMIN-001 to ADMIN-004 · **Docs:** 11, 10 · **Starts after:** T-10, T-09 · **Checkpoint:** CP-4 after T-15.4

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-15.1 | Users list: search, status filter, pagination, status badges | 0.12 | Sonnet 5.5 · medium | T-14 | Search and filters work |
| T-15.2 | User detail: balances; block/unblock, soft delete (typed confirmation) and top-up dialogs | 0.20 | Sonnet 5.5 · medium | T-15.1 | Each action works with its confirm step; top-up limits enforced |
| T-15.3 | Assets page: enable/disable switches with confirm when disabling | 0.08 | Sonnet 5.5 · medium | T-15.2 | Disabling hides the asset from the market |
| T-15.4 | Transactions page: filters incl. date presets, revenue columns, pagination | 0.15 | Sonnet 5.5 · medium | T-15.3 | Filters match the API; no overview or audit page exists |

### T-16 Backend unit tests — 0.50 h

**Features:** – · **Docs:** 12, 08, 09 · **Starts after:** T-08

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-16.1 | Money helper and price calculator tests (09 worked examples) | 0.15 | Sonnet 5.5 · medium | T-08 | Unit scenarios for prices in 12 pass |
| T-16.2 | Trade formula, rounding, minimum and Max tests (08 worked examples) | 0.20 | Sonnet 5.5 · medium | T-16.1 | Unit scenarios for trades in 12 pass |
| T-16.3 | Staleness and OTP rule tests | 0.15 | Sonnet 5.5 · medium | T-16.2 | All unit scenarios in 12 pass; `npm test` green |

### T-17 Backend integration tests — 0.90 h

**Features:** – · **Docs:** 12, 05 §3 · **Starts after:** T-09, T-16 · **Checkpoint:** CP-3 after T-17.5

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-17.1 | Test harness: in-memory replica set, app bootstrap in test mode, helpers (register + verify + login, fund via deposit) | 0.20 | Opus 5.5 · medium | T-16 | A sample test runs against a real transaction-capable DB |
| T-17.2 | Auth integration tests (register, OTP, login, refresh, logout, guards, throttler) | 0.15 | Sonnet 5.5 · high | T-17.1 | Auth scenarios in 12 pass |
| T-17.3 | Deposit integration tests (all outcomes, repeat callback, expiry, late PAID) | 0.15 | Opus 5.5 · medium | T-17.2 | Deposit scenarios in 12 pass |
| T-17.4 | Trade integration tests (PRICE_CHANGED → re-confirm, replay, concurrent double execute, minimum, balance) | 0.25 | Opus 5.5 · medium | T-17.3 | Trade scenarios in 12 pass |
| T-17.5 | Admin tests and reconciliation INV-01 to INV-06 after the whole suite | 0.15 | Opus 5.5 · medium | T-17.4 | All integration scenarios pass, including reconciliation |

### T-18 Playwright E2E — 0.55 h

**Features:** – · **Docs:** 12 · **Starts after:** T-15

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-18.1 | Playwright setup: starts backend in test mode (`itcoin_e2e`) and frontend; line reporter | 0.15 | Sonnet 5.5 · medium | T-15 | An empty test runs against both apps |
| T-18.2 | Flow 1: register + verify (reads the test inbox) + login | 0.12 | Sonnet 5.5 · medium | T-18.1 | Passes twice in a row |
| T-18.3 | Flow 2: deposit through the mock gateway | 0.13 | Sonnet 5.5 · medium | T-18.2 | Passes twice in a row |
| T-18.4 | Flow 3: buy then sell | 0.15 | Sonnet 5.5 · medium | T-18.3 | All 3 flows pass twice in a row on a fresh DB |

### T-19 README and delivery check — 0.20 h

**Features:** – · **Docs:** 15 · **Starts after:** T-18 · **Checkpoint:** CP-5 after T-19.2

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-19.1 | Root `README.md` condensed from 15: prerequisites, MongoDB replica-set steps, env, scripts, troubleshooting | 0.15 | Haiku 5.5 · low | T-18 | A fresh clone reaches a running app using only the README (main model reviews) |
| T-19.2 | Run the delivery checklist (15 §9) and report | 0.05 | Sonnet 5.5 · medium | T-19.1 | Every checklist item is true |

### T-20 Integration and debugging buffer — 1.00 h

**Features:** – · **Docs:** 14 §9 · **Starts after:** –

| ID | Work | h | Model · effort | After | Done when |
|---|---|---|---|---|---|
| T-20.1 | Money-core review after T-08.3: fresh session, read-only, reads 08 and the `common/`, `wallet/`, `transactions/`, `trades/`, `deposits/` code, reports problems | 0.20 | Opus 5.5 · high | T-08.3 | A written list of findings; the builder fixes them in the owning subtask's model |
| T-20.2 | Reserve for wiring problems and failing tests. Not for new features. | 0.80 | Same as the fixed subtask · same | – | Use is noted next to the subtask it was spent on |

Haiku subtasks (T-01.1, T-04.1, T-09.5, T-10.6, T-19.1) are small, mechanical jobs. The model of the task they belong to reviews their output before the commit (14 §9).

## 3. Time allocation

| Area | Tasks | Hours |
|---|---|---|
| Backend | T-01 to T-09 | 5.65 |
| Frontend | T-10 to T-15 | 3.85 |
| Testing | T-16 to T-18 | 1.95 |
| Documentation and delivery | T-19 | 0.20 |
| Review and buffer | T-20 | 1.00 |
| **Total** | | **12.65** |

## 4. Model and effort plan (D-099)

| Model · effort | Subtasks | Count | Agent-h |
|---|---|---|---|
| Opus 5.5 · high | T-06.1, T-06.2, T-06.3, T-08.1, T-08.2, T-08.3, T-20.1 | 7 | 1.35 |
| Opus 5.5 · medium | T-03.1, T-03.2, T-03.3, T-04.3, T-04.4, T-04.5, T-06.4, T-07.2, T-07.3, T-07.4, T-09.3, T-17.1, T-17.3, T-17.4, T-17.5 | 15 | 2.65 |
| Sonnet 5.5 · high | T-02.1, T-02.3, T-02.4, T-07.1, T-09.2, T-10.1, T-10.3, T-10.4, T-11.5, T-13.1, T-13.2, T-13.3, T-17.2 | 13 | 2.18 |
| Sonnet 5.5 · medium | T-01.2, T-01.3, T-01.4, T-02.2, T-03.4, T-04.2, T-04.6, T-05.1, T-05.2, T-05.3, T-08.4, T-09.1, T-09.4, T-10.2, T-10.5, T-10.7, T-11.1, T-11.2, T-11.3, T-11.4, T-12.1, T-12.2, T-12.3, T-14.1, T-14.2, T-14.3, T-14.4, T-15.1, T-15.2, T-15.3, T-15.4, T-16.1, T-16.2, T-16.3, T-18.1, T-18.2, T-18.3, T-18.4, T-19.2 | 39 | 5.32 |
| Haiku 5.5 · low | T-01.1, T-04.1, T-09.5, T-10.6, T-19.1 | 5 | 0.35 |
| Same as the fixed subtask · same | T-20.2 | 1 | 0.80 |
| **Total** | | **80** | **12.65** |

- Opus is used only where a mistake would lose money or weaken security: auth tokens and guards, prices, wallet core, deposits, trades, the top-up, and the tests that prove them.
- Fable 5.2 is not used. No subtask needs more than Opus 5.5.
- The model does not change the hour estimates. They measure work, not speed.
