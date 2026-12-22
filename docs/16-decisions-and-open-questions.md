# itcoin: Decisions and Open Questions

This is the living discovery log. It is updated after every interview answer and is the source of truth for the final `docs/` package. Agents must not treat anything here as a requirement unless its status is **Confirmed**.

- **Last updated:** 2026-12-20
- **Current phase:** Discovery complete (2026-12-22). Scope frozen (D-094). Documentation package written from this log.

**Status legend**

- **Confirmed**: explicitly approved by the product owner (Milad).
- **Confirmed (brief)**: stated as a starting point in the master brief. The requirement stands, but its detailed behaviour is still open.
- **Proposed**: an architect's recommendation. It is not a requirement until approved.
- **Open**: not yet answered.

---

## 1. Confirmed decisions

| ID | Topic | Decision | Reason | Impact | Status |
|---|---|---|---|---|---|
| D-001 | Project | The project is named **itcoin**. | Owner answer. | Project folder is `websites/itcoin/`. | Confirmed (2026-12-20) |
| D-002 | Operating model | itcoin is a **test / simulation app. No real money** is involved at any point. | Owner answer to Q1. | Financial rigour aims at a correct, testable demo, not regulatory compliance or real custody. | Confirmed (2026-12-20) |
| D-003 | Counterparty | The **platform itself fills** every buy, sell and conversion at the displayed price. Users never trade with each other. No real assets are held. There are **no withdrawals**. | Option A in Q1 ("just a test and simulate app"). | No order book, no matching engine and no withdrawal flow. | Confirmed (2026-12-20). Read from the Q1 answer; the owner can correct this. |
| D-004 | Transaction types | Three **separate** user operations, each with its own rules: **Buy** (Toman → asset), **Sell** (asset → Toman) and **Convert** (asset → asset), plus the Toman deposit (B-010). The brief's 2% fee (B-011) applies to Convert. Buy and Sell rules (fees, limits) are defined separately. | Owner answer to Q2 (option C). | Three operation types across API, UI, history and tests, so more rules and more tests than a single engine. | Confirmed (2026-12-20). Reading that Convert never involves Toman: the owner can correct this. |
| D-005 | Buy/Sell pricing | Buy and Sell carry **no visible fee**. The platform earns through a **spread**: every asset has a **buy price** above its market (reference) price and a **sell price** below it. The spread size and who controls it are still open (Q4). | Owner answer to Q3 (option C). | Two Toman prices per asset in lists, detail pages and quotes. The reference price must be defined precisely in Phase 2. | Confirmed (2026-12-20) |
| D-006 | Spread scope | **One spread value applies to every asset.** The value itself is still open (OQ-005). | Owner answer to Q4 (option A). | Buy and sell prices for all assets come from one number. | Confirmed (2026-12-20) |
| D-007 | Convert pricing | Convert uses the **market (reference) price of both assets**, with **no spread**, and charges the **2% fee** (B-011). The fee is the only charge on a conversion. | Owner answer to Q5 (option A). | Convert's quote = source amount × source market price ÷ target market price, minus 2%. Fee currency and rounding are Phase 5. | Confirmed (2026-12-20) |
| D-008 | Spread value | The spread is **1%**, the same distance above and below the market price: buy = market × 1.01, sell = market × 0.99, for every asset. | Owner answer to Q6. | Sell then Buy costs about 2%, the same as Convert's fee (D-007). | Confirmed (2026-12-20) |
| D-009 | Interview process | The rest of discovery runs **one batch per phase**: all of a phase's questions in one message, each with the architect's recommendation filled in. | Owner choice. | About 9 more rounds. A recommendation still becomes Confirmed only after the owner approves it. | Confirmed (2026-12-20) |
| D-010 | Where it runs | itcoin runs **only on the owner's computer** (local). No public deployment in the MVP. | Owner answer B1 1.2 (a). | Deployment doc covers local setup only. Price APIs must answer from the owner's computer (in Germany). | Confirmed (2026-12-20) |
| D-011 | MVP boundary | No must-haves beyond the brief and the confirmed decisions. | Owner answer B1 1.3 ("no"). | Anything new is P1 or later unless the owner adds it. | Confirmed (2026-12-20) |
| D-012 | Gold unit | Gold is priced **per gram of 18k**: USD spot per troy ounce ÷ 31.1035 × 0.75, then converted to Toman. It will not match Iran's street price for 18k gold. | Owner answer B1 2.2 (b). | Silver's unit is still open, because karats apply to gold only. | Confirmed (2026-12-20) |
| D-013 | Crypto price source | **Binance public market data** (`data-api.binance.vision`, no key). Prices are in USDT. | Owner answer B1 2.3 (a). | Reached from the owner's computer on 2026-12-20. | Confirmed (2026-12-20) |
| D-014 | Metals price source | **xaus.com spot API** (no key). One response carries gold (`spot_usd_oz`, `per_gram_usd`) and silver (`silver_usd_oz`). | Owner answer B1 2.4 (a). | Reached from the owner's computer on 2026-12-20. | Confirmed (2026-12-20) |
| D-015 | USD→Toman rate source | **Wallex USDT/Toman price only** (`api.wallex.ir/v1/markets`, symbol `USDTTMN`, quote already in Toman), with no fallback. Official docs: https://developers.wallex.ir/ (linked from wallex.ir/api-document; official SDKs at github.com/wallexchange). Replaces the earlier choice of Nobitex. | Owner answer B1b R4 (a) after Nobitex failed to answer from the owner's computer (F-005). | A Wallex outage longer than 5 min stops all trading (D-017). Endpoint fields and rate limits still need confirming from the docs in Phase 8. | Confirmed (2026-12-20) |
| D-016 | Secondary USD price | Show one USD figure under the Toman prices: the market (reference) price. 1 USDT is treated as $1 for this label only. | Owner answer B1 2.6 (a). | Resolves F-002. | Confirmed (2026-12-20) |
| D-017 | Stale prices | If a price is older than 5 min, show the last price greyed out with its age and disable Buy/Sell/Convert for that asset. If the USD→Toman rate is stale, all trading stops. | Owner answer B1 2.8 ("ok"). | Combined with D-015, a rate-source outage stops all trading. | Confirmed (2026-12-20) |
| D-018 | Charts | One line chart per asset (24 h / 7 d / 30 d) in USD, from provider history. Toman is shown for the current price only. | Owner answer B1 2.10 (b). | Binance klines for crypto. Metals history source to be confirmed in architecture. | Confirmed (2026-12-20) |
| D-019 | Purpose | itcoin is a **teaching project** for the owner's students. | Owner answer B1b R1. | Readable, conventional code and clear module boundaries matter more than clever optimisation. Shapes agent coding rules (Phase 8/10). | Confirmed (2026-12-20) |
| D-020 | Asset catalogue | Exactly 20 assets: USDT, BTC, ETH, BNB, SOL, XRP, TON, TRX, DOGE, ADA, LTC, AVAX, DOT, LINK, SHIB, BCH, XLM, PEPE, gold, silver. | Owner answer B1b R2. | Every crypto must exist as a `<SYMBOL>USDT` pair on Binance. USDT itself is priced from the Wallex rate. | Confirmed (2026-12-20) |
| D-021 | Silver unit | Silver is priced **per gram of pure silver**: USD spot per troy ounce ÷ 31.1035, then converted to Toman. | Owner answer B1b R3 (a). | | Confirmed (2026-12-20) |
| D-022 | Refresh | The backend fetches all prices **every 15 s**, and the frontend re-reads **every 15 s**. | Owner answer B1b R5 (b). | Gold and silver still change at most every 30 s because xaus.com caches for 30 s. | Confirmed (2026-12-20) |
| D-023 | Display precision | **Every Toman price shows 2 decimals.** Crypto amounts: up to 8 decimals. Metals: grams to 3 decimals. USD: 2 decimals, more for prices under $1. | Owner answers B1 2.9 ("ok") and B1b R6 (b). | SHIB (~0.93 Toman) and PEPE (~1.18 Toman) show their buy/sell difference. Display only: calculation precision is Phase 5. See F-006. | Confirmed (2026-12-20) |
| D-024 | OTP email delivery | Codes are sent as **real email through an SMTP account the owner provides** (for example a Gmail app password), using **Nodemailer**. In development mode the code is also written to the server log. | Owner approved B2 3.1 ★. | Resolves F-001. SMTP settings live in the backend `.env`. | Confirmed (2026-12-20) |
| D-025 | Token lifetimes | **Access token 15 min, refresh token 30 days.** Changes brief B-009 (24 h access) with the owner's approval. | Owner approved B2 3.2 ★. Reason: an access token cannot be revoked before it expires. | The frontend must renew access tokens silently. | Confirmed (2026-12-20) |
| D-026 | Token storage | Both tokens are kept in **httpOnly cookies**. Page scripts cannot read them. | Owner approved B2 3.3 ★. | Cookie flags and CSRF handling are specified in Phase 8. | Confirmed (2026-12-20) |
| D-027 | Rotation and logout | Every refresh issues a new refresh token and retires the old one. The server stores only token hashes. Reuse of a retired token ends that login. Logout ends the session on the server and clears both cookies. | Owner approved B2 3.4 ★. | Needs a sessions collection. | Confirmed (2026-12-20) |
| D-028 | Multiple devices | An account may be logged in on several devices. Logout ends only the current device's login. | Owner approved B2 3.5 ★. | | Confirmed (2026-12-20) |
| D-029 | OTP rules | 6 digits, valid 10 minutes, stored hashed. 5 wrong attempts cancel the code. A new code at most once per 60 s and 5 per hour. | Owner approved B2 3.6 ★. | | Confirmed (2026-12-20) |
| D-030 | Unverified users | A user who has not verified their email **cannot log in**. Login answers "verify your email" and offers a resend. | Owner approved B2 3.7 ★. | | Confirmed (2026-12-20) |
| D-031 | Passwords | At least 8 characters with at least one letter and one digit. Hashed with **bcrypt**. | Owner approved B2 3.8 ★. | | Confirmed (2026-12-20) |
| D-032 | Brute-force protection | 5 failed logins for one email within 15 min lock that email for 15 min. Plus a general request limit on auth endpoints with **@nestjs/throttler** (in-memory). | Owner approved B2 3.9 ★. | No Redis. Limits reset when the server restarts (acceptable for local use). | Confirmed (2026-12-20) |
| D-033 | Forgot password | **Not in the MVP** (P2). | Owner approved B2 3.10 ★. Budget. | A user who forgets their password cannot recover the account in the MVP. | Confirmed (2026-12-20) |
| D-034 | Username and email | Username 3–20 characters (English letters, digits, underscore), unique, case-insensitive. Email unique, case-insensitive. Login is email + password. | Owner approved B2 3.11 ★. | | Confirmed (2026-12-20) |
| D-035 | First admin | Created automatically at first start from an email and password in the backend `.env`. No public way to become an admin. | Owner approved B2 3.12 ★. | Admin permissions are defined in Phase 6. | Confirmed (2026-12-20) |
| D-036 | Stack additions (Phase 3) | Approved new libraries: **Nodemailer**, **bcrypt**, **@nestjs/throttler**. | Follows from D-024, D-031, D-032. | Extends B-013. | Confirmed (2026-12-20) |
| D-037 | Getting Toman | Users get virtual Toman through **(1) deposits via the mock gateway** and **(2) admin top-ups**. No welcome balance. | Owner answer B3 4.1. | An admin top-up is a second way to create money. It must write a ledger entry (type ADMIN_CREDIT, admin ID, reason). Its limits and whether admins can also debit are Phase 6 questions. | Confirmed (2026-12-20) |
| D-038 | Deposit flow | A **mock gateway built into itcoin**: create a PENDING deposit → redirect to the gateway page (Pay / Cancel / Fail) → gateway callback → **server-side verify** → credit once. The browser returning is never proof of payment. | Owner answer B3 4.2 ★. | | Confirmed (2026-12-20) |
| D-039 | Deposit statuses | PENDING → SUCCESS / FAILED / CANCELLED, or **EXPIRED after 30 minutes** pending. | Owner answer B3 4.3. | | Confirmed (2026-12-20) |
| D-040 | Deposit limits | Whole Toman only. Min **100,000**, max **1,000,000,000** per deposit. No daily limit. | Owner answer B3 4.4 ★. | | Confirmed (2026-12-20) |
| D-041 | Wallet and ledger | One balance per user per asset (Toman + 20 assets), never negative. **Every balance change writes an append-only ledger entry** (amount, balance after, type, reference). Ledger entries are never edited or deleted. | Owner answer B3 4.5/4.6 ★. | | Confirmed (2026-12-20) |
| D-042 | Atomicity | **MongoDB multi-document transactions**: balances, ledger entries and the deposit/trade record commit together or not at all. Local MongoDB runs as a **single-node replica set**. | Owner answer B3 4.7 ★. | Local setup guide must include the replica-set step. | Confirmed (2026-12-20) |
| D-043 | Number handling | Money is stored as **Decimal128** and calculated with **decimal.js** (approved library). JavaScript floating-point numbers are never used for money. | Owner answer B3 4.8 ★. | | Confirmed (2026-12-20) |
| D-044 | Duplicate protection | Every deposit and trade has a **server-issued ID that can complete only once**. No separate idempotency-key system. | Owner answer B3 4.9 ★. | | Confirmed (2026-12-20) |
| D-045 | Platform side | The platform has **unlimited supply** of every asset. The ledger records the user's side plus the **fee or spread earned per trade** (for admin revenue views). No platform balances. | Owner answer B3 4.10 ★. | | Confirmed (2026-12-20) |
| D-046 | Transaction history | **One list** of deposits, buys, sells, conversions and admin credits, newest first, 20 per page, filter by type and asset. | Owner answer B3 4.11 ★. | Date format is Phase 7. | Confirmed (2026-12-20) |
| D-047 | Reconciliation | **Automated tests** check that every balance equals the sum of its ledger entries. No admin screen for it in the MVP. | Owner answer B3 4.12 ★. | | Confirmed (2026-12-20) |
| D-048 | Price at confirmation | **No price lock.** The client sends the price(s) it showed. At confirmation the server compares them with its current price(s). If they differ at all, nothing executes: the server answers PRICE_CHANGED with the new price, and the user must confirm again. If they match, the trade runs at that price. | Owner answers B4 (No lock, then "Re-confirm if price changed"). | Prices refresh every 15 s (D-022), so a confirm more than ~15 s after the form loaded will often need a second confirm. Owner was told this. See F-007. | Confirmed (2026-12-20) |
| D-049 | Trade inputs | Buy: the user types the **Toman to spend**. Sell: the **asset amount** to sell. Convert: the **source asset amount**. | Owner answer B4 ★. | | Confirmed (2026-12-20) |
| D-050 | Convert fee | The 2% fee is charged **in the source asset, on top of the amount converted**. Converting X BTC to ETH debits X × 1.02 BTC and credits X × BTC market price ÷ ETH market price in ETH. | Owner answer B4 ("From what they send"). | The user needs a balance of at least amount × 1.02. Fee revenue is recorded in the source asset. | Confirmed (2026-12-20) |
| D-051 | Rounding | Always in the **platform's favour**: what the user receives rounds down and what they pay rounds up. Stored precision: **Toman 2 decimals, crypto 8, metals 3 (grams)**. | Owner answer B4 ★. | Toman balances carry 2 decimals. Deposits stay whole Toman (D-040). | Confirmed (2026-12-20) |
| D-052 | Trade size | Each Buy, Sell or Convert is worth **at least 100,000 Toman**, measured at the market (reference) price. **No maximum** beyond the user's balance. | Owner answer B4 ★. | | Confirmed (2026-12-20) |
| D-053 | Insufficient balance | The form blocks the trade, shows an error and offers a **Max** button (largest allowed amount, after fee for Convert = balance ÷ 1.02, rounded down). The server re-checks the balance inside the transaction. | Owner answer B4 ★. | | Confirmed (2026-12-20) |
| D-054 | Convert pairs | **Any of the 20 assets to any other** (380 pairs), including gold, silver and USDT. Toman only through Buy/Sell. | Owner answer B4 ★. | | Confirmed (2026-12-20) |
| D-055 | Failed trades | **Only successful trades are saved.** A failure (price changed, low balance, stale price, minimum not met, error) changes nothing, shows a clear message and is written to the server log. | Owner answer B4 ★. | Failures are not in the user's history. | Confirmed (2026-12-20) |
| D-056 | Admin: users | The admin can **view and search users**, **block/unblock** them (blocked users cannot log in and their sessions end) and **delete** them. There is no way to make another user an admin. Admins cannot be blocked or deleted from the UI. | Owner answer B5 (multi-select). | | Confirmed (2026-12-20) |
| D-057 | Admin: delete | Delete is a **soft delete**: the account is hidden, login disabled and sessions ended. Balances and ledger are kept. The email and username stay taken. | Owner answer B5 ★. | Keeps D-041 and D-047 intact. | Confirmed (2026-12-20) |
| D-058 | Admin: top-up | **Credit only**, written **reason required**, at most **1,000,000,000 Toman** per top-up. Writes a ledger entry (ADMIN_CREDIT). | Owner answer B5 ★. | Completes D-037. | Confirmed (2026-12-20) |
| D-059 | Admin: assets | The admin can **enable or disable** each of the 20 assets. A disabled asset cannot be bought, sold or converted, and is hidden from the market list. Existing balances are kept and still shown in the wallet. | Owner answer B5 ★. | | Confirmed (2026-12-20) |
| D-060 | Admin: pricing settings | The 1% spread and 2% Convert fee are **fixed in backend config**, not editable in the admin panel. | Owner answer B5 ★. | Makes R-006 unnecessary. | Confirmed (2026-12-20) |
| D-061 | Admin: monitoring | An **overview** (user count, deposits, trades, fee + spread revenue) plus **one list of every user's transactions** with filters. | Owner answer B5 ★. | | Confirmed (2026-12-20) |
| D-062 | Admin: audit log | Every admin action (top-up, block/unblock, delete, asset enable/disable) is recorded (admin, action, target, details, time) and shown in a **read-only admin screen**. | Owner answer B5 ★. | | Confirmed (2026-12-20) |
| D-063 | Admin: no wallet | Admin accounts use the **admin panel only**. They have no wallet and cannot deposit or trade. | Owner answer B5 ★. | | Confirmed (2026-12-20) |
| D-064 | Public pages | Before login: a **landing page**, a **public live price list** of the 20 assets, **login** and **register**. | Owner answer B6 ★. | | Confirmed (2026-12-20) |
| D-065 | User pages | After login, **5 pages**: Dashboard (portfolio), Market (prices + per-asset chart), Trade (Buy / Sell / Convert tabs), Wallet (balances + deposit), History. | Owner answer B6 ★. | Admin panel pages follow D-056 to D-062. | Confirmed (2026-12-20) |
| D-066 | Responsive | **Desktop and mobile** both polished. The desktop sidebar becomes a bottom navigation bar on phones. | Owner answer B6 ★. | | Confirmed (2026-12-20) |
| D-067 | Theme | Starts by **following the device's dark/light setting**. A toggle in the header overrides it, and the choice is remembered. | Owner answer B6 ★. | | Confirmed (2026-12-20) |
| D-068 | Design source | A **written style guide** in the docs (colours, glass blur, radius, spacing, components), built with shadcn/ui. No Figma file. | Owner answer B6 ★. | Style guide goes in 10-ui-ux-specification.md. | Confirmed (2026-12-20) |
| D-069 | Colours | **Gold accents on deep navy**, for both themes. | Owner answer B6 ★. | | Confirmed (2026-12-20) |
| D-070 | Font | **Vazirmatn**. | Owner answer B6 ★. | Replaces R-004 (now confirmed). | Confirmed (2026-12-20) |
| D-071 | Digits | **English (Latin) digits everywhere**, with thousands separators. Inputs also accept Persian digits typed by the user and convert them. | Owner answer B6 (not the recommendation). | Use number formatting with Latin digits (e.g. `en-US` grouping) inside the RTL layout. | Confirmed (2026-12-20) |
| D-072 | Dates | **Persian (Jalali) calendar, Tehran time**, shown with Latin digits (D-071), e.g. 1405/09/29 14:30. Uses the browser's built-in Intl formatting (`fa-IR-u-ca-persian-nu-latn`, time zone Asia/Tehran). No extra library. | Owner answer B6 ★. | | Confirmed (2026-12-20) |
| D-073 | UI states | **Skeleton placeholders** while loading, friendly **empty-state messages**, **toast pop-ups** for errors. | Owner answer B6 ★. | | Confirmed (2026-12-20) |
| D-074 | Charts (scope) | **Only the per-asset price chart** (D-018). No portfolio chart. | Owner answer B6 ★. | | Confirmed (2026-12-20) |
| D-075 | Repo layout | **One repository with two folders**, `frontend/` (Next.js) and `backend/` (NestJS). No monorepo tooling. | Owner answer B7 ★. | API types are written out on both sides from the spec. | Confirmed (2026-12-20) |
| D-076 | Frontend data access | **Browser → NestJS API directly with TanStack Query** from client components. Cookies are sent automatically (`credentials: include`). CORS allows the local frontend origin only. | Owner answer B7 ★. | No Next.js server actions for API calls. | Confirmed (2026-12-20) |
| D-077 | MongoDB library | **Mongoose** via `@nestjs/mongoose`. | Owner answer B7 ★. | Supports sessions/transactions and Decimal128. | Confirmed (2026-12-20) |
| D-078 | Local database | **MongoDB Community installed on the owner's computer**, set up once as a **single-node replica set (`rs0`)**. **No Docker** anywhere in the project. | Owner answer B7, revised 2026-12-22: the owner does not want Docker (was Docker Compose). | Setup steps in 15 §4. Tests still use mongodb-memory-server (D-082). No budget change. | Confirmed (revised 2026-12-22) |
| D-079 | Scheduler | **@nestjs/schedule** runs the 15-second price fetch inside the backend process. | Owner answer B7 ★. | Approved library. | Confirmed (2026-12-20) |
| D-080 | API style and docs | REST + JSON under **/api/v1**. Interactive **Swagger** page at **/api/docs** via @nestjs/swagger. | Owner answer B7 ★. | Approved library. | Confirmed (2026-12-20) |
| D-081 | Metals 24 h chart | itcoin **stores its own gold and silver prices every 5 minutes** for the 24 h chart. 7 d / 30 d come from xaus.com daily history. The 24 h chart fills during the first day. | Owner answer B7 ★. | See F-008. | Confirmed (2026-12-20) |
| D-082 | Backend tests | **Jest + Supertest**, with **mongodb-memory-server in replica-set mode** so transactions work in tests. | Owner answer B8 ★. | Approved test libraries. | Confirmed (2026-12-20) |
| D-083 | E2E tests | **Playwright**, 4 key flows: register + verify, deposit, buy then sell, convert. | Owner answer B8 ★. | Needs a test mode for email and prices (see R-007). | Confirmed (2026-12-20) |
| D-084 | Frontend tests | No separate React component tests. Small unit tests for frontend logic only (number/date formatting, digit conversion). E2E covers the UI. | Owner answer B8 ★. | | Confirmed (2026-12-20) |
| D-085 | Test target | A **scenario checklist**: every listed money, auth and price scenario has a test. No coverage percentage. | Owner answer B8 ★. | Checklist goes in 12-testing-strategy.md. | Confirmed (2026-12-20) |
| D-086 | Cut: admin overview and audit screen | **No admin overview cards and no audit-log screen.** Admin actions are still recorded in the database (D-062 keeps its recording part). | Owner answer B9. Saves ~0.30 h. | Changes D-061 (overview removed; all-transactions list stays) and D-062 (screen removed). | Confirmed (2026-12-22) |
| D-087 | Cut: E2E flows | Playwright covers **3 flows**: register + verify, deposit, buy then sell. Convert is covered by backend integration tests. | Owner answer B9. Saves ~0.20 h. | Changes D-083. | Confirmed (2026-12-22) |
| D-088 | Cut: login lockout | **No per-email login lockout.** The general request limit (@nestjs/throttler) stays. | Owner answer B9. Saves ~0.15 h. | Changes D-032. | Confirmed (2026-12-22) |
| D-089 | Cut: token reuse detection | **No refresh-token reuse detection.** Rotation stays: every refresh issues a new token and invalidates the old one. | Owner answer B9 (not recommended). Saves ~0.15 h. | Changes D-027. A stolen, already-rotated token is rejected but does not end the session. | Confirmed (2026-12-22) |
| D-090 | Test mode | When `NODE_ENV=test`: an in-memory email inbox that tests can read, and a fixed fake price provider. Both are off outside tests. | Owner answer B9 ★. | Confirms R-007. | Confirmed (2026-12-22) |
| D-091 | UI items kept | Polished mobile, landing page, 24 h metal chart and history filters **all stay** in the MVP. | Owner answer B9 follow-up ("No, keep them"). | Estimate is ~12.65 h, about 0.65 h over the limit. See F-009. | Confirmed (2026-12-22) |
| D-092 | Time budget | The hard limit is **raised from 12 to about 12.7 effective agent-hours**. The current estimate is 12.65 h. | Owner answer B9b ("Raise the limit to ~12.7 h"), after declining further cuts. | Replaces B-015's 12 h figure. Only ~0.05 h of headroom is left; any new scope needs an equal cut. | Confirmed (2026-12-22) |
| D-093 | Agents | **One Claude Code agent** builds everything in sequence. Clock time ≈ agent time (~12.65 h) plus owner review. | Owner answer B9b. | No parallel work, so no shared-file conflicts. | Confirmed (2026-12-22) |
| D-094 | Scope freeze | **MVP scope is frozen** as recorded in this log. The documentation package is written from it. | Owner answer B9 ("Freeze and write docs"). | New features go to P2 unless the owner reopens scope. | Confirmed (2026-12-22) |
| D-095 | Metal precision | Gold and silver amounts are stored and shown with **6 decimal places** (grams). Changes the metals part of D-051 and D-023 (was 3). | Owner answer 2026-12-22, after the docs showed 0.001 g of gold ≈ 25,600 Toman: a 100,000-Toman buy would lose ~23% to rounding. | 0.000001 g ≈ 26 Toman. Asset `decimals` = 6 for GOLD and SILVER. | Confirmed (2026-12-22) |
| D-096 | Paid deposit, late callback | If the gateway payment was made (PAID) before the 30-minute expiry, the deposit is credited as SUCCESS even when the callback or expiry job runs later. Only unpaid deposits become EXPIRED. Refines D-039. | Owner answer 2026-12-22 (★). | Payment itself is refused after expiry (DEPOSIT_EXPIRED). | Confirmed (2026-12-22) |
| D-097 | Buy minimum | For a **Buy**, the 100,000-Toman minimum is checked on the **Toman spent**. For Sell and Convert it is checked on amount × market price. Refines D-052. | Owner answer 2026-12-22 (★). | A Buy of exactly 100,000 Toman is allowed. | Confirmed (2026-12-22) |
| D-098 | Framework packages | Approved: @nestjs/config, @nestjs/jwt, cookie-parser, class-validator, class-transformer (backend); lucide-react, sonner, next-themes, react-chartjs-2 (frontend). | Owner answer 2026-12-22 (★). Resolves A-06. | Standard companions of NestJS, shadcn/ui and Chart.js. No budget change. | Confirmed (2026-12-22) |
| D-099 | Model and effort per task | Every task in 13 carries a suggested **model and effort level**: Opus 5.5 for money, auth, price and money-test tasks; Sonnet 5.5 for the rest; Haiku 5.5 for the README and small mechanical subtasks. Rules for escalation and token saving are in 14 §9. | Owner request 2026-12-22: code quality first, while managing tokens and usage limits. | No change to hours or scope. Fable 5.2 not used. | Confirmed (2026-12-22) |
| D-100 | Small subtasks | The 20 tasks are split into **80 small subtasks** (T-xx.y). No work subtask is longer than 0.30 h. Each has its own model · effort, dependency and "Done when" check. `TASKS.md` in the project root is the checklist and replaces `PROGRESS.md`. | Owner request 2026-12-22: split all large tasks into small pieces. | Task totals and the 12.65 h total are unchanged. One commit per subtask. | Confirmed (2026-12-22) |

