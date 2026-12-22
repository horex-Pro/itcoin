# itcoin: Pricing and Asset Engine

Rules come from D-005 to D-008, D-012 to D-018, D-020 to D-023, D-059, D-079, D-081 and D-090. Collections match `05-database-design.md` (§2.4, §2.5, §2.6). The endpoint `GET /prices` and `GET /prices/:code/chart` shapes match `06-api-specification.md` §4.

## 1. Principles

1. Prices are **derived, never invented**: every Toman price comes from a provider's USD price × the Wallex USDT→Toman rate.
2. A price always carries its age. After 5 minutes without fresh data it is **stale**: shown greyed out, and not tradable (D-017).
3. All maths uses decimal.js (D-043). Prices are kept with 8 dp; Toman prices are shown with 2 dp (D-023).
4. Provider calls never happen inside a database transaction or inside a user request. Requests read the in-memory board only.

## 2. Asset catalogue (D-020)

Seeded at every startup by upsert on `code`. The seed never overwrites `enabled` (05 §4).

| sortOrder | code | nameFa | nameEn | kind | priceSource | providerSymbol | decimals | unitFa |
|---|---|---|---|---|---|---|---|---|
| 1 | USDT | تتر | Tether | CRYPTO | RATE | – (USD price fixed at 1) | 8 | |
| 2 | BTC | بیت‌کوین | Bitcoin | CRYPTO | BINANCE | BTCUSDT | 8 | |
| 3 | ETH | اتریوم | Ethereum | CRYPTO | BINANCE | ETHUSDT | 8 | |
| 4 | BNB | بی‌ان‌بی | BNB | CRYPTO | BINANCE | BNBUSDT | 8 | |
| 5 | SOL | سولانا | Solana | CRYPTO | BINANCE | SOLUSDT | 8 | |
| 6 | XRP | ریپل | XRP | CRYPTO | BINANCE | XRPUSDT | 8 | |
| 7 | TON | تون‌کوین | Toncoin | CRYPTO | BINANCE | TONUSDT | 8 | |
| 8 | TRX | ترون | TRON | CRYPTO | BINANCE | TRXUSDT | 8 | |
| 9 | DOGE | دوج‌کوین | Dogecoin | CRYPTO | BINANCE | DOGEUSDT | 8 | |
| 10 | ADA | کاردانو | Cardano | CRYPTO | BINANCE | ADAUSDT | 8 | |
| 11 | LTC | لایت‌کوین | Litecoin | CRYPTO | BINANCE | LTCUSDT | 8 | |
| 12 | AVAX | آوالانچ | Avalanche | CRYPTO | BINANCE | AVAXUSDT | 8 | |
| 13 | DOT | پولکادات | Polkadot | CRYPTO | BINANCE | DOTUSDT | 8 | |
| 14 | LINK | چین‌لینک | Chainlink | CRYPTO | BINANCE | LINKUSDT | 8 | |
| 15 | SHIB | شیبا اینو | Shiba Inu | CRYPTO | BINANCE | SHIBUSDT | 8 | |
| 16 | BCH | بیت‌کوین کش | Bitcoin Cash | CRYPTO | BINANCE | BCHUSDT | 8 | |
| 17 | XLM | استلار | Stellar | CRYPTO | BINANCE | XLMUSDT | 8 | |
| 18 | PEPE | پپه | Pepe | CRYPTO | BINANCE | PEPEUSDT | 8 | |
| 19 | GOLD | طلای 18 عیار | Gold 18k | METAL | XAUS_GOLD | – | 6 | گرم |
| 20 | SILVER | نقره | Silver | METAL | XAUS_SILVER | – | 6 | گرم |

- `decimals` is the stored and input precision for **amounts** of that asset (D-051). Toman (`TMN`) is not in this table; it always has 2 dp (A-07).
- Gold is priced **per gram of 18k** (D-012). Silver is priced **per gram of pure silver** (D-021).
- An admin can disable an asset (D-059). A disabled asset is **left out of `GET /prices`** and cannot be previewed or executed (`ASSET_DISABLED`). Wallets still show existing balances with the last price (06 §5).

## 3. Providers (D-013 to D-015, A-01)

| Source ID | Provides | Request (one per tick) | Field used | Docs |
|---|---|---|---|---|
| `BINANCE` | USD (USDT) price of the 17 Binance assets | `GET https://data-api.binance.vision/api/v3/ticker/price?symbols=["BTCUSDT","ETHUSDT",...]` (all 17 pairs, URL-encoded JSON array) | `price` per `symbol` (last trade, as a decimal string) | https://developers.binance.com/docs/binance-spot-api-docs/faqs/market_data_only |
| `XAUS` | Gold and silver spot in USD per troy ounce | `GET https://xaus.com/api/v1/spot` | `spot_usd_oz` (gold), `silver_usd_oz` (silver) | https://xaus.com/api |
| `WALLEX` | The USDT → Toman rate | `GET https://api.wallex.ir/v1/markets` | `result.symbols.USDTTMN.stats.lastPrice` (already in Toman; quote asset `TMN`) | https://developers.wallex.ir/ |

