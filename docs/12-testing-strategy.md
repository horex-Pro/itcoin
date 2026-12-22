# itcoin: Testing Strategy

The aim is that every money, auth and price rule in the decision log is proven by an automated test (D-085), within the budget in `17-mvp-scope-and-time-budget.md`. Feature IDs refer to `02-functional-requirements.md`. They follow the list in 01 §4.

## 1. Tools

| Layer | Tool | Decision |
|---|---|---|
| Backend unit tests | Jest (NestJS default) | D-082 |
| Backend integration tests | Jest + Supertest against a full NestJS app instance | D-082 |
| Test database | mongodb-memory-server in **replica-set mode**, so MongoDB transactions work (D-042) | D-082 |
| Frontend unit tests | Jest via the `next/jest` preset that ships with Next.js. Only for pure logic: number/date formatting and digit conversion. | D-084. *Assumption (owner review): Jest is reused for the frontend because it is already approved; no other runner is added.* |
| End-to-end tests | Playwright, 3 flows, in `frontend/e2e/` | D-083, D-087 |
| React component tests | **None** | D-084 |
| Static checks | ESLint + Prettier (from the CLIs); one Jest "money guard" test (TS-58) | NFR-MAINT-06 |

## 2. Test mode (D-090)

Active only when `NODE_ENV=test`. Nothing in this section exists in development.

| Part | Behaviour in test mode |
|---|---|
| Email | Nodemailer is replaced by an **in-memory inbox**. Integration tests read it through the injected `MailService`. |
| E2E inbox access | *Assumption (owner review):* a test-only endpoint `GET /api/v1/test/inbox/latest?email=` returns the last code sent to that address. It is registered **only** when `NODE_ENV=test` and is not part of the public API in 06. Playwright uses it to read the OTP. |
| Prices | A **fixed fake price provider** replaces Binance, xaus.com and Wallex. Default values are the fixture set in §3. Integration tests can set prices, fail a source, or set a source's `fetchedAt` in the past. *Assumption (owner review):* in E2E runs the fake provider reports its data as freshly fetched, so prices never go stale during a long run. |
| Schedulers | The 15 s price job, 5 min metal snapshot and 1 min deposit-expiry job are **off**. Tests call the job functions directly. |
| Clock | *Assumption (owner review):* time-dependent code (OTP expiry, stale check, deposit expiry, preview expiry, session expiry) reads time from one injectable `Clock` service, so tests move time without real waiting. |
| bcrypt | `BCRYPT_ROUNDS=4` to keep tests fast (NFR-SEC-01). |
| Throttler | Real limits from 07 §8, but each test file starts a fresh app, so counters do not leak between files. |

## 3. Fixtures

| Fixture | Values |
|---|---|
| Rate | USDT→Toman `290000` |
| Crypto USD prices | BTC `46813.53` · ETH `3000` · SHIB `0.00000322` · PEPE `0.00000407` · other 14 cryptos any positive fixed values |
| Metals | Gold spot `3657.75` USD/oz · Silver spot `42.906502` USD/oz |
| Users | `userA`, `userB` (ACTIVE USER), `blockedUser`, `pendingUser` (PENDING_VERIFICATION), seeded `admin` (ADMIN) |
| Balances | Created through real API calls (deposits, admin top-ups) or through `WalletService.credit` inside a transaction, so the ledger is always consistent. **Never** written directly to the `balances` collection. |

Each integration test file gets its own in-memory replica set and drops data between tests where needed.

## 4. Scenario checklist (D-085)

The MVP passes testing when **every row** has a passing test. Amounts are decimal strings. M = market price, B = buy price, S = sell price, all in Toman.

### 4.1 Prices and maths