### Starting points from the master brief

| ID | Topic | Requirement | Status |
|---|---|---|---|
| B-001 | Language and layout | The whole UI is in Persian with a right-to-left (RTL) layout. | Confirmed (brief) |
| B-002 | Visual direction | Modern, minimalist and premium financial look. Custom glassmorphism-inspired design system with dark and light mode. | Confirmed (brief) |
| B-003 | Asset catalogue | At least 20 assets, including cryptocurrencies, gold, silver and USDT. The rest is defined in Phase 2. | Confirmed (brief) |
| B-004 | Pricing | Prices come from official APIs in USD or the source currency and are converted to Toman with a USD→Toman rate. Toman is the primary price and USD is smaller secondary text. Stale or fabricated prices are never shown as live. Providers, rate source and refresh rules are still open. | Confirmed (brief) |
| B-005 | Transaction currency | Toman is the primary transaction currency. | Confirmed (brief) |
| B-006 | Roles | Two roles: ADMIN and USER. Their permissions are still open. | Confirmed (brief) |
| B-007 | Registration | Username, password and email. The email is verified with a one-time code (OTP). | Confirmed (brief) |
| B-008 | Login | Email and password. Uses an access token and a refresh token. | Confirmed (brief) |
| B-009 | Token lifetimes | Access token 24 h, refresh token 30 d. These are initial values and get a security review in Phase 3. | **Superseded by D-025** |
| B-010 | Wallet | View balances, deposit Toman through a hypothetical gateway, record transactions and show history. A frontend redirect is never proof of payment. | Confirmed (brief) |
| B-011 | Conversion | Users convert any supported asset directly into another, with a 2% fee per conversion. Fee currency, rounding and limits are still open. | Confirmed (brief) |
| B-012 | Trading engine | No real trading engine or external liquidity unless explicitly approved. | Confirmed (brief) |
| B-013 | Stack | Frontend: Next.js, TypeScript, TanStack Query, React Hook Form, Tailwind CSS, shadcn/ui, Chart.js. Backend: NestJS, TypeScript, MongoDB. No other technology, service or infrastructure without a stated need and owner approval. | Confirmed (brief) |
| B-014 | Testing | Unit, integration and end-to-end tests. Tools are chosen in Phase 9. | Confirmed (brief) |
| B-015 | Time budget | At most **12 effective AI-agent hours**, including integration, debugging and testing. Aggregate agent-hours and wall-clock time are reported separately. | **Changed by D-092** (about 12.7 h) |
| B-016 | Process | No application code during discovery. All documents are in English. | Confirmed (brief) |