Chart history uses Binance `GET https://data-api.binance.vision/api/v3/klines?symbol=<PAIR>&interval=<i>&limit=<n>` (close price = index 4 of each row) and the xaus.com daily history (§7).

Request rules:
- Timeout **5 s** per request. No retries within a tick; the next tick is 15 s later.
- No API keys are needed for any of the three (D-013 to D-015).
- The three sources are fetched **in parallel**. One failing source never blocks the others.

Validation of each response (before anything is stored):
- The response is JSON with the expected fields.
- Every value parses as a decimal and is **strictly positive**.
- For Binance, every one of the 17 pairs is present. If some are missing, the source is treated as failed for this tick: Binance prices update all together or not at all.

On success: upsert `price_sources` `{_id: source, data, fetchedAt: now}` (05 §2.5) and replace the in-memory copy.
On failure (timeout, HTTP error, bad shape, non-positive value): keep the previous data **and its old `fetchedAt`**, and log one warning line with the source and reason (NFR-OBS-01). The price simply grows older until it is stale (§5).

## 4. Price formulas (D-005, D-008, D-012, D-021)

All intermediate values use decimal.js with ≥ 40 significant digits. "8 dp half-up" means rounding to 8 decimal places, ties away from zero.

| Quantity | Formula | Rounding |
|---|---|---|
| Troy ounce in grams | constant `31.1034768` | exact |
| Gold USD per itcoin unit | `spot_usd_oz ÷ 31.1034768 × 0.75` | 8 dp half-up |
| Silver USD per itcoin unit | `silver_usd_oz ÷ 31.1034768` | 8 dp half-up |
| Crypto USD price | Binance `price` | as received (≤ 8 dp) |
| USDT USD price | `1` | exact |
| Rate | Wallex `USDTTMN` `lastPrice` | as received |
| Market price **M** (Toman) | `usdPrice × rate` (for USDT: `M = rate`) | 8 dp half-up |
| Buy price **B** (Toman) | `M × 1.01` | 8 dp half-up |
| Sell price **S** (Toman) | `M × 0.99` | 8 dp half-up |
| Displayed Toman price | the value above shown with 2 dp half-up, Latin digits (D-023, D-071) | display only |

