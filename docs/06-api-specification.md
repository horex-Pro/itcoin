# itcoin: API Specification

Base URL: `http://localhost:4000/api/v1` · JSON only · Swagger UI at `/api/docs` (D-080).

## 1. Conventions

| Topic | Rule |
|---|---|
| Auth | httpOnly cookies `access_token` (path `/`) and `refresh_token` (path `/api/v1/auth`) (D-026). |
| Auth levels | **Public**: no login. **User**: role USER, status ACTIVE. **Admin**: role ADMIN. |
| Money | Decimal **strings**, e.g. `"1250000.50"`. Inputs accept up to the asset's dp (TMN 2, crypto 8, metals 6, D-095). More dp → `VALIDATION_ERROR`. |
| Prices | Decimal strings with 8 dp (A-02). |
| Times | ISO 8601 UTC strings. |
| Pagination | Query `page` (1-based, default 1). Page size is fixed at 20 (D-046). Response `{items, page, pageSize, total}`. |
| Validation | Unknown body fields are rejected. |

## 2. Error envelope and codes

```json
{ "error": { "code": "PRICE_CHANGED", "message": "قیمت تغییر کرد. لطفاً دوباره تأیید کنید.", "details": { } } }
```

| Code | HTTP | When |
|---|---|---|
| `VALIDATION_ERROR` | 400 | Body or query invalid. `details.fields: [{field, reason}]` |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | A request body that is not `application/json` (07 §11) |
| `UNAUTHENTICATED` | 401 | No or invalid access cookie |
| `TOKEN_EXPIRED` | 401 | Access token expired; the client should refresh |
| `INVALID_REFRESH` | 401 | Refresh token missing, unknown, revoked or expired |
| `INVALID_CREDENTIALS` | 401 | Wrong email/password, or a deleted account |
| `EMAIL_NOT_VERIFIED` | 403 | Login before verification (D-030) |
| `ACCOUNT_BLOCKED` | 403 | Login or any request by a blocked user |
| `FORBIDDEN` | 403 | Wrong role |
| `NOT_FOUND` | 404 | Resource missing or not the caller's |
| `EMAIL_TAKEN` / `USERNAME_TAKEN` | 409 | Registration conflict |
| `OTP_INVALID` | 400 | Wrong code; `details.attemptsLeft` |
| `OTP_EXPIRED` | 400 | Code older than 10 minutes, or cancelled after 5 wrong tries |
| `OTP_RESEND_TOO_SOON` | 429 | Less than 60 s since the last code; `details.retryAfterSeconds` |
| `OTP_RESEND_LIMIT` | 429 | 5 codes already sent in the last hour |
| `RATE_LIMITED` | 429 | Throttler limit (07 §8) |
| `AMOUNT_OUT_OF_RANGE` | 400 | Deposit or top-up outside its limits; `details.min`, `details.max` |
| `BELOW_MINIMUM` | 400 | Below 100,000 Toman: Toman spent for Buy, amount × market price for Sell/Convert (D-097); also when Convert would receive 0. `details.minimumToman` |
| `SAME_ASSET` | 400 | Convert from an asset to itself |
| `ASSET_DISABLED` | 409 | Asset disabled by the admin |
| `PRICE_STALE` | 409 | A needed price or the rate is stale; `details.assetCodes` |
| `PRICE_NOT_AVAILABLE` | 409 | No price received yet since first start |
| `INSUFFICIENT_BALANCE` | 409 | `details.assetCode`, `details.available`, `details.required` |
| `PRICE_CHANGED` | 409 | Execute with prices that differ from current ones; `details` = a fresh quote (§7.2) |
| `PREVIEW_EXPIRED` | 409 | Preview older than 10 minutes |
| `PREVIEW_NOT_FOUND` | 404 | Unknown preview, or another user's |
| `DEPOSIT_EXPIRED` | 409 | Callback or payment after 30 minutes |
| `PAYMENT_NOT_WAITING` | 409 | Gateway action on a payment that is already decided |
| `CHART_NOT_AVAILABLE` | 400 | Chart requested for USDT (A-05) |
| `CANNOT_MODIFY_ADMIN` | 403 | Admin action targeting an admin account |
| `INTERNAL_ERROR` | 500 | Anything unexpected |

## 3. Auth (07)

