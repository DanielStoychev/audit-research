# Dossier — StackingDAO (Stacks / Clarity)

## Overview
StackingDAO is Lido-style liquid stacking for Stacks. Users lock STX (or BTC via a wrapped form) and receive `stSTX` / `stSTXbtc` receipt tokens that accrue PoX BTC yield while remaining liquid. Built in Clarity on the Stacks blockchain.

## Bounty (Immunefi)
- URL: https://immunefi.com/bug-bounty/stackingdao/
- **Smart contract**: Critical $100,000 / High $20,000.
- **Web/App**: Critical $25,000.
- KYC: **not required** (rare and useful).
- PoC: required for all severities.
- Out-of-scope: third-party oracle issues, 51% / governance attacks, already-exploited bugs, leaked-cred attacks, stablecoin depeg not caused by bugs, social-eng / phishing.
- Critical-impact list: 12 items including direct theft, permanent freezing, protocol insolvency, state-modifying authenticated actions on behalf of users, gov-token loss-of-influence, etc.

## Repo
- URL: https://github.com/StackingDAO/contracts
- HEAD on clone: latest main (cloned 2026-05-18)
- Latest commit subjects: `fix: update test suite`, `fix: withdrawals`, `fix: ststxbtc-token-v2`, `feat: stSTXbtc contracts and audit`, `feat: audit reports`.
- Test framework: Clarinet + Vitest.

## In-scope contracts (Clarity, 9 files, **2,325 LOC total**)

| Path | LOC | Added (per Immunefi) | Audit coverage |
|------|-----|----------------------|----------------|
| `contracts/core/dao.clar` | 188 | 2024-05-15 | CoinFabrik 2023-11 *(possibly)* |
| `contracts/version-2/data-pools-v1.clar` | 196 | 2024-05-15 | ClarityAlliance 2024-11 ✓ |
| `contracts/version-2/stacking-pool-v1.clar` | 542 | 2024-05-15 | ClarityAlliance 2024-11 ✓ |
| `contracts/version-2/strategy-v4.clar` | 147 | 2024-05-15 | **NEVER AUDITED** (only v0/v2/v3 covered) |
| `contracts/version-3/data-core-v2.clar` | 161 | 2025-07-10 | possibly ClarityAlliance 2025-01 |
| `contracts/version-3/data-core-v3.clar` | 40 | 2025-07-10 | **NEVER AUDITED** |
| `contracts/version-3/direct-helpers-v4.clar` | 273 | 2025-07-10 | **NEVER AUDITED** (v1 audited 2024-11) |
| `contracts/version-3/stacking-dao-core-v6.clar` | 403 | 2025-07-16 | **NEVER AUDITED** (v2 audited 2024-11; v4 mentioned in 2025-01) |
| `contracts/version-3/stacking-dao-core-btc-v3.clar` | 375 | 2025-07-16 | **NEVER AUDITED** (btc-v1 audited 2025-01) |

### Never-formally-audited in-scope LOC: ~1,238 lines (≈ 53% of total scope)

This is the real signal. The team has rolled major version bumps (v4 strategy, v6 core, btc-v3, helpers-v4, data-core-v3) AFTER the most recent dedicated audit, and the most recent audit (June 2025) only covered `rewards-v5.clar` and `ststxbtc-migration-v1.clar` — neither in current bounty scope.

## Prior audits (full inventory)
| Date | Firm | Scope covered | Relevance to current bounty |
|------|------|---------------|------------------------------|
| 2023-11 | CoinFabrik | early version (stdao-token, strategy-v0, etc.) | only `dao.clar` plausibly carried forward |
| 2024-11 | ClarityAlliance | v2 contracts including data-core-v1, data-pools-v1, direct-helpers-v1, stacking-dao-core-v2, stacking-pool-v1, strategy-v2/v3 | ~30% of current in-scope LOC |
| 2025-01 | ClarityAlliance | BTC LST contracts; stacking-dao-core-v4, stacking-dao-core-btc-v1, etc. | predecessors of current btc-v3 and core-v6 |
| 2025-06 | ClarityAlliance | rewards-v5, ststxbtc-migration-v1 only | NOT in current bounty scope |

