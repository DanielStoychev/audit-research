# audit-research

Working notes from independent Web3 security research. Each subdirectory documents a separate target: scope mapping, invariant inventory, hypothesis generation, and verification or refutation against the live source.

Methodology is the same across targets:
1. Map the scope and prior-audit shelf (duplicate risk).
2. Enumerate invariants and entry points from the source.
3. Generate hypotheses keyed to vulnerability classes.
4. Verify each hypothesis by reading code end-to-end and, where reachable, building a PoC against the deployed or test-harness contracts.
5. Record refutations alongside confirmations.

## Targets

- [`bitflow-dlmm/`](./bitflow-dlmm/) — Bitflow Finance DLMM (Stacks / Clarity). End-to-end PoC for an active-bin manipulation primitive plus a missing cross-pool tolerance check in the liquidity router. Production reachability assessed and documented.
- [`ssv-network/`](./ssv-network/) — SSV Network v2.0.0 (Ethereum / Solidity). Restaking-layer staking module review focused on accumulator accounting and post-Quantstamp deltas.
- [`lombard-finance/`](./lombard-finance/) — Lombard LBTC (Ethereum + bridged). Yield-bearing-BTC review with full 16-audit duplicate-shelf calibration. Concluded as low-residual.
- [`stackingdao/`](./stackingdao/) — StackingDAO (Stacks / Clarity). Liquid-stacking protocol; documented hypothesis refutation and the un-audited surface that remains.

## What's here vs. what's not

The repository contains research artifacts: dossiers, hypothesis registers, invariant lists, and PoC scripts. It does not contain:
- private keys or any production credentials,
- non-public source or unreleased fixes,
- coordinated-disclosure material for unfixed vulnerabilities still under embargo with the affected team.

Where a finding has been responsibly disclosed but not yet fixed, the corresponding write-up is held back from this repo and provided privately on request.
