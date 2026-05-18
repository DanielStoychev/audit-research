# Bitflow DLMM — Stage B hypotheses (Loop 15)

> Hunting against `dlmm-core-v-0-1` (2,101 LOC, deployed source fetched via Stacks API at `evidence/bitflow-deployed/dlmm-core-v01.clar`).

---

## H-BF1 — Free active-bin walking through empty bins (STRONGEST LEAD)

### Statement
A caller can shift the pool's `active-bin-id` by ±1 per swap call WITHOUT moving any tokens, WITHOUT paying any fees, whenever the active bin happens to have `(x-balance == 0 AND y-balance == 0)`. By chaining N such calls across N consecutive empty bins, the attacker walks the pool's "current price" marker N positions away from where liquidity actually sits.

### Targets invariant
INV-BF2 (active-bin always points at the bin closest to last real swap or with positive liquidity).

### Affected code
`dlmm-core-v-0-1.clar`:

**`swap-x-for-y`** (line 1220):
- Line 1253: `(initial-bin-balances-empty (and (is-eq x-balance u0) (is-eq y-balance u0)))`.
- Line 1282-1284:
  ```
  (updated-active-bin-id (if (and (or (is-eq updated-y-balance u0) initial-bin-balances-empty) (> bin-id MIN_BIN_ID))
                             (- bin-id 1)
                             bin-id))
  ```
- Line 1302-1304: `transfer` of x-token guarded by `(and (> updated-x-amount u0) (not initial-bin-balances-empty))` → SKIPPED when empty.
- Line 1307-1309: y-token transfer same guard → SKIPPED.
- Line 1312-1316: protocol-fee update guarded by `(> x-amount-fees-protocol u0)` → SKIPPED (fees compute to 0 when amount = 0).
- Line 1319-1321: `update-bin-balances` guarded → SKIPPED.
- **Line 1324-1326**: `set-active-bin-id` guarded ONLY by `(not (is-eq updated-active-bin-id active-bin-id))`. **Not gated by initial-bin-balances-empty.** → STILL FIRES.

**`swap-y-for-x`** (line 1365): mirror logic. Line 1427-1429 walks active-bin UP by 1 instead of DOWN; same no-op-but-shift pattern.

### Mechanism
When `initial-bin-balances-empty` is true:
- `max-x-amount = ceil(0 * SCALE / bin-price) = 0`
- `updated-max-x-amount = 0`
- `updated-x-amount = min(x-amount, 0) = 0`
- All `dx`, `dy`, fee amounts = 0
- All transfer / balance-update / fee-update guards skip
- BUT `updated-active-bin-id != active-bin-id` (shifted by ±1)
- `set-active-bin-id` IS called → state mutation

### Preconditions
1. `bin-id == active-bin-id` (caller must reference the current active bin).
2. `active bin has x = 0 AND y = 0`.

When can precondition (2) hold?
- After all LPs at the active bin withdraw their liquidity.
- After a pool migration where balances haven't been moved to the new bin yet.
- After move-liquidity drains active bin entirely.

Real-world realization: in a sparse DLMM (LP positions clustered at a few bins, with gaps), the active bin can legitimately become empty when LPs exit.

### Attack chain
1. Pool's active bin = B (empty, x=0, y=0).
2. Adjacent bins B-1, B-2, …, B-k also empty (no LP coverage).
3. Bin B-k-1 has liquidity at price `p_new` materially different from price at B (= `p_old`).
4. Attacker (zero-balance) sends k calls to `swap-x-for-y` with `x-amount = 1`:
   - Each call: passes `bin-id == active-bin-id` check, hits empty-bin branch, no transfers, active-bin shifts by -1.
5. After k calls, active-bin = B - k. Reports price `p_new` (or the price at the next-to-last empty bin).
6. The pool's stated "current price" is now `p_old` reported as `p_new`, even though no actual swap happened.

### Realistic impact framing for Immunefi tiering
- **Direct theft (Critical)**: not directly. No tokens flow to the attacker.
- **Theft of unclaimed yield (High)**: arguable if the active-bin position is used in fee accrual or LP-share computations and shifts cause re-attribution of accrued fees. Need to verify.
- **Permanent fund freezing (High)**: no — anyone can shift further or LPs can add to a new active bin to restore.
- **Temporary fund freezing (High)**: weak — users trying to swap at the "expected" bin would fail the `bin-id == active-bin-id` check after shift, forcing them to discover the new active-bin. Mild UX disruption, not really freezing.
- **Unauthorized state-modifying actions on behalf of users (Critical)**: maybe — the shift modifies pool global state. But "on behalf of users" is the questionable angle since no specific user's funds are touched.
- **Smart contracts unable to operate due to insufficient token funds (Medium)**: not the right framing.

