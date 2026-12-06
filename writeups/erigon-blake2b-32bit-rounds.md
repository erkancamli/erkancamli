# Zero rounds on a 32-bit node: a truncated round count in Erigon's BLAKE2F

*erigontech/erigon [#27345](https://github.com/erigontech/erigon/pull/27345), merged December 2026.*

The short version: Erigon's pure-Go BLAKE2b compression function counted its rounds with `for i := 0; i < int(rounds); i++`. `rounds` is a `uint64`, and `int` is 32 bits on a 32-bit build. A round count of `2^31` or more turns negative when cast to `int`, so the loop runs zero times and the function returns the input state unchanged. On every non-amd64 target this function is the only implementation of the BLAKE2 `F` compression, which is the EVM's `BLAKE2F` precompile, so a 32-bit node computes a different precompile result than a 64-bit one for a round count in `[2^31, 2^32)`. The fix counts with a `uint64`.

## Background: one F for the slow path, one for the fast

The `BLAKE2F` precompile (address `0x09`, [EIP-152](https://eips.ethereum.org/EIPS/eip-152)) exposes the raw BLAKE2b compression function `F` to the EVM. Its input carries a round count in the first four bytes, read as a big-endian `uint32`, and the precompile charges one gas per round.

Erigon has two implementations of `F`. On `amd64` it calls hand-written assembly. On everything else, `blake2b_ref.go` routes both `f` and `fLong` to the pure-Go `fGeneric`, so on a 32-bit target `fGeneric` *is* the precompile. The round loop looked like this:

```go
func fGeneric(h *[8]uint64, m *[16]uint64, c0, c1 uint64, flag uint64, rounds uint64) {
    // ...
    for i := 0; i < int(rounds); i++ {
        // one BLAKE2b round
    }
}
```

`rounds` arrives as a `uint64`, carrying the full `uint32` the precompile parsed. The loop counter is an `int`, and the bound is `int(rounds)`.

## Where the two builds part

In Go, `int` is 64 bits on a 64-bit platform and 32 bits on a 32-bit one. The conversion `int(rounds)` is only lossless on the first.

Take `rounds = 2^31 = 2147483648`. On a 64-bit node, `int(rounds)` is `2147483648`, and the loop runs that many rounds. On a 32-bit node, `2147483648` is one past the largest `int32`, so `int(rounds)` is `-2147483648`, and `0 < -2147483648` is false on the first check. The loop body never runs. `fGeneric` returns the state it was handed, as if the compression had been asked for zero rounds.

Every round count in `[2^31, 2^32)` lands in this gap: negative as an `int32`, so zero iterations on a 32-bit build, and the real count on a 64-bit build. The two produce different 64-byte outputs for the same `BLAKE2F` input. That is a consensus split between a 32-bit node and a 64-bit node, not a crash and not a client-library detail.

## Showing it, not arguing it

The regression test compares `fGeneric` against `F` (the assembly path on `amd64`) across a spread of round counts, so the pure-Go result has to match the reference for each one:

```go
func TestFGenericMatchesF(t *testing.T) {
    v := testVectorsF[0]
    for _, rounds := range []uint32{0, 1, 9, 10, 11, 12, 64} {
        // F(...) vs fGeneric(..., uint64(rounds)), must be equal
    }
}
```

The truncation itself only appears once `int` is 32 bits, so the proof is a build, not a unit assertion that fails in CI on a 64-bit runner. Building the package for `GOARCH=386` and calling `fGeneric` with `rounds = 2^31` returned the zero-round state before the change and the correct state after it. The package also builds for `386` and `arm` and passes under `-race` on `amd64`.

## The fix

Count with the type the value already has:

```go
for i := range rounds {
    // one BLAKE2b round
}
```

`rounds` is a `uint64`, so ranging over it keeps the counter a `uint64` and never narrows the bound to `int`. The numeric sequence is identical on every platform. This mirrors the same fix upstream in go-ethereum ([#36269](https://github.com/ethereum/go-ethereum/pull/36269)).

## Scoping it honestly

A round count of `2^31` costs about `2.1e9` gas, because the precompile charges one gas per round. No metered mainnet block can pay for it, so this is not a live mainnet consensus break today. It is reachable in three places that matter:

* `eth_call` and the `debug_*` tracers, where the caller can raise the gas cap well past a block;
* any chain that runs this code with a high enough block gas limit;
* the plain correctness gap between a 32-bit build and a 64-bit build of the same client, which is exactly the kind of difference a fuzzer or a differential test across architectures is meant to catch.

The cost of the bug is one `int` conversion in a loop header. The cost of the fix is removing it.

## What I take from it

* **`int` is a platform type, and a cast through it is a silent narrowing.** A `uint64` that means a count should be looped as a `uint64`. The moment the bound becomes `int(rounds)`, the function behaves differently on a 32-bit build, and nothing in the code says so.
* **Two implementations of one function are two chances to disagree.** The assembly path and the pure-Go path have to produce the same bytes for the same input. The test that pins them together is what turns "looks right" into "is right" on the builds that only have the slow path.
* **A consensus-relevant fix can still be one line.** The reachability discussion is longer than the diff. Saying plainly where it does and does not bite is what let a collaborator approve and merge it quickly.
