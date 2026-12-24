# Product: go-lighter

Low-latency Go SDK for the Lighter exchange (zkLighter: a perpetuals DEX on its own zk-rollup with an on-chain order book and sequencer-side matching), built for HFT / market-making desks; a sibling of `go-okx`, `go-bybit` and `go-hyperliquid`, consumed by the desk's trading core.

- Module path: `github.com/tonymontanov/go-lighter`
- Status (README): signing and transactions (types 14, 15, 16, 17, 20, 28, 29), REST + WebSocket transports with rate-limit accounting, and the `perpetuals` section (Trading / Account / MarketData / Stream) are implemented; see [docs/API-NOTES.md](API-NOTES.md).
- Project specification: [docs/TS-SINGLE-EXCHANGE-SDK.md](TS-SINGLE-EXCHANGE-SDK.md).

## Who it is for

Go engineers building trading connectors and low-latency services on Lighter; the desk's trading core and sibling tools.

## What it provides

- Transaction construction, signing and sequence allocation; REST and WebSocket transports; the `perpetuals` section; `TxTracker` correlating submissions with outcomes.
- Deterministic transaction vectors and supported transaction types.

## Boundaries

- Single exchange; cross-exchange unification stays with the caller.
- A `TxReceipt` records submission, not execution; fills are established through `TxOutcome` on the account transaction stream.
- Live smoke runs, publication, tagging, committing and pushing require authorization ([SECURITY.md](SECURITY.md)).

## Success

A change preserves market precision and integer scaling, the distinction between account, API key and client order indexes, deterministic serialization, and passes a local contract test.
