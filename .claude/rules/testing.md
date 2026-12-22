---
paths:
  - "**/*.spec.ts"
  - "**/*.test.ts"
  - "backend/test/**"
  - "frontend/e2e/**"
---

# Testing (docs/12)

- Test names start with their TS ID from `docs/12` §4, e.g. `TS-28 idempotent replay`. Every TS row needs a test.
- Backend tests use mongodb-memory-server in replica-set mode; each integration file starts a fresh app.
- Test mode (`NODE_ENV=test`): an in-memory mail inbox (Playwright reads it via the test-only `GET /api/v1/test/inbox/latest?email=`), a fixed fake price provider (fixtures in `docs/12` §3), schedulers off (call the job functions directly), an injectable `Clock` service, and `BCRYPT_ROUNDS=4`.
- Create test balances only through real API calls or `WalletService.credit` in a transaction. Never write `balances` directly.
- Frontend Jest covers only formatters and digit conversion. There are no React component tests.
- Run quietly: Jest `--silent`, Playwright `--reporter=line`. While fixing, re-run only the failing file.
