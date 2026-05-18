# Dossier — Lombard Finance (EVM smart-contracts)

## Overview
LBTC is a yield-bearing, cross-chain 1:1-BTC-backed asset. EVM-side contracts handle the mint-on-Bitcoin-deposit, cross-chain bridge, oracle attestations, and staking-wrapper flows.

## Bounty (Immunefi)
- URL: https://immunefi.com/bug-bounty/lombard-finance/
- Smart-contract caps: Crit $250k (min $50k) / High $50k (min $10k) / Med $2.5k / Low $1k.
- Web/App caps: Crit $30k (min $15k) / High $10k / Med $2k.
- Vault available now: $40k USDC at `0x5B40bf8fED4dd78d9E03c9Fc5f74cA4b90568c3E` — Critical payout is capped at on-chain vault balance.
- **Hard exclusion**: "All issues covered by previous audits", "All issues previously reported via bug bounty or audit competitions", "Any unfixed vulnerabilities mentioned in these reports are not eligible." 16 prior audit reports in `docs/audit/`.
- PoC required for all severities. KYC at payout (Lombard requires passport-tier docs).

## Prior audits (16 reports — duplicate-risk universe)
| Date | Firm | File | Scope |
|------|------|------|-------|
| 2024-08-05 | Halborn | `Halborn_V1.pdf` | consortium, LBTC, libs, bascule |
| 2024-08-21 | Veridise | `Veridise_V1.pdf` | consortium, LBTC, libs |
| 2024-10-10 | Halborn | `Halborn_V1_5.pdf` | LBTC, pmm, libs |
| 2024-12-09 | Halborn | `Halborn_V2.pdf` | fbtc |
| 2024-12-13 | OZ | `OpenZeppelin_V2.pdf` | LBTC, bridge/oft, consortium, libs |
| 2024-12-17 | Veridise | `Veridise_V2.pdf` | LBTC, BasculeV2, bridge, consortium, factory, libs, pmm |
| 2025-07-25 | OZ | `OZ_YB.pdf` | LBTC/NativeLBTC, AssetRouter, GMP, oracle, libs, bridgev2 |
| 2025-07-25 | Sherlock | `Sherlock_YB.pdf` | LBTC/NativeLBTC, AssetRouter, GMP, oracle, libs |
| 2025-09-22 | ABDK | `ABDK_SAB_202509.pdf` | StakeAndBake, iDepositor |
| 2025-10-24 | OZ | `OZ_2025_10.pdf` | BridgeV2, LombardTokenPoolV2, BridgeTokenPool, BridgeTokenAdapter |
| 2025-11-22 | ABDK | `ABDK_SaB_NativeToken_25_11.pdf` | StakeAndBakeNativeToken |
| 2025-12-25 | Sherlock | `Sherlock_GMP_Bascule_12_25.pdf` | GMPBasculeV1 |
| 2025-12-25 | Sherlock | `Sherlock_Wrapper_12_25.pdf` | ERC4626VaultWrapper |
| **2026-04-01** | **Sherlock** | `Sherlock_multipauser_bridge_04_26.pdf` | **BaseLBTC, NativeLBTC, StakedLBTC, BridgeV2** |
| **2026-04-09** | **OZ** | `OZ_multipauser_04_26.pdf` | **BaseLBTC, NativeLBTC, StakedLBTC** |
| n/a | — | `README.md` | index |

Most recent: **OZ April 9 2026 (38 days ago).** That audit covered the EXACT same files the post-audit refactor touched (BaseLBTC/NativeLBTC/StakedLBTC).

## Repo
- URL: https://github.com/lombard-finance/evm-smart-contracts
- HEAD: `5ec153c2803991ac2b0240565b1498d85375c7a5` (cloned 2026-05-17).
- Solidity 0.8.24, Hardhat ^2.22.12.
- **No tag for v2 bounty version** — bounty-targeted commit is mainnet deploy / latest main.

## Architecture (read from README + dir structure)

