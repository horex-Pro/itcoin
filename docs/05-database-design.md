# itcoin: Database Design (MongoDB)

Documentation only. No executable schemas. Mongoose schemas are written in the build tasks from these tables.

## 1. Conventions

- Database name: `itcoin` (tests use an in-memory replica set, D-082).
- All money and price fields are **Decimal128** (D-043). Never `Number`.
- `createdAt` / `updatedAt` come from Mongoose timestamps where listed.
- Asset codes: the 20 codes in 09 §2 plus `TMN` for Toman.
- Precision kept in stored amounts: TMN 2 dp, crypto 8 dp, metals 6 dp (D-051, D-095). Prices are stored with 8 dp.

## 2. Collections

### 2.1 `users`

| Field | Type | Rules |
|---|---|---|
| `_id` | ObjectId | |
| `username` | string | 3–20 chars `[A-Za-z0-9_]`, as typed (D-034) |
| `usernameLower` | string | lowercase copy; **unique** |
| `email` | string | trimmed, lowercase; **unique** |
| `passwordHash` | string | bcrypt (D-031) |
| `role` | `USER` \| `ADMIN` | |
| `status` | `PENDING_VERIFICATION` \| `ACTIVE` \| `BLOCKED` \| `DELETED` | |
| `emailVerifiedAt` | Date \| null | |
| `blockedAt` / `deletedAt` | Date \| null | |
| `createdAt` / `updatedAt` | Date | timestamps |

Indexes: `{email: 1}` unique · `{usernameLower: 1}` unique · `{role: 1, status: 1, createdAt: -1}`.

### 2.2 `email_otps`

| Field | Type | Rules |
|---|---|---|
| `_id` | ObjectId | |
| `userId` | ObjectId | |
| `codeHash` | string | SHA-256 of the 6-digit code |
| `expiresAt` | Date | createdAt + 10 min (D-029) |
| `failedAttempts` | int | 0–5 |
| `consumedAt` | Date \| null | set on success, or when replaced by a newer code |
| `createdAt` | Date | |

Indexes: `{userId: 1, createdAt: -1}` · TTL on `createdAt`, 24 h (long enough to count resends in the last hour).

### 2.3 `sessions`

| Field | Type | Rules |
|---|---|---|
| `_id` | ObjectId | also the `sid` claim in the access token |
| `userId` | ObjectId | |
| `refreshTokenHash` | string | SHA-256 of the current refresh token; **unique** |
| `expiresAt` | Date | 30 days after login (D-025); not extended by refreshes |
| `lastRefreshedAt` | Date \| null | |
| `revokedAt` | Date \| null | logout, block, delete |
| `userAgent` | string | first 200 chars |
| `createdAt` | Date | |

Indexes: `{refreshTokenHash: 1}` unique · `{userId: 1}` · TTL on `expiresAt` (expire at that time).

### 2.4 `assets`

| Field | Type | Rules |
|---|---|---|
| `_id` | ObjectId | |
| `code` | string | e.g. `BTC`, `GOLD`; **unique** |
| `nameFa` / `nameEn` | string | 09 §2 |
| `kind` | `CRYPTO` \| `METAL` | |
| `priceSource` | `BINANCE` \| `XAUS_GOLD` \| `XAUS_SILVER` \| `RATE` | `RATE` = USDT |
| `providerSymbol` | string \| null | Binance pair, e.g. `BTCUSDT` |
| `unitFa` | string | `گرم` for metals, empty for crypto |
| `decimals` | int | 8 for crypto, 6 for metals (D-095) |
| `enabled` | boolean | default `true` (D-059) |
| `sortOrder` | int | 1–20 |

Indexes: `{code: 1}` unique · `{enabled: 1, sortOrder: 1}`.
Seeded at startup by upsert on `code`. The seed never overwrites `enabled`.

### 2.5 `price_sources`

One document per provider: the last **successful** fetch, normalised.

| Field | Type | Rules |
|---|---|---|
| `_id` | `BINANCE` \| `XAUS` \| `WALLEX` | |
| `data` | object | BINANCE: `{ "BTCUSDT": Decimal128, ... }` · XAUS: `{goldUsdPerOz, silverUsdPerOz}` · WALLEX: `{usdtTmn}` |
| `fetchedAt` | Date | time of the successful fetch |

Upserted on each successful fetch. Read once at startup (NFR-REL-06).

### 2.6 `metal_price_snapshots`

| Field | Type | Rules |
|---|---|---|
| `_id` | ObjectId | |
| `assetCode` | `GOLD` \| `SILVER` | |
| `usdPerUnit` | Decimal128 | USD per gram of 18k gold / per gram of pure silver |
| `takenAt` | Date | |

Indexes: `{assetCode: 1, takenAt: -1}` · TTL on `takenAt`, 48 h.

### 2.7 `balances`

| Field | Type | Rules |
|---|---|---|
| `_id` | ObjectId | |
| `userId` | ObjectId | |
| `assetCode` | string | `TMN` or an asset code |
| `amount` | Decimal128 | ≥ 0 at all times (D-041) |
| `updatedAt` | Date | |

Indexes: `{userId: 1, assetCode: 1}` **unique**. A document is created on first credit (upsert).

### 2.8 `ledger_entries` (append-only)

| Field | Type | Rules |
|---|---|---|
| `_id` | ObjectId | |
| `userId` | ObjectId | |
| `assetCode` | string | |
| `amount` | Decimal128 | signed: credit > 0, debit < 0 |
| `balanceAfter` | Decimal128 | balance right after this entry |
| `entryType` | enum | `DEPOSIT`, `ADMIN_CREDIT`, `BUY_PAY`, `BUY_RECEIVE`, `SELL_PAY`, `SELL_RECEIVE`, `CONVERT_PAY`, `CONVERT_FEE`, `CONVERT_RECEIVE` |
| `transactionId` | ObjectId | the `transactions` record that caused it |
| `createdAt` | Date | |