| ID | Scenario | Level | Features | Expected result |
|---|---|---|---|---|
| TS-01 | Market, buy and sell price of BTC at rate 290,000 | Unit | PRICE-002 | M `13575923700.00000000`, B `13711682937.00000000` (M × 1.01), S `13440164463.00000000` (M × 0.99) |
| TS-02 | Gold per gram of 18k | Unit | PRICE-002 | 3657.75 ÷ 31.1034768 × 0.75 = `88.19954495` USD/g → `25577868.03550000` Toman (D-012) |
| TS-03 | Silver per gram of pure silver | Unit | PRICE-002 | 42.906502 ÷ 31.1034768 = `1.37947607` USD/g → `400048.06030000` Toman (D-021) |
| TS-04 | USDT price | Unit | PRICE-002 | USD `1`, M = rate `290000` |
| TS-05 | Cheap coin display | Unit | PRICE-002, UI-005 | SHIB M `0.93380000`, B `0.94313800`, S `0.92446200`. Shown with 2 dp as `0.93` / `0.94` / `0.92` (D-023). *Assumption (owner review): display rounding is half-up.* |
| TS-06 | All prices are 8-dp decimal strings in the API | Integration | PRICE-002 | `GET /prices` items have `usdPrice`, `marketToman`, `buyToman`, `sellToman` as strings with 8 dp (A-02) |
| TS-07 | Price staleness per source | Integration | PRICE-002 | Binance `fetchedAt` set 5 min + 1 s in the past → all crypto items `stale: true`; gold, silver and USDT still `stale: false` (D-017) |
| TS-08 | Stale rate stops everything | Integration | PRICE-002, TRADE-001 | Wallex stale → every item `stale: true`; any preview → `PRICE_STALE` |
| TS-09 | Provider failure keeps last data | Unit | PRICE-001 | Fake source throws on fetch → previous values and original `fetchedAt` are kept, a warning is logged, the other sources still update (NFR-REL-05) |
| TS-10 | Restart keeps original timestamps | Integration | PRICE-001 | Prices reloaded from `price_sources` on startup keep their old `fetchedAt`; stale if older than 5 min (NFR-REL-06) |
| TS-11 | No data yet | Integration | PRICE-002 | Before the first fetch: items have `null` prices and `stale: true`; preview → `PRICE_NOT_AVAILABLE` |
| TS-12 | Provider response validation | Unit | PRICE-001 | Missing pair, zero, negative or non-numeric value → that source's fetch is treated as failed |
| TS-13 | One batched Binance call per tick | Unit | PRICE-001 | One HTTP call covers all 17 pairs (NFR-PERF-04) |
| TS-14 | Chart ranges | Integration | PRICE-003 | `24h`, `7d`, `30d` return USD points in ascending time; other `range` → `VALIDATION_ERROR`; USDT → `CHART_NOT_AVAILABLE` (A-05); chart cached for 60 s (NFR-PERF-05) |
| TS-15 | Metal 24 h snapshots | Unit | PRICE-003 | The snapshot job saves gold and silver USD per gram; the 24 h chart reads only the last 24 h of snapshots (D-081) |

### 4.2 Trades

