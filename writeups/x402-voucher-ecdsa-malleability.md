# A voucher the verifier accepts and the contract cannot: ECDSA malleability across the x402 batch-settlement SDKs

*x402 [GHSA-5cgh-j82v-jvrj](https://github.com/x402-foundation/x402/security/advisories/GHSA-5cgh-j82v-jvrj) (Moderate, CWE-347), fixed in [#4316](https://github.com/x402-foundation/x402/pull/4316). Reported privately.*

The short version: the batch-settlement voucher verifiers in the TypeScript, Go and Python SDKs accepted voucher signatures in forms the on-chain `x402BatchSettlement` contract cannot recover, namely high-s or `v = 0/1`. A payer could send such a voucher, get `isValid: true` from the server and the facilitator, receive the paid resource, and leave the receiver with a stored voucher whose on-chain claim reverts. One such voucher also bricked the receiver's entire claim batch.

## Background

Batch settlement lets a payer pay a receiver off-chain by signing vouchers over an EIP-712 `Voucher { channelId, maxClaimableAmount }`, and lets the receiver collect the accumulated amount on-chain later. Two places check the voucher signature. The server and the facilitator verify it off-chain before serving the resource and storing it as the channel's latest voucher. The `x402BatchSettlement` contract recovers it on-chain when the receiver calls `claim`. For the scheme to be sound, every signature the off-chain side accepts has to be one the contract can also recover. If it is not, the receiver is told a voucher is good, serves against it, and then cannot collect.

## Two recover paths that have to agree

On-chain, the contract recovers with OpenZeppelin 5.5.0 ECDSA: `recoverCalldata` on the `payerAuthorizer` path, and `SignatureChecker` for an EOA payer when `payerAuthorizer` is zero. Both enforce the canonical form: they reject `s > n/2` with `ECDSAInvalidSignatureS`, and `v` outside `{27, 28}` with `ECDSAInvalidSignature`. That low-s rule is EIP-2, and it is there precisely to remove ECDSA's built-in malleability.

Off-chain, the three SDKs recovered with their general-purpose libraries (viem in TypeScript, and the Go and Python equivalents), which accept both forms. secp256k1 makes `(r, s)` and `(r, n - s)` equally valid signatures of the same message, and the recovery id can be written `0/1` or `27/28`. A library that normalizes these for convenience will happily recover a high-s or `v = 0/1` signature back to the correct signer. So the off-chain accept-set was strictly larger than the contract's, and the payer chooses which form to send.

## Turning the gap into free service

The attack is a one-line transform on an otherwise valid signature: replace `s` with `n - s` and flip `v`, or just write `v` as `0/1`. The result still recovers to the payer off-chain, so the server and facilitator return `isValid: true`, the resource is served, and the server stores that signature as the channel's latest voucher. Then `claim` / `claimWithSignature` with it reverts on-chain (`ECDSAInvalidSignatureS` or `ECDSAInvalidSignature`). After the channel's `withdrawDelay` (at least 15 minutes) the payer can `initiateWithdraw` and `finalizeWithdraw` and take the escrow back. The service was free.

It is worse at the batch level. `ChannelManager.claimFromChannels` throws on the first failed claim, so a single poisoned voucher reverts the whole batch and no other channel in it is claimed either. That hands every payer of that receiver the same withdraw window on escrow that should have been collected.

## Showing it

I compiled `x402BatchSettlement.sol` from the repo (solc 0.8.28, optimizer 200, cancun, OpenZeppelin pinned) and ran `claim()` in an in-memory EVM against vouchers signed by the TypeScript client's `signVoucher`:

- the canonical signature: `claim` succeeds,
- high-s (`s' = n - s`, `v` flipped): reverts `ECDSAInvalidSignatureS`,
- `v = 0/1`: reverts `ECDSAInvalidSignature`.

For those same three signatures, the facilitator's `verifyVoucher` (TypeScript), `VerifyBatchedVoucherTypedData` and the EOA clearance (Go), and `verify_batch_settlement_voucher_typed_data` (Python) all returned valid. The regression tests (`voucherSignatureForm.test.ts` and its Go and Python counterparts) fail on `main` and pass with the fix.

## The fix

Require the contract-recoverable form wherever the ECDSA path applies: 65 bytes, `s <= n/2`, `v` in `{27, 28}`, in all three SDKs. ERC-1271 (smart-wallet) payers are unaffected, because there the contract routes to `isValidSignature` instead of `ecrecover`. The patch shipped with tests and changelog fragments for TypeScript, Go and Python.

The telling part is that the same malleability class had already been fixed for the EIP-3009 path (#2454, #2728, #3912, #3964). The vouchers were simply a sibling path the earlier sweep had not reached.

## What I take from it

* **An off-chain check that stands in for an on-chain one has to match its accept-set exactly, not approximately.** "Recovers to the right signer" was not the contract's test; "recovers to the right signer in the canonical form" was, and the gap between the two is the whole bug.
* **ECDSA is malleable by construction.** Any verifier that is not the EVM precompile has to re-impose low-s and `v` in `{27, 28}`, or it drifts from what `ecrecover`, and OpenZeppelin on top of it, will accept.
* **A fixed bug class is a search query.** Once low-s was enforced for EIP-3009, the real question was which other signature path still skipped it. The vouchers were one grep away.
