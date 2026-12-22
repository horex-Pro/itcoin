# itcoin: Wallet and Financial Engine

How money moves: balances, ledger, deposits, Buy / Sell / Convert, admin credits and reconciliation. Collections are in `05-database-design.md`, endpoints and error codes in `06-api-specification.md`. Pseudocode explains business logic only. It is not application code.

## 1. Principles

| # | Principle | Decision |
|---|---|---|
| P1 | All money is virtual. Nothing leaves itcoin, and there are no withdrawals. | D-002, D-003 |
| P2 | The platform is the counterparty for every trade and has unlimited supply. There are no platform balances. Only the user's side is booked, plus revenue fields on each trade. | D-003, D-045 |
| P3 | The **ledger is the truth**. Every balance change writes exactly one append-only ledger entry. A balance is a cached sum of its ledger. | D-041, D-047 |
| P4 | **No JavaScript floating-point numbers** for money or prices. Decimal128 in MongoDB, decimal.js in code, decimal strings in JSON. | D-043 |
| P5 | **No read-modify-write.** Balances change only through atomic `$inc` updates. Debits are conditional. | brief §10, D-042 |
| P6 | Every money movement is **all-or-nothing** in one MongoDB transaction. | D-042 |
| P7 | Each deposit and each trade preview can complete **only once**. | D-044 |
| P8 | Rounding always favours the platform. | D-051 |

## 2. Money helper (`common/money`)

One shared helper. Every module uses it for all money and price arithmetic (NFR-MAINT-03).

| Function | Purpose |
|---|---|
| Configuration | decimal.js with **precision ≥ 40 significant digits**. Intermediate results are never rounded. Rounding happens only through the functions below. |
| `parse(str)` | Builds a Decimal from a **string** only. Rejects numbers, `NaN`, exponents, negative values where not allowed, and more dp than the asset allows (→ `VALIDATION_ERROR`). |
| `floorTo(x, dp)` | Round toward −∞ to `dp` places. Used for amounts the **user receives**. |
| `ceilTo(x, dp)` | Round toward +∞ to `dp` places. Used for amounts the **user pays** and for fees. |
| `halfUpTo(x, dp)` | Round half up. Used for **prices and valuations** (market, buy, sell, revenue, portfolio value). |
| `toDecimal128(x)` / `fromDecimal128(d)` | Convert between Decimal and MongoDB Decimal128 through the decimal string. Never through JS `Number`. |
| `toApiString(x, dp)` | A fixed-dp string for JSON responses, e.g. `"0.01000000"`. |
| `dpOf(assetCode)` | 2 for TMN, 8 for crypto, 3 for metals (from the `assets.decimals` field). |

Rules: `Number(...)`, `parseFloat`, `+str` and arithmetic operators on money values are forbidden in money code. Code review and a lint check in the task's acceptance criteria enforce this (01 §7 criterion 5).

## 3. Precision and rounding (D-023, D-051)