| ID | Scenario | Level | Features | Expected result |
|---|---|---|---|---|
| TS-16 | Buy worked example | Unit + Integration | TRADE-001 | Spend `5000000` TMN on BTC → receive `0.00036465` BTC (floor 8 dp); market value `4950460.58`; spread revenue `49539.42`; ledger BUY_PAY −5000000 TMN, BUY_RECEIVE +0.00036465 BTC |
| TS-17 | Sell worked example | Unit + Integration | TRADE-002 | Sell `0.01` BTC → receive `134401644.63` TMN (floor 2 dp); market value `135759237.00`; spread revenue `1357592.37` |
| TS-18 | Convert worked example | Unit + Integration | CONVERSION-001 | Convert `0.01` BTC → ETH (ETH M `870000000`): fee `0.00020000` BTC (ceil 8 dp), debit total `0.01020000` BTC, receive `0.15604510` ETH (floor 8 dp); fee revenue `2715184.74` Toman (D-050) |
| TS-19 | Cheap coin buy | Unit | TRADE-001 | Spend `100000` TMN on SHIB → receive `106029.02226397` SHIB |
| TS-20 | Rounding directions | Unit | TRADE-001, TRADE-002, CONVERSION-001 | What the user receives rounds **down**, what the user pays and fees round **up**, at TMN 2 / crypto 8 / metals 6 dp (D-051, D-095). A metals trade never stores more than 6 dp. |
| TS-21 | Max for Convert | Unit | CONVERSION-001, UI-003 | Balance `1` → max amount `0.98039215`, fee `0.01960785`, total `1.00000000`. Balance `0.0102` → `0.01000000` (D-053) |
| TS-22 | Minimum trade | Integration | TRADE-001, TRADE-002, CONVERSION-001 | Sell or Convert worth `99999.99` at M → `BELOW_MINIMUM`; worth `100000.00` → allowed. Buy with `99999.99` TMN → `BELOW_MINIMUM`; `100000` → allowed (D-052). *Assumption (owner review): for Buy the minimum applies to the Toman spent; for Sell and Convert to amount × M.* |
| TS-23 | Insufficient balance | Integration | TRADE-001, TRADE-002, CONVERSION-001 | Preview or execute above the balance → `INSUFFICIENT_BALANCE` with `available` and `required`; Convert needs amount × 1.02 |
| TS-24 | Same asset Convert | Integration | CONVERSION-001 | `fromAsset = toAsset` → `SAME_ASSET` |
| TS-25 | Any pair, Toman excluded | Integration | CONVERSION-001 | GOLD → PEPE allowed; `TMN` as Convert source or target → `VALIDATION_ERROR` (D-054) |
| TS-26 | Price changed, then re-confirm | Integration | TRADE-001 | Preview → fake price changes → execute with old prices → 409 `PRICE_CHANGED`, nothing saved, `details` has the same `previewId` and new amounts → execute with the new prices → 201 (D-048) |
| TS-27 | Prices unchanged | Integration | TRADE-001 | Execute with exactly the preview's prices → 201 at those prices |
| TS-28 | Idempotent replay | Integration | TRADE-001 | Execute the same `previewId` twice → second call 200 with the **same** transaction; balances changed once (D-044) |
| TS-29 | Concurrent double execute | Integration | TRADE-001, WALLET-001 | Two parallel executes of one preview → exactly one transaction, one set of ledger entries |
| TS-30 | Concurrent trades on one balance | Integration | WALLET-001 | Two different previews together need more than the balance → one succeeds, the other `INSUFFICIENT_BALANCE`; balance never negative (INV-02) |
| TS-31 | Preview expiry and ownership | Integration | TRADE-001 | Execute after 10 min → `PREVIEW_EXPIRED`; another user's previewId → `PREVIEW_NOT_FOUND` |
| TS-32 | Failed trades leave nothing | Integration | TRADE-001, WALLET-003 | After any failure: no transaction record, no ledger entry, balances unchanged, error logged (D-055) |
| TS-33 | Transaction record contents | Integration | TRADE-001, TRADE-002, CONVERSION-001 | `prices` holds rate and the M / B / S actually used; BUY/SELL have `spreadRevenueToman`; CONVERT has `feeAsset`, `feeAmount`, `feeRevenueToman` |

### 4.3 Wallet and deposits

| ID | Scenario | Level | Features | Expected result |
|---|---|---|---|---|
| TS-34 | Deposit success | Integration | WALLET-002 | Create `500000` → PENDING → gateway pay → callback → SUCCESS, TMN +500000, one DEPOSIT ledger entry (D-038) |
| TS-35 | Deposit cancel and fail | Integration | WALLET-002 | Gateway cancel → CANCELLED; fail → FAILED; no balance change, no ledger entry (INV-04) |
| TS-36 | Repeated callback | Integration | WALLET-002 | Callback 3 times (sequential and parallel) after pay → credited exactly once |
| TS-37 | Browser status ignored | Integration | WALLET-002 | Callback while the payment is still WAITING → deposit stays PENDING, no credit; extra body field `status` → `VALIDATION_ERROR`; `returnUrl` contains no status |
| TS-38 | Deposit expiry | Integration | WALLET-002 | Clock +30 min → expiry job sets EXPIRED; gateway pay after expiry → `DEPOSIT_EXPIRED`; callback → `DEPOSIT_EXPIRED`, no credit (D-039) |
| TS-39 | Gateway decided twice | Integration | WALLET-002 | Pay then cancel the same ref → `PAYMENT_NOT_WAITING` |
| TS-40 | Deposit limits | Integration | WALLET-002 | `99999` and `1000000001` → `AMOUNT_OUT_OF_RANGE`; `100000` and `1000000000` → allowed; `150000.5` → `VALIDATION_ERROR` (whole Toman) (D-040) |
| TS-41 | Wallet view | Integration | WALLET-001 | `GET /wallet`: TMN + all enabled assets (zeros included) + disabled assets with non-zero balance; `totalValueToman` uses M and skips stale assets |
| TS-42 | History | Integration | WALLET-003 | Newest first, 20 per page, `total` correct, filters by type and by asset (either side of a Convert), only the caller's records, all deposit statuses present, failed trades absent (D-046) |