Most defensible severity: **MEDIUM** ($2k flat) framed as "anyone can desync `active-bin-id` from the actual liquidity distribution at zero cost, distorting the pool's reported state." A **HIGH** ($20k) argument requires demonstrating a concrete attack on a downstream consumer of the active-bin price (e.g., add-liquidity at a wrong bin, oracle-style misuse).

### Confidence
- Path verified by reading source. The skip-guards on transfers + non-skip on `set-active-bin-id` are clearly visible.
- Exploitability conditional on empty-bin precondition. Need to verify (a) how often this state arises in production pools, and (b) downstream consumers of `active-bin-id`.

### Stage-C plan
1. Verify the active-bin can reach the empty state from a realistic deployment scenario:
   - Fetch one of the deployed pool instances (`dlmm-pool-b-v-0-1`) via Stacks API.
   - Read the bin map and find any pool where active-bin is currently empty.
   - If none, simulate: create pool, do swap-y-for-x to drain x of active bin, then have LP withdraw the y side.
2. Write a Clarinet test reproducing the chain.
3. Trace downstream consumers of `active-bin-id` in:
   - `add-liquidity` (line 1510 — not yet read).
   - `withdraw-liquidity`.
   - `move-liquidity`.
   - Routers (`dlmm-swap-router-v-0-1`, `dlmm-liquidity-router-v-0-1`).
   - The `get-bin-price` function used as a price reference.
4. Check whether any other Bitflow contract reads `pool.active-bin-id` as a price oracle.

### Duplicate risk
- No public DLMM audit. Unknown private audit history.
- The v-1-1 `audit/ca-fixes-2` commits I reviewed do NOT contain a fix matching this pattern (the empty-bin set-active-bin-id is unchanged between v-0-1 and v-1-1, per spot-check).
- **Duplicate risk: LOW–MEDIUM** pending v-1-1 swap-x-for-y comparison.

---

## H-BF2 — Active-bin shifts on NORMAL drain too (informational)

Same line 1282-1284: when `updated-y-balance == 0` (the swap drained y completely), active-bin shifts down by 1. This is INTENDED design — when y is exhausted at active bin, move to next bin to allow further swaps.

Not a bug per se, but combined with H-BF1: an attacker can:
1. Do a real swap-x-for-y that drains the active bin's y. Active-bin shifts down to B-1.
2. If B-1 was already empty (legitimate sparse-LP scenario), H-BF1 applies — attacker walks further with subsequent no-op calls.

So H-BF1 is reachable not just from "LPs withdrew" but also from "natural swap exhausted the active bin AND the adjacent bin happens to be empty."

---

## H-BF3 — `max-x-amount` ceiling rounding (informational, NOT a bug)

Line 1260: `(max-x-amount (/ (+ (* y-balance PRICE_SCALE_BPS) (- bin-price u1)) bin-price))` — CEIL division. Attacker pays up to 1 unit MORE x to drain the bin, gets the same dy = y-balance. Loss capped at ~1 unit-of-x per drained bin. Protocol-favored rounding. Standard DEX design. Not a bug.

---

## H-BF4 — Fee accumulator math (REFUTED on inspection)

Lines 1267-1271: `fees-provider = fees-total - fees-protocol - fees-variable`. By `floor` subadditivity (`floor(a*p/S) + floor(a*v/S) <= floor(a*(p+v)/S) <= floor(a*(p+v+pr)/S) = fees-total`), the subtraction never underflows. Safe.

---

## Stage-C ordering (next loop)
1. **H-BF1 verification** — read `add-liquidity` (line 1510+) and the pool contract to confirm active-bin is consumed by other paths in a way that creates a concrete attack.
2. Cross-check v-1-1 (`audit/ca-fixes-2` HEAD) to confirm the same pattern survives the audit. If it's been silently fixed in v-1-1, the v-0-1 bug is real and the v-1-1 fix is the team's tacit acknowledgment.
3. If H-BF1 lands a confirmed High or Medium, draft the Foundry-equivalent Clarinet PoC.