---

## 2. Proposed recommendations (awaiting approval)

| ID | Topic | Recommendation | Reason | Impact | Status |
|---|---|---|---|---|---|
| R-001 | Scope | Keep KYC / identity verification and on-chain crypto deposits (wallet addresses, blockchain) out of the MVP. | Both are real-money concerns (D-002) and each would take several hours. | Frees budget for the core flows. | Proposed |
| R-002 | Financial correctness | Even with virtual money, update balances atomically (never read-modify-write) and keep an append-only transaction record for every balance change. | Required by brief §10. It is also what makes the demo trustworthy and testable. | Shapes the wallet and ledger design in Phase 4. Costs little if designed in from the start. | Proposed |
| R-003 | ~~Architecture~~ (confirmed through D-075 to D-080) | A modular monolith: one Next.js app and one NestJS API with domain modules. No microservices, queues or caches unless a requirement calls for them. | Brief §10 and the 12 h budget. | Settled in Phase 8. | Proposed |
| R-004 | ~~Typography~~ (confirmed as D-070) | Use Vazirmatn as the Persian typeface. | Free, well suited to Persian RTL interfaces. | Settled in Phase 7. | Proposed |
| R-005 | Engine design | Build Buy, Sell and Convert on one shared execution core (quote, balance check, atomic balance update, ledger entry) and put each operation's own rules on top. | D-004 needs separate rules. Sharing the core keeps three operations much cheaper than three separate implementations. | Settled in Phases 5 and 8. | Proposed |
| R-007 | ~~Test mode~~ (confirmed as D-090) | When `NODE_ENV=test`, emails go to an in-memory inbox that tests can read, and prices come from a fixed fake provider. Both are switched off outside tests. | E2E tests must not depend on a real mailbox or on live, moving prices. | Small; included in task 15 of the draft budget. | Proposed (asked in B9) |
| R-006 | ~~Spread storage~~ (no longer needed: D-060) | Store the spread on each asset record, all set from one shared default (D-006). | Behaves as one global value now, but a single asset can change later without a redesign. | Small effect on the asset data model (Phase 2 / Phase 8). Whether the admin can edit it is a Phase 6 question. | Proposed |

