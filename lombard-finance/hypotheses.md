# Lombard Stage B — hypothesis generation against the post-April-audit diff

> Loop 7. Each candidate hypothesis cross-checked against the two most recent
> public audits (OZ_multipauser_04_26.pdf and Sherlock_multipauser_bridge_04_26.pdf).

## Verdicts at-a-glance

| H | Surface | Verdict | Duplicate of |
|---|---------|---------|---------------|
| H-L1 | `redeemForBtc` pause-guard gap | **DUPLICATE** | Sherlock L-7 [RESOLVED] |
| H-L2 | `pauseMintBurn` silent no-op | **DUPLICATE** | Sherlock L-1 [RESOLVED] |
| H-L3 | StakedLBTC.deposit cross-chain pause race | **DUPLICATE (acknowledged-not-resolved)** | OZ L-02 |
| H-L4 | AssetRouter token-change race | NOT IN AUDIT, but no concrete attack path | — |
| H-L5 | NativeLBTC `_validateAndMint` parameter removal | NOT IN AUDIT, no concrete attack path | — |
| H-L6 | Teller referral feature post-audit | NOT IN AUDIT — **only uncovered surface**, but no bug found in code | — |
| H-L7 | OPERATOR_ROLE consolidation | NOT IN AUDIT (related to OZ N-01); no concrete attack | — |

## Detailed analysis

### H-L1 — `redeemForBtc` lacked `whenMintBurnAllowed` (now patched)

**Status**: DUPLICATE.

Sherlock April 2026, Issue **L-7 [RESOLVED]**:
> "whenMintBurnAllowed is applied to all functions which mint or burn... This modifier is currently missing on StakedLBTC.deposit and redeemForBtc on both NativeLBTC and StakedLBTC."

The Sherlock report explicitly references commits `33086900` (the B1 patch I was examining) and `451bcfe1` as fixes. Resolved.

OZ April 2026 has the parallel finding as **N-05** "Mint And Burn Pause Enforcement Depends on Entry Point Coverage". Also covered.

### H-L2 — `pauseMintBurn` silent no-op

**Status**: DUPLICATE.

Sherlock April 2026, Issue **L-1 [RESOLVED]**:
> "pauseMintBurn returns silently if mintBurnPaused is already true. unpauseMintBurn returns silently if it is already false. Neither emits an event nor reverts."

Resolved by commit `cb510bb` (the `MintBurnExpectedPaused` error addition).

### H-L3 — StakedLBTC.deposit burns NativeLBTC; cross-chain mint can be paused

**Status**: DUPLICATE (acknowledged, not resolved).

OZ April 2026, Issue **L-02**:
> "StakedLBTC.deposit is not gated by paused() or whenMintBurnAllowed. As a result, deposits remain callable during emergency stops... If the mint reverts, the Mailbox catches the revert and returns success = false in _handle, but the NativeLBTC burn has already occurred and no user-facing refund or cancellation path exists."

Team response:
> "The pause is only for emergency cases. We accept this behaviour."

Per Immunefi rules, acknowledged-but-unfixed audit findings are NOT bounty-eligible. The variant I would have written ("compromised PAUSER_ROLE griefs users by pausing between burn and cross-chain mint") falls within OZ L-02's described scope. Cannot submit.

### H-L4 — AssetRouter token-change race

**Code**: commit `fe955e4` ("Revoke CALLER_ROLE for previous native token in AssetRouter on token change").

**Sketched failure path**: Admin calls AssetRouter.changeNativeToken between (StakedLBTC.deposit burn) and (cross-chain mint). Old NativeLBTC loses CALLER_ROLE → mint rejected on arrival → user funds locked.

**Verdict**: Same shape as H-L3, just substituting `changeNativeToken` for `pauseMintBurn`. Requires DEFAULT_ADMIN_ROLE (higher-privileged than PAUSER). Substantively duplicate of L-02's "acknowledged-not-resolved" envelope. Not eligible.

### H-L5 — NativeLBTC `_validateAndMint` removed `depositAmount` parameter

**Code**: commit `f066bfb`.

