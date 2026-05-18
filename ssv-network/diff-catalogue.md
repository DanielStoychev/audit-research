# SSV Network v2.0.0 — Post-Quantstamp diff catalogue

> Loop 5 = Stage A on the diff `0c772bf..9bb7b21` (audit-time tree vs. v2.0.0 tag).
> Tag commit `9bb7b21` is the "signed-squash" mainnet commit; production-code diff
> against `fcfde8c` is empty, so this is also the audit-to-mainnet delta.
> Total: 26 production files changed, **+1022 / −423 LOC**.

## File-by-file deltas (production scope only)

| File | ± lines | Audit-fix it implements | Net new behavior? |
|------|---------|--------------------------|--------------------|
| `SSVValidators.sol` | 174 | SSV-1, SSV-3, SSV-8 | **YES — new SSV-cluster removal branch + bulk register fee guard** |
| `OperatorLib.sol`   | 150 | SSV-1, SSV-7 | **YES — `updateClusterOperatorsOnReactivation`, `updateClusterOperatorsMigration` rewritten** |
| `SSVViews.sol`      |  95 | SSV-15 (false positive), SSV-3 view supports | views — low priority |
| `SSVOperators.sol`  |  81 | SSV-11, SSV-1 helper paths | yes — `_resetOperatorState` formalized |
| `ClusterLib.sol`    |  73 | SSV-3, SSV-17 | yes — new `isLiquidatableWithVUnits`, `ebToVUnits`/`vUnitsToEB` rounding |
| `SSVDAO.sol`        |  68 | SSV-2, SSV-9, SSV-19 | **YES — `commitRoot` rewritten around `roundFrozenSupply`** |
| `SSVClusters.sol`   |  66 | SSV-7, SSV-8 (liquidation cleanup), SSV-17 (must-use-latest) | yes — `_liquidateAfterEBUpdateIfNeeded`, `_executeLiquidation` deviation cleanup |
| `ISSVNetworkCore.sol` | 63 | new errors moved from PackingLib (SSV-16 prep) | interface only |
| `SSVNetwork.sol`    |   8 | minor | trivial |
| `SSVStaking.sol`    |  24 | SSV-6 (operational mitigation, NO code fix), SSV-16 (SafeERC20) | **YES — dust forfeit on full-exit claim; MAX_PENDING_REQUESTS 10 → 2000** |
| `SSVCoreTypes.sol`  |  18 | refactor | **YES — `_safeUint64`, `PRECISION`, fee bumped 1770e9 → 1778.8e9 (+0.5%)** |
| `SSVPackedLib.sol`  |  12 | refactor | trivial — errors moved to ISSVNetworkCore |
| `ProtocolLib.sol`   |  11 | hardening | **YES — `_safeUint64` cast in `networkTotalEarnings`** |
| `SSVReentrancyGuardLib.sol` | 10 | cosmetic | trivial |
| `ISSVOperators.sol` | 14 | interface signatures | trivial |
| `ISSVDAO.sol`       | 20 | interface (oracle/quorum/cooldown signatures) | trivial |
| `SSVStorage.sol`    |   6 | import style | trivial |
| `SSVStorageEB.sol`  |   6 | **`roundFrozenSupply` mapping added (SSV-2 storage fix)** | trivial schema add |
| `ISSVNetwork.sol`   |   2 | interface | trivial |
| `SSVStorageReentrancy.sol` | 2 | comment fix | trivial |
| `CoreLib.sol`       |   3 | import refactor | trivial |
| `ValidatorLib.sol`  |   4 | minor | trivial |
| `SSVStorageStaking.sol` | 1 | comment add | trivial |
| `upgrades/mainnet/SSVNetworkSSVStakingUpgrade.sol` | **+29 new** | n/a | **NEW FILE — `initializeSSVStaking` (reinitializer(3))** |
| `upgrades/stage/hoodi/SSVNetworkSSVStakingUpgrade.sol` | -20 | n/a | deleted (staging artifact) |

## High-leverage attack surfaces (candidates for Stage B)

### A1. `SSVValidators._bulkRemoveValidator` SSV-cluster removal branch (NEW)
Quantstamp's audit was against a tree where `_bulkRemoveValidator` only handled `VERSION_ETH`. The mainnet code adds a full `VERSION_SSV` branch (legacy SSV-cluster removal). This branch was added AFTER the formal audit window and is the team's own work.

Why it matters:
- The SSV branch reproduces the same shape as ETH (clusterIndex update, DAO update, hash rewrite).
- Variant-analysis lens: if any of the patches that closed SSV-1/3/8 also need to be applied to the SSV branch, gaps are likely.

### A2. `OperatorLib.updateClusterOperatorsOnReactivation` and `...Migration` (REWRITTEN)
Per dossier already, these are the deviation-handling functions for reactivation/migration. The rewrite was specifically to address SSV-1, SSV-7. The `hasDeviation` heuristic at line 285 (`bool hasDeviation = sp.daoTotalEthVUnits != uint64(sp.ethDaoValidatorCount) * BPS_DENOMINATOR;`) is a one-line global decision — worth fuzzing for false-negatives.

### A3. `SSVDAO.commitRoot` rewrite + `roundFrozenSupply`
SSV-2 fixed the live-supply manipulation. The new code freezes supply on first vote per `commitmentKey`. But:
- The `quorumBps` is NOT frozen per round. H-3 (already documented) is the residual.
- `roundFrozenSupply` is keyed by `(blockNum, root)` — different roots in same round get separate frozen supplies. Quantstamp tests this.
- Replacing an oracle mid-round only invalidates the new oracle address; `hasVoted` is keyed by `oracleId`, not address.