---

## 3. Open questions

**Phase 1: Product Definition**
- ~~OQ-001: Supported transaction types.~~ Answered in Q2 (D-004).
- ~~OQ-002: Purpose and audience.~~ Answered (D-019).
- ~~OQ-003: MVP boundaries.~~ Answered (D-011).
- ~~OQ-004: How Buy and Sell are charged.~~ Answered in Q3 (D-005).
- ~~OQ-005: The spread value.~~ Answered in Q6 (D-008).
- ~~OQ-006: Which prices Convert uses.~~ Answered in Q5 (D-007).

**Phase 2: Assets and Pricing**
- ~~OQ-010: Asset list.~~ Answered (D-020).
- ~~OQ-011: Price providers and rate source.~~ Answered (D-013, D-014, D-015).
- ~~OQ-012: Refresh, staleness, failure.~~ Answered (D-017, D-022).
- ~~OQ-013: Charts.~~ Answered (D-018).

**Phase 3: Authentication and Security**
- ~~OQ-020: OTP email delivery.~~ Answered (D-024).
- ~~OQ-021: Password recovery.~~ Answered (D-033).
- ~~OQ-022: Tokens.~~ Answered (D-025 to D-028).

**Phase 4: Wallet**
- ~~OQ-030: Getting Toman.~~ Answered (D-037).
- ~~OQ-031: Mock gateway.~~ Answered (D-038 to D-040).

