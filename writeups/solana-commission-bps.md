# One commission, three answers: SIMD-0291 basis points across Solana's JavaScript SDKs

*solana-foundation/solana-web3.js [#4073](https://github.com/solana-foundation/solana-web3.js/pull/4073) and [#4074](https://github.com/solana-foundation/solana-web3.js/pull/4074), merged December 2026; anza-xyz/kit [#2186](https://github.com/anza-xyz/kit/pull/2186), merged November 2026.*

The short version: SIMD-0291 lets a Solana validator set its vote commission in basis points instead of whole percent. Agave reports the new value as `commissionBps` and keeps the old 8-bit `commission` percent next to it, derived by rounding up. Following that one number through the JavaScript stack turned up three separate gaps: Kit turned `commissionBps` into a `bigint` and left it out of the types, web3.js dropped it from block and transaction rewards entirely, and web3.js derived the legacy percent by rounding down, so it disagreed with Agave, and with web3.js's own `getVoteAccounts`, by one percent. All three are fixed and merged.

## Background: what changed in SIMD-0291

Before SIMD-0291 a vote account's commission was a `u8` percent. The new V4 vote state stores `inflation_rewards_commission_bps` and `block_revenue_commission_bps` as `u16` basis points, so 550 means 5.5%. For compatibility Agave still exposes a percent, computed as:

```rust
bps.div_ceil(100).min(255)
```

That is "round up to the next whole percent, then clamp to a `u8`", and it is what `getVoteAccounts` and `jsonParsed` vote accounts report. Rewards in `getBlock` and `getTransaction` gained an optional `commissionBps` field with the precise value.

Once validators can set values that are not multiples of 100, every place that converts between the two forms, or forgets one of them, becomes visible.

## Gap 1: Kit made it a `bigint` and hid it from the types

Kit's RPC layer upcasts integers to `bigint` unless their path is on a numeric allowlist. `commission` (a `u8`) was on it; `commissionBps` (a `u16`) was not. So the two fields describing the same commission came back with different runtime types, and `reward.commissionBps === 550` was `false` because the value was `550n`. Neither `commissionBps` nor Agave's newer `blockRewardAmount` was declared on the reward response types, so TypeScript users could not read them without a cast.

[kit#2186](https://github.com/anza-xyz/kit/pull/2186) kept `commissionBps` a `number` and declared it on the reward response types. That was the first of the three to merge.

## Gap 2: web3.js dropped it on the way out

web3.js 3.x sits on top of Kit and rebuilds each reward field by field in `mapBlockRewards`:

```ts
return rewards?.map(reward => ({
  commission: reward.commission,
  lamports: coerceNumericToBigInt(reward.lamports, 'lamports'),
  // postBalance, pubkey, rewardType
}));
```

`commissionBps` was neither in the input type nor copied, so it disappeared from `getBlock`, `getTransaction` and their parsed variants. web3.js 1.98.4 had passed it through, so for anyone reading validator commissions this was a regression, and the only value left was the lossy 8-bit percent.

The fix adds the field to the raw and public reward types and copies it through as a `number`. In review the maintainer suggested a shorter form that keeps an explicit `null` and converts everything else:

```ts
commissionBps:
  reward.commissionBps == null
    ? reward.commissionBps
    : Number(reward.commissionBps),
```

As the reviewer expected, that needed test changes. A reward without the field now comes back with `commissionBps: undefined` rather than no key, so two existing deep-equality tests on rewards (one in the response adapters, one in block subscriptions) had to include it. I updated both and said so in the PR rather than leaving the reviewer to discover it.

## Gap 3: web3.js rounded the other way

Decoding V4 vote account data, web3.js derived the legacy percent like this:

```ts
function commissionPercentFromBps(commissionBps: number): number {
  return Math.min(Math.floor(commissionBps / 100), 0xff);
}
```

`floor` where Agave uses `div_ceil`. For any value that is not a multiple of 100 they differ by one: a 550 bps account showed `commission: 6` from `getVoteAccounts` and from `jsonParsed` account data, but `VoteAccount.fromAccountData` returned `5`. Inside web3.js itself, two APIs reported different commissions for the same validator, and the decoder's value understated it. The existing test even pinned the wrong answer: it expected 12 for 1234 bps, where Agave reports 13.

The fix is the one-word change to `Math.ceil`. The tests carry the argument:

```ts
const cases: Array<[bps: number, percent: number]> = [
  [1, 1],
  [99, 1],
  [100, 1],
  [101, 2],
  [550, 6],
  [25_401, 255],
  [65_535, 255],
];
```

Each case pins either the ceiling (`1`, `99`, `101`, `550`, `25_401`, where `floor` would be one lower) or the clamp (`65_535`), and `100` shows that exact multiples are unchanged.

## Scoping it honestly

None of these move funds or affect consensus. They affect what explorers, staking dashboards and delegation tools show about a validator's commission, which is exactly the number people compare when choosing where to stake. A tool that showed 5% for a validator charging 5.5% was understating the fee; a tool on web3.js 3.x that wanted the precise value could not get it at all.

All three were filed as issues first, with reproductions that ran without a network: a mock transport feeding Agave's wire format through Kit, mock JSON-RPC responses through web3.js's `Connection`, and a V4 vote account encoded with the library's own codec. The web3.js maintainer approved both PRs once the review notes were in and merged them the same afternoon.

## What I take from it

* **Follow one value end to end.** Each layer looked fine on its own. Only tracing `commissionBps` from Agave's `Reward` struct to the object a web3.js caller receives showed that it was retyped in one place, dropped in another and derived wrongly in a third.
* **A compatibility value needs the same formula everywhere.** The 8-bit percent exists only for old consumers, so it is worth exactly as much as its agreement with the node that defines it. `floor` against `div_ceil` is a one-percent bug that only appears once values stop being multiples of 100.
* **Field-by-field mappers forget new fields.** Rebuilding an object explicitly is good for types and bad for forward compatibility; every new field on the wire needs a matching line, or it silently vanishes.
* **When a suggestion changes behavior, say what it changed.** Taking the reviewer's shorter form was right, and naming the two existing tests it moved kept the review short.
