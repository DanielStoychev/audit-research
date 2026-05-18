# Bitflow Finance DLMM — research notes

Target: `dlmm-core-v-0-1`, `dlmm-pool-trait-v-0-1`, `dlmm-pool-b-v-0-1`, `dlmm-swap-router-v-0-1`, `dlmm-liquidity-router-v-0-1` (Stacks Clarity, deployed as `SP3ESW1QCNQPVXJDGQWT7E45RDCH38QBK9HEJSX4X.*`).

## Files

- `dossier.md` — scope, deployed addresses, prior-audit map, duplicate-risk universe.
- `hypotheses.md` — hypothesis register with verification status.
- `run-poc.mjs` — Clarinet-SDK reproducer for the active-bin manipulation primitive against the team's own contracts (`dlmm-core-v-1-1`). Demonstrates that an attacker with zero token balance can shift `active-bin-id` by ±1 by calling `swap-y-for-x` against an empty active bin.
- `run-poc-v4.mjs` — second-stage PoC attempting to chain the primitive into LP-fund redirection via `move-relative-liquidity-multi`. Documents the redirect path and the conditions under which it fires.
- `poc-execution-log.txt` — captured execution trace from `run-poc.mjs`.

## Reproduction

```
git clone https://github.com/bitflowfinance/bitflow-dlmm
cd bitflow-dlmm/clarity
npm install
clarinet deployments generate --simnet --no-batch
cp <this-dir>/run-poc.mjs scripts/
node scripts/run-poc.mjs
```

A small mock-pool fix is required so the test mocks return the `core-address` field the router expects. The fix is local to test infrastructure and does not touch the production contracts.

## Status

The active-bin manipulation primitive is real and reproducible against `dlmm-core-v-1-1`. The same code shape exists in deployed `dlmm-core-v-0-1` at lines 1324-1326 and 1469-1471. Production reachability depends on a gap bin existing within tolerance of the active bin; a snapshot of `dlmm-pool-b-v-0-1` at block height ~949926 did not show such a gap within ±175 of active, so the bug is not currently exploitable on that specific pool but the precondition can recur as LP distributions change.

The cross-pool router functions (`add-relative-liquidity-multi`, `withdraw-relative-liquidity-multi`, `move-relative-liquidity-multi`) lack the optional `active-bin-tolerance` parameter that their same-pool siblings expose. This is the consumer-side gap that makes the manipulation primitive economically meaningful when its precondition is reachable.

Findings have been shared privately with the Bitflow team.
