# Write-ups

Longer looks at some of the bugs I have found and fixed, each one traced from the promise the code made to the test that broke it. The pattern is almost always the same: a doc, a spec, or a sibling implementation states an invariant, and the code quietly does not keep it.

## [Zero rounds on a 32-bit node: a truncated round count in Erigon's BLAKE2F](erigon-blake2b-32bit-rounds.md)

*erigontech/erigon [#27345](https://github.com/erigontech/erigon/pull/27345), merged.*

Erigon's pure-Go BLAKE2b compression counted its rounds with `for i := 0; i < int(rounds); i++`. `int` is 32 bits on a 32-bit build, so a round count of `2^31` or more turned negative and the loop ran zero rounds, returning the input unchanged. On every non-amd64 target this function is the EVM's `BLAKE2F` precompile, so a 32-bit node disagreed with a 64-bit one for a count in `[2^31, 2^32)`. Counting with a `uint64` closed it, matching go-ethereum's own fix.

## [A voucher the verifier accepts and the contract cannot: ECDSA malleability across the x402 batch-settlement SDKs](x402-voucher-ecdsa-malleability.md)

*x402 [GHSA-5cgh-j82v-jvrj](https://github.com/x402-foundation/x402/security/advisories/GHSA-5cgh-j82v-jvrj) (Moderate, CWE-347), fixed in [#4316](https://github.com/x402-foundation/x402/pull/4316).*

The batch-settlement voucher verifiers in the TypeScript, Go and Python SDKs accepted signatures the on-chain contract cannot recover (high-s or `v = 0/1`), so a payer could be served and leave the receiver with a voucher whose claim reverts. One such voucher also bricked the whole claim batch. The fix requires the contract-recoverable canonical form (65 bytes, `s <= n/2`, `v` in `{27, 28}`) in all three SDKs.

## [True off chain, reverted on chain: signature encodings in CoFHE's verifyDecryptResult](cofhesdk-verify-decrypt-result.md)

*FhenixProtocol/cofhesdk [#464](https://github.com/FhenixProtocol/cofhesdk/pull/464), merged.*

The SDK's `verifyDecryptResult` promised that `true` means the chain's verifier accepts the signature, but it recovered with viem, which also accepts `v = 0/1` and high `s`, while the TaskManager uses OpenZeppelin's strict `ECDSA.tryRecover`. A genuine signature re-encoded either way passed the SDK and reverted on chain. The fix applies the TaskManager's encoding rules before recovery; I checked both sides by deploying the real TaskManager and calling it with the same bytes.

## [Masked, not rejected: 2^256 packed as zero in go-ethereum's ABI encoder](go-ethereum-abi-uint-overflow.md)

*ethereum/go-ethereum [#35972](https://github.com/ethereum/go-ethereum/pull/35972), merged.*

`accounts/abi` packed a `*big.Int` for a `uint` parameter by masking it to 256 bits. Negative values were already rejected, but `2^256` and above were silently reduced modulo `2^256`, so a binding call could encode `0` instead of failing. One `BitLen() > 256` check, mirroring the existing negative-value check, closed it; the PR explains why the bound is the 256-bit word and not the declared `uintN`.

## [One commission, three answers: SIMD-0291 basis points across Solana's JavaScript SDKs](solana-commission-bps.md)

*solana-foundation/solana-web3.js [#4073](https://github.com/solana-foundation/solana-web3.js/pull/4073) and [#4074](https://github.com/solana-foundation/solana-web3.js/pull/4074), anza-xyz/kit [#2186](https://github.com/anza-xyz/kit/pull/2186), all merged.*

Following a validator's basis-point commission from Agave to a web3.js caller turned up three gaps: Kit upcast `commissionBps` to a `bigint` and left it out of the types, web3.js dropped it from block and transaction rewards, and web3.js rounded the legacy percent down where Agave rounds up, so two of its own APIs disagreed by one percent.

## [Seeing a holding is not owning it: input selection in Canton's wallet SDK](canton-input-holdings-owner.md)

*canton-network/wallet [#2946](https://github.com/canton-network/wallet/pull/2946), merged.*

Canton's wallet SDK picked transfer inputs from every holding the sender was a stakeholder of. An instrument's admin co-signs all holdings of its instrument, so the V1 path could hand it another party's holding as an input, and the registry rejected the transfer. The V2 path already compared the owner; the fix adds the same one-line check to V1.

## [Skipped by the canonical chain, missing from the API: non-canonical headers in Lodestar's getBlockHeaders](lodestar-getblockheaders-skipped-slot.md)

*ChainSafe/lodestar [#10646](https://github.com/ChainSafe/lodestar/pull/10646), merged.*

`/eth/v1/beacon/headers` marks each header `canonical: true` or `false`, but it only returned a non-canonical block when the canonical chain had a block at the same slot. A one-slot reorg of a late block leaves exactly that slot empty, so the orphaned block, still in fork choice, never came back from either the `parent_root` or the `slot` query. The same path also returned the finalized block twice. The fix returns every fork choice block and treats a missing canonical block as "not canonical".

## [One opcode nobody checked: MISC-MEM decoding in Jolt's tracer and program image](jolt-misc-mem-fence-decode.md)

*a16z/jolt [#1902](https://github.com/a16z/jolt/pull/1902), merged.*

RISC-V's MISC-MEM opcode carries `FENCE`, `FENCE.I`, the cache-block instructions and reserved encodings, told apart by `funct3`. Both of Jolt's decoders mapped the whole opcode to `FENCE` without looking at it, so the tracer's `Result`-returning `decode` panicked on `fence.i` in debug builds and silently no-opped it in release, and the program image admitted reserved words as no-op rows. Every other opcode already rejected out-of-profile encodings; the fix makes this one match.

## [Two false claims, one accepted batch: a Fiat-Shamir contract gap in Jolt's batch openings](jolt-batch-opening-binding.md)

*a16z/jolt [#1864](https://github.com/a16z/jolt/issues/1864), resolved by [#1937](https://github.com/a16z/jolt/pull/1937).*

A batch-opening API documented that it binds the commitments to the transcript; the code bound only the claimed values. Through the public API alone I could fix the values, compute the Fiat-Shamir challenge, and then choose polynomials so the verifier accepted two false claims. It was not exploitable in the full zkVM, and I led with that; the maintainers kept the transcript and rewrote the contract so the precondition is now written down.

## [Verifying a signature is not the same as pinning it: RSA malleability in a binius64 circuit](binius64-rs256-signature-malleability.md)

*binius-zk/binius64 [#2483](https://github.com/binius-zk/binius64/pull/2483), merged.*

The RS256 circuit checked `signature^65537 mod modulus` but never that the signature was below the modulus. Modular exponentiation only pins the signature modulo the modulus, so every representative `s + k·N` that still fit the 256-byte field verified too: textbook RSA signature malleability, reproduced inside a proof. One constraint, mirroring RFC 8017's own precondition, closed it.

## [The bound check that overflowed at the top dimension: a shift bug in binius64's subspace indexing](binius64-subspace-index-shift-overflow.md)

*binius-zk/binius64 [#2482](https://github.com/binius-zk/binius64/pull/2482), merged.*

`BinarySubspace::get` guarded itself with `assert!(index < 1 << dim)`. At `dim == usize::BITS` the guard computed `1 << 64` and overflowed, so the method panicked on the one dimension where every index is trivially in range. A short-circuit before the shift fixed it, and the careful version was already next door in `element_at`.
