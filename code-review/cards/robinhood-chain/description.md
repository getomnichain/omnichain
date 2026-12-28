---
id: RIN-525
title: Robinhood's chain (4663), the omnichain part
status: in progress
repos: [omnichain]
---

# Summary

Rango Direct will quote and build swaps on Robinhood's chain. It takes a chain's native coin and Rango
name from omnichain and refuses to start for a chain omnichain doesn't declare, so omnichain comes
first. omnichain-py already declares the chain.

This is design item 1 of RIN-525. The other items (rango-direct, the deploy repo, the admin panel) are
separate PRs in their own repos.

# Facts (checked live 2026-12-28, read-only)

- `https://rpc.mainnet.chain.robinhood.com` answers chain id 4663. The node is Arbitrum Nitro: blocks
  carry a base fee, and the OP-stack L1 fee oracle is not deployed.
- About 0.11 s per block over 20,000 blocks.
- Rango's `/meta` row is `{ name: ROBINHOOD, chainId: 0x1237, type: EVM }`, already in
  `test/fixtures/rango_meta_blockchains.json`.
- A plain ETH transfer is estimated at about 23,300 gas, above the 21,000 of `nativeTransferGasLimit`.
  Arbitrum is the same (about 22,500). The SDK does not use that field, and omnichain-py keeps the
  default for both chains, so it stays.

# Change

Declare Robinhood like the other EVM chains, with omnichain-py's values
(`impl/evm/chains.py:280-286`):

- `chain_ids.ts`: `CHAIN_ID_ROBINHOOD = 4663`.
- `evm/evm_chains.ts`: `Robinhood` (native ETH, 0.1 s blocks, `robinhoodchain.blockscout.com`), and its
  place in `ALL_DECLARED_EVM_CHAINS`. The comments and docs that count the chains say 49.
- `rango_chain_names.ts`: `ROBINHOOD`.
- CHANGELOG and version 0.7.7.

Out of scope: token constants. omnichain-py also has `ROBINHOOD_ETH`, `ROBINHOOD_USDG` and
`ROBINHOOD_USDE`; RIN-525 does not need them.

# Acceptance criteria

1. `rangoNameForChainId(4663)` is `ROBINHOOD` and `chainIdForRangoName('ROBINHOOD')` is 4663.
2. `Robinhood` is chain 4663 with native ETH, 18 decimals, and is in `ALL_DECLARED_EVM_CHAINS`.
3. The other chains are unchanged: `ALL_EVM_CHAINS` still holds its four, and every other id and Rango
   name is as before.
4. Live, read-only: the built package reads Robinhood's chain id, tip and a balance over its public RPC.
5. Typecheck, build and the full suite pass.
