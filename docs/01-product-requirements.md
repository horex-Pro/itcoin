# itcoin: Product Requirements

All rules here come from the decision log. IDs in brackets (D-xxx) point to it.

## 1. Purpose

itcoin lets a student or teacher experience a complete Iranian-style digital exchange without real money. It shows live-derived prices in Toman, lets users fund a wallet through a realistic payment flow, trade, and see an accurate history. For the owner's classes it is a reference codebase for a correct, readable full-stack financial app (D-019).

## 2. Business and operating model

| Aspect | Rule |
|---|---|
| Money | Virtual only. No real payments, custody or withdrawals (D-002, D-003). |
| Counterparty | The platform fills every Buy, Sell and Convert itself at the calculated price. Users never trade with each other (D-003). |
| Supply | Unlimited for every asset. No platform balances (D-045). |
| Revenue (simulated) | 1% spread on Buy and Sell (D-005, D-008). 2% fee on Convert (B-011, D-050). Both are recorded per trade for admin views (D-045). |
| Funding | Toman enters only through mock-gateway deposits (D-038) and admin top-ups (D-037, D-058). |

## 3. Users and roles

| Actor | Description | Can |
|---|---|---|
| Visitor | Not logged in | See the landing page and the live price list (D-064); register; log in. |
| USER | Registered, email verified, active | Deposit, Buy, Sell, Convert, view wallet, history and charts (D-065). |
| ADMIN | Seeded from `.env` (D-035) | Use the admin panel only: view/search users, block/unblock, soft delete, Toman top-up, enable/disable assets, view all transactions (D-056 to D-063, D-086). No wallet, no trading (D-063). |

Audience: the owner's programming students, who read the code, run it locally and use it as test users.

## 4. MVP scope

### In scope (P0)

| Area | Features (see 02) |
|---|---|
| Authentication | Register with email OTP, verify, resend, login, silent refresh, logout, roles, admin seed (AUTH-001 to AUTH-006) |
| Assets and prices | 20 assets, 3 price sources, Toman conversion, buy/sell prices, staleness, public price list, per-asset charts (ASSET-001, PRICE-001 to PRICE-003) |
| Wallet | Balances, ledger, mock-gateway deposits, transaction history with filters (WALLET-001 to WALLET-003) |
| Trading | Buy, Sell, Convert with price-change re-confirmation (TRADE-001, TRADE-002, CONVERSION-001) |
| Admin | Users, top-up, assets, all transactions, audit recording (ADMIN-001 to ADMIN-005) |
| Interface | Glass design system with dark/light themes, landing, public prices, 5 user pages, admin pages, mock gateway page, polished mobile (UI-001 to UI-005) |
| Quality | Unit and integration tests, 3 Playwright flows, scenario checklist (12) |

### Out of scope

See `17-mvp-scope-and-time-budget.md` §3 for the prioritised list (P2/P3).

## 5. User journeys

| ID | Journey | Steps |
|---|---|---|
| J1 | Sign up | Visitor opens the landing page → sees live prices → Register (username, email, password) → receives a 6-digit code by email → enters it → is sent to Login with a success message → logs in → lands on Dashboard. |
| J2 | Deposit | User opens Wallet → Deposit → enters whole Toman (100,000 to 1,000,000,000) → is redirected to the mock gateway → presses Pay → returns to the result page → the server verifies with the gateway → Toman balance increases once → result shows SUCCESS. Cancel and Fail paths end as CANCELLED / FAILED with no balance change. |
| J3 | Buy | User opens Trade → Buy tab → picks an asset → types Toman to spend → Review shows amount received at the buy price → Confirm → if the price changed, the new price is shown and the user confirms again → balances update → toast and history entry. |
| J4 | Sell | Same as J3 with the asset amount to sell and the sell price. |
| J5 | Convert | User picks source and target assets → types the source amount → Review shows the amount received, plus the 2% fee charged in the source asset on top → Confirm (re-confirm on price change). |
| J6 | History | User opens History → sees deposits, buys, sells, conversions and admin credits, newest first, 20 per page → filters by type and/or asset. |
| J7 | Charts | User opens Market → selects an asset → sees a USD line chart with 24 h / 7 d / 30 d tabs. |
| J8 | Admin: block | Admin logs in → lands on the admin panel → Users → searches → blocks a user → that user's sessions end immediately and they cannot log in. |
| J9 | Admin: top-up | Admin opens a user → Top-up → enters an amount (≤ 1,000,000,000) and a reason → the user's Toman balance increases, with a ledger entry and an audit record. |
| J10 | Admin: assets | Admin → Assets → disables an asset → it disappears from the market and price lists and cannot be traded. Existing balances stay visible in wallets. |
| J11 | Admin: transactions | Admin → Transactions → filters all users' transactions by type, status, asset, user and date. |

