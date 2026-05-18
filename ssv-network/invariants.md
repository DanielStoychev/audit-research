# SSV Network v2.0.0 — Invariants

`INV-<n>: <claim> | Enforced by: <code refs> | Breakable if: <conditions>`

## I. Cluster state uniqueness and version
- **INV-1**: A given `(owner, operatorIds)` keccak hash key must exist in **at most one** of `s.clusters` and `s.ethClusters` at any time.
  - Enforced by: `ClusterLib.getClusterData` (lines 339-359 — reverts if both non-zero); `migrateClusterToETH` deletes `s.clusters[hashedCluster]` after writing `s.ethClusters[hashedCluster]`.
  - Breakable if: any code path can set `s.clusters[hash]` after migration; or `validateClusterOnRegistration` can advance through line 218 while `s.clusters[hash] != 0`.

- **INV-2**: A migrated cluster (from SSV → ETH) can never return to SSV state. `migrateClusterToETH` is one-way.
  - Enforced by: `delete s.clusters[hashedCluster]` (SSVClusters.sol:302) and lack of a reverse-migration function.
  - Breakable if: any path can re-write `s.clusters[hash]` on a hash that already has `s.ethClusters[hash]` set.

## II. Accounting solvency
- **INV-3**: For every active ETH cluster, after any state transition that mutates `cluster.balance` or fee indexes, `cluster.balance` is sufficient to cover at least `minimumBlocksBeforeLiquidation * (burnRate + ethNetworkFee) * vUnits / BPS` or the operation must revert with `InsufficientBalance` (or trigger auto-liquidation in `updateClusterBalance`).
  - Enforced by: `isLiquidatableWithEB` and `isLiquidatableWithVUnits` checks at register/reactivate/migrate/withdraw/update-EB call sites.
  - Breakable if: any solvency check skipped on a code path that materially changes burn-rate or balance (e.g., migration with a removed operator that bypasses the check); or rounding (ceil/floor) inverts the inequality.

- **INV-4**: `sum over all ETH clusters (cluster.balance) + sum over operators (ethSnapshot.balance via accumulator) + ethDaoBalance == contract ETH balance` (modulo dust from PackedETH rounding and unsettled lazy accumulators).
  - Enforced by: all paths that mutate the three balances pair them with matching ETH transfers in `CoreLib.transferBalance`.
  - Breakable if: any path debits a balance without paying out, or credits a balance without taking ETH in (this is the classical "create money" exploit class).

## III. Staking accumulator
- **INV-5**: `accEthPerShare` is monotonically non-decreasing. It only ever increases in `_syncFees` when `current > previous` AND `totalStaked != 0`.
  - Enforced by: SSVStaking.sol:200-203.
  - Breakable if: any reordering or branch causes `accEthPerShare` to decrement.

- **INV-6**: For every block `B`, every wei of ETH committed to `sp.ethDaoBalance` between block 0 and block `B` must be claimable by **some** cSSV holder via `claimEthRewards`, OR by a documented admin path. In other words: the protocol must not silently strand ETH revenue.
  - Enforced by: ??? **— this is the invariant I am hunting (see H-1).**
  - Breakable if: `_syncFees` enters the `current > previous` branch while `totalStaked == 0` (no cSSV minted yet). Then `accEthPerShare` is NOT bumped, but `s.stakingEthPoolBalance = current` and the underlying ETH stays committed to DAO with no withdraw path. **No `withdrawNetworkEthEarnings` function exists in SSVDAO.sol.**

- **INV-7**: cSSV total supply equals the net SSV staked-minus-unstaked-yet-not-claimed-back. cSSV mints and burns are 1:1 with SSV transfers in `stake` and SSV refunds at `withdrawUnlocked`.
  - Enforced by: SSVStaking.sol:53-57 / 81-92 / 98-108.
  - Breakable if: `mint`/`burn` callable outside `SSVStaking`, or unstake-request amount disagrees with cSSV burn, or `withdrawUnlocked` refunds a wrong sum.

## IV. Oracle commit / EB update
- **INV-8**: `seb.latestCommittedBlock` is strictly monotonically increasing per `commitRoot` success.
  - Enforced by: SSVDAO.sol:176-178.
  - Breakable if: `commitRoot` accepts `blockNum <= latestCommittedBlock`.

- **INV-9**: A cluster EB update must (a) reference `latestCommittedBlock`, (b) prove its leaf against `seb.ebRoots[blockNum]`, (c) enforce min/max EB-per-validator, (d) be applied at most once per (cluster, blockNum) pair.
  - Enforced by: `_verifyEBRoots`, `_verifyEBStaleness`, `_verifyMerkleProof`, `_verifyEBLimits`, `_verifyEBUpdateFrequency` in SSVClusters.sol.
  - Breakable if: any verifier can be circumvented; e.g., leaf-encoding mismatch (`keccak256(keccak256(abi.encode(clusterId, eb)))`) admits a malformed cluster ID, or replay against the same `blockNum` if `lastRootBlockNum` is not advanced.

## V. DAO and operator vUnit accounting consistency
- **INV-10**: After any cluster-state transition involving validator-count or EB change, the global identity `sp.daoTotalEthVUnits == sum over clusters (effective cluster vUnits) == baselines + sum of deviations`.
  - Enforced by: `ProtocolLib.updateDAO`, `ProtocolLib.updateDAOEthVUnits`, and per-operator deltas in `SSVClusters._updateOperatorVUnits` / `_executeLiquidation` / `migrateClusterToETH` deviation loops.
  - Breakable if: any path adds to `daoTotalEthVUnits` without a matching cluster-level credit, or skips cluster-level updates while crediting DAO. **Specifically: migration with one or more removed operators credits the DAO with the full validator count, but the operator-level loop skips removed operators when adding deviation.** This may be benign because DAO vUnits track network total at baseline + total deviation, but the symmetry should be verified by a test.

- **INV-11**: For every operator, `operatorEthVUnits[opId]` equals the sum, across all ETH clusters where this operator participates, of `(clusterVUnits - clusterBaseline)` (i.e. deviation only).
  - Enforced by: deviation deltas in register/migrate/reactivate/EB-update/liquidate flows.
  - Breakable if: any path applies deviation to operator vUnits without an offsetting reverse at cluster exit, or vice versa.

## VI. Reentrancy and module isolation
- **INV-12**: External-call boundaries (token transfers, ETH transfers, MerkleProof verify-with-external-token) never occur before all in-function state mutations on critical state.
  - Enforced by: `nonReentrant` modifier OR ordering in non-guarded functions (`reactivate`, `deposit`, `migrateClusterToETH`, validator register/remove).
  - Breakable if: any external call happens BEFORE state writes, or a re-entrancy through `CoreLib.transferTokenBalance(msg.sender, ssvClusterBalance)` against a contract `msg.sender` reaches a function with un-updated state.
