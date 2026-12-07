# A refund that lands mid request

x402 batch settlement, verify-to-commit race. Reported privately, fixed in [#4571](https://github.com/x402-foundation/x402/pull/4571) (credited, co-author).

## The gap
`/verify` checks that a voucher's `maxClaimableAmount` fits within the channel balance, but the voucher charge is committed later, and the commit did not re-check that balance. A cooperative refund, or an onchain resync, that lowered the balance between verify and commit was not reflected, so a slow paid request could commit a charge against a balance a concurrent refund had already reduced.

## The trigger
The admission lock TTL is `maxTimeoutSeconds`, clamped between 5 s and 10 min. If a handler runs past that TTL:

1. Request R1 is verified and holds the lock; its handler keeps running past the TTL.
2. The payer sends a refund voucher for everything except 1 unit. The lock has expired, so the refund is admitted; the server signs it and the facilitator executes claim + `refundWithSignature`. The row now has `balance = charged + 1`.
3. R1's handler finishes; `handleBeforeSettle` then `commitVoucherCharge` commits `charged + price` without comparing it against the balance the refund just lowered. R1 is served.
4. The row now has `chargedCumulativeAmount > balance`. Every claim batch that includes it reverts with `ClaimExceedsBalance`.

A second effect: once one channel in a claim batch is unclaimable, the whole batch reverts, stalling the other honest channels in it.

## The fix
Voucher commits across the TypeScript, Go and Python SDKs re-check channel balance inside the commit CAS and reject with `invalid_batch_settlement_evm_cumulative_exceeds_balance`, ignoring a verify snapshot older than a later refund or onchain resync. A failing claim batch is bisected so one unclaimable channel no longer blocks the others, its row is resynced from the `extra.channelState` the facilitator now returns, and later claims are capped at the stored balance.

## Reproduction
TypeScript, Hardhat fork of Base Sepolia, `maxTimeoutSeconds = 10`, an 11 s handler. After the refund the channel is onchain at balance 30001 and totalClaimed 30000; claim runs 1 and 2 revert with `ClaimExceedsBalance`, while claiming the honest channel on its own succeeds. Re-run against the fix (ce030a8): the late settle is rejected with `invalid_batch_settlement_evm_cumulative_exceeds_balance`, and the other channel in the batch is claimed in the same run.