| Concern | Contracts |
|---------|-----------|
| Token (yield-bearing, ERC20) | `LBTC/BaseLBTC.sol`, `LBTC/NativeLBTC.sol`, `LBTC/StakedLBTC.sol` |
| Mint authorization | `LBTC/AssetRouter.sol` — gates mint/burn callers (CALLER_ROLE) |
| Bitcoin notarization | `consortium/` — multisig consortium attests BTC deposits |
| Bridge | `bridge/`, `LBTC/BridgeTokenAdapter.sol`, OFT adapters |
| Cross-chain messaging | `gmp/` (GMP), CCIP integration via TokenPool |
| Oracle | `LBTC/StakedLBTCOracle.sol` |
| Pause | multipauser (the April-2026 feature) — both BaseLBTC and downstream wrappers |
| Staking wrapper | `stakeAndBake/StakeAndBake.sol`, `StakeAndBakeNativeToken.sol`, plus `depositor/veda/` (Veda Teller integration) |
| Proof of Reserve | `PoR/` |
| Bascule (drawbridge / on-chain safeguard) | `bascule/` |
| Governance / Timelock | Lombard Timelock, GnosisSafe-controlled |

## Post-April-audit changes — 21 commits since 2026-04-10 affecting `contracts/*.sol`

### Files touched
| File | LOC changed | Notes |
|------|-------------|-------|
| `LBTC/StakedLBTC.sol` | **305** | major refactor; OPERATOR_ROLE removed; consortium storage slot deprecated; redeemForBtc gets new mint/burn allowance check |
| `LBTC/BaseLBTC.sol` | **101** | multipauser feature finalized; `pauseMintBurn` gets `MintBurnExpectedPaused` guard |
| `LBTC/NativeLBTC.sol` | **83** | `_validateAndMint` refactored — `depositAmount` param removed; `InvalidMintAmount` error removed; redeemForBtc mint/burn allowance check |
| `LBTC/interfaces/IStakedLBTC.sol` | 26 | interface aligned with new signatures |
| `LBTC/interfaces/IBaseLBTC.sol` | 13 | error/struct alignments |
| `LBTC/AssetRouter.sol` | 1 | `CALLER_ROLE` revoked for previous native token on token change |
| `stakeAndBake/depositor/veda/ITeller.sol` | small | **NEW Teller referral-deposit feature** |
| `stakeAndBake/depositor/veda/ERC4626VaultWrapper.sol` | small | Teller referral wiring |
| `mock/TellerWithMultiAssetSupportMock.sol` | small | testing only |

### Commits of immediate interest (post-OZ-2026-04)
- `3308690` Enforce mint/burn allowance check in `redeemForBtc` of StakedLBTC
- `451bcfe` Same check in NativeLBTC
- `cb510bb` `MintBurnExpectedPaused` error + guard in `pauseMintBurn`
- `f066bfb` `_validateAndMint` refactor — depositAmount removed (NativeLBTC)
- `fe955e4` `CALLER_ROLE` revoked for previous native token in `AssetRouter` (token-change hook)
- `c579112` Teller referral deposits — **NEW FEATURE, possibly not yet audited**
- `983906a` OPERATOR_ROLE removed from StakedLBTC
- Multiple `audit/oz-n-XX` / `audit/oz-m-01` / `audit/oz-extra` merges — direct OZ-finding fixes

### Audit branches merged post-cutoff
`audit/oz-extra`, `audit/oz-n-01`, `audit/oz-n-02`, `audit/oz-n-03`, `audit/oz-n-04`, `audit/oz-n-07`, `audit/oz-m-01`, `audit/sherlock-202604`.

The naming convention strongly implies OZ-issue-numbered fix branches (m = Medium, n = Notes/Low/Info; the published April PDF may not include all of these branch labels). Some of these may correspond to findings NOT in the public report — they are the team's response to private audit feedback or post-fix-review follow-ups (similar to SSV's "after the fix review, the team conducted thorough analysis and identified new issues" pattern).

## Post-audit attack-surface catalogue (Stage-A output)

### B1. `redeemForBtc` mint/burn allowance check (StakedLBTC, NativeLBTC) — NEW GUARD
Two commits (3308690 + 451bcfe) added an allowance check to the redeem path. Allowance-check additions are classic "fix attempts hide bugs" zones. Specifically:
- What does the allowance check actually validate?
- Can a caller satisfy the check with a stale or front-runnable allowance?
- Does the check interact with the multipauser flag correctly?

### B2. `pauseMintBurn` with new `MintBurnExpectedPaused` guard (BaseLBTC)
`cb510bb` adds an explicit guard. A guard-check is meaningless if it can be bypassed via the same role. Verify that the role hierarchy actually enforces the intended state machine (paused → unpaused requires X role; calling pause when already paused requires Y; etc.).

### B3. AssetRouter `CALLER_ROLE` revocation on native-token change (`fe955e4`)
Owner/admin changes the native token reference; the OLD token's `CALLER_ROLE` is revoked. Verify:
- Is the OLD token's grant actually atomically revoked?
- Can the OLD token still mint between the token-change and the revoke (race)?
- Does revocation cascade to all callers, or only the previous-native?

