# itcoin: Task Checklist

Tick each subtask when its "Done when" check passes, and write the hours used after it, e.g. `· used 0.12 h`. Details for every subtask are in `docs/13-development-tasks.md`.

**80 subtasks · 12.65 h planned**

## T-01 Setup (0.50 h)

- [ ] **T-01.1** Repo skeleton · 0.05 h · Haiku 5.5 · low
- [ ] **T-01.2** Backend scaffold · 0.15 h · Sonnet 5.5 · medium
- [ ] **T-01.3** Backend core wiring · 0.20 h · Sonnet 5.5 · medium
- [ ] **T-01.4** Frontend scaffold · 0.10 h · Sonnet 5.5 · medium

## T-02 Auth part 1: register, OTP, verify, resend, mail (0.45 h)

- [ ] **T-02.1** `users` model and `UsersService` · 0.15 h · Sonnet 5.5 · high
- [ ] **T-02.2** Mail module · 0.10 h · Sonnet 5.5 · medium
- [ ] **T-02.3** `email_otps` model · 0.12 h · Sonnet 5.5 · high
- [ ] **T-02.4** `POST /auth/otp/resend` · 0.08 h · Sonnet 5.5 · high

## T-03 Auth part 2: login, tokens, refresh, logout, guards, limits, admin seed (0.50 h)

- [ ] **T-03.1** `sessions` model · 0.15 h · Opus 5.5 · medium
- [ ] **T-03.2** AuthGuard · 0.15 h · Opus 5.5 · medium
- [ ] **T-03.3** `POST /auth/refresh` · 0.10 h · Opus 5.5 · medium
- [ ] **T-03.4** Throttler limits from 07 §8 · 0.10 h · Sonnet 5.5 · medium

## T-04 Assets and prices (1.00 h)

- [ ] **T-04.1** Asset catalogue data file · 0.05 h · Haiku 5.5 · low
- [ ] **T-04.2** `assets` model, startup seed · 0.10 h · Sonnet 5.5 · medium
- [ ] **T-04.3** Provider clients for Binance · 0.30 h · Opus 5.5 · medium
- [ ] **T-04.4** `price_sources` persistence, startup reload with original `fetchedAt`, 15 s s… · 0.15 h · Opus 5.5 · medium
- [ ] **T-04.5** Calculator · 0.30 h · Opus 5.5 · medium
- [ ] **T-04.6** `GET /prices` in the PriceBoard shape · 0.10 h · Sonnet 5.5 · medium
- [ ] **CP-1**: stop and report to the owner

## T-05 Charts and metal snapshots (0.50 h)

- [ ] **T-05.1** Crypto charts from Binance klines · 0.20 h · Sonnet 5.5 · medium
- [ ] **T-05.2** Gold/silver snapshot every 20th tick · 0.15 h · Sonnet 5.5 · medium
- [ ] **T-05.3** Metals' 7 d / 30 d from xaus.com daily history · 0.15 h · Sonnet 5.5 · medium
- [ ] **CP-2**: stop and report to the owner

## T-06 Wallet core (0.60 h)

- [ ] **T-06.1** `Money` helper on decimal.js · 0.15 h · Opus 5.5 · high
- [ ] **T-06.2** `runInTransaction` with retry on TransientTransactionError · 0.10 h · Opus 5.5 · high
- [ ] **T-06.3** `balances` and `ledger_entries` models · 0.20 h · Opus 5.5 · high
- [ ] **T-06.4** `transactions` model and `TransactionsService.create` · 0.15 h · Opus 5.5 · medium

## T-07 Deposits and mock gateway (0.60 h)

- [ ] **T-07.1** `mock_gateway_payments` model · 0.15 h · Sonnet 5.5 · high
- [ ] **T-07.2** `POST /deposits` · 0.15 h · Opus 5.5 · medium
- [ ] **T-07.3** `POST /deposits/callback` · 0.20 h · Opus 5.5 · medium
- [ ] **T-07.4** Expiry job every minute · 0.10 h · Opus 5.5 · medium

## T-08 Trades and history API (0.90 h)

- [ ] **T-08.1** Pure quote functions · 0.25 h · Opus 5.5 · high
- [ ] **T-08.2** `trade_previews` model · 0.15 h · Opus 5.5 · high
- [ ] **T-08.3** `POST /trades/execute` · 0.30 h · Opus 5.5 · high
- [ ] **T-08.4** `GET /transactions` · 0.20 h · Sonnet 5.5 · medium

## T-09 Admin API (0.60 h)

- [ ] **T-09.1** Users list · 0.12 h · Sonnet 5.5 · medium
- [ ] **T-09.2** Block / unblock / soft delete with session revocation, CANNOT_MODIFY_ADMIN, a… · 0.15 h · Sonnet 5.5 · high
- [ ] **T-09.3** Toman top-up · 0.15 h · Opus 5.5 · medium
- [ ] **T-09.4** Assets list and enable/disable · 0.13 h · Sonnet 5.5 · medium
- [ ] **T-09.5** Swagger decorators on the admin DTOs · 0.05 h · Haiku 5.5 · low

## T-10 Frontend foundation (1.00 h)