### 4.4 Authentication and security

| ID | Scenario | Level | Features | Expected result |
|---|---|---|---|---|
| TS-43 | Register | Integration | AUTH-001 | Valid input → PENDING_VERIFICATION, one OTP in the inbox; duplicate email or username (any letter case) → `EMAIL_TAKEN` / `USERNAME_TAKEN`; weak password or bad username → `VALIDATION_ERROR` (D-031, D-034) |
| TS-44 | Verify email | Integration | AUTH-002 | Right code → ACTIVE; wrong code → `OTP_INVALID` with `attemptsLeft`; the 5th wrong try cancels the code; then even the right code → `OTP_EXPIRED`; after 10 min → `OTP_EXPIRED` (D-029) |
| TS-45 | Newer code replaces older | Integration | AUTH-002 | After a resend, the previous code no longer works |
| TS-46 | Resend limits | Integration | AUTH-002 | Within 60 s → `OTP_RESEND_TOO_SOON` with `retryAfterSeconds`; 6th code in one hour (registration code included) → `OTP_RESEND_LIMIT`; unknown or verified email → 200 `{sent: true}`, nothing sent |
| TS-47 | OTP storage | Unit | AUTH-002 | Only the SHA-256 hash is stored; a 6-digit code is generated with a secure random source |
| TS-48 | Login | Integration | AUTH-003 | Correct → 200, both cookies httpOnly, SameSite=Lax, refresh cookie path `/api/v1/auth`; wrong password or unknown email → `INVALID_CREDENTIALS`; unverified → `EMAIL_NOT_VERIFIED` (D-030); blocked → `ACCOUNT_BLOCKED`; soft-deleted → `INVALID_CREDENTIALS` (D-057) |
| TS-49 | Access token expiry | Integration | AUTH-004 | Clock +15 min → protected call → `TOKEN_EXPIRED` (D-025) |
| TS-50 | Refresh rotation | Integration | AUTH-004 | Refresh → new cookies, old refresh token → `INVALID_REFRESH`, session still works with the new token (D-027, D-089); session older than 30 days → `INVALID_REFRESH` |
| TS-51 | Logout | Integration | AUTH-005 | Logout → 204, cookies cleared, that session's access and refresh tokens rejected; the same user's other device session still works (D-028) |
| TS-52 | Block and delete end sessions | Integration | ADMIN-001, AUTH-004 | Admin blocks a logged-in user → the user's next request → `ACCOUNT_BLOCKED`, refresh rejected (A-09); unblock → login works again; soft delete → sessions revoked, data kept |
| TS-53 | Role guards | Integration | AUTH-006 | USER on any `/admin/*` → `FORBIDDEN`; ADMIN on `/wallet`, `/deposits`, `/trades/*` → `FORBIDDEN` (D-063); no cookie → `UNAUTHENTICATED` |
| TS-54 | Throttler | Integration | AUTH-003 | Exceeding the login limit from 07 §8 within one minute → 429 `RATE_LIMITED` (D-032, D-088) |
| TS-55 | Admin seed | Integration | AUTH-006 | First start creates the admin from env; a second start with a different `ADMIN_PASSWORD` does not change the existing admin (D-035) |

### 4.5 Admin

| ID | Scenario | Level | Features | Expected result |
|---|---|---|---|---|
| TS-56 | Top-up | Integration | ADMIN-002 | `500000` with reason → TMN +500000, ADMIN_CREDIT transaction and ledger entry, one audit record with admin ID, amount, reason and transaction ID, written in the same transaction; `1000000001` or `0` → `AMOUNT_OUT_OF_RANGE`; reason under 5 or over 200 chars → `VALIDATION_ERROR`; DELETED user → `NOT_FOUND`; BLOCKED user → allowed (D-058) |
| TS-57 | Admin cannot modify admins | Integration | ADMIN-001, ADMIN-002 | Block, unblock, delete or credit on an ADMIN account → `CANNOT_MODIFY_ADMIN` |
| TS-58 | Asset disable | Integration | ADMIN-003 | Disable SOL → missing from `GET /prices`; preview Buy, Sell or Convert from/to SOL → `ASSET_DISABLED`; wallet still lists a SOL balance with `enabled: false`; enable → back; one audit record per change (D-059) |
| TS-59 | User list and search | Integration | ADMIN-001 | Prefix search on email or username, case-insensitive; status filter; 20 per page |
| TS-60 | All transactions | Integration | ADMIN-004 | Filters by type, status, asset, user and date range; includes the user summary and revenue fields |
| TS-61 | Audit coverage | Integration | ADMIN-005 | Block, unblock, delete, credit, enable and disable each write exactly one audit record (D-062, D-086) |

