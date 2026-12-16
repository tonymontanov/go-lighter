# Verifying changes to the Lighter SDK

## A local contract check

Run from the [module root](../go.mod). This [existing test](../perpetuals/contract_test.go) illustrates a specific contract. Select a test that actually exercises the change.

```sh
go test -count=1 -v ./perpetuals -run '^TestCreateOrderWire$'
```

The order test verifies encoded submission and the receipt's hash, nonce, key index and transaction type. For outcome handling use the [tracker tests](../tx-tracker_test.go).

Check deterministic [transaction vectors](../internal/tx/vectors_test.go) after serialization changes. `make check` covers formatting checks, vet and race tests. Use `make bench` to preserve zero allocations on the existing hot paths. `make vectors` rewrites fixtures and `make smoke` reaches the live API.

## When changing behavior

- For a bug fix, confirm that the original case fails for the expected reason before the fix and passes afterwards. Add a focused regression case if needed. Include a nearby case that should remain unchanged. For a new operation test both valid and invalid input.
- Check that the selected tests ran. Inspect test names, assertions, skipped cases and the exit status. A run reporting no matching tests provides no evidence.
- Check formatting with `gofmt -l` on changed Go files. Run `go vet ./...` from the module root. For concurrent code use `go test -race -count=1 ./perpetuals` when testing the example package, or substitute the package that owns the changed behavior. Inspect package tests for external dependencies first.
- For a hot path choose or add a benchmark for the changed operation. Use identical input, Go version, machine and settings. Select the benchmark by name with `-bench`, skip unrelated tests with `-run '^$'` and collect `-benchmem -count=3`. Compare median ns/op, B/op and allocs/op. Investigate increased allocations. Separate local processing costs from time spent waiting for a network response.
- Record the observed result and its limits. A fixture verifies the implemented contract for those inputs. It cannot prove the behavior of a live venue.