- The spread (0.01) and the fee (0.02) are constants in backend config. They are not editable at runtime (D-060).
- The API sends **B, S and M with 8 dp**. The price-change check in trades (D-048, A-02) compares these exact strings; the 2 dp display rounding is never used in calculations.
- How trades use M, B and S (amounts, fees, rounding in the platform's favour) is defined in `08-wallet-and-financial-engine.md`.

### 4.1 Worked examples (rate = 290,000 Toman per USDT)

| Asset | USD input | M | B | S | Shown (M / B / S) |
|---|---|---|---|---|---|
| BTC | 46,813.53 | 13,575,923,700.00000000 | 13,711,682,937.00000000 | 13,440,164,463.00000000 | 13,575,923,700.00 / 13,711,682,937.00 / 13,440,164,463.00 |
| SHIB | 0.00000322 | 0.93380000 | 0.94313800 | 0.92446200 | 0.93 / 0.94 / 0.92 |
| GOLD | spot 3,657.75 per oz → 88.19954495 per gram 18k | 25,577,868.03550000 | M × 1.01 | M × 0.99 | 25,577,868.04 / … |
| SILVER | 42.906502 per oz → 1.37947607 per gram | 400,048.06030000 | M × 1.01 | M × 0.99 | 400,048.06 / … |
| USDT | fixed 1 | 290,000.00000000 | 292,900.00000000 | 287,100.00000000 | 290,000.00 / 292,900.00 / 287,100.00 |

These numbers are the expected outputs for the unit tests of the price calculator (12).

## 5. Freshness and staleness (D-017, D-022)

| Rule | Value |
|---|---|
| Fetch interval | every 15 s (@nestjs/schedule, D-079) |
| Stale threshold | 300 s since the source's last successful `fetchedAt` |
| Source of each asset | BINANCE assets → `BINANCE`; GOLD and SILVER → `XAUS`; USDT → `WALLEX` |
| Asset `stale` | true if its source is stale **or** the rate (`WALLEX`) is stale |
| Asset `updatedAt` | the **older** of its source's `fetchedAt` and the rate's `fetchedAt` |
| Rate stale | **every** asset is stale and **no trading at all** is possible (`PRICE_STALE`) |
| No data yet | before a source's first successful fetch (fresh database), its assets have `null` prices, `stale: true`; trades answer `PRICE_NOT_AVAILABLE` |

Staleness is recomputed on every read of the board, not only on each tick, so a price turns stale at 300 s even if every fetch keeps failing.

The frontend shows a stale price greyed out with its age (for example "5 دقیقه پیش") and disables Buy, Sell and Convert for that asset (D-017, 10).

## 6. Scheduler, startup and the in-memory board

| Event | Work |
|---|---|
| Startup | Load the three `price_sources` documents (if present) **with their stored `fetchedAt`**. Prices older than 300 s are stale immediately; old data is never presented as fresh (NFR-REL-06). Then run the first tick at once. |
| Every 15 s (tick) | Fetch the three sources in parallel (§3), store successes, rebuild the board. |
| Every 20th tick (≈ 5 min) | If XAUS data is not stale, insert one `metal_price_snapshots` document each for GOLD and SILVER with `usdPerUnit` from §4 and `takenAt: now` (D-081). TTL removes snapshots after 48 h. |
| `GET /prices` | Returns the board for **enabled** assets only, in `sortOrder`, with `rate` and `sources` blocks (06 §4). Served from memory (NFR-PERF-02). |
| Test mode (`NODE_ENV=test`) | Scheduled jobs are off. Tests call the tick directly, and the fake provider (§9) replaces the three HTTP sources (D-090). |

`PricesService` exposes to other modules: `getCurrent(code)` → `{usdPrice, marketToman, buyToman, sellToman, updatedAt, stale}` or "not available", and `getRate()` → `{usdtTmn, fetchedAt, stale}`. Trades and the wallet use only these (04 §3).

## 7. Charts (D-018, D-074, D-081)

`GET /prices/:code/chart?range=24h|7d|30d` returns **USD per itcoin unit** (per coin for crypto, per gram of 18k gold, per gram of pure silver), sorted by time.

| Asset | 24h | 7d | 30d |
|---|---|---|---|
| Crypto (17 Binance assets) | Binance klines `interval=15m`, `limit=96` | `interval=1h`, `limit=168` | `interval=4h`, `limit=180` |
| GOLD, SILVER | itcoin's own 5-minute snapshots from the last 24 h (`metal_price_snapshots`). The chart **fills during the first day** after install. | xaus.com daily history, last 7 days, converted to per-gram units with §4 | xaus.com daily history, last 30 days, converted the same way |
| USDT | – (`CHART_NOT_AVAILABLE`, A-05) | – | – |

- Point format: `{t: ISO time, price: decimal string}`. For klines, `t` = open time and `price` = close price.
- Results are cached in memory for **60 s** per (code, range) (NFR-PERF-05).
- A provider error on a chart request returns the last cached data if there is any; otherwise an empty `points` array with `unavailable: true` (06 §4). The page shows an empty-state message.
- A disabled asset's chart returns `NOT_FOUND`.
- The xaus.com daily-history endpoint path and fields must be confirmed at build start (§10). Whether it also covers **silver** is unverified (F-008). **If silver daily history is missing, the agent must stop and ask the owner.** It must not substitute another source.

## 8. Failure modes

| Situation | Behaviour | User sees |
|---|---|---|
| One source times out once | Keep last data and its time; warn in log | Nothing changes (price age grows) |
| A source fails for > 5 min | Its assets become stale | Greyed prices with age; trading disabled for those assets |
| Wallex fails for > 5 min | Rate stale → all assets stale | All prices greyed; no trading anywhere |
| A source returns 0, a negative number or a broken shape | Treated as a failed fetch | As above |
| Binance response misses one pair | Whole Binance fetch treated as failed for that tick | As above |
| Fresh install, a source never answered | Its prices are null | "No price yet" state; `PRICE_NOT_AVAILABLE` on trades |
| Backend restarts | Board reloaded from `price_sources` with original times | Correct ages; no false "live" |
| Klines or xaus history fails | Cached data if available, else empty points | Chart empty state |
| Provider changes its response format | Validation fails → treated as failed fetch → stale after 5 min | Greyed prices; log line explains which source |

## 9. Test-mode fake provider (D-090)

When `NODE_ENV=test`, the three HTTP sources are replaced by one fake provider:
- It returns fixed values that tests can set: per-pair USD prices, gold and silver per ounce, and the rate. The defaults are the §4.1 numbers: rate 290,000, BTC 46,813.53, SHIB 0.00000322, gold 3,657.75, silver 42.906502. Every other pair defaults to 1.00.
- Tests can make a source fail or move a price between preview and execute (to test `PRICE_CHANGED`), and can set `fetchedAt` in the past (to test staleness).
- It is never active outside `NODE_ENV=test` (NFR-SEC-10).

## 10. Verify at build start (task T-05)

Before writing the price module, the agent checks these against the live services from the owner's computer and records the results in the task notes:

- [ ] All 17 Binance pairs in §2 exist on `data-api.binance.vision` and answer in one batched `ticker/price` call.
- [ ] Binance `klines` answers for one pair with `15m`, `1h` and `4h`.
- [ ] xaus.com `/api/v1/spot` still returns `spot_usd_oz` and `silver_usd_oz`.
- [ ] The xaus.com **daily history** endpoint: its path, parameters and fields, for gold **and silver** (F-008). If silver is missing → stop and ask the owner.
- [ ] Wallex `GET /v1/markets` still contains `result.symbols.USDTTMN.stats.lastPrice`, and the field names match the official docs at https://developers.wallex.ir/. Note any documented rate limit.
- [ ] All three answer from the owner's computer (they did on 2026-12-20; F-004, F-005).

If any check fails, the agent stops and asks the owner. It does not switch providers or invent a fallback (D-013 to D-015 have no fallback).
