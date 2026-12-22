# itcoin: Deployment and Delivery

Documentation only. No executable configuration is given here; the build tasks create `.env.example` files and npm scripts from these descriptions.

## 1. Scope: local only

itcoin runs **only on the owner's computer** (D-010). Students run their own copy the same way.

**Production deployment is not applicable to the MVP.** A public deployment would need work that is outside the frozen scope (D-094) and the budget (D-092):

- HTTPS and `Secure` cookies. Locally, cookies are sent over plain `http://localhost` (07 §5).
- A hosted MongoDB replica set, backups and secret management.
- A shared store for rate limits. The throttler keeps counters in memory in one process (D-032).
- A real payment gateway instead of the mock gateway (D-038), and possibly KYC, which is out of scope for a simulation (D-002).
- Checking that the price providers accept requests from the hosting location (F-004, F-005).

Anything of this kind is P2/P3 (17).

## 2. Prerequisites

| Item | Notes |
|---|---|
| MongoDB Community Server and `mongosh`, installed on the computer | The database, set up once as a single-node replica set (§4, D-078). No Docker. |
| Node.js, current LTS release, with npm | Runs the backend and frontend. Check nodejs.org for the current LTS. |
| Git | To clone the repository |
| An SMTP account | For OTP emails (D-024). For example, Gmail with 2-Step Verification and an **app password** (host `smtp.gmail.com`, port 465 or 587). Without it, development mode still prints each code in the backend log (D-024). |
| Internet access | The backend fetches prices from Binance, xaus.com and Wallex every 15 s (D-013 to D-015, D-022). All three answered from the owner's computer on 2026-12-20. |

## 3. Repository layout (reminder, 04 §2)

```text
itcoin/
├── docs/
├── backend/               ← NestJS API (port 4000); .env.example committed, .env ignored
└── frontend/              ← Next.js app (port 3000); .env.local.example committed, .env.local ignored; e2e/ for Playwright
```

## 4. MongoDB installed locally (D-078)

MongoDB runs directly on the computer. No Docker. Transactions (D-042) need a **replica set**; a plain standalone `mongod` does not work, so the one-time steps below turn the local server into a single-node replica set named **`rs0`**.

### 4.1 Install (once)

Install **MongoDB Community Server** (current version) and **mongosh** from mongodb.com:

| System | How |
|---|---|
| macOS | Homebrew: tap `mongodb/brew`, then install `mongodb-community` (mongosh comes with it). |
| Windows | The MSI installer, with "Install MongoD as a Service" ticked; install mongosh separately. |
| Linux | The official MongoDB package for the distribution (`mongod` service). |

### 4.2 Make it a replica set (once)

1. Open MongoDB's config file:

   | System | Usual location |
   |---|---|
   | macOS, Apple Silicon (Homebrew) | `/opt/homebrew/etc/mongod.conf` |
   | macOS, Intel (Homebrew) | `/usr/local/etc/mongod.conf` |
   | Windows | `mongod.cfg` in the `bin` folder of the MongoDB install directory |
   | Linux | `/etc/mongod.conf` |

2. Add a `replication` section with the replica-set name `rs0`, and keep `bindIp` at `127.0.0.1`:

   ```text
   replication:
     replSetName: rs0
   ```

3. Restart MongoDB (macOS: `brew services restart mongodb-community`; Windows: restart the MongoDB service; Linux: `sudo systemctl restart mongod`).
4. Initiate the set once:

   ```text
   mongosh --eval "rs.initiate({_id: 'rs0', members: [{_id: 0, host: 'localhost:27017'}]})"
   ```

5. Check: `mongosh --eval "rs.status().members[0].stateStr"` prints `PRIMARY` (it can take a few seconds).

After this, MongoDB starts as a replica set every time. The steps never need repeating.

### 4.3 Connection

```text
mongodb://localhost:27017/itcoin?replicaSet=rs0
```

If the driver reports that the replica-set member cannot be reached, add `&directConnection=true`.

E2E runs use a separate database, `itcoin_e2e`, on the same server. Backend unit and integration tests do not use this server at all: they start an in-memory replica set (D-082).

## 5. Environment variables

### 5.1 `backend/.env`

