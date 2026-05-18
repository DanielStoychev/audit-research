# SSV Network v2.0.0 — research notes

Target: SSV Network v2.0.0 (Ethereum, Solidity). Focus on the staking module (`SSVStaking.sol`, `SSVDAO.sol`, `SSVClusters.sol`, `ProtocolLib.sol`) and the post-Quantstamp delta.

## Files

- `dossier.md` — scope, addresses, prior-audit map.
- `invariants.md` — invariant inventory.
- `entry-points.md` — public-function catalogue.
- `diff-catalogue.md` — post-Quantstamp diff with audit coverage flags.
- `prior-art-calibration.md` — Solodit-style calibration of similar past findings.
- `hypotheses.md` — hypothesis register with verification status.
- `reasoning.md` — derivation notes.

## Status

H-1 (DAO ETH revenue locked during a zero-supply window) was investigated end-to-end. The team's own Echidna suite affirmatively tests "no user accrues from a zero-cSSV window," which establishes the locked-fees outcome as accepted behaviour, not as an oversight. H-1 is retained as research documentation, not pitched as a submission.

The productive surface is the post-Quantstamp diff: deltas the published audit explicitly did not re-validate, treated under a differential-review lens.