- [ ] **T-10.1** Design tokens and glass utilities for both themes · 0.20 h · Sonnet 5.5 · high
- [ ] **T-10.2** Theme · 0.08 h · Sonnet 5.5 · medium
- [ ] **T-10.3** Layout shells · 0.20 h · Sonnet 5.5 · high
- [ ] **T-10.4** `apiFetch` · 0.20 h · Sonnet 5.5 · high
- [ ] **T-10.5** Formatters · 0.15 h · Sonnet 5.5 · medium
- [ ] **T-10.6** Persian messages file · 0.05 h · Haiku 5.5 · low
- [ ] **T-10.7** UI state components · 0.12 h · Sonnet 5.5 · medium

## T-11 Public and auth pages (0.70 h)

- [ ] **T-11.1** Landing page · 0.15 h · Sonnet 5.5 · medium
- [ ] **T-11.2** `/prices` · 0.12 h · Sonnet 5.5 · medium
- [ ] **T-11.3** Register page · 0.12 h · Sonnet 5.5 · medium
- [ ] **T-11.4** Verify page · 0.13 h · Sonnet 5.5 · medium
- [ ] **T-11.5** Login, logout, protected layouts, role redirects · 0.18 h · Sonnet 5.5 · high

## T-12 Dashboard and Market (0.55 h)

- [ ] **T-12.1** Dashboard · 0.15 h · Sonnet 5.5 · medium
- [ ] **T-12.2** Market list · 0.15 h · Sonnet 5.5 · medium
- [ ] **T-12.3** Asset detail with PriceChart · 0.25 h · Sonnet 5.5 · medium

## T-13 Trade page (0.60 h)

- [ ] **T-13.1** Trade page shell and Buy tab · 0.20 h · Sonnet 5.5 · high
- [ ] **T-13.2** Sell and Convert tabs · 0.15 h · Sonnet 5.5 · high
- [ ] **T-13.3** Review → Confirm, PRICE_CHANGED dialog · 0.25 h · Sonnet 5.5 · high

## T-14 Wallet, deposit, gateway page and history (0.45 h)

- [ ] **T-14.1** Wallet page · 0.12 h · Sonnet 5.5 · medium
- [ ] **T-14.2** Mock gateway page · 0.08 h · Sonnet 5.5 · medium
- [ ] **T-14.3** Deposit result page · 0.10 h · Sonnet 5.5 · medium
- [ ] **T-14.4** History page · 0.15 h · Sonnet 5.5 · medium

## T-15 Admin pages (0.55 h)

- [ ] **T-15.1** Users list · 0.12 h · Sonnet 5.5 · medium
- [ ] **T-15.2** User detail · 0.20 h · Sonnet 5.5 · medium
- [ ] **T-15.3** Assets page · 0.08 h · Sonnet 5.5 · medium
- [ ] **T-15.4** Transactions page · 0.15 h · Sonnet 5.5 · medium
- [ ] **CP-4**: stop and report to the owner

## T-16 Backend unit tests (0.50 h)

- [ ] **T-16.1** Money helper and price calculator tests · 0.15 h · Sonnet 5.5 · medium
- [ ] **T-16.2** Trade formula, rounding, minimum and Max tests · 0.20 h · Sonnet 5.5 · medium
- [ ] **T-16.3** Staleness and OTP rule tests · 0.15 h · Sonnet 5.5 · medium

## T-17 Backend integration tests (0.90 h)

- [ ] **T-17.1** Test harness · 0.20 h · Opus 5.5 · medium
- [ ] **T-17.2** Auth integration tests · 0.15 h · Sonnet 5.5 · high
- [ ] **T-17.3** Deposit integration tests · 0.15 h · Opus 5.5 · medium
- [ ] **T-17.4** Trade integration tests · 0.25 h · Opus 5.5 · medium
- [ ] **T-17.5** Admin tests and reconciliation INV-01 to INV-06 after the whole suite · 0.15 h · Opus 5.5 · medium
- [ ] **CP-3**: stop and report to the owner

## T-18 Playwright E2E (0.55 h)

- [ ] **T-18.1** Playwright setup · 0.15 h · Sonnet 5.5 · medium
- [ ] **T-18.2** Flow 1 · 0.12 h · Sonnet 5.5 · medium
- [ ] **T-18.3** Flow 2 · 0.13 h · Sonnet 5.5 · medium
- [ ] **T-18.4** Flow 3 · 0.15 h · Sonnet 5.5 · medium

## T-19 README and delivery check (0.20 h)

- [ ] **T-19.1** Root `README.md` condensed from 15 · 0.15 h · Haiku 5.5 · low
- [ ] **T-19.2** Run the delivery checklist · 0.05 h · Sonnet 5.5 · medium
- [ ] **CP-5**: stop and report to the owner

## T-20 Integration and debugging buffer (1.00 h)

- [ ] **T-20.1** Money-core review after T-08.3 · 0.20 h · Opus 5.5 · high
- [ ] **T-20.2** Reserve for wiring problems and failing tests. Not for new features. · 0.80 h · Same as the fixed subtask · same

## Open questions for the owner

_None yet._