| Method & path | Auth | Request | Success | Errors |
|---|---|---|---|---|
| `POST /auth/register` | Public | `{username, email, password}` | 201 `{userId, email}`. User PENDING_VERIFICATION. OTP emailed. | VALIDATION_ERROR, EMAIL_TAKEN, USERNAME_TAKEN, RATE_LIMITED |
| `POST /auth/verify-email` | Public | `{email, code}` | 200 `{verified: true}`. User ACTIVE. | OTP_INVALID, OTP_EXPIRED, NOT_FOUND, RATE_LIMITED |
| `POST /auth/otp/resend` | Public | `{email}` | 200 `{sent: true}` (same answer for unknown or already verified emails) | OTP_RESEND_TOO_SOON, OTP_RESEND_LIMIT, RATE_LIMITED |
| `POST /auth/login` | Public | `{email, password}` | 200 `{user}` + both cookies | INVALID_CREDENTIALS, EMAIL_NOT_VERIFIED, ACCOUNT_BLOCKED, RATE_LIMITED |
| `POST /auth/refresh` | Refresh cookie | – | 204 + both cookies rotated | INVALID_REFRESH, ACCOUNT_BLOCKED |
| `POST /auth/logout` | User or Admin | – | 204; session revoked; cookies cleared | UNAUTHENTICATED (cookies are cleared anyway) |
| `GET /auth/me` | User or Admin | – | 200 `{id, username, email, role, status}` | UNAUTHENTICATED, TOKEN_EXPIRED |

`user` object: `{id, username, email, role}`.

## 4. Assets and prices (09)

| Method & path | Auth | Request | Success |
|---|---|---|---|
| `GET /prices` | Public | – | 200 PriceBoard (below). Enabled assets only (D-059). |
| `GET /prices/:code/chart` | Public | `?range=24h\|7d\|30d` | 200 `{code, range, unit: "USD", points: [{t, price}], unavailable}`. `unavailable: true` with empty `points` when the provider failed and nothing is cached. Errors: NOT_FOUND (unknown or disabled asset), CHART_NOT_AVAILABLE, VALIDATION_ERROR. |

PriceBoard:

```json
{
  "rate": { "usdtTmn": "290000.00000000", "fetchedAt": "2026-12-22T10:00:00Z", "stale": false },
  "sources": {
    "BINANCE": { "fetchedAt": "...", "stale": false },
    "XAUS":    { "fetchedAt": "...", "stale": false },
    "WALLEX":  { "fetchedAt": "...", "stale": false }
  },
  "items": [
    { "code": "BTC", "nameFa": "بیت‌کوین", "nameEn": "Bitcoin", "kind": "CRYPTO", "unitFa": "", "decimals": 8,
      "usdPrice": "46813.53000000", "marketToman": "...", "buyToman": "...", "sellToman": "...",
      "updatedAt": "...", "stale": false }
  ]
}
```

Before the first successful fetch of a source, its items have `null` prices and `stale: true`. `updatedAt` is the older of the item's source fetch time and the rate's fetch time.

## 5. Wallet and history (08)

| Method & path | Auth | Request | Success |
|---|---|---|---|
| `GET /wallet` | User | – | 200 `{totalValueToman, balances: [{assetCode, nameFa, amount, decimals, marketToman, valueToman, stale, enabled}]}`. Includes TMN, every enabled asset (zero if none), and any disabled asset with a non-zero balance. `totalValueToman` = TMN + Σ amount × market price, over non-stale prices. `valueToman` is null when stale. |
| `GET /transactions` | User | `?type=DEPOSIT\|BUY\|SELL\|CONVERT\|ADMIN_CREDIT&asset=<code>&page=` | 200 paginated Transaction (below), newest first (D-046). |

Transaction:

```json
{ "id": "...", "type": "CONVERT", "status": "SUCCESS",
  "from": { "asset": "BTC", "amount": "0.01000000" },
  "to":   { "asset": "ETH", "amount": "0.32123456" },
  "fee":  { "asset": "BTC", "amount": "0.00020000" },
  "prices": { "rate": "...", "fromMarketToman": "...", "toMarketToman": "...", "executedPriceToman": null },
  "createdAt": "...", "completedAt": "..." }
```

For DEPOSIT and ADMIN_CREDIT, `from` and `fee` are null. For admin credits, the user's view also includes `reason`.

## 6. Deposits and mock gateway (08 §5)

| Method & path | Auth | Request | Success | Errors |
|---|---|---|---|---|
| `POST /deposits` | User | `{amount}` (whole Toman) | 201 `{depositId, status: "PENDING", amount, expiresAt, redirectUrl: "/mock-gateway/<ref>"}` | AMOUNT_OUT_OF_RANGE, VALIDATION_ERROR |
| `POST /deposits/callback` | User | `{ref}` | 200 `{depositId, status, amount}`. Credits once on verified payment. | NOT_FOUND, DEPOSIT_EXPIRED |
| `GET /deposits/:id` | User | – | 200 `{depositId, status, amount, createdAt, completedAt}` | NOT_FOUND |
| `GET /mock-gateway/payments/:ref` | Public | – | 200 `{ref, amount, merchantName: "itcoin", status, expiresAt}` | NOT_FOUND |
| `POST /mock-gateway/payments/:ref/pay` | Public | – | 200 `{status: "PAID", returnUrl}` | PAYMENT_NOT_WAITING, DEPOSIT_EXPIRED |
| `POST /mock-gateway/payments/:ref/cancel` | Public | – | 200 `{status: "CANCELLED", returnUrl}` | PAYMENT_NOT_WAITING |
| `POST /mock-gateway/payments/:ref/fail` | Public | – | 200 `{status: "FAILED", returnUrl}` | PAYMENT_NOT_WAITING |