| Variable | Example / default | Secret | Purpose |
|---|---|---|---|
| `NODE_ENV` | `development` | No | `development` locally. `test` is set only by test runners (D-090). |
| `PORT` | `4000` | No | API port (A-08) |
| `MONGODB_URI` | `mongodb://localhost:27017/itcoin?replicaSet=rs0` | No | Database connection (§4) |
| `FRONTEND_ORIGIN` | `http://localhost:3000` | No | The only origin CORS allows, with credentials (04 §1) |
| `JWT_ACCESS_SECRET` | 32+ random characters | **Yes** | Signs access tokens (07 §4) |
| `ACCESS_TOKEN_TTL` | `15m` | No | Access token lifetime (D-025) |
| `REFRESH_TOKEN_TTL_DAYS` | `30` | No | Session lifetime (D-025) |
| `BCRYPT_ROUNDS` | `12` | No | Password hashing cost (D-031). Tests use 4 (12 §2). |
| `COOKIE_SECURE` | `false` | No | Sets the cookies' `Secure` flag. Must be `true` if itcoin is ever served over HTTPS (07 §5). |
| `SMTP_HOST` | `smtp.gmail.com` | No | Mail server (D-024) |
| `SMTP_PORT` | `465` | No | *Assumption (owner review):* port 465 uses TLS from the start; other ports use STARTTLS. |
| `SMTP_USER` | the sending address | **Yes** | SMTP login |
| `SMTP_PASS` | app password | **Yes** | SMTP password |
| `SMTP_FROM` | `itcoin <your-address@gmail.com>` | No | Sender shown on OTP emails |
| `ADMIN_EMAIL` | `admin@itcoin.local` | No | Seeded admin's email (D-035) |
| `ADMIN_USERNAME` | `admin` | No | Seeded admin's username |
| `ADMIN_PASSWORD` | a strong password | **Yes** | Seeded admin's password. Used only when the admin does not exist yet. |

The backend validates these at startup and refuses to start if a required value is missing or malformed (04 §7). Business constants (spread, fee, stale time, refresh interval, minimum trade) are **not** environment variables (D-060).

### 5.2 `frontend/.env.local`

| Variable | Example | Secret | Purpose |
|---|---|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | `http://localhost:4000/api/v1` | No | Base URL for all API calls (04 §11) |

### 5.3 Rules

- `backend/.env.example` and `frontend/.env.local.example` are committed, with every variable and **placeholder** values only (NFR-SEC-08).
- The real `.env` and `.env.local` are listed in `.gitignore` and never committed.

## 6. npm scripts

| App | Script | What it does |
|---|---|---|
| backend | `start:dev` | Runs the API with file watching on port 4000 |
| backend | `build` | Compiles TypeScript |
| backend | `test` | Runs all Jest unit and integration tests (in-memory replica set, `NODE_ENV=test`) |
| backend | `start:e2e` | Runs the API with `NODE_ENV=test` against the `itcoin_e2e` database, for Playwright |
| backend | `lint` | ESLint with Prettier rules |
| frontend | `dev` | Next.js dev server on port 3000 |
| frontend | `build` | Production build (used as a correctness check) |
| frontend | `lint` | ESLint |
| frontend | `test` | Jest unit tests for formatters and digit conversion (12 §1) |
| frontend | `test:e2e` | Playwright. Starts the backend (`start:e2e`) and the frontend, then runs the 3 flows (D-087). |

## 7. First run (target: under 15 minutes, 01 §7)

