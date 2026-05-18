# StackingDAO Stage B — hypotheses

> Loop 10. All hypotheses target the never-audited in-scope contracts. Out-of-scope per
> Immunefi: oracle manipulation by third parties, 51%/governance, centralization risks
> (so admin abuse like 100% fee setting is OUT of scope).

## H-SD1 (REFUTED on Stage-C verification, 2026-05-18) — Underflow DOS in `data-core-v3::get-stx-per-ststx`
- **Targets invariants**: INV-SD2 (no underflow), INV-SD1 (rate consistency).
- **Affected code**: `contracts/version-3/data-core-v3.clar:19-29` (the entire `get-stx-per-ststx` function).
- **Mechanism**: `(stx-for-ststx (- total-stx-amount ststxbtc-supply ststxbtc-supply-v2))`. Clarity uint subtraction reverts on underflow. If `total-stx-amount < ststxbtc-supply + ststxbtc-supply-v2` at the call moment, the function reverts.
- **Reachability**: The function is called inside `try!` by every state-changing path in `stacking-dao-core-v6` (deposit at L124, withdraw-idle at L169, init-withdraw at L223) and in `direct-helpers-v4` at L217. A revert in `get-stx-per-ststx` propagates all the way out, DOSing every stSTX deposit and withdrawal.
- **Path to violation**: a mint path on the BTC side (`stacking-dao-core-btc-v3.clar`) that increments `ststxbtc-token-v2.totalSupply` before the corresponding STX is added to the reserve's `get-total-stx` return. The window depends on whether mint and reserve-credit are atomic in the same tx. Stage C must verify by reading `core-btc-v3`'s deposit path end-to-end.
- **Severity target**: depending on window duration:
  - Atomic (no window) → not exploitable.
  - Non-atomic (separate txs / multi-block) → **Critical-impact** (12-list item "Permanent freezing of funds" or "Block stuffing for profit" — but our case is "DOS of deposit/withdraw"). Critical = $100k cap. More realistic for this bug class: High = $20k.
- **Duplicate risk**: HIGH-ish. The 2025-01 ClarityAlliance audit covered `stacking-dao-core-btc-v1.clar` (predecessor). Need to read that audit's findings before submitting.

### Stage-C verdict (refutation)
Atomicity verified across all four ststxbtc-v2 supply-changing paths in `stacking-dao-core-btc-v3.clar`:
- **deposit** L120–121: STX → reserve FIRST, then mint ststxbtc-v2. `total-stx >= ststxbtc-v2` preserved at every observation point.
- **withdraw-idle** L171–173: STX out → user, then burn. Intra-tx window between these statements is not externally observable (no Clarity reentry from `request-stx-for-withdrawal` or `burn-for-protocol` back into `data-core-v3`).
- **init-withdraw** L212–213: `lock-stx-for-withdrawal` only updates a reservation counter (does not move STX out); ststxbtc-v2 is *transferred to the contract*, not burned. Both total-stx and ststxbtc-v2 supply are unchanged.
- **withdraw** L255–256: same shape as withdraw-idle. Atomic.
- `ststxbtc-migration-v1` (out of scope for this bounty, but checked): mints v2 while burning v1 1:1. Net total unchanged.
- `swap-ststx-ststxbtc-v2` (also out of scope): mint/burn in mirrored amounts.

Clarity prohibits direct/transitive reentrancy at the runtime level, so no fake-reserve or fake-staking-contract can observe the intra-tx window. The underflow is invisible.

## H-SD2 (FUTURE RISK / INFORMATIONAL) — Hardcoded ststxbtc v1+v2 references in pricing
- **Targets invariant**: INV-SD1.
- **Affected code**: `data-core-v3.clar:22-23` — `(contract-call? .ststxbtc-token get-total-supply)` and `.ststxbtc-token-v2`.
- **Mechanism**: When a future `ststxbtc-token-v3` is deployed and minted into, its supply is NOT subtracted from `total-stx-amount`. The `stx-for-ststx` term gets inflated → `stxPerStSTX` rate is inflated → stSTX holders redeem MORE STX than they're entitled to, effectively at the expense of stSTXbtc-v3 holders.
- **Reachability**: NOT YET reachable. v3 token doesn't exist on-chain.
- **Severity**: Informational today, but worth recommending a generic "registry-driven subtraction" pattern.