Indexes: `{userId: 1, assetCode: 1, createdAt: 1}` · `{transactionId: 1}`.
Never updated or deleted (NFR-REL-07).

### 2.9 `transactions` (one user-facing record per operation)

| Field | Type | Rules |
|---|---|---|
| `_id` | ObjectId | the server-issued ID (D-044) |
| `userId` | ObjectId | |
| `type` | `DEPOSIT` \| `BUY` \| `SELL` \| `CONVERT` \| `ADMIN_CREDIT` | |
| `status` | `PENDING` \| `SUCCESS` \| `FAILED` \| `CANCELLED` \| `EXPIRED` | trades and admin credits are always `SUCCESS` (D-055) |
| `fromAsset` / `fromAmount` | string / Decimal128 \| null | what the user paid (null for DEPOSIT and ADMIN_CREDIT) |
| `toAsset` / `toAmount` | string / Decimal128 | what the user received |
| `feeAsset` / `feeAmount` | string / Decimal128 \| null | CONVERT only |
| `assetCodes` | string[] | every non-TMN asset involved; for the asset filter |
| `prices` | object \| null | trades: `{rate, fromMarketToman, toMarketToman, executedPriceToman}`, as used |
| `spreadRevenueToman` | Decimal128 \| null | BUY and SELL (D-045) |
| `feeRevenueToman` | Decimal128 \| null | CONVERT: fee × source market price (for reporting) |
| `previewId` | ObjectId \| null | trades; **unique sparse** |
| `deposit` | object \| null | `{gatewayRef, expiresAt, verifiedAt}`; `gatewayRef` **unique sparse** |
| `adminCredit` | object \| null | `{adminId, reason}` |
| `createdAt` / `completedAt` | Date / Date \| null | |

Indexes: `{userId: 1, createdAt: -1}` · `{userId: 1, type: 1, createdAt: -1}` · `{userId: 1, assetCodes: 1, createdAt: -1}` · `{createdAt: -1}` · `{type: 1, status: 1, createdAt: -1}` · `{status: 1, "deposit.expiresAt": 1}` · `{previewId: 1}` unique sparse · `{"deposit.gatewayRef": 1}` unique sparse.

### 2.10 `trade_previews`

| Field | Type | Rules |
|---|---|---|
| `_id` | ObjectId | the preview ID |
| `userId` | ObjectId | |
| `type` | `BUY` \| `SELL` \| `CONVERT` | |
| `input` | object | BUY `{assetCode, tomanAmount}` · SELL `{assetCode, assetAmount}` · CONVERT `{fromAsset, toAsset, fromAmount}` |
| `createdAt` / `expiresAt` | Date | expires 10 min after creation |
| `consumedAt` | Date \| null | |
| `transactionId` | ObjectId \| null | |

Indexes: `{userId: 1, createdAt: -1}` · TTL on `expiresAt`, 1 h after.

### 2.11 `mock_gateway_payments` (the fake gateway's own store)

| Field | Type | Rules |
|---|---|---|
| `_id` | ObjectId | |
| `ref` | string | 32 random URL-safe characters; **unique** |
| `amount` | Decimal128 | whole Toman |
| `merchantOrderId` | ObjectId | the deposit's transaction ID |
| `status` | `WAITING` \| `PAID` \| `CANCELLED` \| `FAILED` | |
| `expiresAt` | Date | same as the deposit's |
| `createdAt` / `decidedAt` | Date / Date \| null | |

Indexes: `{ref: 1}` unique.

### 2.12 `audit_logs`

| Field | Type | Rules |
|---|---|---|
| `_id` | ObjectId | |
| `adminId` | ObjectId | |
| `action` | `USER_BLOCK` \| `USER_UNBLOCK` \| `USER_DELETE` \| `ADMIN_CREDIT` \| `ASSET_ENABLE` \| `ASSET_DISABLE` | |
| `targetType` / `targetId` | `USER` \| `ASSET` / string | |
| `details` | object | e.g. `{amount, reason, transactionId}` |
| `createdAt` | Date | |

Indexes: `{createdAt: -1}` · `{targetType: 1, targetId: 1}`. No screen in the MVP (D-086).

## 3. Invariants (checked by tests)

| ID | Invariant |
|---|---|
| INV-01 | For every (userId, assetCode): `balances.amount` = sum of `ledger_entries.amount` (D-047). |
| INV-02 | No `balances.amount` is ever negative. |
| INV-03 | For every SUCCESS transaction, its ledger entries sum to: DEPOSIT/ADMIN_CREDIT `+toAmount` TMN; BUY `−fromAmount` TMN and `+toAmount` asset; SELL `−fromAmount` asset and `+toAmount` TMN; CONVERT `−(fromAmount + feeAmount)` source and `+toAmount` target. |
| INV-04 | Non-SUCCESS transactions have no ledger entries. |
| INV-05 | Each `previewId` and each `deposit.gatewayRef` appears in at most one transaction. |
| INV-06 | The last ledger entry's `balanceAfter` for (userId, assetCode) equals the current balance. |

## 4. Seed data

| Data | When | How |
|---|---|---|
| 20 assets | Every startup | Upsert by `code` (09 §2) |
| First admin | Every startup | Create from `ADMIN_EMAIL` / `ADMIN_USERNAME` / `ADMIN_PASSWORD` if no user has that email. Never overwrite an existing user (D-035). |
| Demo data | Never | Not part of the MVP |