### B4. NativeLBTC `_validateAndMint` refactor (`f066bfb`) — `depositAmount` param removed
The parameter is removed because it's "no longer needed." Removed parameters often imply removed checks. Look for:
- Any caller that previously passed `depositAmount` for a check that's now skipped.
- The `InvalidMintAmount` error was removed — what conditions previously triggered it?
- The new `_validateAndMint` should still enforce bounds; verify it does.

### B5. StakedLBTC OPERATOR_ROLE removal (`983906a`) and consortium-slot deprecation
- The OPERATOR_ROLE was consolidated under another role. Find which permissions moved.
- The `consortium` storage slot is now `__removed__consortium`. Verify no path still reads it.
- Any function previously gated by OPERATOR_ROLE that's now gated by a wider role (e.g., DEFAULT_ADMIN_ROLE or CLAIMER_ROLE) is a privilege-creep candidate.

### B6. NEW Teller referral-deposit feature (`c579112`) — **most likely uncovered ground**
`stakeAndBake/depositor/veda/` is touched. Referral deposits add a new actor (referrer) with new permissions. Possible bugs:
- Referrer can claim referrals on deposits they didn't refer.
- Referral counter / rewards distributed incorrectly.
- Re-entrancy if referrer is a contract receiving callback.
- DoS via gas griefing on the referrer path.

**B6 is the highest-leverage candidate** — it's a NEW feature, smaller scope, and may not have been in the most recent OZ/Sherlock audit windows.

### B7. CCIP v1.7 merge (b7b0962, feat/ccip-v1_7 branch)
A CCIP upgrade. CCIP is Chainlink's cross-chain. v1.7 has new release notes. Worth checking what changed in the integration code.

## 5 Invariants (Stage A exit gate)

- **INV-L1**: LBTC `totalSupply()` equals the sum of all attested BTC deposits minus the sum of all completed BTC redemptions, both measured at any post-consortium-attestation finality. *Enforced by:* AssetRouter caller-gated mint/burn, consortium attestation flow. *Breakable if:* any mint path bypasses consortium check; or burn fails to remove from the consortium-attested set.
- **INV-L2**: `CALLER_ROLE` on AssetRouter is granted to at most one canonical native-token (the current `nativeLBTC()` per AssetRouter's state). *Enforced by:* `fe955e4` revoke-old-on-change pattern. *Breakable if:* a token-change race or two-step grant/revoke is interrupted mid-call.
- **INV-L3**: When `mintBurnPaused == true`, every external mint/burn path on BaseLBTC, NativeLBTC, StakedLBTC reverts (multipauser invariant). *Enforced by:* `MintBurnExpectedPaused` guard + per-path checks. *Breakable if:* any non-redeem path skips the multipauser flag (`stakeAndBake`, `Teller` referral deposits, CCIP-driven mints from bridge).
- **INV-L4**: `redeemForBtc` deducts exactly the burned LBTC amount from the redeemer's balance and ledgers a single unique redemption request. *Enforced by:* burn-then-record pattern; new mint/burn allowance check. *Breakable if:* the allowance check can be reused (re-entrancy or replay) to ledger more than one request per burn.
- **INV-L5**: Teller referral deposits credit the correct referrer for the correct deposit, with no double-credit and no front-runnable referrer assignment. *Enforced by:* (need to verify in code — newly added). *Breakable if:* referrer is set after deposit lands, allowing front-running; or referrer can re-claim across mint events.

## Stage-B priority (next loop)
1. **B6** — Teller referral deposit (fewest auditor eyes; new feature; smallest scope).
2. **B1** — `redeemForBtc` mint/burn allowance check (recent guard addition; mint/burn paths are highest-impact).
3. **B3** — AssetRouter token-change race.
4. **B4** — NativeLBTC `_validateAndMint` refactor (removed parameter implies removed check; investigate).
5. **B5** — OPERATOR_ROLE consolidation (privilege creep).

## Risks / caveats
- 16 prior audits with broad coverage. **Duplicate risk: HIGH** by default. Each candidate must be checked against the relevant audit PDFs before submission.
- April 2026 OZ + Sherlock audits cover BaseLBTC/NativeLBTC/StakedLBTC. Any bug in those files needs to be in code post-audit OR a missed item.
- The `audit/oz-extra` branch may correspond to follow-up findings NOT yet published. If so, those are also off-bounty.
- "Vault $40k available" caps Critical payouts pragmatically — full $250k requires Lombard to top up the vault.