## H-SD3 (REFUTED) — Init-withdraw NFT off-by-one
- I initially suspected `(nft-id (unwrap-panic (.ststx-withdraw-nft-v2 get-last-token-id)))` returned `LAST minted id` while `mint-for-protocol` allocated `LAST+1`, producing a stored-data vs minted-NFT mismatch.
- **Verified by reading `ststx-withdraw-nft-v2.clar` lines 30+135**: `last-id` is initialized to `u100000` and is the **next id to mint**. The `mint-for-protocol` function mints at `var-get last-id` (NOT incremented before mint) and then sets `last-id = next-id = current+1`. So the data store in `set-withdrawals-by-nft nft-id` aligns with the minted NFT id. No off-by-one.
- Naming is misleading — `last-id` semantically means "next id" — but the code is correct.

## H-SD4 (LOW priority) — `subtract-direct-stacking-user` lets users alter pool/global accounting
- **Affected code**: `direct-helpers-v4.clar:167-173` exposes a public function where any user can subtract their own direct-stacking tally. The `(as-contract ...)` wrapper makes the inner `subtract-direct-stacking` see `contract-caller == direct-helpers-v4` (whitelisted protocol contract), bypassing the gate that would otherwise prevent direct user access.
- **Design**: Documented as intended — "User can stop or reduce direct stacking. To increase, a deposit is needed."
- **Possible exploit angle**: if `pool-amount < user's current-direct-amount` (because of inconsistent prior state), `stop-direct-stacking` underflows on line 149 — DOS for that user only. Not high impact.
- **Severity**: LOW / Informational.

## H-SD5 (REFUTED, with caveat) — Trait substitution attack via `reserve` parameter
- The trait-param functions `(deposit reserve ...)` and `(get-stx-per-ststx reserve)` allow ANY conforming contract.
- The `check-is-protocol (contract-of reserve)` gate happens AFTER the trait function is called (reads from `reserve.get-total-stx`).
- **Why bounded**: Clarity disallows direct/transitive call cycles (no reentrancy). The attacker's fake reserve can run arbitrary code BUT cannot call back into the StackingDAO contracts already in the call stack (core-v6, data-core-v3). Most other Stacking DAO contracts that a fake reserve might call (e.g., dao, ststx-token) have their own gates.
- **Remaining caveat**: if any public function on a third contract reachable from the fake reserve (e.g., `strategy-v4`, `direct-helpers-v4`, `dao`) lacks proper input validation AND doesn't itself appear in the call stack at that moment, the attacker could call it. Stage C should grep for any state-mutating public function in those contracts that doesn't already check `contract-caller`.

## H-SD6 (DESIGN / INFORMATIONAL) — `get-stx-per-ststx` is `define-public` not `define-read-only`
- **Affected code**: `data-core-v3.clar:19`.
- **Reason it's public**: `(contract-call? reserve-contract get-total-stx)` is not declared read-only in the trait, and `(contract-call? .dao check-is-protocol ...)` is also public. Clarity forbids `read-only` functions from calling non-read-only functions, so the price helper is forced to be public.
- **Implication**: callers of the price function (deposit, withdraw) cannot easily use it inside their own `read-only` views, AND the pricing function carries the security-properties of a state-mutating function (must propagate errors carefully). The `try!` chain in the callers does this correctly, so no direct bug. **Code quality / design** finding.

## H-SD7 (NOT YET INVESTIGATED) — Strategy v4 + commission-address binding
- `set-commission-address` is callable by any `check-is-protocol`-approved contract-caller. If the protocol whitelist includes a contract that exposes a function reachable by external users that proxies into `set-commission-address`, an attacker can change the commission destination. Requires a confused-deputy reach across the protocol contracts.
- Stage C task: grep all `check-is-protocol`-passing contracts for any public function that calls `set-commission-address` or analogous setters without restricting the actual caller.

