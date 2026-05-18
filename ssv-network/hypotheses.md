# SSV Network v2.0.0 — Hypotheses

> Each hypothesis ties to invariants in `invariants.md` and to a vulnerability class.
> Sources: P=Pashov attack-vector taxonomy, C=clustered-web3-vulnerabilities corpus,
> M=restaking/AVS modern-surfaces references, F=first-principles.

---

## H-1 (CONFIRMED-as-DESIGN, lower severity than first estimated) — Pre-staker / post-full-exit DAO ETH revenue permanently locked, but team's own Echidna asserts this as desired behavior
- **Targets invariants**: INV-4 (loss-side), INV-6 (revoked by team's own design).
- **Source**: C (cluster: "MasterChef-style pre-mint reward loss" / "accumulator with zero-supply"), P (vector: first-depositor inflation), F.
- **Affected code**: SSVStaking.sol `_syncFees` 183-207; `claimEthRewards` 113-151; SSVDAO.sol (no ETH twin to `withdrawNetworkSSVEarnings`); ProtocolLib `networkTotalEarnings` 84-90.
- **Verification**: grep across `contracts/` confirms no production path drains `ethDaoBalance` other than `claimEthRewards`. Test harnesses have setters for ETH-DAO balance but those don't deploy to mainnet.
- **🔻 Severity downshift — important new context**: the team's own Echidna test suite asserts the property `echidna_zero_cssv_no_accrual` at SSVStakingEchidna.sol:773-775, with backing assertion at 654-658:
  ```
  if (s.userIndex[targetAddr] != accAfterZeroWindow) zeroCssvAccrualViolation = true;
  if (s.accrued[targetAddr] != 0) zeroCssvAccrualViolation = true;
  ```
  In plain English: the team EXPLICITLY tests that "after a zero-cSSV window, no user accrues anything from that window." Their property fires if anyone accrues. So the team's chosen invariant **affirmatively states fees-during-zero-supply belong to no one**.
- **The remaining angle**: The team's Echidna covers "no phantom rewards to users" but does NOT assert "no permanent stranding of DAO ETH." Their `echidna_pool_matches_dao_balance` keeps `stakingEthPoolBalance == ethDaoBalance` — which is consistent with the fees being LOCKED in both buckets simultaneously, not RECOVERED. The contract is missing a `withdrawNetworkEthEarnings` symmetric to `withdrawNetworkSSVEarnings` to extract those stuck DAO fees.
- **Realistic severity targets**:
  - **Medium** if argued as protocol revenue loss without admin-recovery, with concrete bootstrap-window quantification (10k validators × 0.0256 ETH/day) and emphasis that "the team explicitly tests user-side correctness but never tested loss-side recoverability."
  - **Low/Informational** if Immunefi (or their judges) classify as design — likely outcome.
- **Why still worth reporting**: the Echidna coverage GAP is itself a finding. The team is one withdrawal-function and one symmetry-invariant away from full recovery. A clear mitigation (one new owner-only function) makes the report actionable.
- **PoC plan**: Foundry test that (a) registers ETH cluster, (b) advances blocks, (c) shows `ethDaoBalance > 0` while `accEthPerShare == 0`, (d) shows no admin function can recover those funds.
- **Status**: triage-Medium pending PoC and Solodit calibration. Not pitched as Critical.

---

## H-2 (STALLED) — Migration with removed operators may drift DAO vs operator vUnit sums
- **Targets invariants**: INV-10, INV-11.
- **Source**: F.
- **Affected code**: SSVClusters.sol 310-326 (DAO deviation unconditional; operator deviation gated by `ethSnapshot.block != 0`). OperatorLib.sol `updateClusterOperatorsMigration` 343-383 (`ethValidatorCount += validatorCount` only on alive operators; comment "Removed operators contribute their frozen index but are not mutated").
- **Preconditions**: legacy SSV cluster with stored EB deviation AND ≥1 removed operator AND non-zero `vUnitsCluster > baseline`.
- **Open question**: does the asymmetry actually misbill anyone, given DAO vUnits and per-operator vUnits feed different formulas (DAO accumulates global; operators bill per-operator-balance)? Need a fork test exercising migration with mixed removed/alive operators and a non-trivial EB deviation.
- **Confidence**: LOW until tested.
- **Status**: move to `/triage/medium/` until disproved or PoC; revisit after H-1.

---

## H-3 (Likely INFORMATIONAL) — `updateQuorumBps` mutable mid-round, no minimum bound
- **Targets invariant**: INV-8.
- **Source**: P (vector: governance parameter changeable while in use), F.
- **Affected code**: SSVDAO.sol `updateQuorumBps` 254-260 (only checks `0 < quorum <= BPS_DENOMINATOR`); `commitRoot` 168-221 recomputes threshold on every call, so a quorum drop after the first commit changes the bar mid-round.
- **Failure**: owner can lower quorum (e.g., 7500 → 2500) while a round is in flight, allowing a contested root to pass with fewer signatures than originally required.
- **Severity**: bounty programs typically exclude trusted-owner abuse. Filing as Informational. May still be worth a recommendation note for the report.
- **Confidence**: HIGH on path; LOW on payability.

---

## H-4 (REFUTED) — `onCSSVTransfer` pre/post settle ordering
- Verified at CSSVToken.sol 26-31: hook fires in `_beforeTokenTransfer` BEFORE balance update, so `balanceOf(from)` and `balanceOf(to)` at settle time are correctly pre-transfer values. Standard accumulator pattern is preserved.

---

## H-5 (REFUTED on re-examination during Stage C) — Owner self-liquidation under stale EB skips the solvency check
- **Targets invariant**: INV-3.
- **Source**: F (and partial overlap with restaking-avs.md §1 "withdrawal-queue / slashing race").
- **Affected code**: SSVClusters.sol `liquidate` 51-62. The guard `clusterOwner != msg.sender && !isLiquidatableWithEB(...)` short-circuits — when the owner is the caller, **the solvency check is skipped entirely**.
- **Preconditions**:
  1. Owner has a long-running ETH cluster that's been billing against a STALE (under-estimated) EB.
  2. Real EB has grown materially; under real burn-rate the cluster would already be liquidatable (i.e. owner owes more than balance).
  3. Owner calls `liquidate(self, ...)` BEFORE anyone calls `updateClusterBalance` with a fresh root.
- **What the owner avoids**: under-billed-fee retroactive top-up. By self-liquidating at stale state, the cluster's `updateClusterData` deducts fees computed only against the stale vUnits (via `getVUnits` returning `seb.clusterEB[clusterId].vUnits` or baseline). The owner walks away with `cluster.balance` net of stale fees. Effective discount on the bill.
- **Magnitude**: bounded by the gap between stale and real EB and the time since last EB update. With `minBlocksBetweenUpdates` configurable by owner, this could be non-trivial.
- **Stage C re-examination**: walking through the cash flows step-by-step:
  - Owner's cluster.balance = X (their own deposit).
  - Between commits, protocol bills at stale rate → balance drops to `X - M·Y_stale`.
  - If next EB update arrives BEFORE owner self-liquidates AND new burn-rate makes the cluster insolvent → auto-liquidation transfers `X - (M+1)·Y_stale` to the EB-updater (third-party liquidator).
  - If owner self-liquidates first → same `X - (M+1)·Y_stale` returns to owner.
  - In BOTH cases the protocol gets the same fees (charged at stale rate over the same period).
  - The only difference is who captures the post-burn remainder — owner (via self-liquidation) or third party (via auto-liquidation bounty).
- **Verdict**: this is not a protocol-loss exploit. It's a documented "owner can exit" option that pre-empts the third-party liquidation bounty. The owner is NOT extracting value beyond their own deposited collateral; they are denying a future liquidator-bounty payment to a third party. Since the liquidator bounty is meant to *incentivize cleanup*, and self-liquidation IS cleanup, this is consistent with system design.
- **Closing rationale**: REFUTED as bounty-eligible bug. Could still be an Informational observation about "the liquidation bounty is undermined by the owner-skip clause" — but that's a design-philosophy debate, not a payable vuln.

---

## H-6 (REFUTED) — `withdraw` inline loop on removed operators
- Verified: `removeOperator` (SSVOperators.sol `_resetOperatorState` 349-360) explicitly zeroes `ethFee` along with `ethSnapshot.block`. The inline loop adds `0 + (block - 0) * 0 = 0` to `clusterIndex`, modulo the preserved `ethSnapshot.index`. Consistent with `updateClusterOperators`'s "frozen index" semantics.

---

## H-7 (LIKELY DESIGN) — Third-party MEV via auto-liquidation in `updateClusterBalance`
- **Targets invariant**: economic incentive design, not a strict invariant.
- **Affected code**: SSVClusters.sol `updateClusterBalance` → `_liquidateAfterEBUpdateIfNeeded` 522-553 (`_executeLiquidation(clusterOwner, msg.sender, ...)` — anyone who triggers the EB update becomes the liquidator).
- **Observation**: ANY caller with a valid Merkle proof from the latest committed root can call `updateClusterBalance`. If the new EB makes the cluster liquidatable, the caller captures the full `cluster.balance` as liquidator reward.
- **Implication**: oracle gatekeepers (or anyone who can build the Merkle proof from public root data) have a profitable MEV opportunity at every commit-root cycle. This is **designed behavior** but worth flagging in the report under "economic considerations" — informational only.

---

## H-8 (LOW priority) — `claimEthRewards` discards user dust on full-exit claim
- SSVStaking.sol 124-131 + 144-145: a user with `userBalance == 0` and `accrued < ETH_DEDUCTED_DIGITS` loses their dust on claim. The dust is left in `ethDaoBalance` / `stakingEthPoolBalance`. Cumulatively this is the same H-1 channel — undistributable dust accumulates.
- **Severity**: Informational / sub-dust impact.

---

## H-9 (LOW priority) — `commitRoot` `roundFrozenSupply` derived from CURRENT `cSSV.totalSupply()`, not snapshot at round start
- SSVDAO.sol 191-200: on the **first** vote for a given `commitmentKey`, the supply is captured. Subsequent votes use the captured value. This is correct — the round is frozen on first vote. Refuted as bug; noted as documentation reference.

---

## Stage-C ordering (next loop) — REVISED after Echidna review
The team's Echidna coverage analysis re-shuffled priorities:
- H-1 is now likely Low/Informational (team explicitly tested for the user-side behavior).
- H-5 is **NOT** covered by any Echidna property I found (verified via grep — none of the staking/clusters Echidna files exercise `liquidate` with `clusterOwner == msg.sender` AND a stale EB). It also has the cleanest "owner extracts value at protocol's expense" framing.

1. **H-5 (PROMOTED)** — owner self-liquidation under stale EB. Build the test fork-style: register cluster, advance many blocks while real EB grows (simulate by manipulating `seb.clusterEB` via owner OR by waiting between two committed roots), call `liquidate(self, ...)`, measure refund vs. what fees would have been deducted at real EB.
2. **H-1** — still write a clean PoC because it materially supports an Informational/Low submission AND identifies the missing `withdrawNetworkEthEarnings` mitigation. Could pair with H-5 in a single report under "DAO/stake-pool revenue strand-and-leak class."
3. **H-2** — only after H-1/H-5; requires deeper migration-flow reasoning.

## Notes on the Echidna coverage gap (worth its own Informational report)
The team's `echidna_zero_cssv_no_accrual` ASSERTS no user-side accrual during zero-supply windows, but the symmetric property "no protocol-side stranding of DAO ETH" is absent. Submitting H-1 reframed as "coverage gap with concrete loss path" is a softer but still-valid Informational angle.

## Excluded from this loop
- `bulkRegisterValidator` / `SSVValidators.sol` flow — not read this loop. Park for Stage A revisit if Stage C disproves H-1.
- `SSVNetworkSSVStakingUpgrade.sol` upgrade initializer — same.
- Echidna invariants in `test/echidna/` — read in Stage C to see which property test predicates the team itself wrote; gap is a tell.
