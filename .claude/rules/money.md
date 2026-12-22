---
paths:
  - "backend/src/common/**"
  - "backend/src/database/**"
  - "backend/src/wallet/**"
  - "backend/src/transactions/**"
  - "backend/src/deposits/**"
  - "backend/src/mock-gateway/**"
  - "backend/src/trades/**"
  - "backend/src/admin/**"
---

# Money and consistency rules (docs/04 §5, docs/08)

Never weaken these to make a test pass.

- Money is always a decimal string or a `decimal.js` value (the `Money` helper in `common/`), stored as Decimal128. **Never a JS `Number`.**
- Every money operation runs inside `runInTransaction` (`database/`). It retries `TransientTransactionError` up to 3 attempts in total; `UnknownTransactionCommitResult` retries only the commit.
- Every credit or debit writes the balance and its ledger entry in the caller's session. The ledger's `balanceAfter` comes from the document returned by the same update.
- A debit is one conditional update (`amount ≥ x`, `$inc -x`); no match throws `INSUFFICIENT_BALANCE`. A credit is an upsert with `$inc`. Never read, modify, then write a balance.
- Idempotency uses conditional state changes:
  - Deposit callback flips `PENDING→SUCCESS` once; a second callback returns the current status without crediting. The gateway is verified server-side; the browser's word is ignored.
  - Trade execute consumes its preview (`consumedAt: null → now`); a replay returns the original transaction with HTTP 200. `transactions.previewId` is unique as a final guard.
- Never call a price provider inside a transaction.
- Invariant: every balance equals the sum of its ledger entries.
- Trades: `preview` stores a `trade_previews` row; `execute` sends back the prices shown. If they changed, return `409 PRICE_CHANGED` so the user confirms again. Buy/Sell ±1% spread; Convert charges 2% in the source asset, on top. Rounding rules are in `docs/08`.
