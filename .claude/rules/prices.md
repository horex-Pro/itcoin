---
paths:
  - "backend/src/prices/**"
  - "backend/src/assets/**"
---

# Price pipeline (docs/04 §4.1, docs/09)

- A 15 s scheduler fetches Binance (crypto), xaus.com (gold, silver) and Wallex (USDT→Toman rate) in parallel. Each successful source is upserted into `price_sources` with its `fetchedAt`; a failed source keeps its last data. Toman prices are recomputed in memory and reloaded from `price_sources` (with the original `fetchedAt`) on startup.
- Data older than 5 minutes is stale. Stale prices block trading; a stale Wallex rate stops all trading. Never show stale prices as live.
- Gold is per gram of 18k (spot ÷ 31.1034768 × 0.75); silver is per gram of pure silver (spot ÷ 31.1034768).
- Every 20th tick (5 min) saves a gold/silver snapshot. Chart data is cached in memory for 60 s per (asset, range).
- Each provider sits behind a `PriceProvider` interface. If a real response differs from `docs/09`, stop and ask the owner.
