# MST & MeshPet Contracts

MST brings AI tools and onchain services together on GIWA. This repository contains the MST token and MeshPet NFT contract sources, along with the pinned protocol revisions used by the trading and NFT services. The original MeshPet collection uses the contract name `Meshling`.

[mst.money](https://mst.money/) · [Developer docs](https://doc.mst.money/) · [GIWA networks and contracts](https://doc.mst.money/docs/contracts) · [MeshPet](https://mst.money/pets)

## GIWA Sepolia source verification

The GIWA Sepolia explorer (chain ID 91342) publishes the verified source for these deployments.

| Contract       | Address and source                                                                                                                               | Explorer match |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | -------------- |
| MST (ERC-20)   | [`0xa6035044721Cc4EF758F587Ab3Adbe4c35fccae4`](https://sepolia-explorer.giwa.io/address/0xa6035044721Cc4EF758F587Ab3Adbe4c35fccae4?tab=contract) | Exact Match    |
| PetCommerce    | [`0xa881bcf2e23e9f29a9c5f02735771bee210c563d`](https://sepolia-explorer.giwa.io/address/0xa881bcf2e23e9f29a9c5f02735771bee210c563d?tab=contract) | Exact Match    |
| MstUsageEscrow | [`0x77d2697a40c90a767b6060a61a5baaa119b13f64`](https://sepolia-explorer.giwa.io/address/0x77d2697a40c90a767b6060a61a5baaa119b13f64?tab=contract) | Exact Match    |

[GIWA networks and contracts](https://doc.mst.money/docs/contracts#giwa-contracts)

## Contract sources

| Contract or service | Version or upstream pin |
|---|---|
| [MST token](src/MeshToken.sol) | Original Solidity 0.8.24 / OpenZeppelin 5.1.0 source |
| [MeshPet legacy collection](src/Meshling.sol) | Original owner-minted ERC-721 |
| [MeshSwap](https://github.com/meshcode-ai/mst-amm-v4-core) | Uniswap v4.0.0, `e50237c43811bd9b526eff40f26772152a42daba` |
| [MeshSwap Periphery](https://github.com/meshcode-ai/mst-amm-v4-periphery) | Router dependency pin `a7af5b345b479b05fde9182d7e40913a73b3e18f`. No independent stable tag. |
| [MeshSwap Router](https://github.com/meshcode-ai/mst-amm-universal-router) | Universal Router 2.2.0, `64027f3372aa235734207c4e05667204f6f927e1` |
| [Perp DEX](https://github.com/meshcode-ai/mst-perps) | GMX Synthetics v2.2, `ee721b7e2d1891312dde52964d774144208cd1a0` |
| [NFT Marketplace](https://github.com/meshcode-ai/mst-nft-market) | Seaport 1.6, `e9c5a9f17cb5ee658ccc9cb1a8eeab02c1f5a4cd` |
| [NFT Mint](https://github.com/meshcode-ai/meshpet-mint) | SeaDrop 1.0, `368b005b78cbcf35752983eb257afe3a37387285` |

The source lock records exact commits and contract source hashes. [Source lock](source-lock.json) · [Third-party notices](THIRD_PARTY_NOTICES.md)

## Reproduce local validation

Install Bun 1.4.0 and initialize the pinned submodules:

```sh
git submodule update --init --recursive
bun install --frozen-lockfile
bun run test
```

`test` compiles the unchanged legacy contracts and tests mint/burn roles, supply, NFT enumeration, metadata, royalties, and transfer authority on an isolated Anvil instance. Test accounts are local unlocked fixtures.

Build the original NFT protocols before their integration tests:

```sh
cd upstream/seaport
FOUNDRY_PROFILE=optimized ../../node_modules/.bin/forge build contracts/Seaport.sol lib/seaport-core/src/conduit/ConduitController.sol
cd ../seadrop
../../node_modules/.bin/forge build src/SeaDrop.sol src/ERC721SeaDrop.sol
cd ../..
bun run test:nft
```

The NFT integration test uses real upstream contracts: native-ETH public mint, wrong-payment/wallet-cap rejection, an MST fixed-price Seaport sale, duplicate fulfillment rejection, and onchain cancellation. SeaDrop v1 public mint uses ETH, not MST. The original ERC721SeaDrop does not implement ERC-2981; the legacy Meshling contract does. Any royalties must be expressed by the settlement order and are not an automatic token burn.

The [AMM integration guide](AMM.md) records exact source/SDK pins, original-contract build commands, wallet call flow and test inputs. For real MST/WETH swap and full-range LP tests, run `bun run build:amm` followed by `bun run test:amm`. A separate `bun run deploy:amm:local` adds the pool to the existing local token/NFT deployment.

AMM and perpetuals also retain their original toolchain tests:

```sh
cd upstream/v4-core
../../node_modules/.bin/forge test --match-path 'test/PoolManager*.t.sol' --match-test 'test_(initialize|swap|addLiquidity_succeedsIfInitialized|removeLiquidity_succeedsIfInitialized)' --fuzz-runs 32 --threads 2
cd ../gmx
SKIP_YARN_COREPACK_CHECK=1 bunx yarn@1.22.22 install --frozen-lockfile --ignore-scripts --ignore-engines --non-interactive
node node_modules/hardhat/internal/cli/cli.js test test/exchange/LiquidationOrder.ts test/guardian/testLiquidation.ts test/oracle/Oracle.ts
```

GMX's existing oracle signing helpers and liquidation contracts are used. Its test chain is Hardhat 31337 without a live-chain fork. The displayed price scenario in an application is separate from execution of this engine test. Foundry gas snapshots may be regenerated by upstream tests; these are not protocol source modifications.

The controlled oracle driver [test/demo-perps.cts](test/demo-perps.cts) uses those same original helpers and contracts. From `upstream/gmx`, run:

```sh
node node_modules/hardhat/internal/cli/cli.js test --no-compile --network hardhat ../../test/demo-perps.cts
```

It checks normal-price rejection, a $4,000 long liquidation, a $6,000 short liquidation, rejection of duplicate liquidation, and the actual oracle's stale-price rejection. Set `MST_DEMO_SCENARIO` to `normal`, `long-crash`, `short-squeeze`, or `stale` to run one scenario. Each starts a fresh fixture. The `.cts` extension is intentional for GMX's CommonJS Hardhat toolchain inside this ESM workspace. No contract logic is modified.

`bun run deploy:local` deploys only to `127.0.0.1:8547`, verifies chain 31337, and uses unlocked test accounts. It has no private-key argument. It writes `deployments/local.json`; it can optionally update a sibling local application's address registry. No GIWA deployment is implied.

## Scope and provenance

MST has role-controlled elastic supply. The original `computeUnits` event field records offchain metering; it does not prove GPU work or guarantee token value. Source comments are preserved for reproducibility and do not override the implemented behavior.

Upstream audit records are linked in their own repositories. A published fork, local test, or tagged library is not an independent audit of a new deployment. GIWA contract addresses, oracle feeds, keeper roles, production liquidity, and deployment verification must be recorded separately. No private RPC credentials or signing keys belong in this repository.

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and each pinned submodule's license. Preserve per-file license headers; no blanket MIT claim applies to upstream BUSL/GPL code.