**Phase 5: Conversion**
- ~~OQ-040: Conversion rules.~~ Answered (D-048 to D-055).

**Phase 6: Admin**
- ~~OQ-050: Admin capabilities.~~ Answered (D-056 to D-063).

**Phases 7–10:** complete (see section 1, D-064 to D-098).

---

## 3a. Batch B1: questions and the architect's recommendations (answered; see D-010 to D-023)

Kept for history. The owner's answers in section 1 are what count.

| Q | Topic | Recommendation (Proposed) |
|---|---|---|
| 1.1 | Purpose and audience | Owner's call. No recommendation. |
| 1.2 | Where it runs | A server outside Iran and the US (for example EU), or local only. Iranian hosting would rule out Binance. |
| 1.3 | Extra must-haves beyond the brief | None. The brief plus decisions D-001 to D-009 is the MVP. |
| 2.1 | Asset list | 18 cryptos (USDT, BTC, ETH, BNB, SOL, XRP, TON, TRX, DOGE, ADA, LTC, AVAX, DOT, LINK, SHIB, BCH, XLM, PEPE) + gold + silver = 20. |
| 2.2 | Gold/silver unit | Per gram of 24k (pure) metal, derived from the USD spot price per troy ounce. |
| 2.3 | Crypto price source | Binance public market-data API (`data-api.binance.vision`, no key). |
| 2.4 | Gold/silver price source | xaus.com spot API (free, no key, XAU + XAG). |
| 2.5 | USD→Toman rate | Nobitex USDT/IRT market price, with an admin-entered rate as labelled fallback. |
| 2.6 | Secondary price under Toman | One USD figure: the market (reference) price, treating 1 USDT = 1 USD. |
| 2.7 | Refresh | Backend fetches every 60 s and stores the result. Frontend re-reads every 30 s. |
| 2.8 | Stale data | Older than 5 min: show the last price greyed out with its age and disable trading for that asset. A stale USD→Toman rate disables all trading. |
| 2.9 | Precision | Toman: whole numbers. Crypto amounts: up to 8 decimals. Metals: grams to 3 decimals. USD: 2 decimals, more for prices under $1. |
| 2.10 | Charts | A per-asset line chart (24 h / 7 d / 30 d) in USD from provider history. Toman is shown for the current price only. |