| Quantity | Stored / sent dp | Shown dp | Rounding |
|---|---|---|---|
| Toman amounts (balances, paid, received) | 2 | 2 | received: floor · paid: ceil (Buy's paid amount is the exact typed T) |
| Deposit amounts | whole Toman (0 dp) | 2 | input must be an integer (D-040) |
| Crypto amounts | 8 | up to 8 | received: floor · paid/fee: ceil |
| Metal amounts (grams) | 6 | up to 6 | received: floor · paid/fee: ceil |
| Prices (market, buy, sell, rate) in Toman | 8 | 2 | half-up |
| USD prices | 8 | 2, more under $1 | half-up |
| Revenue and valuations (Toman) | 2 | 2 | half-up |

**Metal precision (resolved).** With 3 dp, one step of 0.001 g of 18k gold was worth about 25,578 Toman, so a 100,000-Toman Buy would have lost about 23% to rounding. The owner changed metals to **6 dp** (D-095): one step is now about 26 Toman.

## 4. Wallet and ledger (module `wallet`, the only writer of `balances` and `ledger_entries`)

### 4.1 Operations (always inside a caller's transaction session)

```text
credit(session, userId, assetCode, amount > 0, entryType, transactionId):
    doc = balances.findOneAndUpdate(
            filter  {userId, assetCode},
            update  {$inc: {amount: +amount}, $set: {updatedAt: now}},
            options {upsert: true, returnDocument: "after", session})
    ledger_entries.insert({userId, assetCode, amount: +amount,
                           balanceAfter: doc.amount, entryType, transactionId, createdAt: now}, session)
    return doc.amount

debit(session, userId, assetCode, amount > 0, entryType, transactionId):
    doc = balances.findOneAndUpdate(
            filter  {userId, assetCode, amount: {$gte: amount}},      ← the conditional part
            update  {$inc: {amount: -amount}, $set: {updatedAt: now}},
            options {returnDocument: "after", session})
    if doc is null:
        throw INSUFFICIENT_BALANCE {assetCode, available: currentBalanceOrZero, required: amount}
        ← the whole transaction aborts, so nothing done before is kept
    ledger_entries.insert({userId, assetCode, amount: -amount,
                           balanceAfter: doc.amount, entryType, transactionId, createdAt: now}, session)
    return doc.amount
```

- There is no other way to change a balance. Ledger entries are never updated or deleted (NFR-REL-07).
- Entry types (05 §2.8): `DEPOSIT`, `ADMIN_CREDIT`, `BUY_PAY`, `BUY_RECEIVE`, `SELL_PAY`, `SELL_RECEIVE`, `CONVERT_PAY`, `CONVERT_FEE`, `CONVERT_RECEIVE`.

### 4.2 `runInTransaction` (module `database`)

```text
runInTransaction(work):
    for attempt in 1..3:
        session = startSession()
        try:
            session.startTransaction(readConcern "snapshot", writeConcern "majority")
            result = work(session)               ← all reads and writes use this session
            commitWithRetry(session)
            return result
        catch error with label "TransientTransactionError":
            abort; if attempt == 3: log + throw INTERNAL_ERROR; else retry the whole work
        catch any other error:
            abort; rethrow (DomainErrors keep their code)
        finally:
            endSession()

commitWithRetry(session):
    loop up to 3 times:
        try commit; return
        catch error with label "UnknownTransactionCommitResult": retry the commit only
    throw INTERNAL_ERROR
```

- **External calls never happen inside `work`.** Price providers, SMTP and the mock gateway's `verify` run before the transaction starts (NFR-REL-01).
- `work` must be safe to run again from the start. It may read and write only through the session.

## 5. Deposits (D-037 to D-040, D-044)

### 5.1 Rules

| Rule | Value |
|---|---|
| Amount | Whole Toman, 100,000 to 1,000,000,000 per deposit (D-040). Outside → `AMOUNT_OUT_OF_RANGE` with `details.min` / `details.max`. Decimals → `VALIDATION_ERROR`. |
| Daily limit | None (D-040) |
| Expiry | 30 minutes after creation (D-039) |
| Who | USER role, ACTIVE status. ADMIN accounts have no wallet (D-063). |
| Proof of payment | Only the server-side `verify(ref)` result. The browser's return is never proof (D-038). |

### 5.2 State machines

```mermaid
stateDiagram-v2
  [*] --> PENDING: POST /deposits
  PENDING --> SUCCESS: verify = PAID, amount matches
  PENDING --> FAILED: verify = FAILED, or amount mismatch
  PENDING --> CANCELLED: verify = CANCELLED
  PENDING --> EXPIRED: 30 min passed and gateway still WAITING
  SUCCESS --> [*]
  FAILED --> [*]
  CANCELLED --> [*]
  EXPIRED --> [*]
```

Mock gateway payment (`mock_gateway_payments.status`): `WAITING` → `PAID` / `CANCELLED` / `FAILED`. A payment changes state once only. Further actions → `PAYMENT_NOT_WAITING`. **Pay** is refused after `expiresAt` (`DEPOSIT_EXPIRED`). Cancel and Fail are accepted while WAITING.

### 5.3 Create (`POST /deposits`)

```text
createDeposit(user, amountStr):
    amount = parse(amountStr); require integer and 100,000 ≤ amount ≤ 1,000,000,000
    ref = 32 random URL-safe characters
    expiresAt = now + 30 min
    deposit = transactions.create({userId, type: DEPOSIT, status: PENDING,
                                   toAsset: TMN, toAmount: amount, assetCodes: [],
                                   deposit: {gatewayRef: ref, expiresAt, verifiedAt: null}})
    try:
        mockGateway.createPayment({ref, amount, merchantOrderId: deposit.id, expiresAt})
    catch:
        transactions.setStatus(deposit.id, from PENDING to FAILED); log; throw INTERNAL_ERROR
    return {depositId, status: PENDING, amount, expiresAt, redirectUrl: "/mock-gateway/" + ref}
```

### 5.4 Callback (`POST /deposits/callback {ref}`)

The result page calls this with the `ref` from its URL. Nothing else from the URL is used.

```text
callback(user, ref):
    deposit = transactions.findOne({type: DEPOSIT, "deposit.gatewayRef": ref, userId: user.id})
    if none: throw NOT_FOUND                          ← unknown ref, or another user's ref
    if deposit.status == EXPIRED: throw DEPOSIT_EXPIRED
    if deposit.status != PENDING: return {depositId, status: deposit.status, amount}   ← repeat callback
    v = mockGateway.verify(ref)                        ← server side, outside any transaction
    return settle(deposit, v)

settle(deposit, v):
    if v.status == PAID:
        if v.amount != deposit.toAmount or v.merchantOrderId != deposit.id:
            setStatusIfPending(deposit, FAILED); log "amount mismatch"; return status FAILED
        runInTransaction(session =>
            updated = transactions.updateOne({_id: deposit.id, status: PENDING},
                        {$set: {status: SUCCESS, completedAt: now, "deposit.verifiedAt": now}}, session)
            if updated.matchedCount == 0: return            ← someone else settled it; no credit
            wallet.credit(session, deposit.userId, TMN, deposit.toAmount, DEPOSIT, deposit.id))
        return current status (SUCCESS)
    if v.status == CANCELLED: setStatusIfPending(deposit, CANCELLED)
    if v.status == FAILED:    setStatusIfPending(deposit, FAILED)
    if v.status == WAITING:
        if now > deposit.deposit.expiresAt: setStatusIfPending(deposit, EXPIRED); throw DEPOSIT_EXPIRED
        return status PENDING                            ← user came back without deciding
    return current status
```

`setStatusIfPending` is a conditional update (`status: PENDING` → new status, `completedAt: now`). It writes no ledger entries (INV-04).

### 5.5 Expiry job (every minute, D-039)

```text
for each deposit with status PENDING and deposit.expiresAt < now:
    v = mockGateway.verify(deposit.gatewayRef)
    settle(deposit, v)     ← WAITING past expiry becomes EXPIRED
```

Confirmed (D-096): a deposit whose gateway payment is already **PAID** (payment is only possible before `expiresAt`) is settled as **SUCCESS** by the job or a late callback, not EXPIRED. Otherwise a user who paid and then closed the browser would lose the deposit.

### 5.6 Edge cases

| Case | Result |
|---|---|
| Pay pressed after 30 minutes | Gateway answers `DEPOSIT_EXPIRED`. The deposit becomes EXPIRED at the next callback or job run. |
| Gateway amount ≠ deposit amount | Deposit FAILED, no credit, logged |
| Unknown `ref` | `NOT_FOUND` |
| Another user's `ref` | `NOT_FOUND` (no information leak) |
| Callback repeated or concurrent | One conditional PENDING → SUCCESS wins. Others return the current status. TMN is credited once. |
| Browser URL edited to say "success" | Ignored. Only `verify` counts. |

## 6. Trades: Buy, Sell, Convert (D-004 to D-008, D-048 to D-055)

Notation: **M** = market price in Toman (09). **B** = M × 1.01 (buy price). **S** = M × 0.99 (sell price). All three are computed with `halfUpTo(…, 8)`. `dpX` = decimals of asset X.

### 6.1 Check order (preview and execute run the same checks)

1. **Input validation**: shape, type, positive amount, dp limits (`VALIDATION_ERROR`). Unknown asset → `NOT_FOUND`.
2. **Asset enabled**: every asset involved (`ASSET_DISABLED`, D-059).
3. **Not the same asset** for Convert (`SAME_ASSET`). Convert never involves TMN (D-004, D-054).
4. **Prices available and fresh**: every asset involved **and the rate** (`PRICE_NOT_AVAILABLE`, `PRICE_STALE` with `details.assetCodes`, D-017).
5. **Compute** amounts (6.2).
6. **Minimum**: trade value ≥ 100,000 Toman (`BELOW_MINIMUM`, D-052). A received amount that floors to 0 is also `BELOW_MINIMUM`.
7. **Balance**: enough of the paid asset, **including the Convert fee** (`INSUFFICIENT_BALANCE`). The database re-checks it inside the transaction.

### 6.2 Formulas

| | Buy (Toman → X) | Sell (X → Toman) | Convert (X → Y) |
|---|---|---|---|
| User types | T Toman (2 dp) | q units of X | a units of X |
| Prices used | M_X, B_X | M_X, S_X | M_X, M_Y (no spread, D-007) |
| User pays | T TMN (exact) | q X | a X **plus fee** in X |
| Fee | – | – | fee = `ceilTo(a × 0.02, dpX)` (D-050) |
| User receives | q = `floorTo(T ÷ B_X, dpX)` | r = `floorTo(q × S_X, 2)` TMN | r = `floorTo(a × M_X ÷ M_Y, dpY)` |
| Trade value (minimum check) | T | `halfUpTo(q × M_X, 2)` | `halfUpTo(a × M_X, 2)` (fee excluded) |
| Revenue field | `spreadRevenueToman = halfUpTo(T − q × M_X, 2)` | `spreadRevenueToman = halfUpTo(q × M_X − r, 2)` | `feeRevenueToman = halfUpTo(fee × M_X, 2)` |
| `executedPriceToman` | B_X | S_X | null |
| Ledger entries | `BUY_PAY` −T TMN; `BUY_RECEIVE` +q X | `SELL_PAY` −q X; `SELL_RECEIVE` +r TMN | `CONVERT_PAY` −a X; `CONVERT_FEE` −fee X; `CONVERT_RECEIVE` +r Y |

Confirmed (D-097): for **Buy**, the trade value checked against the 100,000-Toman minimum is the typed Toman amount T itself. Measuring the received asset at market price would reject a Buy of exactly 100,000 Toman, because of the 1% spread.

USDT: its USD price is 1, so M_USDT = rate (09).

`transactions` record fields per type (05 §2.9):

| Field | Buy | Sell | Convert |
|---|---|---|---|
| `fromAsset` / `fromAmount` | TMN / T | X / q | X / a |
| `toAsset` / `toAmount` | X / q | TMN / r | Y / r |
| `feeAsset` / `feeAmount` | null | null | X / fee |
| `assetCodes` | [X] | [X] | [X, Y] |
| `prices` | `{rate, fromMarketToman: null, toMarketToman: M_X, executedPriceToman: B_X}` | `{rate, fromMarketToman: M_X, toMarketToman: null, executedPriceToman: S_X}` | `{rate, fromMarketToman: M_X, toMarketToman: M_Y, executedPriceToman: null}` |
| revenue | `spreadRevenueToman` | `spreadRevenueToman` | `feeRevenueToman` |

### 6.3 Worked examples (use as test fixtures)

Rate 290,000 Toman per USDT. BTC = 46,813.53 USD, ETH = 3,000 USD, SHIB = 0.00000322 USD.

| Quantity | Value |
|---|---|
| BTC M / B / S | 13,575,923,700.00000000 / 13,711,682,937.00000000 / 13,440,164,463.00000000 |
| ETH M | 870,000,000.00000000 |
| SHIB M / B / S | 0.93380000 / 0.94313800 / 0.92446200 (shown as 0.93 / 0.94 / 0.92) |

| Example | Input | Result |
|---|---|---|
| E1 Buy BTC | T = 5,000,000 | q = **0.00036465 BTC**; spread revenue **49,539.42** Toman |
| E2 Sell BTC | q = 0.01 BTC | value 135,759,237.00; receive **134,401,644.63** Toman; spread revenue **1,357,592.37** |
| E3 Convert BTC → ETH | a = 0.01 BTC | fee **0.00020000 BTC**; total debit **0.01020000 BTC**; receive **0.15604510 ETH**; value 135,759,237.00; fee revenue **2,715,184.74** Toman |
| E4 Buy SHIB | T = 100,000 | q = **106,029.02226397 SHIB** |
| E5 Max Convert | balance 1 X (8 dp) | a = **0.98039215**, fee 0.01960785, total 1.00000000 |
| E6 Max Convert | balance 0.0102 X (8 dp) | a = **0.01000000**, fee 0.00020000 |

### 6.4 Preview and execute (D-044, D-048, A-02, A-03)

A **preview** is a single-use, server-issued ID for one trade. It expires 10 minutes after creation. **It does not lock the price** (D-048). It only makes a double click or repeated request execute once.

```text
preview(user, input):                                 ← POST /trades/preview
    quote = buildQuote(user, input)                   ← checks 6.1 steps 1–7, formulas 6.2
    p = trade_previews.insert({userId, type, input, createdAt: now,
                               expiresAt: now + 10 min, consumedAt: null, transactionId: null})
    return quote + {previewId: p.id, expiresAt: p.expiresAt}       ← 201

execute(user, previewId, clientPrices):              ← POST /trades/execute
    p = trade_previews.findOne({_id: previewId, userId: user.id})
    if none: throw PREVIEW_NOT_FOUND
    if p.consumedAt != null: return 200 transactions.findOne({previewId})   ← idempotent replay
    if now > p.expiresAt: throw PREVIEW_EXPIRED
    quote = buildQuote(user, p.input)                ← fresh prices; same checks (stale, disabled, minimum, balance)
    if not samePrices(clientPrices, quote.prices):
        throw PRICE_CHANGED with details = quote + {previewId: p.id, expiresAt: p.expiresAt}   ← nothing saved
    tx = runInTransaction(session =>
        consumed = trade_previews.updateOne(
                     {_id: p.id, consumedAt: null, expiresAt: {$gt: now}},
                     {$set: {consumedAt: now}}, session)
        if consumed.matchedCount == 0: throw REPLAY        ← internal signal, see below
        record = transactions.create({userId, type, status: SUCCESS, ...fields from 6.2,
                                      previewId: p.id, completedAt: now}, session)
        BUY:     wallet.debit (session, user, TMN, T,   BUY_PAY,        record.id)
                 wallet.credit(session, user, X,   q,   BUY_RECEIVE,    record.id)
        SELL:    wallet.debit (session, user, X,   q,   SELL_PAY,       record.id)
                 wallet.credit(session, user, TMN, r,   SELL_RECEIVE,   record.id)
        CONVERT: wallet.debit (session, user, X,   a,   CONVERT_PAY,    record.id)
                 wallet.debit (session, user, X,   fee, CONVERT_FEE,    record.id)
                 wallet.credit(session, user, Y,   r,   CONVERT_RECEIVE, record.id)
        trade_previews.updateOne({_id: p.id}, {$set: {transactionId: record.id}}, session)
        return record)
    on REPLAY: return 200 transactions.findOne({previewId: p.id})
    return 201 tx
```

- `samePrices` compares every non-null field of `prices` (`rate`, `fromMarketToman`, `toMarketToman`, `executedPriceToman`) as **exact 8-dp decimal strings**. Any difference → `PRICE_CHANGED`. After a `PRICE_CHANGED`, the client shows the new quote. The user confirms again, and the client sends the same `previewId` with the new prices.
- The debit of a Convert is two conditional debits in one transaction (amount, then fee). If the fee debit fails, the whole trade rolls back (`INSUFFICIENT_BALANCE`).
- `transactions.previewId` is unique (05). If two concurrent executes both pass the conditional update, which MongoDB's write conflict prevents, the unique index still stops a second record.

### 6.5 Max button (D-053)

The client computes Max from `GET /wallet` (06 §7.2). The server re-checks everything.

| Tab | Max |
|---|---|
| Buy | The TMN balance (2 dp) |
| Sell | The asset balance |
| Convert | `a = floorTo(balance ÷ 1.02, dpX)`; then, while `a + ceilTo(a × 0.02, dpX) > balance`, reduce `a` by one smallest unit (10^−dpX). Examples E5, E6. |

If Max is below the minimum trade value, the form shows `BELOW_MINIMUM` before any request is sent.

### 6.6 Failed trades (D-055)

A failed preview or execute **writes nothing** to `transactions`, `balances` or `ledger_entries`. A preview that was created stays unconsumed and expires by TTL. The user sees the Persian `message` from the error. The server logs one line with user ID, type, code and input (no secrets) (NFR-OBS-01).

## 7. Admin credit (D-037, D-058)

| Rule | Value |
|---|---|
| Endpoint | `POST /admin/users/:id/credit {amount, reason}` |
| Amount | TMN, 2 dp, > 0 and ≤ 1,000,000,000 (`AMOUNT_OUT_OF_RANGE`) |
| Reason | 5–200 characters (`VALIDATION_ERROR`) |
| Target | USER with status ACTIVE or BLOCKED. DELETED → `NOT_FOUND`. ADMIN → `CANNOT_MODIFY_ADMIN`. |
| Direction | Credit only. There is no admin debit (D-058). |

```text
adminCredit(admin, userId, amount, reason):
    validate as above
    runInTransaction(session =>
        record = transactions.create({userId, type: ADMIN_CREDIT, status: SUCCESS,
                                      toAsset: TMN, toAmount: amount, assetCodes: [],
                                      adminCredit: {adminId: admin.id, reason}, completedAt: now}, session)
        wallet.credit(session, userId, TMN, amount, ADMIN_CREDIT, record.id)
        audit.record(session, {adminId, action: ADMIN_CREDIT, targetType: USER, targetId: userId,
                               details: {amount, reason, transactionId: record.id}})
        return record)                                                         ← 201
```

## 8. Revenue accounting (D-045)

- There are no platform balances. Revenue is stored on each trade record: `spreadRevenueToman` (Buy, Sell) and `feeRevenueToman` (Convert, valued at the source's market price at execution).
- The fee itself is booked on the user's side as a `CONVERT_FEE` ledger entry, so the user's balances still reconcile.
- The admin transaction list (`GET /admin/transactions`, 11) shows both revenue fields per row. There are no revenue totals or overview cards in the MVP (D-086).

## 9. Reconciliation (D-047)

The integration suite ends with a reconciliation test over the whole test database. It checks the invariants in 05 §3:

| Invariant | Check |
|---|---|
| INV-01 | Aggregate `ledger_entries` by (userId, assetCode); each sum equals `balances.amount`. Also: no ledger group without a balance document, and no non-zero balance without ledger entries. |
| INV-02 | No `balances.amount` < 0. |
| INV-03 | For each SUCCESS transaction, its ledger entries match its type (DEPOSIT/ADMIN_CREDIT +toAmount TMN; BUY −fromAmount TMN, +toAmount X; SELL −fromAmount X, +toAmount TMN; CONVERT −(fromAmount + feeAmount) X, +toAmount Y). |
| INV-04 | Transactions with status other than SUCCESS have no ledger entries. |
| INV-05 | No duplicate `previewId` or `deposit.gatewayRef` among transactions. |
| INV-06 | For each (userId, assetCode), the newest ledger entry's `balanceAfter` equals the balance. |

The suite runs many deposits, trades (including Max, concurrent executes and replays) and admin credits before this test. One mismatch fails the build. There is no admin screen for reconciliation (D-047).

## 10. Concurrency and failure cases

| Situation | Behaviour |
|---|---|
| Double click on Confirm (two identical executes) | One consumes the preview and creates the trade (201). The other gets the same trade (200). One debit, one credit. |
| Two different trades at once draining the same balance | Both update the same balance document. MongoDB aborts one with a transient write conflict. It retries and then either succeeds against the new balance or fails with `INSUFFICIENT_BALANCE`. Never negative. |
| Repeated or concurrent deposit callback | The conditional PENDING → SUCCESS update succeeds once. Only that transaction credits TMN. |
| Backend crash in the middle of a transaction | The transaction never commits, so nothing is written. The preview is unconsumed and can be executed again (with a fresh price check). |
| Price provider down between preview and execute | Execute rebuilds the quote. A price older than 5 minutes → `PRICE_STALE`. A newer price that differs → `PRICE_CHANGED`. No provider call happens during the transaction. |
| Asset disabled between preview and execute | `ASSET_DISABLED`, nothing saved |
| Preview older than 10 minutes | `PREVIEW_EXPIRED`. The user starts again from the form. |
| User blocked between preview and execute | The auth guard rejects the request (`ACCOUNT_BLOCKED`, 07) before any trade logic. |
| Admin credits a user while that user trades | Both update the TMN balance atomically. A write conflict is retried. Both apply. |

## 11. Not in the MVP

- Withdrawals of Toman or assets (D-003)
- Platform or house balances and full double-entry bookkeeping (D-045)
- Price locking or quote holds (D-048)
- Refunds, reversals or corrections of completed transactions (there is no admin debit, D-058)
- Saving failed trade attempts (D-055)
- Fees or limits that change at runtime (D-060)
