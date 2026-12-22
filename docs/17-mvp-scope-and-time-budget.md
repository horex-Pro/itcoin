# itcoin: MVP Scope and Time Budget

## 1. Frozen MVP scope (D-094)

| Area | In scope | Feature IDs |
|---|---|---|
| Auth | Register, email OTP verify and resend, login, 15-min access / 30-day refresh in httpOnly cookies with rotation, logout, roles, admin seed, request limits | AUTH-001 to AUTH-006 |
| Assets and prices | 20 assets, Binance + xaus.com + Wallex, 15 s refresh, Toman market/buy/sell prices, 5-min stale rule, public price board, USD charts 24h/7d/30d | ASSET-001, PRICE-001 to PRICE-003 |
| Wallet | Balances, append-only ledger, mock-gateway deposits, history with filters | WALLET-001 to WALLET-003 |
| Trading | Buy, Sell (1% spread), Convert (2% fee in source asset), no price lock with re-confirm on change, Max, minimum 100,000 | TRADE-001, TRADE-002, CONVERSION-001 |
| Admin | Users (search, block, unblock, soft delete), Toman top-up, asset enable/disable, all-transactions list, audit recording | ADMIN-001 to ADMIN-005 |
| Interface | Glass design system, dark/light following the system, landing page, public prices, 5 user pages, admin pages, gateway page, polished mobile, Latin digits, Jalali dates | UI-001 to UI-005 |
| Quality | Unit + integration tests (scenario checklist), 3 Playwright flows, test mode | 12 |

## 2. Changes from the original brief (all owner-approved)

| Brief said | Now | Decision |
|---|---|---|
| Access token 24 h | 15 min (refresh stays 30 days) | D-025 |
| 12 effective agent-hours | About 12.7 h | D-092 |
| Conversion fee 2% "per conversion" | 2% on Convert only; Buy/Sell use a 1% spread instead | D-004, D-005, D-007, D-008 |
| Toman primary price, USD secondary | Two Toman prices (buy/sell) plus one USD market price | D-005, D-016 |
| "Official APIs" for prices | Binance, xaus.com, Wallex public APIs, each reachable from the owner's computer on 2026-12-20 | D-013 to D-015 |

## 3. Out of scope

| Item | Priority | Why | Decision |
|---|---|---|---|
| Password recovery | P2 | Budget | D-033 |
| Per-email login lockout | P2 | Budget cut | D-088 |
| Refresh-token reuse detection | P2 | Budget cut | D-089 |
| Admin overview cards and audit-log screen | P2 | Budget cut (audit is still recorded) | D-086 |
| Convert E2E browser test | P2 | Budget cut (covered by integration tests) | D-087 |
| Portfolio chart | P2 | Not chosen | D-074 |
| Admin-editable spread and fee | P2 | Fixed in config | D-060 |
| Welcome balance | P2 | Not chosen | D-037 |
| "Log out everywhere" | P2 | Not chosen | D-028 |
| Promote user to admin, admin debit | P2 | Not chosen | D-056, D-058 |
| Public asset detail pages | P2 | Not chosen | D-064 |
| 24 h change % in lists | P2 | Not specified | A-10 |
| Price lock | P3 | Owner chose no lock | D-048 |
| Real money, real gateway, KYC, withdrawals, on-chain deposits | P3 | Simulation only | D-002, D-003 |
| Order book, matching engine, external liquidity, platform balances | P3 | Platform is the counterparty with unlimited supply | D-003, D-045 |
| Public deployment | P3 | Local only | D-010 |
| 2FA, notifications, mobile app, other languages | P3 | Not requested | – |

## 4. Time allocation

| Task | Work | Agent-h |
|---|---|---|
| T-01 | Setup | 0.50 |
| T-02 | Auth: register, OTP, verify, resend, mail | 0.45 |
| T-03 | Auth: login, tokens, refresh, logout, guards, throttler, admin seed | 0.50 |
| T-04 | Assets and prices | 1.00 |
| T-05 | Charts and metal snapshots | 0.50 |
| T-06 | Wallet core | 0.60 |
| T-07 | Deposits and mock gateway | 0.60 |
| T-08 | Trades and history API | 0.90 |
| T-09 | Admin API | 0.60 |
| T-10 | Frontend foundation | 1.00 |
| T-11 | Public and auth pages | 0.70 |
| T-12 | Dashboard and market | 0.55 |
| T-13 | Trade page | 0.60 |
| T-14 | Wallet, deposit, gateway, history | 0.45 |
| T-15 | Admin pages | 0.55 |
| T-16 | Backend unit tests | 0.50 |
| T-17 | Backend integration tests | 0.90 |
| T-18 | Playwright E2E (3 flows) | 0.55 |
| T-19 | README | 0.20 |
| T-20 | Integration and debugging buffer | 1.00 |
| | **Total (aggregate agent-hours)** | **12.65** |

