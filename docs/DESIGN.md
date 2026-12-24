# Design principles: go-lighter

The invariants are in [AGENTS.md](../AGENTS.md); this page names the boundaries to preserve.

## Layering

- Trace [NewClient](../client.go) → [Perpetuals](../perpetuals/) → [engine](../internal/engine/).
- Keep transaction construction in [tx](../internal/tx/), key handling in [signing](../internal/signing/) and sequence allocation in [nonce](../internal/nonce/).
- A `TxReceipt` records submission. Verify execution through `TxOutcome` on the account transaction stream. Preserve correlation in [TxTracker](../tx-tracker.go), including how the caller identifies a transaction. Never infer a fill from a receipt.

## Contract

- Preserve market precision, integer scaling and the distinction between account, API key and client order indexes. Check the market grid before I/O; do not silently round inputs.
- Follow file headers, explicit declarations, time suffixes and enum comments in [handoff.md](../handoff.md). Route JSON through [codec](../internal/codec/). Check [API notes](API-NOTES.md) for wire details.

## Hot path

- Preserve zero allocations on the existing hot paths; `make bench` checks them.
- Do not add reflection or allocations; measure before and after under identical conditions.