## Architecture (high-level)
- `stacking-dao-core-v6.clar` — primary entry point for STX deposits/withdrawals → mints `stSTX` token.
- `stacking-dao-core-btc-v3.clar` — primary entry point for BTC-yield deposits → mints `stSTXbtc` token.
- `direct-helpers-v4.clar` — helpers for "direct stacking" path (user picks a specific pool).
- `data-core-v2.clar` / `data-core-v3.clar` — read-helpers for exchange-rate math and NFT-withdrawal storage.
- `data-pools-v1.clar` — pool registry (whitelist of approved Stacks PoX pools).
- `stacking-pool-v1.clar` — pool-signer logic for delegated stacking.
- `strategy-v4.clar` — allocation strategy (decides how much STX goes to which pool).
- `dao.clar` — governance and access control (the `check-is-protocol` gate used everywhere).

## Clarity-specific bug classes (Modern Surfaces Module — analogue)
Since I don't have a Clarity-specific skill file, here is the working class list to hunt against:

- **Trait substitution**: any function taking a `<trait>` parameter accepts ANY contract implementing that trait. Verify `check-is-protocol` or equivalent allow-listing gates the substitution.
- **Underflow reverts (DOS)**: Clarity uint subtraction reverts on underflow. A subtraction `(- a b)` where attacker can push `b > a` is a DOS vector.
- **`as-contract` vs `tx-sender`**: `tx-sender` is the original caller; inside `as-contract` it's the current contract. Confusion = privilege bug.
- **Post-conditions vs internal balance accounting**: Stacks transactions can attach post-conditions externally; internal contract logic should not rely on them.
- **Read-only function abuse for state-write paths**: `read-only` functions must not call public functions. Verify.
- **NFT/FT minting under wrong principal**: `ft-mint?` and `nft-mint?` require the right asset-defining contract to call them.
- **Trait reference upgrade**: a contract that holds a trait reference can be upgraded via DAO to point to a new contract. Verify allow-listing is per-version.
- **Reserved principal addresses**: SP000000... and the contract's own principal have special semantics.
- **`stx-transfer?` post-conditions**: outbound STX transfers should be from the contract's principal under `as-contract`.

## 5 invariants (Stage A exit gate)

- **INV-SD1**: `stSTX.totalSupply * stxPerStSTX == totalStxHeldByReserve - stSTXbtc.totalSupply (v1) - stSTXbtc.totalSupply (v2)` at every block. Enforced by `data-core-v3::get-stx-per-ststx` math. *Breakable if:* a future `stSTXbtc-v3` token gets minted that this calculation doesn't subtract (new version handles only v1+v2); or the reserve's `get-total-stx` returns a stale/lagging value; or `ststx-supply == 0` returns the wrong default `DENOMINATOR_6` while protocol has STX in reserve.
- **INV-SD2**: Any subtraction `(- total-stx-amount ststxbtc-supply ststxbtc-supply-v2)` must hold `total-stx-amount >= ststxbtc-supply + ststxbtc-supply-v2`. Otherwise reverts (DOS). *Breakable if:* the BTC-side mint path can outrun the STX-side deposit settlement, making the BTC supplies temporarily exceed total STX reserve.
- **INV-SD3**: Only contracts whitelisted in `dao::check-is-protocol` may call privileged paths. Verify each public function in the in-scope contracts enforces the gate AND that the gate-check uses the right principal (caller vs tx-sender vs contract-of). *Breakable if:* any gated function uses `tx-sender` when it should use `contract-caller`, or vice versa.
- **INV-SD4**: For every user deposit of N STX, the user receives exactly `N / stxPerStSTX` stSTX. No more, no less. Enforced by core-v6's deposit logic. *Breakable if:* rounding in either direction is asymmetric (e.g., floor on mint but ceil on burn), or if a stale `stxPerStSTX` is used pre-update.
- **INV-SD5**: Withdrawal NFTs encode the exact STX amount due. Burning the NFT releases exactly that STX (less fees). *Breakable if:* the NFT can be created in a state inconsistent with the contract's burn-side accounting; or if the cycle-unlock math can be wrong by one period.

