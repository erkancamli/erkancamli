# Masked, not rejected: 2^256 packed as zero in go-ethereum's ABI encoder

*ethereum/go-ethereum [#35972](https://github.com/ethereum/go-ethereum/pull/35972), merged November 2026.*

The short version: go-ethereum's `accounts/abi` package packs a `*big.Int` for a `uint` parameter by masking it to 256 bits. Negative values were already rejected by an earlier fix, but a value of `2^256` or more was not: it was silently reduced modulo `2^256` and packed as a different number, with no error. A Go program that computed an amount with `big.Int` arithmetic and passed it to a binding like `transfer(to, amount)` could send `0` instead of failing. The fix is one comparison that matches the existing negative-value check.

## Background: where the value goes

`accounts/abi` is the encoder behind `abigen` bindings and anything else in Go that calls `abi.Pack` or `abi.Arguments.Pack`. For an unsigned integer parameter, `packElement` hands the value to `packNum`, which writes it as a 32-byte word through `math.U256Bytes`. That helper is built for EVM arithmetic, where wrapping is the point: it masks its argument to the low 256 bits.

A `*big.Int` has no upper bound. So before the value reaches `packNum`, `packElement` is the only place that can say "this does not fit". It already did that for one direction:

```go
case UintTy:
    // make sure to not pack a negative value into a uint type.
    if reflectValue.Kind() == reflect.Pointer {
        val := new(big.Int).Set(reflectValue.Interface().(*big.Int))
        if val.Sign() == -1 {
            return nil, errInvalidSign
        }
    }
    return packNum(reflectValue), nil
```

That negative check came from an earlier fix (#31790), made because negative values were being packed as their two's complement, which is a different and much larger number. The same reasoning applies at the other end of the range, and that end had no check.

## Showing it, not arguing it

```go
uint256Ty, _ := abi.NewType("uint256", "", nil)
out, err := abi.Arguments{{Type: uint256Ty}}.Pack(new(big.Int).Lsh(big.NewInt(1), 256))
// out = 0x0000...0000, err = nil
```

`2^256` is one more than the largest `uint256`. It comes back as the all-zero word, with `err == nil`. Any larger value comes back as itself modulo `2^256`. Nothing in the result tells the caller that the value they asked for is not the value that was encoded.

The regression test sits next to the existing negative-value case in `TestMethodPack`, which keeps the two halves of the range check together:

```go
// test that we can't pack a value that does not fit in 256 bits for a uint
// parameter, instead of silently truncating it
if _, err := abi.Pack("send", new(big.Int).Lsh(big.NewInt(1), 256)); err == nil {
    t.Fatal("expected error when trying to pack big.Int larger than 256 bits into uint256 value")
}
```

It fails on the old code (the value packs as zero) and passes with the fix.

## The fix

```go
if val.BitLen() > 256 {
    return nil, errOutOfRange
}
```

with a new error, `abi: value larger than 256 bits cannot be packed into uint parameter`, alongside `errInvalidSign`. Values that fit are encoded exactly as before.

## Why 256 bits and not the declared size

The obvious stronger version would check the declared width, so that `uint24` rejects anything above `2^24 - 1`. The PR deliberately did not do that, and said why: `Unpack` currently accepts any 256-bit word for those smaller types, and the package's `FuzzABI` target requires that whatever `Unpack` accepts can be packed again. Tightening `uintN` on the packing side alone would break that round trip; it needs a matching decoder change, which is a larger and separate decision. The 256-bit bound has no such conflict, because nothing wider than a word can be decoded in the first place. Signed types were left unchanged.

Keeping the change that narrow is what made it easy to accept. `go test ./accounts/abi/...`, `FuzzABI` for a minute and the repository's lint step all passed, and the reviewer from the go-ethereum team approved it with a one-word "SGTM" and merged it.

## Scoping it honestly

This is a client-library bug, not a node or consensus bug: it changes what a Go program encodes, not how go-ethereum validates blocks or transactions. Its impact depends on the caller. Most code never builds a `big.Int` above `2^256`. But code that does, through an unchecked multiplication, a unit conversion, or a value taken from outside, would have sent a different amount in a signed transaction rather than getting an error before signing. That is the kind of failure that is cheap to prevent in the encoder and expensive to discover on chain.

## What I take from it

* **A range check has two ends.** The lower bound was fixed because a negative number became a large one. The upper bound fails the same way, by wrapping, and deserved the same check.
* **Helpers built for wrapping arithmetic are not validators.** `math.U256Bytes` masking to 256 bits is correct for EVM math and wrong as the last step of input encoding.
* **Respect the invariants the tests already encode.** The fuzzer's pack/unpack round trip is why the check stops at 256 bits. Stating that in the PR answered the obvious "why not `uintN`?" before anyone asked.
* **Small, precedent-shaped changes merge.** The fix mirrors an existing check, adds one error and one test next to the old one, and touches nothing else.