**Investigation**: The previous signature was `_validateAndMint(recipient, amount, depositAmount, payload, proof)`. Now: `_validateAndMint(recipient, amount, payload, proof)`. The `depositAmount` previously fed an `InvalidMintAmount` check; that error was also removed.

Reading the current code: the function still validates `amount` via consortium proof and Bascule confirmation. The amount-mismatch check is no longer needed because `amount` is derived directly from the payload (via `Actions.depositBtcV1(rawPayload[4:])`) — there's no separate `depositAmount` input to be inconsistent with.

**Verdict**: refactor, not a new attack surface. No bug. No submission.

### H-L6 — Teller referral feature

**Code**: commit `c579112` (Apr 14, 2026 — 5 days AFTER OZ audit ended).

**Coverage**: NOT in OZ April 2026 (cutoff was Apr 9). NOT in Sherlock April 2026 (cutoff Apr 1).

**This is the only truly uncovered surface.**

**What was added**:
1. Two new storage fields: `tellerReferralAddress` (address) and `tellerDepositWithReferral` (bool). Appended to the ERC-7201 namespaced storage struct → upgrade-safe.
2. `setTellerDepositConfig(useReferral, referral)` — `onlyRole(DEFAULT_ADMIN_ROLE)`, no validation that `referral != address(0)` when `useReferral == true`.
3. Conditional branch in `_depositCustom`: when `useReferral`, calls `teller.deposit(token, amount, min, referralAddress)`; otherwise the 3-arg form.

**Hypotheses considered and refuted**:
- **Referral-callback reentrancy**: Veda's Teller may call back into the referrer. The wrapper's `_depositCustom` has the asset-transferred-in / vault-shares-pending state during the teller call. Public `deposit` functions don't have `nonReentrant`. But the only sensitive ops a re-entrant call could perform are independent deposits (with separate allowances) or admin functions (gated). No state-corruption path identified.
- **Self-mint via wrapper-as-receiver**: an external caller can pass `receiver = wrapper`, sending shares to the wrapper. `_checkAssetTotalBalance` requires `totalSupply ≤ totalAssets`. Both grow by the same `shares` amount, invariant holds. No exploit.
- **Storage collision**: new fields appended at end of struct. Solidity packs `address + bool` into one slot. Pre-upgrade slot was unused (no prior fields beyond `teller` + `sabAsset` mapping). No collision.
- **Admin malicious referral**: admin can set referral to themselves, harvesting Veda's referral credits. Bounded by admin trust. Not exploitable by non-admin.
- **Pause-bypass during deposit**: wrapper inherits ERC20Pausable; `_mint(receiver, shares)` triggers `_update` which checks the pause. Deposit reverts under pause, but only AFTER the teller call has committed external state. Gas waste, not a bug.

**Verdict**: NO BUG FOUND in B6 after focused review. The feature is small, admin-gated, and integrates cleanly. The only ambient risk is the unknown Veda-Teller-side referral logic (external protocol — out of scope).

### H-L7 — OPERATOR_ROLE consolidation in StakedLBTC

**Code**: commit `983906a`.

The OPERATOR_ROLE was removed; its permissions moved to other roles (mainly DEFAULT_ADMIN_ROLE and CLAIMER_ROLE). Tested via the OZ N-01 follow-up branch (`audit/oz-n-01`).

**Verdict**: code reads cleanly; no privilege creep identified.

## Honest assessment

After Stage B on Lombard:
- **3 of 5 high-leverage candidates are direct duplicates** of OZ/Sherlock April 2026 (B1, B2, L-02-variant for cross-pause).
- **1 (B6 — Teller referral) is genuinely uncovered** — but I cannot find a concrete bug in it after focused review.
- **1 (B4 — NativeLBTC refactor) is benign**.

This is exactly the same shape SSV had: heavy prior-audit coverage, narrow residual, and a high duplicate-risk gate on anything found. Lombard is not the easier target I hoped.

## Conclusion

Sixteen prior audits with broad coverage and a remaining residual that is narrow and well-defended. Lombard is not a productive target without a fresh code delta. Newer or less-audited protocols are a better next stop; the methodology used here transfers directly.