`returnUrl` = `/wallet/deposit/result?ref=<ref>`. It carries no status. The status always comes from the server-side verification (D-038).

## 7. Trades (08 §6)

### 7.1 `POST /trades/preview` (User)

Request, one of:

```json
{ "type": "BUY",     "assetCode": "BTC", "tomanAmount": "5000000" }
{ "type": "SELL",    "assetCode": "BTC", "assetAmount": "0.01000000" }
{ "type": "CONVERT", "fromAsset": "BTC", "toAsset": "ETH", "fromAmount": "0.01000000" }
```

Response 201 (Quote):

```json
{ "previewId": "...", "type": "CONVERT", "expiresAt": "...",
  "pay":     { "asset": "BTC", "amount": "0.01000000" },
  "fee":     { "asset": "BTC", "amount": "0.00020000" },
  "receive": { "asset": "ETH", "amount": "0.32123456" },
  "prices":  { "rate": "...", "fromMarketToman": "...", "toMarketToman": "...", "executedPriceToman": null },
  "valueToman": "13580000.00" }
```

For BUY, `executedPriceToman` is the buy price. For SELL, it is the sell price. `fee` is null for BUY and SELL.

Errors: VALIDATION_ERROR (including `TMN` as a Convert asset: Toman moves only through Buy/Sell, D-054), NOT_FOUND (unknown asset), ASSET_DISABLED, SAME_ASSET, PRICE_STALE, PRICE_NOT_AVAILABLE, BELOW_MINIMUM, INSUFFICIENT_BALANCE.

### 7.2 `POST /trades/execute` (User)

Request: `{ "previewId": "...", "prices": { ...exactly the prices object from the latest Quote shown... } }`

| Outcome | Response |
|---|---|
| Prices equal current prices, all checks pass | 201 Transaction |
| Any price differs (D-048) | 409 `PRICE_CHANGED`. `details` = a fresh Quote with the **same** `previewId` and new prices and amounts. Nothing is saved. |
| Preview already executed | 200 the original Transaction (idempotent replay) |
| Other failures | PREVIEW_EXPIRED, PREVIEW_NOT_FOUND, ASSET_DISABLED, PRICE_STALE, BELOW_MINIMUM, INSUFFICIENT_BALANCE |

`Max` support: the client computes Max from `GET /wallet` using the rules in 08 §6.5. The server re-checks everything.

## 8. Admin (11)

All endpoints need role ADMIN. Each state change writes an audit record in the same transaction (D-062, D-086).

| Method & path | Request | Success | Errors |
|---|---|---|---|
| `GET /admin/users` | `?search=<email or username, prefix, case-insensitive>&status=&page=` | 200 paginated `{id, username, email, role, status, createdAt}` | – |
| `GET /admin/users/:id` | – | 200 user + `balances` (as in `GET /wallet`) | NOT_FOUND |
| `POST /admin/users/:id/block` | – | 200 user. All sessions revoked. | NOT_FOUND, CANNOT_MODIFY_ADMIN |
| `POST /admin/users/:id/unblock` | – | 200 user | NOT_FOUND, CANNOT_MODIFY_ADMIN |
| `DELETE /admin/users/:id` | – | 200 user (status DELETED). All sessions revoked. Data kept (D-057). | NOT_FOUND, CANNOT_MODIFY_ADMIN |
| `POST /admin/users/:id/credit` | `{amount, reason}`. Amount: TMN 2 dp, > 0, ≤ 1,000,000,000. Reason: 5–200 chars. | 201 Transaction (ADMIN_CREDIT) | AMOUNT_OUT_OF_RANGE, NOT_FOUND, CANNOT_MODIFY_ADMIN |
| `GET /admin/assets` | – | 200 all 20 assets with `enabled` and current prices | – |
| `PATCH /admin/assets/:code` | `{enabled: boolean}` | 200 asset | NOT_FOUND |
| `GET /admin/transactions` | `?type=&status=&asset=&userId=&from=<ISO date>&to=<ISO date>&page=` | 200 paginated Transaction + `user: {id, username, email}` + revenue fields | – |

Admin top-ups are allowed for ACTIVE and BLOCKED users, not DELETED ones (`NOT_FOUND`).

## 9. Test-only endpoint (D-090)

Registered **only** when `NODE_ENV=test`. It does not exist in development or any other mode.

| Method & path | Auth | Request | Success |
|---|---|---|---|
| `GET /test/inbox/latest` | Public (test mode only) | `?email=<address>` | 200 `{email, code, sentAt}`: the newest OTP sent to that address by the in-memory test inbox. 404 `NOT_FOUND` if none. |

Playwright uses it to read the verification code (12 §2).
