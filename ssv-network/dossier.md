# Dossier — SSV Network v2.0.0

## Overview
SSV Network is Ethereum's distributed-validator-technology (DVT / SSV) staking infrastructure. v2.0.0 ("SSV Staking") is a major release tagged 28 Apr 2026. It introduces ETH-denominated fees, effective-balance (EB) aware accounting via vUnits, and a new staking system where SSV holders receive `cSSV` and earn pro-rata ETH protocol revenue.

## Bounty
- Program: Immunefi — https://immunefi.com/bug-bounty/ssvnetwork/
- Max payout: Critical $250k (min $50k, 10% of funds-affected scaling) / High $30k / Med $10k / Low $1.5k
- PoC requirement: required for all severities, including Low
- KYC: at payout
- Permitted testing: local forks of mainnet/testnet only
- Submit at: bugs.immunefi.com/dashboard/new-submission

## Scope
- Repo: https://github.com/ssvlabs/ssv-network @ tag `v2.0.0`
- Commit: `9bb7b21d4432f34f623bed3e0bb3fa77f1e5d2b9`
- Total core LOC: ~4,500 (modules + libraries + token)
- In-scope modules: SSVClusters, SSVOperators, SSVOperatorsWhitelist, SSVDAO, SSVStaking, SSVValidators, SSVViews; libraries: ClusterLib, OperatorLib, ProtocolLib, CoreLib; entrypoint: SSVNetwork (UUPS, Ownable2Step); receipt token: CSSVToken.

## Architecture
- Proxy/module pattern: `SSVNetwork` (UUPS, Ownable2Step) is the single entrypoint. Per-module logic delegated via deterministic-slot diamond storage.
- Storage roots: `ssv.network.storage.{main,protocol,eb,staking,reentrancy}`.
- Dual-cluster state: `s.clusters` (legacy SSV, VERSION_SSV=0) and `s.ethClusters` (new, VERSION_ETH=1). Migration is one-way and deletes the SSV mapping entry.
- Packed types: `PackedSSV` (uint64, factor 10^7), `PackedETH` (uint64, factor 10^5). Sub-precision values revert.
- Accounting:
  - Cluster bills against its own vUnits (effectiveBalance · 10000 / 32 via ceil; back-conversion via floor).
  - Operator bills its own `ethValidatorCount * BPS + storedDeviation` of vUnits at its own `ethFee`.
  - DAO bills against `daoTotalEthVUnits` (network-wide) at `ethNetworkFee` — see `ProtocolLib.networkTotalEarnings`.
- Staking accumulator: `accEthPerShare` settled per-user-balance on stake/unstake/claim/cSSV-transfer via `_syncFees + _settle`. cSSV mints/burns are 1:1 with SSV stake.
- Oracle: 4-slot oracle registry (`MAX_DELEGATION_SLOTS=4`). `commitRoot` runs a weighted vote (each oracle weight = `roundFrozenSupply/4`) against a `quorumBps` threshold. With default 7500 bps, three of four committed signatures pass.

## Chains
- Ethereum mainnet (Immunefi-scope confirms ETH-only payout chain).

## Privileged roles
| Role | Address | Power |
|------|---------|-------|
| Owner (`Ownable2Step`) | Multisig | Module replacement, fee params, oracle replacement, quorum, withdraw network SSV earnings, upgrade auth |
| Operator owner | Per-operator | Declare/execute operator fee, withdraw operator earnings, whitelist updates, remove operator |
| Cluster owner | Per-cluster | Register/remove validators, deposit, withdraw, self-liquidate, reactivate, migrate |
| Oracle (4 slots) | DAO-managed | `commitRoot` to publish EB merkle roots |
| cSSV holder | Per-user | Stake / requestUnstake / withdrawUnlocked / claimEthRewards |

## Asset flows
- ETH **in**: `deposit`, `reactivate`, `migrateClusterToETH` (`payable`). ETH credited to per-cluster `cluster.balance`.
- ETH **out**:
  - `withdraw` to cluster owner.
  - `withdrawOperatorEarnings` / `withdrawAllOperatorEarnings` / `withdrawAllVersionOperatorEarnings` to operator owner.
  - `liquidate` / `_executeLiquidation` to liquidator (incl. self-liquidation by cluster owner).
  - `claimEthRewards` to staker — from `ethDaoBalance` simultaneous with `stakingEthPoolBalance` debit.
- ETH **DAO bucket**: `ethDaoBalance` accumulates lazily via `ProtocolLib.networkTotalEarnings` (read-on-demand). **No dedicated DAO ETH withdraw function exists.** The only debit path is `claimEthRewards` (via stakers).
- SSV token: cluster deposits, operator earnings, network earnings (`withdrawNetworkSSVEarnings` exists), stake/unstake.
- cSSV: 1:1 receipt token, mint/burn restricted to `SSVStaking`, transfer hook `onCSSVTransfer` settles index BEFORE balance changes.

## Integrations and external surface
- OpenZeppelin: ERC20, MerkleProof, ERC165Checker, Ownable2Step.
- External oracle network (off-chain, owned by SSV Labs) signs `commitRoot` payloads.
- ssv-oracle subscribes to events: `ValidatorAdded/Removed`, `ClusterLiquidated/Reactivated/Withdrawn/Deposited/MigratedToETH`, `ClusterBalanceUpdated`, `RootCommitted`, `WeightedRootProposed`.

## v2 admitted design behaviors (do not classify these as bugs)
- ETH deposits into liquidated ETH clusters are allowed (prepares reactivation).
- ETH withdrawals from liquidated ETH clusters are allowed.
- Reactivation may rely on a stale on-chain EB snapshot; auto-liquidation on next EB update is by design.
- Migration & reactivation can skip removed operators and proceed with reduced operator coverage.
- Legacy SSV clusters are read-restricted post-upgrade (only remove/exit/liquidate/migrate/EB-update remain).

## Known-issue exclusions (per Immunefi page)
- Liquidation timing dependencies.
- Operator-fee settlement mechanics.
- Cluster accounting overflow scenarios.
- Two more unspecified design trade-offs (per Immunefi page).
- Anything addressed in prior audit reports.

These exclusions are SURGICAL. Adjacent classes (e.g. accounting *underflow*, *misaccrual* due to operator removal, dust-stranding, oracle-weight gaming, fee-update reentrancy) are NOT excluded.

## Reentrancy posture (per repo CLAUDE.md)
- Guard is a custom diamond-storage flag, NOT inherited.
- Guarded: `liquidate`, `liquidateSSV`, `withdraw`, `updateClusterBalance`, all operator withdrawals, all staking functions, `withdrawNetworkSSVEarnings`.
- **NOT guarded (claimed safe because no external calls before state writes)**: `reactivate`, `deposit`, `migrateClusterToETH`, validator register/remove. *I verified `migrateClusterToETH` — state writes precede the `CoreLib.transferTokenBalance(msg.sender, ssvClusterBalance)` external call; deletion of `s.clusters[hashedCluster]` happens at line 302 before the line-337 transfer. So claim holds against straightforward reentrancy.*

## Rules-that-affect-testing
- Local fork only. Cannot test against mainnet contracts directly.
- PoC required for ALL severities (Immunefi).
- Submissions must follow Immunefi PoC guidelines.
- KYC at payout.
