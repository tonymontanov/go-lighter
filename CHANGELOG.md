# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.1.1] — 2026-12-11

### Fixed
- Closing a client during signing, REST requests or WebSocket subscriptions now cancels pending work and safely releases signing keys.

## [1.1.0] — 2026-12-11

- Expose `lighter.MaxBatchSizeREST` and `lighter.MaxBatchSizeWS`.
- Split `CancelForgottenOrders` into ordered batches on the selected key and
  transport. Its receipt counts only acknowledged transactions, including on
  a partial failure. The returned orders include the failed attempt and omit
  the unattempted suffix. Subsequent chunks are never retried automatically.

## [1.0.0] — 2026-10-26 (Perpetuals)

### Added
- Common layer: root `lighter` package (`Client`, `Config`, error / logger /
  metrics re-exports, rate-limit events, `TxTracker`); `types` (`Fixed`,
  `Precision`, enums, requests, market / order / account / transaction views).
- Signing: allocation-free Poseidon2 sponge, Schnorr over ECgFp5 via
  `elliottech/poseidon_crypto`, auth tokens; transactions createOrder,
  cancelOrder, cancelAllOrders, modifyOrder, updateLeverage,
  createGroupedOrders, updateMargin with the reference validation rules and
  all eight L2 attributes. 19 vectors generated with the official
  `lighter-go` v1.0.10 — hash, signature (fixed k) and tx_info byte-identical.
- Nonce lanes per API key: sequential (`+1`, serialised sends, rollback on
  API rejection, resync on nonce errors / transport failures) and skip mode
  (monotonic millisecond nonces).
- Transports: REST (`/api/v1`, form-encoded sendTx / sendTxBatch, envelope
  mapping), supervised WebSocket (`/stream`: keepalive both ways,
  per-subscription auth tokens, resubscribe + reset, jsonapi posts by id).
- SDK-side rate-limit accounting: endpoint weights, tiers, Premium sendTx
  bucket by staked LIT, per-transaction-type buckets, 429 / 405 cooldowns,
  observer events, optional local fail-fast.
- Market registry (symbol ↔ market id ↔ grid) with background refresh;
  order-book engine (snapshot + deltas, `begin_nonce` continuity,
  automatic resubscribe on gaps).
- `perpetuals` section: Trading (create / modify / cancel + batches,
  cancel-all with market scope and dead man's switch, forgotten orders,
  active / inactive / by-client-index reads), Account (account, positions,
  balance, leverage, isolated margin, close position, API key check,
  limits, trades), MarketData (markets, details, book, trades, candles,
  funding rates, slippage price), Stream (order book, ticker, market stats,
  trades, candles, orders, positions, account stats, transactions,
  account trades).
- Stream `WatchAccountTrades` (`account_all_trades`): the account's own
  executions with trade id, price, size, maker side, raw fees and the order /
  client order indexes of both sides; the documented snapshot shape
  (`"trades": []`) and the update shape (object keyed by market) are both
  decoded. `PositionsPush.TransactionTimeUs` carries the `transaction_time`
  of the positions frame.
- `types.Order.Timestamp` / `CreatedAt` / `UpdatedAt` are unix SECONDS (live
  2026-10-26; the former `*Ms` names were wrong); `CancelForgottenOrders`
  measures the age from `created_at` in seconds — before, every order looked
  forgotten against a millisecond deadline.
- `Account().GetAccountsByL1Address` — the accounts (main and sub-accounts) of
  an L1 wallet: the way to learn the account index for the configuration.
- Root helpers for desk-side rate limiters: `TierFromName` (tier name →
  `RateLimitTier`, with an ok flag) and `TierBudget` (documented per-minute
  budgets of a tier: weighted window, Standard request window, Premium / Plus
  sendTx bucket by staked LIT).
- Examples `market-data` (keyless) and `simple-trade` (gated, live funds).
- Tooling: Makefile, golangci-lint config, GitHub Actions (fmt, vet, race,
  cgo-free build, lint), vector generator module.

[Unreleased]: https://github.com/tonymontanov/go-lighter/compare/v1.1.1...HEAD
[1.1.1]: https://github.com/tonymontanov/go-lighter/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/tonymontanov/go-lighter/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/tonymontanov/go-lighter/releases/tag/v1.0.0