- **Aggregate agent-hours:** 12.65 h, against the raised limit of about 12.7 h (D-092).
- **Clock time:** about the same, because one agent works in sequence (D-093), plus owner time at the 5 checkpoints.
- **Hidden effort:** none. Testing (1.95 h) and integration (1.00 h) are separate lines.

## 5. Feasibility assessment

The plan **fits the limit, with almost no headroom (0.05 h).**

- The estimates are rough, about ±25%. That means the real effort could fall anywhere from about 9.5 h to about 15.8 h. The 1.00 h buffer absorbs normal overruns, but not a large one.
- Most likely to overrun: T-04 (live providers), T-08 (trade logic and rounding), T-10 (glass design in two themes, polished on mobile) and T-17 (transactions in tests).
- **If the build runs over**, the agent stops at the 50% overrun rule (14 R3). These are the first cuts the owner already knows about, with the time each saves: mobile polish (~0.40 h), landing page (~0.20 h), metal 24 h chart (~0.20 h), history filters (~0.15 h). They were offered in B9 and kept by the owner. Only the owner can approve them later.
- Any new scope needs an equal cut.

## 6. Approvals

All approvals needed to start the build are in place. The framework companion packages were approved on 2026-12-22 (D-098). The assumptions in §8.3 are built as written unless the owner changes them. None of them blocks the start.

## 7. Final validation (brief §14)

Checked on 2026-12-22 by a scripted cross-check of all 18 documents, plus a manual review.

| Check | Result |
|---|---|
| Every functional feature has a specification | **Pass.** 26 features in 02, each with the 20 required fields. Every feature ID used anywhere is specified. |
| Every feature has acceptance criteria | **Pass.** Field 17 in every feature; per-task criteria in 13. |
| Every API requirement is documented | **Pass.** 06 covers auth, prices, wallet, deposits, gateway, trades, admin and the test-only inbox. Every error code used in the docs is in the 06 table. |
| Database entities support the business rules | **Pass.** 12 collections in 05; invariants INV-01 to INV-06. |
| Financial operations have consistent accounting rules | **Pass.** 08 formulas and worked examples match 09 and the 12 test scenarios, digit for digit. |
| Authentication requirements are internally consistent | **Pass**, after aligning `verify-email` for already-active users (07 now matches 02). |
| Admin permissions are defined | **Pass.** 11 and 02 ADMIN-001 to ADMIN-005. The top-up target rule is aligned (ACTIVE or BLOCKED only). |
| Price calculations are unambiguous | **Pass.** Exact provider fields, formulas, precision and rounding in 09 and 08. |
| Error and failure scenarios are covered | **Pass.** Failure scenarios per feature (02), failure tables in 08 and 09, troubleshooting in 15. |
| Testing covers critical functionality | **Pass.** 70 scenarios (TS-01 to TS-70), including reconciliation, concurrency, replay and price change. |
| Task dependencies are valid | **Pass.** 20 tasks, no cycles, order in 13 §1. |
| No unresolved critical decisions remain | **Pass.** Every decision is confirmed. The only open items are F-008 (decided at CP-2) and the non-critical assumptions in §8.3. |
| The MVP fits the time budget | **Pass, tightly.** 12.65 h within about 12.7 h (D-092). See §5. |

## 8. Consistency review and risk report

### 8.1 Fixed during the review

| Issue | Fix |
|---|---|
| 0.001 g of 18k gold ≈ 25,600 Toman, so a minimum gold buy would lose ~23% to rounding | Owner chose 6 dp for metals (D-095). Applied in 00, 01, 02, 05, 06, 08, 09, 10 and 12. |
| A paid deposit could expire if the callback arrived late | Owner confirmed it is credited (D-096) |
| D-052 "measured at market price" made an exact 100,000-Toman Buy fail | Owner confirmed Buy checks the Toman spent (D-097) |
| Framework packages pending | Approved (D-098) |
| 06 had no code for a non-JSON body, and no test-only inbox endpoint | Added `UNSUPPORTED_MEDIA_TYPE` and 06 §9 |
| Throttle limits referenced as 07 §7; they are in 07 §8 | References fixed in 02 and 06 |
| `COOKIE_SECURE` was missing from the env table | Added to 15 |
| `verify-email` on an ACTIVE user: 07 said NOT_FOUND, 02 said 200 | Aligned to 200, no change |
| Top-up for unverified users: 02 allowed it, 06 and 08 did not | Aligned to ACTIVE or BLOCKED only |
| Admin date filter: 02 said date pickers, 11 said presets | Aligned to presets (no new library) |
| Chart failure flag `unavailable` only in 02 | Added to 06 §4 and 09 |
| `TMN` as a Convert asset: unclear error | 06 now says `VALIDATION_ERROR` (D-054) |

