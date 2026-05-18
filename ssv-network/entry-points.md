# SSV Network v2.0.0 — Entry points

All entries route through `SSVNetwork` proxy and `delegatecall` to the target module. Read entries route through `SSVNetworkViews`.

## Owner-only (Ownable2Step at proxy)
- `updateNetworkFee(uint256)` / `updateNetworkFeeSSV(uint256)` — change ETH/SSV network fee. Settles DAO earnings first.
- `withdrawNetworkSSVEarnings(uint256)` — DAO SSV withdraw. **No ETH analogue.**
- `updateOperatorFeeIncreaseLimit(uint64)`, `updateDeclareOperatorFeePeriod(uint64)`, `updateExecuteOperatorFeePeriod(uint64)`.
- `updateLiquidationThresholdPeriod(uint64)` / `updateLiquidationThresholdPeriodSSV(uint64)` — must satisfy `blocks >= MINIMAL_LIQUIDATION_THRESHOLD (21,480)`.
- `updateMinimumLiquidationCollateral(uint256)` / `updateMinimumLiquidationCollateralSSV(uint256)`.
- `updateMaximumOperatorFee(uint256)` / `updateMinimumOperatorEthFee(uint256)` — bidirectional range constraint.
- `updateUnstakeCooldownDuration(uint64)`.
- `updateMinBlocksBetweenUpdates(uint32)`.
- `replaceOracle(uint32, address)`.
- `updateQuorumBps(uint16)` — must be in (0, BPS_DENOMINATOR].
- `updateModule(SSVModules, address)`.
- `rescueERC20(address, address, uint256)` — owner ERC20 rescue at proxy.
- `_authorizeUpgrade(address)` (UUPS).

## Oracle-only (slot-membership at module)
- `commitRoot(bytes32 merkleRoot, uint64 blockNum)` — only oracle slots `s.oracleIdOf[msg.sender] != 0` may call. Enforces `latestCommittedBlock < blockNum <= block.number`. Freezes `roundFrozenSupply` on first commit per (block, root). Weighted vote; threshold is `roundFrozenSupply * quorumBps / 10000`.

## cSSV-only (in `SSVStaking.onCSSVTransfer`)
- `onCSSVTransfer(address from, address to, uint256 amount)` — only callable when `msg.sender == CSSV_ADDRESS`. Settles BOTH endpoints' indexes. Not `nonReentrant` but called from `_beforeTokenTransfer` so external surface is constrained.

## Operator-owner-only
- `removeOperator(uint64)`.
- `declareOperatorFee(uint64, uint256)` / `executeOperatorFee(uint64)` / `cancelDeclaredOperatorFee(uint64)` / `reduceOperatorFee(uint64, uint256)`.
- `withdrawOperatorEarnings(uint64, uint256)` / `withdrawAllOperatorEarnings(uint64)` / `withdrawAllVersionOperatorEarnings(uint64)`.
- `withdrawOperatorEarningsSSV(uint64, uint256)` / `withdrawAllOperatorEarningsSSV(uint64)`.
- `setOperatorWhitelist(uint64, address)` etc. (in SSVOperatorsWhitelist).

## Cluster-owner-only (verified via `keccak256(owner, operatorIds)` matching)
- `registerValidator(...)` / `bulkRegisterValidator(...)` (SSVValidators).
- `removeValidator(...)` / `exitValidator(...)` (SSVValidators).
- `withdraw(operatorIds, amount, cluster)` — `nonReentrant`.
- `reactivate(operatorIds, cluster) payable` — NOT `nonReentrant` (claim: no external calls before state writes).
- `migrateClusterToETH(operatorIds, cluster) payable` — NOT `nonReentrant` (claim verified; `delete s.clusters` precedes `transferTokenBalance` to msg.sender).

## Anyone (publicly callable)
- `deposit(clusterOwner, operatorIds, cluster) payable` — NOT `nonReentrant`; no fee update — just `balance += msg.value` and rehash. Allowed against liquidated clusters by design.
- `liquidate(clusterOwner, operatorIds, cluster)` — `nonReentrant`. If `msg.sender == clusterOwner`, the `isLiquidatableWithEB` check is skipped (owner self-liquidation).
- `liquidateSSV(clusterOwner, operatorIds, cluster)` — `nonReentrant`. Same owner-skip pattern.
- `updateClusterBalance(blockNum, clusterOwner, operatorIds, cluster, effectiveBalance, merkleProof)` — `nonReentrant`. Anyone can call with a valid Merkle proof from the latest committed root.
- `stake(uint256)`, `requestUnstake(uint256)`, `withdrawUnlocked()`, `claimEthRewards()`, `syncFees()` — all `nonReentrant`.

## View
- `SSVNetworkViews.*` — all read-side queries (cluster balance, getBalance returns `(balance, ebBalance)`, operator earnings, oracle status, fee indexes).

## Off-chain producer / oracle plant
- `commitRoot` is fed by a 4-oracle off-chain network committing Merkle roots of `(clusterId, effectiveBalance)` leaves at `latestCommittedBlock` checkpoints.

## High-priority Stage-B targets
Based on this map, the highest-leverage entry points for hypothesis generation are:
1. `claimEthRewards` + `_syncFees` boundary (H-1 / staking-accumulator surface).
2. `migrateClusterToETH` (one-way, payable, no-guard, multi-bucket accounting).
3. `reactivate` (stale-EB design-allowed; check for adjacent invariants).
4. `updateClusterBalance` + `commitRoot` (oracle quorum + Merkle proof + EB update).
5. Owner self-liquidation flow (skip-isLiquidatable branch in `liquidate`).
6. `onCSSVTransfer` settling-vs-balanceOf ordering (verified pre-transfer; still review settlement on a contract receiver).