## Entry points (Clarity = public function = `define-public`)
I have not yet enumerated every `define-public`. Stage B (next loop) will catalogue them per file. For now:

- `stacking-dao-core-v6`: deposit, withdraw, init-withdraw, NFT mint/burn, claim — main user paths.
- `stacking-dao-core-btc-v3`: BTC-yield equivalent paths.
- `direct-helpers-v4`: pool-targeted deposit/withdraw helpers.
- `data-core-v3`: `get-stx-per-ststx` is `define-public` (not read-only — UNUSUAL for a price helper; this is worth investigating).
- `dao`: `check-is-protocol` (read-only) plus governance setters.
- `strategy-v4`: rebalance / allocation calls.

## Stage-A immediate red flags (for Stage B priority)

### RF-1: `data-core-v3::get-stx-per-ststx` is `define-public`, not read-only
The function reads cross-contract state (multiple `contract-call?`s) and calls `dao::check-is-protocol`. Being `define-public` means it can modify state IF its callees do — but per its definition, it should be pure read math. Why public? Possibly because Clarity disallows `contract-call?` from `read-only` functions when the callee isn't `read-only` itself. But `get-total-supply` and `get-total-stx` should be read-only. Need to verify each callee.

If the function ACTUALLY modifies state somewhere in the chain (via a non-read-only `get-total-stx`), that's a price-manipulation surface.

### RF-2: Hardcoded `ststxbtc-token` and `ststxbtc-token-v2` references in `data-core-v3`
The exchange-rate function explicitly subtracts BOTH v1 and v2 supplies. A future v3 token would not be subtracted, inflating the rate for stSTX holders at the expense of stSTXbtc holders. Whether `data-core-v3` is the LIVE one or if there's already a `data-core-v4` (out-of-scope) is the immediate question.

### RF-3: Underflow DOS on the exchange-rate math
If `total-stx-amount < ststxbtc-supply + ststxbtc-supply-v2` at any moment (e.g., during a redemption-in-flight or settlement gap), `get-stx-per-ststx` reverts. Any caller depending on it (e.g., deposit, withdraw) reverts. Net effect: a single timing race could block the protocol's core paths.

### RF-4: `stacking-dao-core-v6` (403 LOC) and `stacking-dao-core-btc-v3` (375 LOC) — never audited
These are the main user-facing contracts. Together they're 778 LOC of post-audit code. Highest leverage for finding novel bugs.

### RF-5: `strategy-v4` (147 LOC) — never audited
Strategies decide allocation across pools. A bug here directs user funds to wrong pools or in wrong amounts.

## Stage-B priorities (next loop)
1. **RF-3 (underflow DOS in data-core-v3)** — small, isolated, easy to PoC. Verify whether the timing race is reachable.
2. **RF-4 → core-v6 deposit/withdraw math** — main user paths, never audited.
3. **RF-4 → core-btc-v3** — BTC equivalent.
4. **RF-5 → strategy-v4** — allocation math.
5. **dao::check-is-protocol gate verification** — every privileged path.

## Risks / caveats
- Clarity is a new language for me. I will lean on the user (if available) to validate Clarity-specific semantics. Patterns from Solidity audits DO translate but with adjustments.
- Bounty pool ($100k crit) is meaningful but vault balance not confirmed — typical pattern is crit-capped at vault. Verify before submission.
- The protocol has ~$80M+ TVL on Stacks (rough order of magnitude from public stats). Real economic gravity.
