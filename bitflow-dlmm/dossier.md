# Dossier — Bitflow Finance DLMM/HODLMM

## Overview
HODLMM = "High-throughput Orderbook-style Decentralized Liquidity Market Maker". A bin-based concentrated-liquidity DEX inspired by Trader Joe's Liquidity Book and Meteora's DLMM (both Solana). First non-EVM/Solana Clarity implementation of the design. Live on Stacks.

## Bounty (Immunefi)
- URL: https://immunefi.com/bug-bounty/bitflow/
- Smart contract: Critical $100,000 / High $20,000 / Medium $2,000 / Low $1,000.
- Web/App: Critical $25,000.
- KYC: **NOT REQUIRED.**
- PoC: required for all severities.
- Vault: not directly verified but bounty page shows program is funded.
- Bounty live since: November 26, 2025.

## In-scope contracts (10 total)
All deployed under `SP3ESW1QCNQPVXJDGQWT7E45RDCH38QBK9HEJSX4X` except token-stx:

| # | Contract | Role |
|---|----------|------|
| 1 | `dlmm-core-v-0-1` | Core: pool registration, liquidity, swap orchestration |
| 2 | `dlmm-swap-router-v-0-1` | Router for swaps |
| 3 | `dlmm-liquidity-router-v-0-1` | Router for liquidity ops |
| 4 | `dlmm-pool-trait-v-0-1` | Pool trait interface |
| 5 | `dlmm-pool-b-v-0-1` | Pool instance b |
| 6 | `dlmm-pool-c-v-0-1` | Pool instance c |
| 7 | `dlmm-pool-d-v-0-1` | Pool instance d |
| 8 | `dlmm-pool-g-v-0-1` | Pool instance g |
| 9 | `dlmm-pool-h-v-0-1` | Pool instance h |
| 10 | `token-stx-v-1-2` (SM1793C4R5PZ4NS4VQ4WMP7SKKYVH8JZEWSZ9HCCR) | SIP-010 wrapper for native STX |
| 11 | hodlmm.bitflow.finance | App / Web |

### Sizes confirmed
- `dlmm-core-v-0-1`: **2,101 LOC** (fetched directly from Stacks API).
- Total in-scope LOC likely 5,000-10,000.

## Critical-impact list (7 items)
- Direct theft of user funds at-rest or in-motion (excluding unclaimed yield).
- Permanent fund freezing.
- Protocol insolvency.
- Retrieval of sensitive server data.
- Unauthorized state-modifying actions on behalf of users.
- Malicious wallet interactions (param modifying, address substitution).

## High-impact list (4 items)
- Governance voting manipulation.
- Theft of unclaimed yield.
- Permanent freezing of unclaimed yield.
- Temporary fund freezing.

## Medium-impact list (1 item)
- Smart contracts unable to operate due to insufficient token funds.

## Out of scope
- Tokens not from SPQC38PW542EQJ5M11CR25P7BS1CA6QT4TBXGB3M.
- Oracle issues (excluding manipulation/flash-loan).
- 51% / economic governance attacks.
- Liquidity impacts, Sybil, centralization.
- Phishing / social engineering.

## Prior audits — DUPLICATE-RISK UNIVERSE (per Immunefi rules)

Published list at `docs.bitflow.finance/bitflow-documentation/resources/audits`:

| Date | Firm | Scope | Relevance to v-0-1 DLMM |
|------|------|-------|--------------------------|
| 2023-06-08 | StrataLabs | StableSwap (3 contracts) | None — different product |
| 2023-12-26 | CoinFabrik | LP Token / DEX / Rewards / Stacking | None — different product |
| 2024-06-17 | ClarityAlliance | XYK AMM | None — different AMM model |
| 2024-09-25 | ClarityAlliance | Stableswap | None — different product |
| 2024-09-30 | ClarityAlliance | Stableswap Staking | None — different product |
| 2025-03-13 | ClarityAlliance | Stableswap Midpoint | None |
| 2025-04-25 | ClarityAlliance | Stableswap Midpoint Upgrade | None |

**🔥 KEY FINDING: NONE of the published audits cover DLMM contracts.** The v-0-1 DLMM deployed and bountied contracts have NO PUBLIC AUDIT.

### Caveat on private audits
ClarityAlliance branding appears in the v-1-1 GitHub repo's commit history (`audit/ca-fixes-2` merged Dec 15, 2025), suggesting CA audited the in-development v-1-1 (NOT v-0-1). Whether v-0-1 had a private CA audit is unknown — would need to ask the team or get the report. If a private audit exists with documented findings, those would still count as excluded by Immunefi's "previous audits" clause.

**Working assumption**: v-0-1 has had at most a private audit; public-knowledge duplicate risk is LOW.

## v-1-1 audit-fix commit history (informational)

The GitHub repo `bitflowfinance/bitflow-dlmm` contains v-1-1 (not bountied). Recent audit-fix commits I inspected:

| Commit | Patch | Already in v-0-1? |
|--------|-------|-------------------|
| `1a29605` Sep 15 — `validate initial-price during pool creation` | Adds `(asserts! (> initial-price u0) ...)` | YES (line 1126 of v-0-1) |
| `a900478` Sep 15 — `validate variable fees when creating pool` | Removes hardcoded `u0` for x/y variable-fee | YES (v-0-1 already reads from pool-data) |
| `52275fd` — `update hash length check in 'add-verified-pool-code-hash'` | `(is-eq (len hash) u32)` instead of `(> (len hash) u0)` | n/a — v-0-1 param is `(buff 32)` so type-enforced |

So three "easy backport" hopes refuted on v-0-1. v-0-1 is actually tighter than v-1-1 was during development. **Need to find native v-0-1 bugs, not backport patches.**

## Architecture (working model — to be refined Stage B)

DLMM (Liquidity Book / Meteora-style):
- **Liquidity is binned**: discrete price-range "bins" indexed by integer `bin-id`.
- Each bin has its own X/Y token amounts. Active bin determines current price.
- LPs deposit liquidity at chosen bins (range of bin-ids).
- Swaps "consume" bins in order (active bin first, then adjacent bins as price moves).
- Fees: protocol-fee, provider-fee, variable-fee (dynamic based on volatility).
- Each pool implementation (b, c, d, g, h) is presumably a different bin-step or token-pair variant.
- The CORE contract orchestrates; pool contracts hold per-pool state.

## Known-vulnerability classes for bin-based DEXes (from EVM/SOL prior art)
- Active-bin index drift after swap (off-by-one).
- Bin reserve accounting mismatch (X+Y bin balances diverge from claimed liquidity).
- Fee accumulator rounding (small drains accumulate per-LP).
- Pool creation with degenerate parameters (bin-step 0, etc.).
- Swap-through-empty-bins (skipping bins with 0 liquidity — bin-id arithmetic edge case).
- Migrate-liquidity griefing (moving liquidity into illiquid bins).
- LP token totalSupply vs underlying mismatch.
- Token-direction restriction bypass.
- "Veridical" pricing oracle manipulation if other protocols use bin prices.

## 5 invariants (Stage A exit gate)

- **INV-BF1**: For every pool, `sum over bins (bin.X) == pool.totalX` and `sum over bins (bin.Y) == pool.totalY`. *Breakable if:* swap/add/withdraw doesn't update per-bin and pool-total consistently.
- **INV-BF2**: `active-bin-id` always points to a bin with positive liquidity OR the bin closest to last swap. After a swap that exhausts bins, the active-bin moves to the next bin with liquidity. *Breakable if:* active-bin can be set to an empty bin or skipped past a bin with liquidity.
- **INV-BF3**: For every swap, the user pays at least the expected output AND fees are deducted before user receives. No path skips fee accounting. *Breakable if:* fee subtraction can be evaded via bin boundary, or rounding direction favors the swapper.
- **INV-BF4**: `add-liquidity` mints LP tokens proportional to deposit value at current bin prices. `withdraw-liquidity` burns LP tokens for proportional underlying. *Breakable if:* mint or burn ratio is wrong; or if minting at a degenerate bin price allows free LP shares.
- **INV-BF5**: A pool created via `create-pool` cannot be re-initialized with new parameters. Initial-price, bin-step, token addresses are immutable post-creation. *Breakable if:* any setter exists that mutates these post-creation; or if create-pool can be called multiple times for the same (token-x, token-y) pair allowing pre-mining of a malicious pool.

## Stage-B priorities for next loop
1. **`dlmm-core-v-0-1` swap math + active-bin updates** — primary swap path. INV-BF2 + INV-BF3.
2. **`dlmm-pool-trait-v-0-1` + one concrete pool instance** to understand per-pool storage layout.
3. **Liquidity add/withdraw flow** in core + a pool contract. INV-BF1 + INV-BF4.
4. **`create-pool` access control** — is creation permissioned? What's the hash-verification gate (the `verified-pool-code-hashes` mechanism)?
5. **`token-stx-v-1-2`** — STX wrapper. Mint/burn semantics, fee paths.

## Risks / caveats
- Unknown private audit history (the v-0-1 might have had a private CA review).
- 5,000-10,000 LOC across 9 contracts = larger surface than StackingDAO. Multi-loop investment.
- Bin-based DEX math is the same on Clarity as on EVM/Solana, but Clarity's lack of float / fixed-point handling can introduce unique rounding bugs.
- "Pool instances b, c, d, g, h" — these are MULTIPLE deployed pools. If they share a common bug, multi-pool impact.

## Stage A close-out
- Repo material: `evidence/bitflow-dlmm/` (v-1-1 source for reference).
- Deployed source: `evidence/bitflow-deployed/dlmm-core-v01.clar` (2,101 LOC, fetched via Stacks API).
- 5 invariants drafted.
- 9 contracts catalogued; 2,101 LOC quantified for the largest one.
- Three v-1-1 audit-fix backport candidates REFUTED on v-0-1.
- DLMM has zero published audits — the strongest signal so far.
