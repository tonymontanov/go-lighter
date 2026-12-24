---
name: verify
description: Verify a change to the Lighter SDK before reporting it done — pick a contract test for the changed behaviour, run it, check the observation and state what remains unverified. Use before saying works, fixed or done.
---

# Verify a change

Read [docs/testing.md](../../docs/testing.md). Run from the module root.

## Steps

1. State the expected observation and the failure it must catch. For a bug, reproduce the case before the fix.
2. Run a targeted contract check, for example:
   `go test -count=1 -v ./perpetuals -run '^TestCreateOrderWire$'`
   The order test verifies encoded submission and the receipt's hash, nonce, key index and transaction type. For outcome handling use the [tracker tests](../../tx-tracker_test.go).
3. Check the neighbouring case. Check deterministic [transaction vectors](../../internal/tx/vectors_test.go) after serialization changes.
4. `make check` covers formatting checks, vet and race tests. `make bench` preserves zero allocations on the existing hot paths. `make vectors` rewrites fixtures and `make smoke` reaches the live API: both require explicit authorization.
5. For a hot path use `-run '^$' -bench` and `-benchmem -count=3` before and after; compare median `ns/op`, `B/op` and `allocs/op`.
6. Check that the selected tests ran: test names, assertions, skipped cases and exit status. No matching tests is no evidence.

## Report

Result first, then commands run, what they established, and any unverified property with its reason. A fixture verifies the implemented contract for those inputs; it cannot prove live venue behaviour.
