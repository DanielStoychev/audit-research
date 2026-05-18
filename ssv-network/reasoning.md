# SSV Network v2.0.0 — reasoning notes

## Initial observations on SSVStaking.sol

### Suspicious patterns flagged (raw)

**S1. Pre-staker fee permanent lock (line 198-205 of SSVStaking.sol)**
- `_syncFees`: when `totalStaked == 0`, the `if (totalStaked != 0)` branch is skipped, so `accEthPerShare` is NOT incremented for fees accrued before the first staker exists.
- But `s.stakingEthPoolBalance = current` is set unconditionally at line 205.
- Net effect: any DAO-routed fees accrued before the first stake are tracked in the pool balance but never distributed via the index.
- Need to confirm: are those funds reachable by a separate DAO-withdraw path? If yes, intentional. If no, those funds are permanently locked.
- Also check race: `stake()` calls `_syncFees(s)` BEFORE `mint()`, so `totalStaked` is still 0 at sync time. First staker's mint happens after sync — first staker therefore inherits nothing from pre-stake fees.
- Impact: depends on real DAO timing. Could be Medium/Informational depending on whether DAO can re-route.

**S2. Asymmetric dust handling in `claimEthRewards` (line 144-145)**
- `s.accrued[msg.sender] = (remainder != 0 && userBalance == 0) ? 0 : remainder;`
- If a user has any cSSV they keep their dust. If they have zero cSSV, dust is discarded.
- Why? Possibly to clear state for unstaking-exit users. But it's mildly user-hostile: an unstaking user loses sub-ETH_DEDUCTED_DIGITS wei.
- Severity: Low / Informational.

**S3. `onCSSVTransfer` lacks `nonReentrant`**
- All other staking functions are guarded. `onCSSVTransfer` is `external virtual` and only restricted by `msg.sender == CSSV_ADDRESS`.
- Inside: calls `_syncFees`, `_settle(from)`, `_settle(to)`.
- All internal calls go back to CSSV for totalSupply / balanceOf only.
- CSSV is a trusted contract (deployer-set). Reentrancy risk only if CSSV is upgradable or attacker-controllable. Need to check `ICSSVToken` and `CSSVToken.sol`.

**S4. Transferring cSSV with `_settle(from)` and `_settle(to)` order**
- `onCSSVTransfer(from, to, amount)` settles BOTH endpoints based on `balanceOf(from)` and `balanceOf(to)`.
- Crucially, the order: is this called BEFORE or AFTER the token balance updates in CSSVToken transfer? If after, `balanceOf` already reflects post-transfer state — so `from` is credited with post-transfer (smaller) balance for the same `accEthPerShare` window.
- Standard accumulator pattern requires settling BEFORE balance change so the user gets credit for the pre-transfer holding. If hook is post-transfer, `from` underpays themselves on the index delta that should have been credited for the pre-transfer balance. Need to verify.

**S5. Unstake amount truncation (line 88)**
- `requests.push(UnstakeRequest({amount: uint192(amount), ...}))` — silent cast from `uint256` to `uint192`.
- Not exploitable because cSSV supply is bounded by SSV supply (~1e25). 2^192 ≈ 6e57. Safe.

**S6. `requestUnstake` burns immediately**
- cSSV is burned at line 90, BEFORE `_syncFees`+`_settle` complete? No — settle is at line 75 (`_settleWithBalance(msg.sender, bal, s)`). Then burn at line 90. So settle is BEFORE burn, using pre-burn balance. Correct order.
- BUT: between `_syncFees` (line 72) and `burn` (line 90), no further fees can be added (no external calls). Safe.

**S7. `_settle` uses `s.userIndex[user] = idx` even when balance is zero**
- If bal == 0 (new user), `pending = 0` and `accrued` unchanged.
- But `userIndex[user] = idx` is set. This is important: when this user later stakes, their userIndex is the current idx, so they don't get credit for fees that accrued before they staked. CORRECT for new stakers.
- BUT — is `_settle(to, s)` called in `onCSSVTransfer` BEFORE the receiver actually receives the tokens? If receiver had 0 cSSV at hook time, their userIndex becomes current idx. Then transfer happens — they now have positive cSSV. Then future fees credit them.
  - This is correct ONLY IF the hook is post-transfer (so balanceOf(to) at hook time reflects new balance including the transferred amount).
  - If the hook is pre-transfer, `_settle(to)` reads balanceOf(to) = old (pre-transfer) balance. `userIndex[to] = idx` is set. Then transfer happens. The receiver now has new balance. From this point forward they accrue on the new balance with the just-set index. **This is correct** — they get credit for new balance against future fees only.
  - The risk is more subtle for `from`. If pre-transfer, `_settle(from)` correctly uses old balance, awarding accrued for old holding period. Good.
  - If post-transfer, `_settle(from)` uses new balance (already reduced), under-awarding `from`.
  - **MUST verify: when does CSSVToken call onCSSVTransfer relative to its `_update` / `_transfer`?**

## Stage-A close-out

### What confirmed
- `CSSVToken.sol`: `_beforeTokenTransfer` hook fires PRE balance change AND skips when `from==0` (mint), `to==0` (burn), `msg.sender==ssvStaking`. Settling order in `onCSSVTransfer` is correct because it reads `balanceOf` while balances are still pre-transfer. **S4 refuted.**
- `SSVDAO.sol`: confirmed there is `withdrawNetworkSSVEarnings` (SSV-only) but **no analogous ETH withdraw function**. ETH DAO balance can only ever leave via `claimEthRewards` → which routes via `accEthPerShare`. This locks the conditions for H-1.
- `commitRoot`: requires `cSSV.totalSupply() > 0` to commit any root (revert `ZeroCSSVSupply` otherwise). Therefore EB updates cannot run before the first staker arrives — but ETH cluster registration CAN (it doesn't require oracles). This is the precise window where DAO revenue accrues with no staker to claim against, AND with `_syncFees` blind to it.
- `migrateClusterToETH` reentrancy claim: state writes precede the external `transferTokenBalance` to msg.sender. Claim holds against straightforward reentrancy.

### What's open (carried to hypotheses)
- H-1 (HIGH-confidence) — pre-staker DAO ETH lock. Persisted at `/notes/ssv-network_hypotheses.md`.
- H-2 (LOW-confidence) — migration vUnit asymmetry with removed operators.
- H-3 (LOW-confidence in payability, HIGH in correctness) — `updateQuorumBps` mid-round.
- H-5 (MED-confidence) — owner self-liquidation under stale EB.

### Why H-1 is the strongest first lead
1. Code path is direct and short — single concrete window in `_syncFees`.
2. Architecturally CONFIRMED unrecoverable: `withdrawNetworkSSVEarnings` exists only for SSV, no ETH twin in `SSVDAO.sol`.
3. PoC is straightforward to write in Foundry.
4. Real-world magnitude is meaningful (~$300k–$1M/day depending on validator count during bootstrap, plus any future full-exit window).
5. Not in known-issues list (Immunefi-stated exclusions are limited to liquidation timing, operator-fee settlement, and cluster accounting overflow).

### Stage-B/C plan for next loop
1. Validate H-1 with a Foundry test (Stage C).
2. Spot-check the upgrade initializer (`contracts/upgrades/mainnet/SSVNetworkSSVStakingUpgrade.sol`) for any owner-side ETH-rescue path I might have missed.
3. Solodit-search analogous "first-depositor inflation" / "pre-mint reward lock" findings to calibrate severity (Stage D).