## 3c. Batch B2: Phase 3 questions and the architect's recommendations (answered: all approved; see D-024 to D-036)

Kept for history.

| Q | Topic | Recommendation (Proposed) |
|---|---|---|
| 3.1 | Sending OTP emails (F-001) | Real email through an SMTP account the owner provides, sent with Nodemailer (new library). In development, the code is also written to the server log. |
| 3.2 | Token lifetimes | Access 15 min, refresh 30 d (the brief says 24 h / 30 d). |
| 3.3 | Token storage | Both tokens in httpOnly cookies. |
| 3.4 | Rotation and logout | Rotate the refresh token on every use. Store only hashes. Reuse of a retired token ends that login. Logout ends the session on the server and clears the cookies. |
| 3.5 | Several devices | Allowed. Logout ends only the current device's login. |
| 3.6 | OTP rules | 6 digits, valid 10 min, stored hashed. 5 wrong tries kill the code. Resend at most once per 60 s and 5 per hour. |
| 3.7 | Unverified users | Cannot log in. Login says to verify the email and offers a resend. |
| 3.8 | Passwords | At least 8 characters with at least one letter and one digit. Hashed with bcrypt (new library). |
| 3.9 | Brute force | 5 failed logins for one email within 15 min lock it for 15 min. A general request limit on auth endpoints with @nestjs/throttler (in-memory, new library). |
| 3.10 | Forgot password | Not in the MVP (P2). The budget is already tight. |
| 3.11 | Username and email | Username 3–20 characters (English letters, digits, underscore), unique, case-insensitive. Email unique, case-insensitive. Login stays email + password. |
| 3.12 | First admin | Created automatically at first start from an email and password in the backend's `.env`. No public admin sign-up. |

## 3d. Batch B3: Phase 4 questions and the architect's recommendations (answered; see D-037 to D-047)

Kept for history. Differences from the recommendation: 4.1 (admin top-ups added) and 4.3 (30-minute expiry).

