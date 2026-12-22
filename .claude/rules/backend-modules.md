---
paths:
  - "backend/**"
---

# Backend modules and errors (docs/04 §3, §6, §7)

- itcoin is a modular monolith. The browser calls the NestJS API directly; Next.js does not proxy. CORS allows only `FRONTEND_ORIGIN`, with credentials.
- **Module ownership is strict.** A module uses another only through its exported service, never through its Mongoose model.
  - Only `wallet` writes `balances` and `ledger_entries`.
  - Only `transactions` writes the `transactions` collection.
  - `deposits` and `admin` own no money collections; they go through `wallet` and `transactions`.
- Errors: throw `DomainError(code, httpStatus, persianMessage, details?)`. A global filter returns `{"error": {"code", "message", "details"}}`. Validation failures become `VALIDATION_ERROR` (400) with `details.fields`; anything unexpected becomes `INTERNAL_ERROR` (500), logged server-side and never leaked.
- Business constants (spread 0.01, Convert fee 0.02, stale 300 s, refresh 15 s, minimum trade 100,000) live in one typed config file in `backend/src/config/`, not in env vars. Env is validated at startup.
- API contract: `docs/06`. Data contract: `docs/05`. JSON money and prices are decimal strings; times are ISO 8601 UTC.