### 8.2 Remaining risks

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R-1 | The build overruns the ~12.7 h limit (only 0.05 h headroom; estimates ±25%) | Medium | High | 1 h buffer; the agent stops at a 50% overrun on any task (14 R3); the owner already knows the four optional UI cuts (§5). |
| R-2 | A provider changes or blocks access (Binance, xaus.com, Wallex). Nobitex already failed from the owner's computer. | Medium | High: no Toman prices means all trading stops (D-017) | Reachability is checked at CP-1. The stale rule keeps the app honest. Tests use the fake provider. |
| R-3 | xaus.com has no silver daily history (F-008) | Medium | Low | Decided by the owner at CP-2 |
| R-4 | The Wallex rate swings sharply (Nobitex paused USDT trading on 2026-11-28 for that reason) | Medium | Low (simulation) | Prices still follow the source; the stale rule covers outages. |
| R-5 | Users often see PRICE_CHANGED, because there is no lock and prices refresh every 15 s (F-007) | High | Low (user friction) | Accepted by the owner; the dialog makes re-confirming one click. |
| R-6 | SMTP setup problems on student machines | Medium | Low | The development-mode OTP log line (D-024); troubleshooting in 15 |
| R-7 | MongoDB replica-set setup fails, so transactions don't work | Low | High | Step-by-step one-time replica-set setup with a status check (15 §4); a clear error at startup |
| R-8 | Security trade-offs from the budget cuts (no login lockout, no refresh-token reuse detection) | Low (local app) | Medium | Throttler limits; 15-min access tokens; listed as P2 |
| R-9 | Glass effects reduce readability | Medium | Medium | AA contrast rule (NFR-A11Y-01); blur fallback (10) |

### 8.3 Assumptions for owner review (not blocking)

Built as written unless the owner changes them.

| Area | Assumption | Where |
|---|---|---|
| Prices | A-01 provider fields; A-02 8-dp API prices, 2-dp display, exact compare; A-05 no USDT chart; A-10 no 24 h change % | 01 §8 |
| Prices | Binance batch is all-or-nothing per tick; staleness is evaluated on every read; metal snapshots are skipped while xaus.com is stale; fake test prices default to 1.00; in E2E the fake provider is always fresh | 09, 12 |
| Charts | Provider failure → cached data or `unavailable: true`; a disabled asset's chart → NOT_FOUND | 02, 06, 09 |
| Trades | A-03 Review step with a single-use preview ID; Convert that would receive 0 → BELOW_MINIMUM | 01, 02 |
| Auth | A-04 login after verification (no auto-login); A-09 status checked on every request; A-11 admins land on `/admin`; A-12 sessions last 30 days from login | 01 §8, 07 |
| Auth | Password max 72 characters; dummy bcrypt compare for unknown emails; resend answers 200 for any email; verify on an ACTIVE user → 200, no change; non-JSON body → 415; password checked before account status; OTP email failure still creates the user (201); one retry on INVALID_REFRESH (two tabs); logout → `/login` | 02, 07 |
| Admin seed | `ADMIN_EMAIL` owned by an existing USER stays USER, with a warning; a weak `ADMIN_PASSWORD` stops startup | 02 |
| Admin | Unblock of an unverified user → PENDING_VERIFICATION; deleted users hidden unless filtered; repeating a no-op block or asset toggle writes no audit record; date filter presets; no server-side duplicate protection for top-ups (button disabled while pending) | 02, 11 |
| UI | Tablet 768–1023 px gets an icon-only sidebar; the landing page shows the first 6 assets; the landing page and footer say it's a simulation with virtual money; the history asset filter lists the 20 assets, not TMN | 02, 10 |
| Setup and tests | A-07 `TMN` code; A-08 ports 3000/4000/27017; Jest via `next/jest` for frontend unit tests; injectable Clock service; SMTP port 465 = TLS, otherwise STARTTLS; separate `itcoin_e2e` database for E2E; Persian `٬` removed and `٫` → `.` in inputs | 01, 12, 15 |