| Q | Topic | Recommendation (Proposed) |
|---|---|---|
| 4.1 | Getting virtual Toman | Only through deposits via the mock gateway. |
| 4.2 | Mock gateway flow | A mock gateway built into itcoin: create a pending deposit → redirect to the gateway page (Pay / Cancel / Fail) → callback → server-side verify → credit once. |
| 4.3 | Deposit statuses | PENDING → SUCCESS / FAILED / CANCELLED / EXPIRED (PENDING older than 15 min). |
| 4.4 | Deposit limits | Whole Toman. Min 100,000, max 1,000,000,000 per deposit. No daily limit. |
| 4.5 | Wallet structure | One balance per user per asset (Toman + 20 assets). Never negative. |
| 4.6 | Ledger | An append-only ledger entry for every balance change (amount, balance after, type, reference). |
| 4.7 | Atomicity | MongoDB transactions: balance updates, ledger entries and the deposit/trade record commit together. Local MongoDB runs as a single-node replica set. |
| 4.8 | Number storage | Decimal128 in MongoDB and decimal.js in code (new library). No JavaScript floating-point numbers for money. |
| 4.9 | Duplicate requests | Each deposit and trade has a server-issued ID that can complete only once. No separate idempotency-key system. |
| 4.10 | Platform side | Unlimited platform supply. The ledger records the user side plus the fee or spread earned on each trade. |
| 4.11 | Transaction history | One list of all deposits, buys, sells and conversions, newest first, 20 per page, filter by type and asset. |
| 4.12 | Reconciliation | Automated tests check that every balance equals the sum of its ledger entries. No admin screen for it in the MVP. |

## 3e. Draft budget (2026-12-20, before Phase 10 cuts)

Estimates are in effective agent-hours and are rough (about ±25%).

| # | Work | Agent-h |
|---|---|---|
| 1 | Setup: repo, local MongoDB replica set connection, NestJS + Next.js skeletons, config, Swagger, error format | 0.50 |
| 2 | Auth backend: register, OTP email, verify, resend limits, login lockout, throttler, JWT cookies, rotation + reuse detection, logout, roles, admin seed | 1.25 |
| 3 | Pricing backend: Binance / xaus / Wallex clients, 15 s scheduler, Toman / 18k / silver / spread maths, stale rule, public prices API | 1.00 |
| 4 | Charts backend: Binance klines, xaus daily history, metal 5-min snapshots, chart API | 0.50 |
| 5 | Wallet core: balances, ledger, transaction helper, Decimal128 / decimal.js, rounding | 0.60 |
| 6 | Deposits and mock gateway: page, callback, verify, 30-min expiry | 0.60 |
| 7 | Trades: Buy / Sell / Convert, PRICE_CHANGED check, minimum, fee, history API with filters | 0.90 |
| 8 | Admin backend: users, block, soft delete, top-up, asset toggle, overview, all transactions, audit log | 0.70 |
| 9 | Frontend foundation: style guide tokens, glass, RTL, Vazirmatn, theme, sidebar + bottom nav, formatters, UI states | 1.00 |
| 10 | Public and auth pages: landing, public prices, register, verify, login, silent refresh | 0.70 |
| 11 | User pages: dashboard, market + chart, trade (3 forms, re-confirm, Max), wallet + deposit, history | 1.60 |
| 12 | Admin pages (6 screens) | 0.75 |
| 13 | Backend unit tests | 0.50 |
| 14 | Backend integration tests (auth, deposit, trades, reconciliation, double submit) | 0.90 |
| 15 | Playwright E2E (4 flows) + test mode (R-007) | 0.75 |
| 16 | Integration and debugging buffer | 1.00 |
| 17 | README and local setup guide | 0.20 |
| | **Total** | **13.45** |

**Over the 12 h limit by about 1.45 h.** Cuts are proposed to the owner in B9. None is applied without approval.

## 3b. Research notes (2026-12-20)

**Reachability check from the owner's computer (built-in browser, 2026-12-20):**
- Binance `data-api.binance.vision/api/v3/ticker/price?symbol=BTCUSDT`: answered (JSON).
- xaus.com `/api/v1/spot`: answered (gold `spot_usd_oz`, `per_gram_usd`, silver `silver_usd_oz`).
- Nobitex `api.nobitex.ir/market/stats?...`: **failed immediately**. nobitex.ir homepage: **no answer within 50 s**.
- Wallex `api.wallex.ir/v1/markets`: answered. 370 symbols, including `USDTTMN` (quote asset TMN = Toman; bid/ask/last ≈ 290,000 Toman at the time).
- Wallex official API page: https://wallex.ir/api-document → docs at https://developers.wallex.ir/ (REST + WebSocket), official SDKs at https://github.com/wallexchange.
- Bitpin `api.bitpin.ir`: no answer within 8 s. tgju.org: answered (website, not an API).
- Binance prices at the same moment: SHIB 0.00000322, PEPE 0.00000407 USDT. At about 290,000 Toman per USDT that is about 0.93 and 1.18 Toman, so whole-Toman prices would hide both the price and the 1% spread for these coins (relevant to B1 2.9).

Agents must re-check these before building. Providers change their terms.

- **CoinGecko Demo plan:** free, needs a key, 10,000 calls a month. One call can return many coins, but polling every minute would use about 43,000 calls a month, so refresh would be limited to about once every 5 minutes. https://www.coingecko.com/en/api/pricing
- **Binance market-data-only endpoints:** `https://data-api.binance.vision` serves `/api/v3/ticker/price`, `/ticker/24hr` and `/klines` without an API key. Binance refuses requests from restricted locations (US servers get a "restricted location" error) and blocks Iran. Prices are quoted in USDT. https://developers.binance.com/docs/binance-spot-api-docs/faqs/market_data_only
- **xaus.com:** free spot API with no key for gold, silver in the same response, gram units and 30-second edge caching. https://xaus.com/api
- **Nobitex:** official public API docs at https://apidocs.nobitex.ir/ (source: https://github.com/nobitex/docs-api). The docs site could not be loaded during research, so the endpoint, the Rial/Toman unit and access from non-Iranian IPs are **unverified**. Nobitex briefly suspended USDT trading on 2026-11-28 because of price swings (Shafaq News).
- **Metals alternatives:** GoldAPI.io (free key, small quota), MetalCharts (free key, very small monthly quota), API Ninjas (free plan = last daily close only).

**Documentation assumptions:** non-blocking assumptions made while writing the docs are listed in `17-mvp-scope-and-time-budget.md` §8.3 for owner review.

## 4. Flags and contradictions