### A4. `SSVClusters._executeLiquidation` deviation cleanup (PATCHED)
SSV-7 / SSV-8 fixes added per-operator deviation cleanup. Look for: pre-fix `_executeLiquidation` is the old code; post-fix has the `if (vUnitsCluster > 0)` block. Variant-analysis target: anywhere else liquidation-like cleanup happens (e.g., the new SSV-cluster removal branch in `_bulkRemoveValidator`).

### A5. `ClusterLib.ebToVUnits` / `vUnitsToEB` (NEW ROUNDING FUNCTIONS)
The team added explicit ceil/floor conversions for EB↔vUnits. These functions did not exist at audit time in this form (they were inlined). Asymmetric rounding (ceil up, floor down) is the documented design but creates dust accumulation paths. Reachability of `vUnitsCluster < baselineVUnits` (the SSV-12 "unreachable" branch) hinges on these rounding boundaries — **this is the Loop 6 target**.

### A6. `ProtocolLib.networkTotalEarnings` — `_safeUint64` introduced
The old code did unchecked `uint64(earningsUnits)` (silent truncation). New code does `_safeUint64` (reverts on overflow). Trade-off: under-billing replaced by potential DoS. Reachability of overflow: ~19,000 years at realistic SSV scale. Not a near-term concern; flag for completeness.

### A7. `SSVStaking` — `MAX_PENDING_REQUESTS` raised 10 → 2000
A 200x increase. `withdrawUnlocked` iterates all pending requests with swap-pop. At 2000 entries × ~10k gas per swap = 20M gas. Within block gas limit but borderline. Self-DoS only (users can't add requests on each other's behalf), so not an attack vector. Documented for completeness.

### A8. SSVStaking dust forfeit on full-exit claim
The Quantstamp-era code had `s.accrued[msg.sender] = claimable - payout` always. The mainnet code adds:
```solidity
s.accrued[msg.sender] = (remainder != 0 && userBalance == 0) ? 0 : remainder;
```
And the early-return-on-zero-payout path also zeroes accrued when balance is 0. Effect: an exiting user (cSSV burned to zero) forfeits any sub-`ETH_DEDUCTED_DIGITS` (100,000 wei) dust on their final claim. The dust stays in `stakingEthPoolBalance` / `ethDaoBalance` with no claim path. Same architectural class as SSV-6 (H-1). Likely also covered by SSV-6 envelope. Duplicate risk: HIGH.

### A9. `SSVNetworkSSVStakingUpgrade.initializeSSVStaking` (NEW)
This is the v2 upgrade initializer:
```solidity
external onlyOwner reinitializer(3)
```
- Sets `cooldownDuration`, `defaultOracleIds`, `quorumBps`.
- Validates `quorumBps ∈ (0, 10000]`.
- Does NOT seed oracle addresses (those come via `replaceOracle` later).
- Does NOT validate `defaultOracleIds` for duplicates or zero values.
- The SSV-6 mitigation (stake 1 SSV at deploy) is NOT in this contract — it lives in the Safe multisig batch transaction off-chain. **If the batch is misexecuted, SSV-6's window re-opens.** This is an operational risk, not a smart-contract bug.

### A10. `DEFAULT_OPERATOR_ETH_FEE` increased 1.77e9 → 1.7788e9 wei/vUnit/block (+0.5%)
Cosmetic. Used as the fee when an operator gets ETH-defaulted via `ensureETHDefaults`. No attack surface.

## Coverage gaps vs. Quantstamp

Quantstamp window: 2026-02-16 → 2026-02-26, target commit `#0c772bf`. The 7 weeks between then and tag `v2.0.0` saw:
- All 21 documented findings addressed (some via fix, some via mitigation, some acknowledged).
- New functionality added: SSV-cluster removal in `_bulkRemoveValidator`, dust-forfeit logic in `claimEthRewards`, `_safeUint64` hardening, MAX_PENDING_REQUESTS raised, fee bumped, upgrade initializer.
- Quantstamp comment: *"After the fix review, the SSV team conducted a thorough analysis of their implementation and independently identified new issues. Additionally, they refactored code, addressed quality concerns, added new features, adjusted parameters, and created new tests. A new fix-review phase followed, and no unintended side effects were identified."*

The "new fix-review phase" is **not detailed in the public report**. Some of the "new features and adjusted parameters" may not have had the same auditor depth.

## Next loop targets (Stage B on the diff)

Ordered by yield expectancy:

1. **A1 — `_bulkRemoveValidator` SSV branch** (high-leverage; new code; mirrors a path that had multiple patches on the ETH side).
2. **A4 — `_executeLiquidation` deviation cleanup variant analysis**.
3. **A5 — `ebToVUnits` / `vUnitsToEB` rounding boundary** for SSV-12 reachability (Loop 6 target merged here).
4. **A2 — reactivation/migration `hasDeviation` heuristic** for false-negative paths.

Lower priority:
5. A3 — commitRoot quorum residual (H-3 already noted, trusted-role).
6. A6 — `_safeUint64` DoS (unreachable in practice).
7. A8 — dust forfeit (likely SSV-6 duplicate envelope).
