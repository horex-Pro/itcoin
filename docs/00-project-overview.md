# itcoin: Project Overview

| | |
|---|---|
| **Status** | Discovery complete. Scope frozen on 2026-12-22 (D-094). |
| **Source of truth** | `16-decisions-and-open-questions.md`. If any document disagrees with the decision log, the log wins. The building agent must stop and ask the owner. |
| **Owner** | Milad (product owner) |
| **Builder** | One Claude Code agent (D-093) |
| **Budget** | About 12.7 effective agent-hours (D-092); current estimate 12.65 h |

## 1. What itcoin is

itcoin is a **Persian-language, right-to-left, simulated digital exchange**. Users deposit **virtual Toman** through a **mock payment gateway**. They buy and sell **20 assets** (18 cryptocurrencies, gold and silver) at prices derived from live public APIs, and convert any asset into another.

- **No real money** is involved at any point (D-002). The platform itself is the counterparty and has unlimited supply (D-003, D-045).
- It is a **teaching project** for the owner's programming students (D-019). Readable, conventional code is a requirement, not a nice-to-have.
- It runs **only on the owner's computer** (D-010). There is no public deployment in the MVP.

## 2. Goals

1. **Teach a realistic, correct full-stack financial app**: email-OTP sign-up, cookie-based JWT with rotating refresh tokens, a ledger-backed wallet, atomic MongoDB transactions, a live price pipeline and a polished RTL glass interface.
2. **Never lose or invent money.** Every balance must always equal the sum of its ledger entries (D-041, D-047).
3. **Never show stale prices as live.** Prices carry their age, and trading stops when a price is stale (D-017).
4. **Fit the budget.** Build within about 12.7 agent-hours, including tests, integration and debugging (D-092).

## 3. Not in the MVP

Real money, KYC, withdrawals of any kind, order book or matching engine, external liquidity, on-chain deposits, password recovery (P2), public deployment, admin overview cards and audit-log screen (cut, D-086), per-email login lockout (cut, D-088), refresh-token reuse detection (cut, D-089), portfolio chart (D-074), editable spread or fee (D-060), welcome balance (D-037). The full list with priorities is in `17-mvp-scope-and-time-budget.md`.

## 4. Key numbers

| Rule | Value | Decision |
|---|---|---|
| Spread on Buy/Sell | 1% above / below the market price | D-005, D-008 |
| Convert fee | 2% of the converted amount, in the source asset, on top | D-007, D-050 |
| Price refresh | Backend fetches every 15 s; frontend re-reads every 15 s | D-022 |
| Stale threshold | 5 minutes | D-017 |
| Minimum trade | 100,000 Toman: Toman spent for Buy; amount × market price for Sell and Convert. No maximum. | D-052, D-097 |
| Deposit limits | Whole Toman, 100,000 to 1,000,000,000 | D-040 |
| Deposit expiry | 30 minutes pending | D-039 |
| Admin top-up | Credit only, reason required, max 1,000,000,000 Toman | D-058 |
| Access / refresh token | 15 minutes / 30 days | D-025 |
| OTP | 6 digits, 10 minutes, 5 wrong tries, resend ≥ 60 s apart and ≤ 5 per hour | D-029 |
| Stored precision | Toman 2 dp, crypto 8 dp, metals 6 dp (grams) | D-051, D-095 |
| Gold unit | Per gram of 18k (spot ÷ 31.1034768 × 0.75) | D-012 |
| Silver unit | Per gram of pure silver (spot ÷ 31.1034768) | D-021 |

## 5. Technology

