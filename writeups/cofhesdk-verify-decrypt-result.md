# True off chain, reverted on chain: signature encodings in CoFHE's verifyDecryptResult

*FhenixProtocol/cofhesdk [#464](https://github.com/FhenixProtocol/cofhesdk/pull/464), merged October 2026.*

The short version: the CoFHE SDK has a helper, `verifyDecryptResult`, that tells an app whether a decrypt result from an untrusted source carries a valid signature. Its docs say `true` means the chain's verifier accepts the signature. It did not quite mean that. The on-chain TaskManager recovers the signer with OpenZeppelin's `ECDSA.tryRecover`, which accepts only one encoding of a signature; the SDK recovered with viem's `recoverAddress`, which accepts three. The same genuine signature re-encoded as `v = 0/1` or with a high `s` returned `true` from the SDK and reverted with `InvalidSignature()` on chain. The fix runs the TaskManager's encoding checks before recovery.

## Background: two verifiers for one result

Fhenix's CoFHE keeps values encrypted on chain. When a contract's ciphertext needs to become a plaintext, the threshold network decrypts it and signs the pair `(ctHash, plaintext)`. That signed result can then be published to the TaskManager, which checks the signature against its configured `decryptResultSigner` before anything trusts the plaintext.

The SDK exposes the same check off chain:

```ts
const ok = await client.verifyDecryptResult(ctHash, plaintext, signature);
```

It exists for results that did not come from your own `decryptForTx` call: one relayed by a backend, read from a cache, or handed over by another client. An app is expected to call it before relaying or publishing such a result, and the docs promise that `true` means the chain's verifier considers the signature a valid attestation.

So there are two verifiers for one result, and the SDK's whole value is that it agrees with the chain.

## Where they disagreed

On chain, `TaskManager._verifyDecryptResult` calls `ECDSA.tryRecover(messageHash, signature)`. OpenZeppelin's recover is deliberately strict. It accepts only:

- exactly 65 bytes, `r || s || v`
- `v` of 27 or 28
- `s` in the lower half of the curve order, `s <= n / 2`

Anything else is treated as an invalid signature, even if it mathematically recovers the right address. That is OpenZeppelin's protection against signature malleability: for every valid ECDSA signature `(r, s, v)` there is a second valid one, `(r, n - s, v')`, and refusing the high `s` form makes the signature unique.

Off chain, `verifyDecryptResult.ts` recovered with viem's `recoverAddress`. viem is lenient on purpose: it normalizes `v` of 0 or 1 to 27 or 28, and it recovers high `s` signatures as they are. Both are the right defaults for a general purpose library. They are the wrong defaults for a function whose contract is "agrees with OpenZeppelin".

So one genuine signature, re-encoded either way:

| encoding | SDK `verifyDecryptResult` | TaskManager `verifyDecryptResult` |
|---|---|---|
| canonical (`v` 27/28, low `s`) | `true` | accepted |
| `v` of 0 or 1 | `true` | reverts `InvalidSignature()` |
| high `s` | `true` | reverts `InvalidSignature()` |

The two non-canonical forms are not exotic. Anyone holding a genuine result can compute the high `s` twin in one subtraction, and any code that serializes the recovery id as a y-parity bit produces the `v = 0/1` form without trying.

## Showing it, not arguing it

The SDK tests build both forms from the configured signer's own signature, so they are genuine signatures over the right message, only differently encoded:

```ts
it('rejects the signer signature with a high s value', async () => {
  const signature = await signDecryptResult(CT_HASH, CLEARTEXT);
  const s = hexToBigInt(slice(signature, 32, 64));
  const v = hexToNumber(slice(signature, 64));
  const highS = concat([
    slice(signature, 0, 32),
    numberToHex(SECP256K1_N - s, { size: 32 }),
    numberToHex(v === 27 ? 28 : 27, { size: 1 }),
  ]);

  expect(await verifyDecryptResult(CT_HASH, CLEARTEXT, highS, fakeClient(signer.address))).to.equal(false);
});
```

The `v = 0/1` case does the same with `v - 27`. Both failed on master with `expected true to equal false`.

A unit test only shows what the SDK does, though. The claim was about the chain, so I checked the other side too: I compiled `TaskManager` from cofhe-contracts and the repository's `MockTaskManager`, deployed both on an in-process Hardhat network with a signer set, and called `verifyDecryptResult` and `verifyDecryptResultSafe` with the three encodings of one signature. Both contracts accepted the canonical form and rejected the other two. On the same bytes the SDK returned `true, true, true` before the change and `true, false, false` after it.

## The fix

The SDK now applies the TaskManager's rules before it recovers anything:

```ts
// Upper bound for s in OpenZeppelin's ECDSA.tryRecover (secp256k1 order / 2).
const SECP256K1_HALF_N = 0x7fffffffffffffffffffffffffffffff5d576e7357a4501ddfe92f46681b20a0n;

const isAcceptedByTaskManager = (signature: Hex) => {
  if (!/^0x[0-9a-fA-F]{130}$/.test(signature)) return false;
  const s = BigInt(`0x${signature.slice(66, 130)}`);
  const v = parseInt(signature.slice(130), 16);
  return (v === 27 || v === 28) && s <= SECP256K1_HALF_N;
};
```

Malformed input still returns `false` rather than throwing, which keeps the function's existing fail-closed behavior. The JSDoc and the docs page now state the rule, so the next reader of "the signature must be exactly as returned by `decryptForTx`" knows why. Review asked for one change, the changeset wording, and the PR was merged.

## Scoping it honestly

This never allowed a forged plaintext. Every encoding still recovers the configured signer for the same `(ctHash, plaintext)`, so the only thing an attacker could do was turn a valid result into one that passes the SDK and then fails on chain. And results taken straight from `decryptForTx` were never affected, because the SDK already re-serializes the threshold network's signature with `v` of 27 or 28.

The impact is on the apps the function exists for: those that accept results from somewhere else, check them with the SDK, and then relay or publish them. For them, a passed check followed by a revert means a failed transaction, wasted gas, and a "verified" result that is not usable, triggered by anyone who can re-encode a signature.

## What I take from it

* **"Valid signature" depends on who is asking.** ECDSA has several encodings of one signature. A library that recovers all of them and a contract that recovers one of them are both correct, and they still disagree.
* **An off-chain check is only worth its agreement with the on-chain one.** When the docs say `true` means the chain accepts it, the off-chain check has to implement the chain's rules, not a library's defaults.
* **Test the claim on both sides.** The SDK test proves what the SDK returns; deploying the actual TaskManager and calling it with the same bytes is what proves the two disagreed.
* **The same bug travels.** I had found this class before in x402's batch-settlement verifiers, written up in [A voucher the verifier accepts and the contract cannot](x402-voucher-ecdsa-malleability.md). Wherever an SDK pre-checks an ECDSA signature for an OpenZeppelin contract, the encoding rules are worth checking first.
