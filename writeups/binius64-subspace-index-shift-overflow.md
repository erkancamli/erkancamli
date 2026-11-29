# The bound check that overflowed at the top dimension: a shift bug in binius64's subspace indexing

*binius-zk/binius64 [#2482](https://github.com/binius-zk/binius64/pull/2482), merged September 2026.*

The short version: `BinarySubspace::get(index)` guarded itself with `assert!(index < 1 << dim)`. At the one dimension where every `usize` is trivially in range, `dim == usize::BITS`, the guard itself computed `1 << 64` and overflowed, so the method panicked on inputs it was supposed to accept. The fix short-circuits the bound before the shift is ever evaluated.

## Background

A `BinarySubspace` is the span of an ordered basis of a binary field under XOR. Its elements are enumerated in order: element `index` is the subset-XOR of the basis elements whose bit is set in `index`, so the subspace has `2^dim` elements for a basis of dimension `dim`. `get(index)` returns element `index`, and its documented domain is `0..2^dim`.

The access itself, `element_at`, is careful about the width:

```rust
basis
    .iter()
    .take(usize::BITS as usize)
    .enumerate()
    .map(|(i, &basis_i)| basis_i * BinaryField1b::from((index >> i) & 1 == 1))
    .sum()
```

It reads bit `i` with `index >> i` only for `i < usize::BITS`, so the per-bit shift is always in range. The body was fine.

## The bound check was the bug

The precondition check in front of it was not:

```rust
assert!(index < 1 << self.dim(), "precondition: index must be less than 2^dim");
```

`1 << self.dim()` is well defined only while `self.dim()` is strictly below the width of the type. On a 64-bit target, a subspace of dimension 64 (a `BinaryField128b` can easily hold one) makes `self.dim() == 64`, and `1usize << 64` is a shift overflow: a panic in debug, an unspecified result in release. So `get` blew up precisely at `dim == usize::BITS`, which is the one case where the bound it was trying to assert is *always* satisfied: every `usize` is less than `2^64`. The guard meant to protect the call was the only thing that could fail it.

## The fix

Decide the trivially-true case before touching the shift:

```rust
assert!(
    self.dim() >= usize::BITS as usize || index < 1 << self.dim(),
    "precondition: index must be less than 2^dim"
);
```

`||` short-circuits, so once `dim` reaches the width the second operand is never evaluated and `1 << dim` never runs. Below the width it behaves exactly as before. The sibling `iter()` documents the same boundary, so the two agree on what "the top dimension" means.

## What I take from it

* **A bound check has to be valid across the whole domain it guards, including the edge.** This one was correct for every dimension except the largest representable one, which is exactly where a reader stops checking.
* **`1 << n` is a trap at `n == width`.** The shift is undefined at the type's bit width, so any `1 << dim` where `dim` can reach `usize::BITS` needs the boundary handled first, by a short-circuit or a checked shift.
* **The careful version was already in the file.** `element_at` had solved the same width problem with `.take(usize::BITS)`; the assert just hadn't learned from it. Reading the neighbouring code is often where the fix is.