| ID | Flag | Between | Resolution |
|---|---|---|---|
| F-001 | Email OTP needs a way to send email, but no email service is in the approved stack. | B-007 and B-013 | **Resolved** by D-024. |
| F-005 | The owner chose Nobitex as the only USD→Toman source (D-015) and runs itcoin locally in Germany (D-010). On 2026-12-20 Nobitex's API and homepage did **not** answer from the owner's computer. Wallex's public API (`api.wallex.ir/v1/markets`, pair USDTTMN, already in Toman) did answer. Without a rate, D-017 stops all trading. | D-010, D-015 and D-017 | **Resolved**: owner switched to Wallex (D-015). |
| F-006 | With 2 decimals for Toman prices (D-023), an asset priced below 0.005 Toman would show 0.00. No asset in D-020 is near that today (lowest is SHIB, ~0.93 Toman). | D-020 and D-023 | Accepted risk. Watch only. |
| F-007 | With no price lock (D-048) and 15-second refresh (D-022), users will often be asked to confirm twice. | D-022 and D-048 | Accepted by owner after warning. Revisit only if the owner asks. |
| F-008 | xaus.com advertises daily gold history. Whether it also gives **silver** daily history for 7 d / 30 d is unverified. | D-018 and D-081 | Open. Check in the first build task; if missing, silver 7 d / 30 d fills from itcoin's own stored prices (owner to confirm then). |
| F-009 | After the approved cuts the estimate is ~12.65 agent-hours, over the 12 h hard limit (B-015). The owner asked to freeze scope and write the docs. | B-015 and D-091 | **Resolved** by D-092 (limit raised to ~12.7 h). |
| F-002 | The brief shows one USD price as secondary text, but D-005 gives each asset two Toman prices. Which USD figure is shown: the market reference, or the buy and sell prices in USD? | B-004 and D-005 | **Resolved** by D-016. |
| F-004 | Price providers may refuse requests depending on where the server is (Binance: Iran and US). Nobitex access from outside Iran is unverified. | Q1.2, Q2.3 and Q2.5 | **Resolved**: Binance, xaus.com and Wallex all answered from the owner's computer on 2026-12-20. Re-check at the start of the build. |
| F-003 | With a spread on Buy/Sell (D-005) and a 2% fee on Convert (B-011), Convert could price at the market reference of both assets plus 2%, or at sell price → buy price plus 2%. The second charges both spread and fee. | B-011 and D-005 | **Resolved** by D-007 (market prices + 2%, no spread). |

---

## 5. Interview log

| # | Date | Phase | Question | Answer (summary) | Decisions |
|---|---|---|---|---|---|
| Q1 | 2026-12-20 | 1 | Is the money real, and who takes the other side of each trade? | "Just a test and simulate app, not real money." Project name: itcoin. | D-001, D-002, D-003 |
| Q2 | 2026-12-20 | 1 | Which transaction types exist, and is Toman just another asset in the converter? | "C": Buy, Sell and Convert are separate operations with their own rules. | D-004 |
| Q3 | 2026-12-20 | 1 | How are Buy and Sell charged? | "C": a spread instead of a fee, with a buy price and a sell price per asset. | D-005 |
| Q4 | 2026-12-20 | 1 | How big is the spread, and is it the same for every asset? | "A": one spread for all assets. No number given. | D-006 |
| Q5 | 2026-12-20 | 1 | The spread value, and which prices Convert uses. | "A": Convert uses market prices plus the 2% fee. Spread value not given. | D-007 |
| Q6 | 2026-12-20 | 1 | What is the spread value? | 1% (confirmed via a choice card, because the reply "b" was ambiguous). Also chose batch-per-phase interviewing. | D-008, D-009 |
| B1 | 2026-12-20 | 1–2 | Batch B1: questions 1.1–1.3 and 2.1–2.10 (see section 3a). | Answered 1.2 a, 1.3 no, 2.2 b, 2.3 a, 2.4 a, 2.5 a, 2.6 a, 2.8 ok, 2.10 b. Unclear: 1.1 (all four options pasted), 2.7 ("15s"), 2.9 ("ok add decimals"). No answer: 2.1. | D-010 to D-018 |
| B1b | 2026-12-20 | 1–2 | Follow-ups: 1.1, 2.1, silver unit, rate source (F-005), 2.7, 2.9. | Teaching project; the 20 recommended assets; silver per gram pure; Wallex; 15 s / 15 s; 2 decimals on all Toman prices. Phase 1 and Phase 2 complete. | D-015 (revised), D-019 to D-023 |
| B2 | 2026-12-20 | 3 | Batch B2: Authentication and Security, questions 3.1–3.12 (see section 3c). | "Do all as your recommendation." Phase 3 complete. | D-024 to D-036 |
| B3 | 2026-12-20 | 4 | Batch B3: Wallet and Financial Operations, questions 4.1–4.12 (see section 3d). | Answered by choice cards (owner asked for clickable options from now on). All ★ except 4.1 (gateway + admin top-up) and 4.3 (30 min). Phase 4 complete. | D-037 to D-047 |
| B4 | 2026-12-20 | 5 | Batch B4: Exchange and Conversion, by choice cards. | No lock (conflicting second answer clarified: re-confirm if price changed); simple inputs; Convert fee from source; platform-favour rounding; min 100K no max; Max button; any pair; only successes saved. Phase 5 complete. | D-048 to D-055 |
| B5 | 2026-12-20 | 6 | Batch B5: Admin Dashboard, by choice cards. | View/search, block, delete (clarified as soft delete); top-up credit-only with reason, max 1B; enable/disable assets; spread and fee fixed in config; overview + all transactions; audit log screen; admins have no wallet. Phase 6 complete. | D-056 to D-063 |
| B6 | 2026-12-20 | 7 | Batch B6: UI/UX, by choice cards. | All ★ except digits: English digits everywhere. Phase 7 complete. | D-064 to D-074 |
| B7 | 2026-12-20 | 8 | Batch B7: Technical Architecture, by choice cards. | All ★. Phase 8 complete. | D-075 to D-081 |
| B8 | 2026-12-20 | 9 | Batch B8: Testing and Quality, by choice cards. | All ★. Phase 9 complete. | D-082 to D-085 |
| B9 | 2026-12-22 | 10 | Batch B9: Final scope and budget cuts, by choice cards. | UI cuts: "not important", then clarified as keep them all. Other cuts approved: admin overview + audit screen, E2E 3 flows, login lockout, token reuse detection. Test mode approved. Agent count: skipped. Freeze + write docs requested. | D-086 to D-091; F-009 |
| B9b | 2026-12-22 | 10 | Close the ~0.65 h gap; agent count. | Raise the limit to ~12.7 h (cut list skipped); 1 agent. Discovery complete. | D-092 to D-094 |
| B10 | 2026-12-22 | Docs | Issues found while writing the docs: metal precision, late paid callback, Buy minimum basis, framework packages. | 6 dp; credit it; Toman spent; approve all. | D-095 to D-098 |
| B11 | 2026-12-22 | 8 | Owner: no Docker. How should MongoDB run? | Installed MongoDB as a single-node replica set (★). Docker removed from all docs and tasks. | D-078 (revised) |
| B12 | 2026-12-22 | 10 | Owner: label each task with a suggested model and effort; cheap models for easy tasks. | Added to 13 and 14 §9. | D-099 |
| B13 | 2026-12-22 | 10 | Owner: split all large tasks into small ones. | 80 subtasks in 13; `TASKS.md` checklist; 14 updated. | D-100 |