| Layer | Technology |
|---|---|
| Frontend | Next.js (App Router), TypeScript, TanStack Query, React Hook Form, Tailwind CSS, shadcn/ui, Chart.js |
| Backend | NestJS, TypeScript, Mongoose, MongoDB Community installed locally as a single-node replica set (D-078). No Docker. |
| Approved additions | Nodemailer, bcrypt, @nestjs/throttler (D-036); decimal.js (D-043); @nestjs/schedule, @nestjs/swagger (D-079, D-080); Jest, Supertest, mongodb-memory-server, Playwright (D-082, D-083) |
| Framework companions (approved, D-098) | @nestjs/config, @nestjs/jwt, cookie-parser, class-validator, class-transformer; lucide-react, sonner, next-themes, react-chartjs-2 |
| Price sources | Binance public market data (crypto), xaus.com (gold, silver), Wallex (USDT→Toman rate) (D-013 to D-015) |

## 6. Document map

| File | Contents |
|---|---|
| 00-project-overview.md | This file: summary, key numbers, glossary |
| 01-product-requirements.md | Purpose, users, scope, journeys, success criteria, assumptions |
| 02-functional-requirements.md | Every feature with the 20 required fields |
| 03-non-functional-requirements.md | Performance, security, reliability, maintainability, localisation |
| 04-system-architecture.md | Modular monolith, modules, data flows, consistency, errors, config |
| 05-database-design.md | MongoDB collections, fields, indexes, invariants |
| 06-api-specification.md | REST endpoints, request/response shapes, error codes |
| 07-authentication-security.md | Registration, OTP, tokens, cookies, guards, limits |
| 08-wallet-and-financial-engine.md | Ledger, deposits, Buy/Sell/Convert formulas, rounding, atomicity |
| 09-pricing-and-asset-engine.md | Asset catalogue, providers, price maths, staleness, charts |
| 10-ui-ux-specification.md | Glass style guide, pages, components, states, formatting |
| 11-admin-dashboard.md | Admin pages and rules |
| 12-testing-strategy.md | Tools, test mode, scenario checklist |
| 13-development-tasks.md | Ordered tasks with estimates and acceptance criteria |
| 14-agent-orchestration.md | Rules for the single building agent |
| 15-deployment-and-delivery.md | Local setup, environment variables, delivery checklist |
| 16-decisions-and-open-questions.md | Decision log (source of truth) |
| 17-mvp-scope-and-time-budget.md | Scope, time allocation, final validation, risks |

## 7. Glossary

| Term | Meaning |
|---|---|
| **Toman (TMN)** | The primary currency. Stored with code `TMN`, 2 decimal places. Not one of the 20 assets. |
| **Asset** | One of the 20 tradable items in D-020 (18 cryptos, gold, silver). |
| **Rate** | The USDT → Toman rate from Wallex (`USDTTMN`). Used to convert every USD price to Toman. |
| **USD price** | An asset's price in USDT from its provider, shown as USD (1 USDT is treated as $1 for display, D-016). |
| **Market price (M)** | USD price × rate, in Toman. The reference price. Used for Convert, minimum-trade checks and portfolio value. |
| **Buy price (B)** | M × 1.01. What a user pays per unit when buying. |
| **Sell price (S)** | M × 0.99. What a user receives per unit when selling. |
| **Spread revenue** | The Toman difference between market value and what the user paid or received on Buy/Sell. Recorded per trade. |
| **Convert fee** | 2% of the converted source amount, charged in the source asset on top of the amount. |
| **Ledger entry** | A permanent record of one balance change. Never edited or deleted. |
| **Stale** | A price whose source has not been fetched successfully for more than 5 minutes. |
| **Mock gateway** | itcoin's built-in fake payment gateway, used for Toman deposits. |
| **Preview ID** | A single-use, server-issued ID for one trade (D-044). It is not a price lock (D-048). |
| **Soft delete** | Admin delete that hides an account and disables login but keeps all records (D-057). |
| **dp** | Decimal places. |

## 8. How the building agent uses these docs

1. Read `14-agent-orchestration.md` first, then this file, then `13-development-tasks.md`.
2. Work through the tasks in order. Each task lists the documents it depends on.
3. If something needed is not covered by the docs, or two docs disagree, **stop and ask the owner**. Do not invent a requirement.