## 6. Business rules summary

| Rule | Value |
|---|---|
| Market price | USD price × Wallex USDT→Toman rate |
| Buy / Sell price | Market × 1.01 / Market × 0.99 |
| Convert | Uses market prices of both assets, no spread. Fee = 2% of the source amount, charged in the source asset on top. |
| Minimum trade | 100,000 Toman: the Toman spent for Buy; amount × market price for Sell and Convert (D-052, D-097). No maximum. |
| Price at confirm | No lock. If the price behind the user's screen differs from the current price, the trade is rejected with the new price and must be confirmed again (D-048). |
| Rounding | Always in the platform's favour, to 2 / 8 / 6 dp for Toman / crypto / metals (D-051, D-095). |
| Stale | Price older than 5 min: shown greyed with its age; that asset cannot be traded. Stale rate: no trading at all (D-017). |
| Duplicates | Each deposit and each trade preview can complete only once (D-044). |
| Failures | Nothing is saved for a failed trade; the user gets a clear message (D-055). |

Detailed formulas: `08-wallet-and-financial-engine.md`.

## 7. Success criteria

The MVP is accepted when all of these hold:

1. All 20 assets appear on the public price list with a Toman buy price and sell price (2 dp, Latin digits) and a USD price. Each shows its age and goes grey after 5 minutes without fresh data.
2. The three Playwright flows (sign-up, deposit, buy-then-sell) pass on a fresh local install.
3. Every scenario in the checklist in `12-testing-strategy.md` has a passing automated test.
4. The reconciliation test passes: every balance equals the sum of its ledger entries after the full integration suite.
5. No money-handling code uses JavaScript floating-point numbers.
6. A new developer can start the app locally by following `15-deployment-and-delivery.md` in under 15 minutes, given Node.js and MongoDB installed (MongoDB set up once as in 15 §4) and an SMTP account.
7. Total build effort stays within about 12.7 agent-hours (D-092).

## 8. Assumptions made while writing the specification

These fill small gaps the interview did not cover. They are **not** owner-confirmed unless marked. More assumptions are written inline as "Assumption (owner review)" in 02, 07, 08, 09, 10, 11 and 12; all are listed in `17-mvp-scope-and-time-budget.md` §8. The owner should review them; until then the agent builds them as written.

| ID | Assumption |
|---|---|
| A-01 | Price fields used: Binance `ticker/price` `price` (last trade, USDT); xaus.com `spot_usd_oz` (gold) and `silver_usd_oz` (silver); Wallex `USDTTMN` `stats.lastPrice` (rate). |
| A-02 | Toman prices are calculated and sent by the API with 8 dp and shown with 2 dp (D-023). The price-change check (D-048) compares the exact API values the client received. |
| A-03 | Each trade has a Review step that returns a single-use **preview ID** (D-044). The preview does not lock the price (D-048). |
| A-04 | After a successful email verification the user goes to Login with a success message (no automatic login). |
| A-05 | USDT has no chart, because its USD price is fixed at $1. Its page shows a short note instead. |
| A-06 | ~~Framework companion packages need approval~~ **Approved by the owner (D-098).** |
| A-07 | Toman uses the code `TMN` in balances, ledger and API. |
| A-08 | Local ports: frontend 3000, backend 4000, MongoDB 27017. |
| A-09 | Blocking or deleting a user ends all their sessions at once. The auth guard checks the user's status on every request. |
| A-10 | Market and price lists show buy price, sell price and USD price. There is no 24-hour change percentage. |
| A-11 | Admins log in through the normal login page and are sent to `/admin`. |
| A-12 | A session's 30-day lifetime counts from login. Refreshing rotates the token but does not extend the 30 days. |