### 4.6 Integrity, code checks and formatting

| ID | Scenario | Level | Features | Expected result |
|---|---|---|---|---|
| TS-62 | Reconciliation | Integration | WALLET-001 | Runs in `afterAll` of every integration file that moves money, plus one full-journey test (deposit, top-up, buy, sell, convert, failed attempts). Checks INV-01 to INV-06 from 05 §3. All hold (D-047). |
| TS-63 | Ledger is append-only | Unit (static) | WALLET-001 | No code calls update or delete on the ledger model (Jest test scans `backend/src`) (NFR-REL-07) |
| TS-64 | Money guard | Unit (static) | WALLET-001 | Jest test scans `backend/src`: no `type: Number` on money or price schema fields, and no `parseFloat` / `Number(` / `toFixed` in the wallet, trades, deposits, prices and admin modules (D-043) |
| TS-65 | Jalali date and Latin digits | Unit (frontend) | UI-005 | `2026-12-22T10:00:00Z` → `1405/10/01 13:30` (Tehran time, Jalali, Latin digits) (D-072) |
| TS-66 | Number formatting | Unit (frontend) | UI-005 | `13711682937` → `13,711,682,937.00`; Toman always 2 dp; crypto amounts trimmed to at most 8 dp, metals to 6 dp (D-023, D-071, D-095) |
| TS-67 | Persian digit input | Unit (frontend) | UI-005 | `۱۲۳٬۴۵۶٫۷۸` → `123456.78`; Arabic-Indic digits `٠-٩` also converted; Latin input unchanged. *Assumption (owner review): the Persian thousands separator `٬` is removed and the Persian decimal separator `٫` becomes `.`.* |

### 4.7 End-to-end (Playwright, D-087)

| ID | Flow | Features | Expected result |
|---|---|---|---|
| TS-68 | Register + verify + login | AUTH-001, AUTH-002, AUTH-003, UI-002 | Fill the register form → read the OTP via the test inbox → verify → redirected to login with a success message (A-04) → log in → dashboard shows the username and total value 0.00 |
| TS-69 | Deposit | WALLET-002, UI-003 | Wallet → Deposit `500,000` → mock gateway page shows the amount → Pay → result page shows success → wallet shows `500,000.00` TMN |
| TS-70 | Buy then sell | TRADE-001, TRADE-002, UI-003 | After a deposit: Trade → Buy BTC with `200,000` → Review → Confirm → BTC balance > 0 → Sell all BTC with Max → Review → Confirm → BTC 0, TMN balance reflects both trades; History lists DEPOSIT, BUY, SELL newest first |

Convert has no E2E flow. It is covered by TS-18 to TS-25 (D-087).

## 5. Acceptance gates

The build is done only when all of these pass on a fresh clone:

1. `backend`: `npm run lint` and `npm test` (unit + integration) pass with no skipped scenario.
2. `frontend`: `npm run lint`, `npm test` and `npm run build` pass.
3. `frontend`: `npm run test:e2e` passes the 3 flows against the backend in test mode.
4. Every TS row above maps to at least one named test. The test name starts with its TS ID, e.g. `TS-28 idempotent replay`.

## 6. Not tested

| Area | Why |
|---|---|
| Load and stress testing | Local, single-user teaching app (D-010). NFR-PERF timings are checked only in integration tests. |
| Real SMTP delivery | Depends on the owner's account. Checked manually once during setup (15 §6). |
| Real provider uptime and response formats over time | Live APIs change. The fake provider is used in tests; real reachability is checked manually at setup (15 §7). |
| Visual design and RTL layout details | No component or visual tests (D-084). Checked by the owner by eye against 10. |
| Browsers other than Playwright's default Chromium | Out of budget. |
