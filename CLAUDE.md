# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

itcoin is a Persian (RTL) **simulated** crypto/metals exchange: virtual Toman, a mock payment gateway, 20 assets. It is a teaching project that runs only on the owner's machine. No real money, no deployment.

The repo is currently **specification only** (`docs/00`–`17` and `TASKS.md`). `backend/` (NestJS) and `frontend/` (Next.js) are created by T-01.

## Workflow (docs/14)

- Read `docs/14-agent-orchestration.md` and `TASKS.md` first, then only the docs and sections the current task in `docs/13` lists. Grep `docs/02` (about 91 KB) for feature IDs; don't read it whole.
- `docs/16` (the decision log) wins over every other doc. When docs disagree or a rule is missing, stop and ask the owner. Don't choose yourself.
- Work subtask by subtask in order. For each: lint + tests pass → "Done when" passes → commit `T-xx.y: <title>` → tick it in `TASKS.md` with `· used N h`.
- Use the model and effort labelled on each subtask. Stop at checkpoints CP-1 to CP-5.
- Build only what the docs specify, using only the stack approved in `docs/00` §5 and D-098. **Never edit `docs/`.**

## Commands (planned, docs/15 §6)

- Backend: `npm run start:dev` (port 4000, Swagger at `/api/docs`), `npm run lint`, `npm test`, single test `npx jest <file> --silent` or `npx jest -t "TS-28"`, `npm run start:e2e`
- Frontend: `npm run dev` (port 3000), `npm run lint`, `npm run build`, `npm test`, `npm run test:e2e` (run `npx playwright install` once first)
- MongoDB must be a local single-node replica set `rs0`: `mongodb://localhost:27017/itcoin?replicaSet=rs0` (setup in `docs/15` §4)

## Topic rules (`.claude/rules/`, each loads automatically when you touch matching files)

- `backend-modules.md`: module ownership, error envelope, config (`backend/**`)
- `money.md`: decimal-only money, transactions, conditional debits, idempotency (wallet, trades, deposits, admin…)
- `prices.md`: price pipeline, staleness, metal units (`prices/`, `assets/`)
- `auth.md`: cookies, tokens, OTP, shared refresh (`auth/`, `users/`, `mail/`, `frontend/src/lib/`)
- `testing.md`: TS IDs, test mode, fixtures (spec files, `backend/test/`, `frontend/e2e/`)
- `frontend.md`: `apiFetch`, query keys, polling, RTL/Jalali formatting (`frontend/**`)

## Agent skills

### Issue tracker

GitHub Issues on `horex-Pro/itcoin` via the `gh` CLI. See `.claude/agents-config/issue-tracker.md`.

### Domain docs

Single-context. Glossary is `docs/00` §7, decisions are `docs/16` (both read-only). See `.claude/agents-config/domain.md`.