## Stage-C ordering (next loop) — REVISED 2026-05-18

H-SD1 refuted. Remaining candidates ordered:

1. **NEW priority — `strategy-v4`** (RF-5). 147 LOC, never audited, allocation math. Allocation bugs are high-impact for LST protocols (Lido-style depeg, wrong-pool routing). Read this contract end-to-end next loop.
2. **H-SD7** — confused-deputy reach. Grep all whitelisted protocol contracts for public functions that proxy into `set-commission-address` or analogous admin setters in core-v6 / core-btc-v3. The check `contract-caller` lets ANY whitelisted-contract caller modify these — find one with weak input validation.
3. **H-SD5 caveat** — grep state-mutating public functions in `direct-helpers-v4`, `dao` for missing `contract-caller` checks.
4. **`data-core-v2` cross-check** vs ClarityAlliance 2025-01 — its `data-core-v1` predecessor was audited. Did the auditors note any patterns that v2 modifies?

---

## H-SD8 (REFUTED on Stage-B/C verification, 2026-05-18) — `strategy-v4` allocation math
- **Affected code**: `contracts/version-2/strategy-v4.clar` (147 LOC, never audited).
- **Investigation**: read entire file. Function inventory:
  - `perform-pool-delegation(pool, delegates-info)` — manager-only via `(asserts! (is-eq contract-caller (get-manager)) ...)`.
  - `set-manager(new-manager)` — gated by `check-is-protocol contract-caller`.
  - PoX/list helpers — read-only.
- **Findings**:
  - Manager-gated user path. Trusted role. Out of scope per Immunefi centralization carve-out.
  - `map` iteration over `delegates-info` (max 10) is well-formed. Shortest-list semantics make empty input a no-op (footgun, not exploit).
  - `try!` rolls back entire tx on helper failure — atomicity correct.
  - `delegate-contract` trait substitution is bounded by manager trust + delegates-handler-v1 internal checks.
  - `set-manager` asymmetric gate (any protocol contract can change manager) is a confused-deputy candidate — but no protocol-whitelisted contract has a user-callable function that proxies into it.
- **Verdict**: NO BUG. The contract is tight and well-scoped. The small surface area limits hiding spots.

---

## Bottom-line on StackingDAO (after Loops 9-12)

After 4 loops on StackingDAO covering 5 of 9 in-scope contracts (the never-audited ones plus partial reads of audited ones):
- 8 hypotheses generated.
- 0 confirmed exploits.
- 4 REFUTED (H-SD1, H-SD3, H-SD5, H-SD8).
- 2 design / informational only (H-SD2, H-SD6).
- 1 LOW priority self-DOS (H-SD4).
- 1 unverified (H-SD7 confused-deputy — pending grep).

The team has done careful work on the version-3 extension. Bugs are not where naive intuition expected them.

## Remaining surface to check before final pivot
- **H-SD7 grep** — quick to execute (1 loop). High-confidence refutation or surprise discovery.
- **`stacking-pool-v1`** (542 LOC, audited 2024-11 — 6 months ago, duplicate risk MEDIUM). Largest in-scope file. Did the team modify it post-audit?
- **`dao.clar`** (188 LOC, oldest in scope — covered by CoinFabrik 2023-11). The trust root of everything. A bug here is jackpot — but extremely unlikely given 2+ years of production usage.

## Cross-check vs prior audits (Stage D pre-bind, partial)
- ClarityAlliance 2025-01 covered `stacking-dao-core-btc-v1` and related BTC contracts. Need to read whether they noted the underflow-DOS pattern on a predecessor. If yes, the bug is documented and the v3 inherits the same — likely duplicate.
- ClarityAlliance 2024-11 covered v2 contracts, not v3. So `data-core-v3` (new in v3) was not in their scope.
- CoinFabrik 2023-11 is from the original protocol design, predates the BTC fork.
- ClarityAlliance 2025-06 covered `rewards-v5` and `ststxbtc-migration-v1` only.

The underflow risk pattern in pricing exists in `data-core-v2` (v3's predecessor). If `data-core-v2` is identical in this respect and was audited, that's a stronger duplicate signal.
