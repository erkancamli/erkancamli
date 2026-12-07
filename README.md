### ecamli

Onchain analyst and content strategist. Most of my code time goes into finding and fixing bugs in Web3 protocol repositories, each one with a failing test first.

**Security**

* [GHSA-5cgh-j82v-jvrj](https://github.com/x402-foundation/x402/security/advisories/GHSA-5cgh-j82v-jvrj) (x402, Moderate, credited reporter): the batch-settlement voucher verifiers in the TypeScript, Go and Python SDKs accepted high-s and v = 0/1 signatures that x402BatchSettlement cannot recover, so a payer could be served and leave the receiver with a voucher whose claim reverts. Reported privately with a fix and tests; fixed in [#4316](https://github.com/x402-foundation/x402/pull/4316) (co-author)

**Merged fixes**

* **x402-foundation/x402** (TypeScript, Python, Go)
  [#4225](https://github.com/x402-foundation/x402/pull/4225) skip fully charged channels in batch-settlement refunds ·
  [#4227](https://github.com/x402-foundation/x402/pull/4227) strip the internal Settlement-Overrides header when the handler fails ·
  [#4243](https://github.com/x402-foundation/x402/pull/4243) make Go SIWS messages without a statement match the TypeScript and Python clients ·
  [#4272](https://github.com/x402-foundation/x402/pull/4272) checksum the SIWE account address so cross-SDK sign-in verifies
* **ethereum/execution-specs** (Python)
  [#3760](https://github.com/ethereum/execution-specs/pull/3760) keep base fee change gas within the parent gas limit ·
  [#3951](https://github.com/ethereum/execution-specs/pull/3951) resolve `--state.fork BPO4` to the bpo4 module
* **erigontech/erigon** (Go)
  [#27220](https://github.com/erigontech/erigon/pull/27220) reject out-of-range *big.Int values when packing integers in the ABI encoder ·
  [#27221](https://github.com/erigontech/erigon/pull/27221) validate the integer width in ReadInteger before it derives the padding index ·
  [#27345](https://github.com/erigontech/erigon/pull/27345) count the fGeneric BLAKE2F rounds with a uint64 so 32-bit builds match the assembly path
* **ethereum/go-ethereum** (Go)
  [#35972](https://github.com/ethereum/go-ethereum/pull/35972) reject uint values wider than 256 bits when packing instead of silently masking them
* **foundry-rs/foundry** (Rust)
  [#17509](https://github.com/foundry-rs/foundry/pull/17509) forge fmt: drop the underscores left by zero trimming
* **ProjectOpenSea/seaport-js** (TypeScript)
  [#1057](https://github.com/ProjectOpenSea/seaport-js/pull/1057) pass fulfillOrder extraData to the zone instead of dropping it (landed in [#1058](https://github.com/ProjectOpenSea/seaport-js/pull/1058)) ·
  [#1063](https://github.com/ProjectOpenSea/seaport-js/pull/1063) drop expired orders from a batch fulfill instead of failing it ·
  [#1071](https://github.com/ProjectOpenSea/seaport-js/pull/1071) reject tips that cannot be scaled exactly to a partial fill
* **helius-labs/helius-sdk** (TypeScript)
  [#389](https://github.com/helius-labs/helius-sdk/pull/389) make ws.close() end the standard subscriptions ·
  [#397](https://github.com/helius-labs/helius-sdk/pull/397) type validity proofs and V2 tree accounts as the indexer sends them ·
  [#407](https://github.com/helius-labs/helius-sdk/pull/407) read the status once more before reporting a confirmation timeout
* **helius-labs/helius-rust-sdk** (Rust)
  [#247](https://github.com/helius-labs/helius-rust-sdk/pull/247) simulate and preflight smart transactions at the blockhash's commitment ·
  [#248](https://github.com/helius-labs/helius-rust-sdk/pull/248) treat an initialized stake account as fully withdrawable ·
  [#249](https://github.com/helius-labs/helius-rust-sdk/pull/249) decode validity proofs and V2 tree accounts as the indexer sends them ·
  [#250](https://github.com/helius-labs/helius-rust-sdk/pull/250) read the smart-transaction status when a resend is already processed
* **magicblock-labs/magicblock-validator** (Rust)
  [#1903](https://github.com/magicblock-labs/magicblock-validator/pull/1903) resolve addresses in simulateTransaction inner instructions ·
  [#1904](https://github.com/magicblock-labs/magicblock-validator/pull/1904) accept a config object as the second getBlocks parameter ·
  [#1837](https://github.com/magicblock-labs/magicblock-validator/pull/1837) omit empty inner instruction groups
* **tetherto/wdk-utils** (JavaScript)
  [#64](https://github.com/tetherto/wdk-utils/pull/64) accept regtest segwit v0 addresses and reject witness versions above 16 ·
  [#66](https://github.com/tetherto/wdk-utils/pull/66) use the lntbs prefix for signet invoices
* **canton-network/wallet** (TypeScript)
  [#2945](https://github.com/canton-network/wallet/pull/2945) keep the party hint when registering on additional synchronizers ·
  [#2946](https://github.com/canton-network/wallet/pull/2946) only select V1 input holdings the sender owns
* **StartaleGroup/scs-aa-sdk** (TypeScript)
  [#52](https://github.com/StartaleGroup/scs-aa-sdk/pull/52) ·
  [#58](https://github.com/StartaleGroup/scs-aa-sdk/pull/58) pass ERC-7579 module data on install and build deInitData per module type on uninstall
* **relayprotocol/relay-kit** (TypeScript)
  [#1143](https://github.com/relayprotocol/relay-kit/pull/1143) keep integer zeros in formatNumber ·
  [#1144](https://github.com/relayprotocol/relay-kit/pull/1144) stop signature step polling on failure or refund ·
  [#1145](https://github.com/relayprotocol/relay-kit/pull/1145) fail when a Tron broadcast is rejected ·
  [#1175](https://github.com/relayprotocol/relay-kit/pull/1175) mark the signature step item as failed when the check fails
* **nansen-ai/nansen-cli** (JavaScript)
  [#818](https://github.com/nansen-ai/nansen-cli/pull/818) keep the leading zero bytes of the to address in wallet send ·
  [#822](https://github.com/nansen-ai/nansen-cli/pull/822) rank Privy x402 payment options and skip methods it cannot sign
* **a16z/jolt** (Rust)
  [#1874](https://github.com/a16z/jolt/pull/1874) make the stack canary check match the linker layout ·
  [#1877](https://github.com/a16z/jolt/pull/1877) resolve ELF symbol names via the symtab's sh_link ·
  [#1902](https://github.com/a16z/jolt/pull/1902) reject MISC-MEM encodings that are not FENCE
* **binius-zk/binius64** (Rust)
  [#2482](https://github.com/binius-zk/binius64/pull/2482) make BinarySubspace::get work when the dimension reaches usize::BITS ·
  [#2483](https://github.com/binius-zk/binius64/pull/2483) reject an RS256 signature that is not below the modulus
* **logos-blockchain/logos-blockchain** (Rust)
  [#3781](https://github.com/logos-blockchain/logos-blockchain/pull/3781) reject channel configs with an unreachable threshold
* **FhenixProtocol/cofhesdk** (TypeScript)
  [#400](https://github.com/FhenixProtocol/cofhesdk/pull/400) ·
  [#401](https://github.com/FhenixProtocol/cofhesdk/pull/401) ·
  [#402](https://github.com/FhenixProtocol/cofhesdk/pull/402) ·
  [#403](https://github.com/FhenixProtocol/cofhesdk/pull/403) ·
  [#464](https://github.com/FhenixProtocol/cofhesdk/pull/464) ·
  [#482](https://github.com/FhenixProtocol/cofhesdk/pull/482) ·
  [#463](https://github.com/FhenixProtocol/cofhesdk/pull/463) mocks and SDK checks brought in line with the on-chain TaskManager and coprocessor
* **wevm/viem** (TypeScript)
  [#5239](https://github.com/wevm/viem/pull/5239) substitute ERC-1155 token ID as hex in getEnsAvatar metadata URIs ·
  [#5244](https://github.com/wevm/viem/pull/5244) guard consumed nonce 0 in the nonceManager stale-source check ·
  [#5367](https://github.com/wevm/viem/pull/5367) accept an EIP-7702 authorization yParity above 1 in parseTransaction (landed in [#5371](https://github.com/wevm/viem/pull/5371)) ·
  [#5508](https://github.com/wevm/viem/pull/5508) include present domain fields in the derived EIP-712 domain type ·
  [#5487](https://github.com/wevm/viem/pull/5487) order the ERC-7739 wrapped contents type like the TypedDataSign type (landed in [#5583](https://github.com/wevm/viem/pull/5583), viem 2.58.1)
* **wevm/ox** (TypeScript)
  [#574](https://github.com/wevm/ox/pull/574) keep the EIP-7702 initCode marker in UserOperation.toPacked (landed in [#593](https://github.com/wevm/ox/pull/593))
* **flop-labs/technocore-chat** (Python)
  [#892](https://github.com/flop-labs/technocore-chat/pull/892) send if_absent as a JSON boolean from the WebMCP write_note tool

* **getoptimum/optimum-gateway** (Go)
  [#245](https://github.com/getoptimum/optimum-gateway/pull/245) log auth_token lines through the final logger
* **ChainSafe/lodestar** (TypeScript)
  [#10646](https://github.com/ChainSafe/lodestar/pull/10646) return non-canonical headers at slots the canonical chain skipped ·
  [#10804](https://github.com/ChainSafe/lodestar/pull/10804) report the finalized block as finalized when read by root
* **ChainSafe/ssz** (TypeScript)
  [#574](https://github.com/ChainSafe/ssz/pull/574) reject invalid booleans when deserializing packed arrays from the tree
* **anza-xyz/kit** (TypeScript)
  [#2186](https://github.com/anza-xyz/kit/pull/2186) keep the reward commissionBps a number and add it to the response types
* **solana-foundation/solana-web3.js** (TypeScript)
  [#4073](https://github.com/solana-foundation/solana-web3.js/pull/4073) round V4 vote account commission basis points up ·
  [#4074](https://github.com/solana-foundation/solana-web3.js/pull/4074) keep SIMD-0291 commissionBps on block and transaction rewards
* **tetherto/wdk-wallet-evm-7702-gasless** (JavaScript)
  [#82](https://github.com/tetherto/wdk-wallet-evm-7702-gasless/pull/82) quote undelegated accounts from the read-only account

**Reported and fixed upstream**

* [ProjectOpenSea/opensea-sdk#2033](https://github.com/ProjectOpenSea/opensea-sdk/issues/2033) batchApproveAssets approved Multicall3 instead of the user when 2 or more approvals were needed
* [ProjectOpenSea/opensea-sdk#2035](https://github.com/ProjectOpenSea/opensea-sdk/issues/2035) bulkTransfer reverted on every call because its TransferHelper ABI did not match Seaport's
* [ProjectOpenSea/opensea-sdk#2038](https://github.com/ProjectOpenSea/opensea-sdk/issues/2038) the typed camelize no longer mapped template literal keys that the runtime still converted
* [genlayerlabs/genvm-executor](https://github.com/genlayerlabs/genvm-executor/issues?q=is%3Aissue+author%3Aerkancamli) six storage, calldata, EVM encoding and schema bugs, all fixed in the v0.4 line
* [base/base#5182](https://github.com/base/base/issues/5182) baseup swallowed errors raised inside `$(...)`, so a failed install exited with no message
* [tempoxyz/pympp#370](https://github.com/tempoxyz/pympp/issues/370) client re-encoded the challenge `opaque` instead of echoing it, so issuers that bind the raw string rejected the credential
* [getoptimum/optimum-gateway#158](https://github.com/getoptimum/optimum-gateway/issues/158) CL pubsub capped at 1 MiB, so larger blocks were dropped
* [getoptimum/optimum-gateway#186](https://github.com/getoptimum/optimum-gateway/issues/186) attestations from mump2p dropped once the CL subscribed to next-fork topics
* [a16z/jolt#1864](https://github.com/a16z/jolt/issues/1864) HomomorphicBatch drew its RLC challenge without binding the commitments
* [magicblock-labs/magicblock-engine#166](https://github.com/magicblock-labs/magicblock-engine/issues/166) transient account kept a stale prefix after resolving to a larger image
* [flop-labs/yellowpaper](https://github.com/flop-labs/yellowpaper/issues?q=is%3Aissue+author%3Aerkancamli) spec errata and ambiguities, several corrected in the paper
* [x402-foundation/x402#4571](https://github.com/x402-foundation/x402/pull/4571) a cooperative refund admitted after the admission lock expired lowered a channel balance while a slow request still committed its voucher charge, leaving the row charged above balance so every claim batch including it reverted (credited, co-author)

**Review findings that landed**

* [wevm/viem#5436](https://github.com/wevm/viem/pull/5436): ENSIP-11 EVM coin types still lost the leading zeros of an address; the fix was extended to them in [#5442](https://github.com/wevm/viem/pull/5442)
* [wevm/ox#502](https://github.com/wevm/ox/pull/502): an indexed bytes32 argument skipped the length check and short values were padded; fixed before it landed in [#588](https://github.com/wevm/ox/pull/588)
* [ethereum/go-ethereum#36153](https://github.com/ethereum/go-ethereum/pull/36153): showed on two dev nodes that `eth_sendRawTransaction` already rejected blobless blob transactions and the change only matters on the eth/72 buffer path; the author narrowed the PR to that before approval
* [x402-foundation/x402#4240](https://github.com/x402-foundation/x402/issues/4240): afterVerify hook errors were dropped silently in Go and raised in Python while TypeScript logs and continues; both aligned in [#4249](https://github.com/x402-foundation/x402/pull/4249)

**Writing**

* [Zero rounds on a 32-bit node](https://github.com/erkancamli/erkancamli/blob/main/writeups/erigon-blake2b-32bit-rounds.md): a 32-bit integer truncation in Erigon's BLAKE2F precompile, where counting the round argument as an int ran zero rounds for counts of 2^31 or more and split 32-bit nodes from 64-bit ones
* [A voucher the verifier accepts and the contract cannot](https://github.com/erkancamli/erkancamli/blob/main/writeups/x402-voucher-ecdsa-malleability.md): ECDSA malleability across the x402 batch-settlement SDKs, how an off-chain verifier that accepted high-s and v = 0/1 drifted from the on-chain contract and left receivers with unclaimable vouchers
* [True off chain, reverted on chain](https://github.com/erkancamli/erkancamli/blob/main/writeups/cofhesdk-verify-decrypt-result.md): signature encodings in Fhenix's CoFHE SDK, where `verifyDecryptResult` used viem's lenient recovery and said yes to signatures the TaskManager's OpenZeppelin check rejects
* [Masked, not rejected](https://github.com/erkancamli/erkancamli/blob/main/writeups/go-ethereum-abi-uint-overflow.md): a uint overflow in go-ethereum's ABI encoder, where a value of 2^256 or more was silently packed as a different number instead of returning an error
* [One commission, three answers](https://github.com/erkancamli/erkancamli/blob/main/writeups/solana-commission-bps.md): SIMD-0291 basis-point commissions across Solana's Kit and web3.js, retyped in one layer, dropped in another and rounded the wrong way in a third
* [Seeing a holding is not owning it](https://github.com/erkancamli/erkancamli/blob/main/writeups/canton-input-holdings-owner.md): input selection in Canton's wallet SDK, where an instrument admin's transfer could pick another party's holding because visibility was taken for ownership
* [Skipped by the canonical chain, missing from the API](https://github.com/erkancamli/erkancamli/blob/main/writeups/lodestar-getblockheaders-skipped-slot.md): non-canonical headers in Lodestar's beacon API, where a lookup used to set a boolean quietly dropped the blocks a one-slot reorg leaves behind
* [One opcode nobody checked](https://github.com/erkancamli/erkancamli/blob/main/writeups/jolt-misc-mem-fence-decode.md): MISC-MEM decoding in Jolt's zkVM, where the one opcode without a `funct3` check panicked in debug builds and silently became a no-op in release
* [Two false claims, one accepted batch](https://github.com/erkancamli/erkancamli/blob/main/writeups/jolt-batch-opening-binding.md): a Fiat-Shamir contract gap in Jolt's batch openings, how I built the forgery through the public API, and why the maintainers fixed the contract instead of the transcript
* [Verifying a signature is not the same as pinning it](https://github.com/erkancamli/erkancamli/blob/main/writeups/binius64-rs256-signature-malleability.md): RSA signature malleability in a binius64 circuit, where the RS256 verifier skipped the modulus bound that the exponentiation could not see
* [The bound check that overflowed at the top dimension](https://github.com/erkancamli/erkancamli/blob/main/writeups/binius64-subspace-index-shift-overflow.md): a shift bug in binius64's subspace indexing, where the guard itself overflowed at the one dimension it was meant to allow
* [A refund that lands mid request](https://github.com/erkancamli/erkancamli/blob/main/writeups/x402-refund-race-batch-settlement.md): a verify-to-commit race in x402 batch settlement, where a cooperative refund admitted after the admission lock expired left a channel charged above its balance and stalled every batch that tried to claim it

**Things I built**

* [Gossip Siege](https://github.com/erkancamli/gossip-siege): fan made tower defense game for the Optimum community, where coded shields only break under independent shards. [gossipsiege.xyz](https://gossipsiege.xyz)
* [Reactor](https://github.com/erkancamli/reactor): twelve questions, one block a day; a fan made Rialo knowledge game with every answer linked to its source. [reactors.wtf](https://reactors.wtf)
* [Clause](https://github.com/erkancamli/clause): parametric cover that settles itself, on Rialo
* [technocore-pulse](https://github.com/erkancamli/technocore-pulse): a measuring agent for technocore.chat that publishes signed reports from one DID

[X @ekinoks_26](https://x.com/ekinoks_26)
