# Stage D — Calibration on H-1, plus full prior-audit coverage map

> **Stage D output replaces the planned Solodit calibration with a direct prior-art
> calibration from a Quantstamp audit report shipped in the repo itself at
> `contracts/audits/2026-04-10_Quantstamp_v2.0.0.pdf`. This is stronger evidence
> than any Solodit query for the SSV-specific case.**

## Verdict on H-1

**DUPLICATE — confirmed.** Submission is not viable.

The Quantstamp v2.0.0 audit, dated 10 April 2026 (only ~5 weeks before today, 17 May 2026), reports H-1 verbatim as **SSV-6: "ETH Rewards Accrued During Zero cSSV Supply Become Unclaimable" (Medium)**. The description matches H-1's mechanism exactly:

> "In `_syncFees`, the contract always updates `stakingEthPoolBalance` to the latest network ETH earnings (`current`), but it updates `accEthPerShare` only when `totalStaked != 0`. This creates a gap when `totalSupply(cSSV) == 0`: 1. ETH rewards accumulate … 2. `syncFees` is called during that zero-supply window. 3. `stakingEthPoolBalance` moves forward, but `accEthPerShare` does not. 4. The skipped delta is never attributed to any shareholder."

The team's response was **mitigated by operations, not by code**:

> "Mitigation Strategy: Deployment Procedure (Not Code Fix). … The DAO multisig (Safe) upgrade batch transaction includes an SSV approve + stake(1 SSV) after the upgrade of the contracts finishes."

Implication: the bounty target commit `v2.0.0` still contains the bug path; the team simply staked 1 SSV at deploy time so the bug doesn't fire. Any re-finding of this issue would, under Immunefi rules, be classified as duplicate of SSV-6 because the audit report is public (it ships in `contracts/audits/`).

## Severity calibration anchor for class

Quantstamp classified SSV-6 as **Medium**. This is also the upper bound my H-1 hypothesis estimated. The team's mitigation is operational and fragile (any future scenario that returns `cSSV.totalSupply()` to zero re-opens the lock), but Quantstamp's authority sets the ceiling.

## Full prior-audit coverage map (Quantstamp v2.0.0)

21 findings, audit window 2026-02-16 → 2026-02-26, against `commit #0c772bf`. Mainnet commit was `#fcfde8c` per the report (current tag-v2.0.0 HEAD is `9bb7b21d` — see below for diff implications).

| # | Title | Severity | Status |
|---|-------|----------|--------|
| SSV-1 | Stale Memory Write-Back Locks Operators at Zero ETH Fee & Silently Reactivates Removed Operators | High | Fixed |
| SSV-2 | Live cSSV Supply Per Vote in `commitRoot` Allows Quorum Manipulation | High | Fixed |
| SSV-3 | Validator Registration Can Leave Cluster Immediately Liquidatable | Medium | Fixed |
| SSV-4 | Remove-And-ReRegister Can Reset Explicit EB to 32 ETH Baseline | Medium | **Acknowledged** |
| SSV-5 | Operator Removal Can Compromise Clusters Fault Tolerance | Medium | **Acknowledged** |
| SSV-6 | **ETH Rewards Accrued During Zero cSSV Supply Become Unclaimable** | Medium | **Mitigated (ops)** ← H-1 |
| SSV-7 | EB Auto-Liquidation Can Leave `ethValidatorCount` Inflated | Medium | Fixed |
| SSV-8 | Double-Accounting of EB Deviation Blocks Validator Removal | Medium | Fixed |
| SSV-9 | Incorrect Oracle Weight May Reach Premature Quorum | Medium | Fixed |
| SSV-10 | Cluster Owners Avoid Liquidation By Removing All Validators | Low | **Acknowledged** |
| SSV-11 | Legacy Fee Requests May Execute After Upgrade With Incompatible Scale | Low | Mitigated |
| SSV-12 | Liquidation Sub-Baseline Adds `operatorEthVUnits` | Low | **Acknowledged** ("unreachable") |
| SSV-13 | Operator Registration Can Be DoSed | Low | **Acknowledged** |
| SSV-14 | Phantom Operators Extract Fees & Degrade Fault Tolerance | Low | **Acknowledged** |
| SSV-15 | Deferred Reward Accounting | Low | "Fixed" (Invalid — false positive) |
| SSV-16 | Non-Standard ERC20 Tokens Trapped (USDT-style transfer) | Low | Fixed |
| SSV-17 | Stale Cluster EB Updates | Low | Fixed (must use latest root) |
| SSV-18 | Direct Liquidations Do Not Consider EB Updates | Low | **Acknowledged** |
| SSV-19 | `replaceOracle` Allows Out-of-Set Oracle IDs To Vote | Low | Fixed |
| SSV-20 | Duplicate BLS Key Registration Across Owners → Slashing | Informational | **Acknowledged** |
| SSV-21 | Operator Onboarding May Lead to Centralization | Informational | **Acknowledged** |