| # | Step | Expected result |
|---|---|---|
| 1 | Clone the repository and open its folder. | `docs/`, `backend/` and `frontend/` are present. |
| 2 | Make sure MongoDB is installed, set up as replica set `rs0` and running (§4). | `mongosh --eval "rs.status().members[0].stateStr"` prints `PRIMARY`. |
| 3 | In `backend/`: copy `.env.example` to `.env` and fill in the secrets and SMTP values. | – |
| 4 | In `backend/`: `npm install`, then `npm run start:dev`. | The log shows the app started on port 4000. On the first run it also shows that the admin account was created and that 20 assets were seeded. Price-fetch warnings should not repeat. |
| 5 | Open `http://localhost:4000/api/docs`. | The Swagger page lists the auth, prices, wallet, deposits, trades, transactions and admin endpoints (D-080). |
| 6 | Open `http://localhost:4000/api/v1/prices`. | `sources.BINANCE`, `XAUS` and `WALLEX` each have a `fetchedAt` within the last 30 s and `stale: false`. 20 items have Toman prices. |
| 7 | In `frontend/`: copy `.env.local.example` to `.env.local`, then `npm install` and `npm run dev`. | `http://localhost:3000` shows the landing page with live prices (D-064). |
| 8 | Register a user. | An email with a 6-digit code arrives. In development mode the code is also printed in the backend log (D-024). |
| 9 | Verify, then log in. | The dashboard opens. |
| 10 | Log out and log in with `ADMIN_EMAIL` / `ADMIN_PASSWORD`. | The admin panel at `/admin` opens (A-11). |
| 11 | Run the tests: backend `npm test`; frontend `npm test`; once `npx playwright install` (downloads test browsers), then `npm run test:e2e`. | All pass (12 §5). |

## 8. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Every money action fails; the log mentions transactions or "replica set" | MongoDB is not running as an initiated replica set | Do the one-time steps in §4 and check that `rs.status()` shows PRIMARY. Check `MONGODB_URI` has `replicaSet=rs0`; add `directConnection=true` if the member host cannot be reached (§4). |
| Backend cannot connect to MongoDB | The MongoDB service is not running | Start it (macOS: `brew services start mongodb-community`; Windows: the MongoDB service in Services; Linux: `sudo systemctl start mongod`). |
| Prices greyed out with an age label; trading disabled | A provider is unreachable or changed its response; or the Wallex rate is stale, which stops all trading (D-017) | Open `/api/v1/prices` and check which `sources.*.fetchedAt` is old. Read the backend log warning for that source. Check internet access and the provider's status. |
| No OTP email | Wrong SMTP settings, or the app password is not set up | Read the code from the backend log (development mode, D-024). Fix the `SMTP_*` values. With Gmail, use an app password, not the account password. |
| `EADDRINUSE` on 3000 or 4000 | Another process uses the port | Stop it, or change `PORT` and `NEXT_PUBLIC_API_BASE_URL` (and `FRONTEND_ORIGIN` if the frontend port changes). |
| Logged in, but every API call returns 401; cookies not sent | Origin or credentials mismatch | `FRONTEND_ORIGIN` must exactly match the frontend URL. The frontend must call the API with `credentials: 'include'` (04 §11). Use `localhost` consistently, not `127.0.0.1` on one side and `localhost` on the other. |
| `RATE_LIMITED` while testing by hand | Throttler limits (07 §8) | Wait one minute, or restart the backend (counters are in memory). |
| Playwright cannot start browsers | Browsers not installed | Run `npx playwright install` once. |

## 9. Delivery checklist

The build is delivered when every item is true:

- [ ] All acceptance gates in `12-testing-strategy.md` §5 pass on a fresh clone.
- [ ] `npm run lint` passes in both apps.
- [ ] A root `README.md` gives a short project description and links to this file for setup.
- [ ] `backend/.env.example` and `frontend/.env.local.example` list every variable in §5, with placeholders only.
- [ ] No secret is committed: `.env` and `.env.local` are git-ignored, and a search of the repository for the real SMTP password, JWT secret and admin password finds nothing.
- [ ] `docs/` still matches the build. Any change from these documents was approved by the owner first and recorded in `16-decisions-and-open-questions.md`.
- [ ] The first-run steps in §7 work as written.

## 10. Handover to students

- Each student clones the repository and follows §7 with their own `.env` and their own SMTP account. Without SMTP, they read OTP codes from the backend log.
- Swagger at `/api/docs` is the quickest way to explore the API.
- **Reset the database:** `mongosh itcoin --eval "db.dropDatabase()"`. This **permanently deletes all local itcoin data** (users, balances, ledger, transactions). The next backend start seeds the 20 assets and the admin again.
- Suggested reading order for the code: `common/` money helper → `wallet/` → `trades/` → `prices/` → `auth/` (matches 08, 09 and 07).
