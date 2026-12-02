# Seeing a holding is not owning it: input selection in Canton's wallet SDK

*canton-network/wallet [#2946](https://github.com/canton-network/wallet/pull/2946), merged December 2026.*

The short version: when Canton's wallet SDK built a token transfer, it picked input holdings from everything the sender could see on the ledger. For most parties that is the same as what they own, but an instrument's admin co-signs every holding of its instrument, so it sees all of them. The V1 selection path filtered by instrument and lock state only, so a transfer by the admin could choose another party's holding as its input, and the registry then rejected the whole transaction. The newer V2 path already checked the owner; the fix adds the same check to V1.

## Background: visibility in Canton

Canton is a ledger where each party sees only the contracts it is a stakeholder of. A token holding names an `owner`, but other parties can be stakeholders too: the instrument's admin co-signs holdings, which is what lets the registry enforce its rules. So the active contract set a party can query is "everything I am a stakeholder of", and for an admin that includes every holding of the instrument, not just its own.

The wallet SDK's `CoreService.getInputHoldingsCids` turns a request like "send 25 of instrument X" into a list of input holdings. It lists the V1 holdings the sender is a stakeholder of and then narrows them down:

```ts
const unlockedSenderHoldings = senderHoldings.filter(
    (utxo) => !TokenStandardService.isHoldingLocked(utxo, now)
)
```

Instrument and lock state were checked. Ownership was not, because for an ordinary holder it never needed to be.

## When the admin is the sender

Take an instrument admin that owns a holding of 10 and, as admin, also sees another party's holding of 25. It asks to transfer 25. Both holdings pass the instrument and lock filters, and the selection prefers an exact amount match, so the 25 is picked: a holding the sender does not own.

The SDK does not move anything by itself; it builds the transaction, and the registry checks it. In the test token that check is `requireMatchExpected ("holding owner", holdingView.owner) sender`, and Amulet enforces the same thing through `ForOwner`. So the transfer is rejected. Nothing can be taken from the other party, but the admin's transfer fails for a reason that has nothing to do with its own balance, and the exact-match preference makes that the likely outcome rather than a rare one.

The same distinction had already come up once in the repository: #2478 hit the "sees but does not own" case in the portfolio view. The V2 selection path had the check too, through `isSameAccount`. Only the V1 path was left without it.

## Showing it, not arguing it

The test builds exactly that situation with the admin as the sender:

```ts
it('should only select holdings the sender owns', async () => {
    // The instrument admin observes every holding of its instrument
    const ownHolding = makeHolding('own', '10', instrumentAdmin, instrumentId, null, instrumentAdmin)
    const othersHolding = makeHolding('others', '25', instrumentAdmin, instrumentId, null, senderParty)
    // ...
    await expect(
        service.core.getInputHoldingsCids({ sender: instrumentAdmin, instrumentAdmin, instrumentId }),
    ).resolves.toEqual(['own'])
    await expect(
        service.core.getInputHoldingsCids({
            sender: instrumentAdmin, instrumentAdmin, instrumentId, amount: new Decimal(25),
        }),
    ).rejects.toThrow("Sender doesn't have sufficient funds")
})
```

Before the change, the transfer of 25 selected the other party's holding. After it, selection returns only the admin's own holding, and an amount the admin cannot cover fails with the normal insufficient-funds error instead of a transaction the registry will reject. One existing test needed a small fixture change: its holdings used the default owner `'dummy'`, which the new check correctly filters out, so they now name the sender as owner. The rest of the suite gives the same results as on `main`.

## The fix

```ts
// The ACS also holds holdings the sender only observes or co-signs
// (e.g. every holding of an instrument for its admin), and the
// registry rejects inputs the sender does not own.
const unlockedSenderHoldings = senderHoldings.filter(
    (utxo) =>
        utxo.interfaceViewValue.owner === sender &&
        !TokenStandardService.isHoldingLocked(utxo, now)
)
```

One condition, matching what the V2 path and the registry already require. A maintainer approved it with a short "Thanks!" and merged it.

## Scoping it honestly

This was never a way to spend someone else's tokens: Canton's authorization and the registry's owner check stop that, and they did. The bug was that the SDK could build a transaction that was certain to fail, and it did so for exactly one kind of sender, the instrument's admin. For an ordinary holder, what it sees and what it owns are the same set, so the path behaved correctly and the gap stayed invisible.

## What I take from it

* **"Visible to me" and "mine" are different predicates.** On a ledger with stakeholder-based visibility, a query for what a party can see is not a query for what it owns. Any code that spends from the first set has to filter to the second.
* **The special party is where the assumption breaks.** For almost every sender the two sets coincide. The admin, which co-signs everything, is the one case that exposes the missing check.
* **A sibling path is the best spec.** V2 already compared the owner. Bringing V1 in line was a one-line change with an obvious justification.
* **Match the validator you submit to.** The registry's own rule is "inputs must be owned by the sender". Checking the same rule before submitting turns a rejected transaction into a clear local error.
