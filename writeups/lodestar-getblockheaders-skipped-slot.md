# Skipped by the canonical chain, missing from the API: non-canonical headers in Lodestar's getBlockHeaders

*ChainSafe/lodestar [#10646](https://github.com/ChainSafe/lodestar/pull/10646), merged November 2026.*

The short version: Lodestar's `/eth/v1/beacon/headers` endpoint marks each returned header with `canonical: true` or `false`, so it is meant to return blocks that lost a fork as well as the ones that won. It decided the flag by looking up the canonical block at the same slot, and when the canonical chain had skipped that slot the lookup came back empty and the block was silently dropped. That empty slot is exactly what the most common reorg leaves behind, so the blocks the `canonical: false` entries exist for were the ones that went missing. The same path also returned the finalized block twice.

## Background: what the endpoint promises

The beacon API's `getBlockHeaders` takes an optional `slot` and an optional `parent_root` and returns matching headers, each with a `canonical` flag. Lodestar answers it from two places: the block archive for finalized blocks, and fork choice for everything newer. Fork choice keeps the unfinalized blocks it has imported, including the ones that lost a fork, so it can list the children of a parent root or all blocks at a slot. For each of those, Lodestar set `canonical` by asking fork choice which block the canonical chain has at that block's slot and comparing roots.

That comparison is where the assumption hid: it quietly required the canonical chain to *have* a block at that slot.

## The reorg that triggers it

The usual way a block ends up non-canonical is a one-slot reorg of a late block:

```
            ┌── A (slot N, arrives late)
   P ───────┤
            └── B (slot N+1, parent P)   ← canonical
```

The proposer of slot N publishes `A` late. The proposer of slot N+1 builds `B` directly on `P`, either because `A` arrived too late or because it chose to reorg the late block out. `B` wins, `A` is orphaned, and the canonical chain now goes `P → B` with **no block at slot N**.

Ask Lodestar about that fork:

- `/eth/v1/beacon/headers?parent_root=P`: fork choice correctly lists both children, `A` and `B`. For `A`, `getCanonicalBlockAtSlot(N)` returns `null`, and the code only pushed a header inside `if (canonical) { ... }`. So `A` was skipped and the response held only `B`.
- `/eth/v1/beacon/headers?slot=N`: the code returned `[]` as soon as there was no canonical block at `N`, before it ever looked at the fork choice blocks at that slot. `A` was there and was never seen.

`A` was in fork choice and in the hot database the whole time. The API just had no path that reached it, because both paths treated "the canonical chain skipped this slot" as "there is nothing at this slot".

## The second bug in the same function

With `parent_root`, Lodestar first reads the finalized child from the archive, then adds the children it finds in fork choice. But when a block is finalized and archived, fork choice keeps it as its anchor. So when the child of `parent_root` was the finalized block itself, it came back twice: once from the archive and once from fork choice. The fork choice copy also set the response's `finalized` meta to `false`, which is wrong for a response that contains only the finalized block.

There was also a smaller inconsistency: `execution_optimistic` was taken from the canonical block at the child's slot rather than from the child being returned. For an orphaned child that block may not exist at all.

## Showing it, not arguing it

Each case became a unit test in `getBlockHeaders.test.ts`, built from fork choice stubs that describe the exact situation:

```ts
it("parent root - child at a slot skipped by the canonical chain", async () => {
  // The child at slot 1 was reorged out by its sibling at slot 2, the canonical chain has no block at slot 1
  // ...
  when(modules.forkChoice.getCanonicalBlockAtSlot).calledWith(1).thenReturn(null);
  when(modules.forkChoice.getCanonicalBlockAtSlot).calledWith(2).thenReturn(canonicalSummary);
  // ...
  expect(blockHeaders.map((h) => [h.header.message.slot, h.canonical]).sort()).toEqual([
    [1, false],
    [2, true],
  ]);
});
```

The other two cover the `slot` query at a skipped slot with one non-canonical block (expect exactly that block, `canonical: false`) and the finalized child (expect it once, with `finalized: true`). All three failed on `unstable` before the change and passed after it, and the existing "skip slot" test, which expects an empty result when there really is nothing at the slot, kept passing with one added stub for the fork choice lookup it now reaches.

## The fix

For `parent_root`, every child that fork choice knows about is returned, and the flag is computed with optional chaining so that a missing canonical block simply means "not canonical":

```ts
// There is no canonical block at the slot of a child that was reorged out by a later sibling
const canonical = chain.forkChoice.getCanonicalBlockAtSlot(blockResult.block.message.slot);
result.push(
  toBeaconHeaderResponse(config, blockResult.block, canonical?.blockRoot === summary.blockRoot)
);
if (isOptimisticBlock(summary)) {
  executionOptimistic = true;
}
```

The fork choice entry whose root matches the finalized block already read from the archive is skipped, so the finalized block appears once. For `slot`, the canonical block is added if there is one, the fork choice blocks at that slot are added either way, and the empty response is returned only when both turned up nothing. A comment in the old code, `// TODO: What is this logic?`, sat right above that fork choice loop; it became a description of what the loop is for.

## Scoping it honestly

This is an API correctness bug, not a consensus bug: fork choice, block import and the chain itself were never affected. What was affected is anyone who uses the beacon API to see forks, such as block explorers, reorg monitors, or tooling that looks for late blocks. For them, the most common reorg was invisible on Lodestar, even though the endpoint already returned non-canonical blocks whenever the canonical chain happened to fill the same slot.

In review, a reviewer noted that the beacon API spec is not specific here and that clients behave differently. That is true (Lighthouse, for one, returns only the canonical block), and it shaped the framing of the change: it does not invent a new behavior, it makes Lodestar's existing one consistent. Lodestar already chose to return non-canonical blocks with `canonical: false`; whether a block showed up depended only on whether its slot was skipped, which has nothing to do with whether the block exists. The duplicate finalized header was wrong under any reading of the spec. The PR was approved and merged.

## What I take from it

* **A lookup that can return nothing is a filter.** `getCanonicalBlockAtSlot` was used to compute a boolean, but because the result guarded the push, a `null` silently removed the block instead of making the boolean false.
* **Test the reorg you actually see.** A skipped slot is not an edge case on mainnet; it is the shape a late block leaves behind. Building the test from that exact fork made the gap obvious.
* **Two sources of truth need a join rule.** The archive and fork choice overlap at exactly one block, the finalized anchor, and without an explicit rule for that block it was counted twice.
* **When the spec is open, argue from the code's own contract.** The strongest case was not "the spec requires this" but "this endpoint already does this, except when an unrelated slot happens to be empty".