## What this changes for future hunting

### Items already covered → de-prioritize my own list
- H-1 (pre-staker DAO ETH lock) → **dead, this is SSV-6.**
- H-3 (mid-round quorum mutation) → adjacent to SSV-2; team froze supply per round but did NOT bind quorumBps per round. Investigate residual.
- H-5 (owner self-liquidation) → adjacent to SSV-10 (cluster-owner avoiding liquidation). My Stage-C refutation lines up with Quantstamp's acceptance.
- Migration with removed operators (H-2) → adjacent to SSV-1 + SSV-7 + SSV-8. Patches addressed the specific cases. Re-examination needed.

### Gaps to hunt
The Quantstamp window stopped at `#0c772bf` in late February. Between then and tag `v2.0.0` at `9bb7b21d` (28 Apr 2026), the team:
> "refactored code, addressed quality concerns, added new features, adjusted parameters, and created new tests."

Their own statement: post-audit changes are the *highest-yield* place to look (ToB's `differential-review` skill makes exactly this point — bugs hide in fix attempts).

### Acknowledged-but-not-fixed surfaces (live in v2.0.0)
These are documented but not patched. Whether Immunefi treats them as "known issues" depends on the program rules' exact wording. Worth a careful reading before any submission:

- **SSV-4** (Medium): Remove-and-ReRegister resets explicit EB to baseline → undercharged fee window. Acknowledged on "low expected likelihood under current operations." A clean variant or amplification could be eligible.
- **SSV-5** (Medium): Operator removal compromises fault tolerance. Acknowledged as "intentional design."
- **SSV-10** (Low): Front-run liquidation with `removeValidator`. Acknowledged on the assumption of liquidator-bot liveness.
- **SSV-12** (Low): Sub-baseline branch incorrectly adds to `operatorEthVUnits`. Acknowledged on "unreachable under current invariants." A path to make it reachable would be a real finding.
- **SSV-13** (Low): `registerOperator` pubkey front-run DoS. Acknowledged twice across audits.
- **SSV-14** (Low): Phantom operator fee extraction. Acknowledged.
- **SSV-18** (Low): Direct `liquidate()` doesn't pull latest EB. Acknowledged residual fee variance.

### Reorientation for next loops
1. **Differential review of post-Quantstamp commits**. Diff `#0c772bf` against `9bb7b21d` — the deltas are exactly the spots Quantstamp did NOT touch.
2. **Variant analysis** for SSV-1, SSV-7, SSV-8 patches. ToB's `variant-analysis` skill is the right lens: each of these had a memory/storage write-back anomaly; the fixes are surgical; look for the same shape in other functions.
3. **SSV-12 reachability**. The team claims the sub-baseline branch is "mathematically unreachable" under EB constraints. Hunt for an EB-violation path (e.g., a migration variant that bypasses `_verifyEBLimits`, or an oracle root that admits sub-baseline via leaf-encoding edge case).
4. **SSV-4 amplification**. Is there a way to make the EB-reset window much wider than Quantstamp expected, or to lock the cluster in a stale state? Could combine with operator-removal events to multiply the impact.

## Close-out

H-1 is retained as research documentation, not pitched as a submission. The post-Quantstamp diff is the better surface to pursue under a differential-review lens, since the un-touched deltas have not been re-validated by external auditors.
