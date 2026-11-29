# Verifying a signature is not the same as pinning it: RSA malleability in a binius64 circuit

*binius-zk/binius64 [#2483](https://github.com/binius-zk/binius64/pull/2483), merged September 2026.*

The short version: binius64's RS256 circuit proved that a signature raised to the public exponent matched the encoded message, but it never constrained the signature to be smaller than the modulus. Raising to a power only fixes a number modulo the modulus, so every representative `s + k·N` that still fit in the signature field satisfied the circuit just as well. One valid signature therefore had many accepting witnesses: textbook RSA signature malleability, reproduced inside a proof.

## Background: what the circuit proves

binius64 proves statements over a binary field. One of its gadgets, `crates/circuits/src/rs256.rs`, verifies a 2048-bit RSA PKCS#1 v1.5 signature with SHA-256, which is exactly the RS256 scheme behind JWTs. It takes the signature and the RSA modulus as 256-byte inputs and proves three things in sequence:

1. `EM = signature^65537 mod modulus` (RSAVP1, the modular exponentiation),
2. `EM` has the PKCS#1 v1.5 shape (`00 01` ‖ `FF…FF` ‖ `00` ‖ DigestInfo ‖ hash),
3. the embedded hash equals `SHA-256(message)`.

If the circuit is satisfied, anything built on top is meant to conclude that the signature on that message was known.

## The precondition the implementation dropped

RFC 8017 §5.2.2 (RSAVP1) is explicit: the signature representative `s` must lie in `[0, n)`, and a verifier that is handed `s >= n` must stop and output *"signature representative out of range."* Every conforming software verifier does this check before it exponentiates. It is not a formality, and the reason is in the arithmetic. Exponentiation is computed modulo `n`, so it cannot see any multiple of `n` added to the base:

```
(s + k·n)^e ≡ s^e   (mod n)   for every integer k
```

Because the RSA map is a bijection modulo `n`, the set of values that produce a given `EM` is exactly `{ s + k·n : k ≥ 0 }`. Every one of them yields the *identical* `EM`, so the PKCS#1 and hash checks that follow pass unchanged. The only thing standing between a verifier and the non-canonical representatives is the explicit bound `s < n`.

The circuit did the exponentiation and both structural checks, but it bounded the signature only by its 256-byte field, never by the modulus. So whenever a lifted representative such as `s + n` still fit in 256 bytes, it verified too. The modular exponentiation had quietly become the whole check, and it was blind to the lattice of alternates sitting on top of each real signature.

## Showing it, not arguing it

The convincing form of this is a test, not a paragraph. The regression test builds a real RSA signature, then constructs the malleated representative and feeds it through the circuit:

```rust
// Find a message whose signature leaves room to add the modulus within 256 bytes.
// ...
let mut lifted_bytes = (&signature + &n).to_bytes_be();
assert!(lifted_bytes.len() <= 256);
// ...
assert!(!accepted, "circuit accepted a signature representative not below the modulus");
```

Whether a particular signature leaves room for `s + n` inside 256 bytes depends on `s` and `n` (for a modulus close to `2^2048` only the smaller signatures do), which is why the test searches for a message that does. But the point is not that one specific lift always fits: it is that the circuit imposed no bound at all, so it accepted non-canonical representatives outright instead of the canonical form the spec requires. The existing tests that accept a genuine signature and reject a corrupted prefix or a wrong message keep passing; only the new malleability case changes from accept to reject.

## The fix

Enforce the RSAVP1 bound before trusting the exponentiation. The signature is zero-extended to the modulus width and constrained to be strictly below the modulus:

```rust
// RSAVP1 (RFC 8017, section 5.2.2) requires the signature representative to lie in
// `[0, modulus)`. The exponentiation below only fixes the signature modulo `modulus`, so
// without this check `signature + modulus` would verify too whenever it fits in 256 bytes.
let signature_wide =
    signature_bignum.pad_limbs_to(modulus_bignum.limbs.len(), builder.add_constant_64(0));
builder.assert_true(
    "signature_below_modulus",
    biguint_lt(builder, &signature_wide, &modulus_bignum),
);
```

`biguint_lt` is the crate's existing big-integer comparison gadget, so the fix is one constraint that mirrors the RFC's own precondition. It rejects every non-canonical representative and leaves every genuine signature untouched. The reviewer confirmed it as real signature malleability, said the regression test was convincing, and merged it.

## Scoping it honestly

Inside a proof system the consequence is signature non-uniqueness: the witness for "I know a valid RS256 signature for this message" is no longer unique or canonical, so anyone with one valid signature can derive other 256-byte strings that satisfy the circuit. Whether that is a security hole depends on what consumes the witness. Anything that treats a signature as a unique identifier (a nullifier, a dedup key, one-signature-one-action accounting, replay protection) can be bypassed with a malleated representative; a circuit that only asks "does a valid signature exist" is unaffected. Either way the gadget diverged from what a conforming RFC 8017 verifier accepts, which is reason enough to close it.

## What I take from it

* **A spec you implement is a checklist of preconditions.** RFC 8017 states `s < n` in the same breath as the exponentiation. Porting the scheme into a circuit means spending a constraint to keep that check, exactly as a software verifier spends a branch.
* **Reducing mod n is not a range check.** Any verifier that exponentiates inherits the full `s + k·n` lattice unless it separately bounds the base. The two steps look redundant and are not.
* **"A valid X exists" and "the X is unique" are different claims.** Scheme malleability silently turns the second into the first, and only the canonical-form constraint tells them apart.
* **Write the attack as a test.** A representative that passes the exponentiation and is rejected only after the fix is a far better argument than prose about modular arithmetic, and it stays in the suite as the regression.
