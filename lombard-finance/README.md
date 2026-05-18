# Lombard Finance LBTC — research notes

Target: Lombard LBTC core and bridged contracts (Ethereum + L2s). The protocol is yield-bearing BTC with a multi-chain mint/burn surface.

## Files

- `dossier.md` — scope, addresses, prior-audit map (16 reports).
- `hypotheses.md` — hypothesis register, all refuted or ruled out.

## Status

This target was assessed and de-prioritised. The 16 prior audit reports cover the residual surface in depth, and the remaining un-audited deltas are either refactors with no new attack surface or operations already addressed by acknowledged-but-unfixed findings (which a bounty programme treats as out of scope).

The notes are retained because the duplicate-shelf calibration itself is useful: protocols with 10+ prior audits are usually a poor bug-bounty target, and this folder is a worked example of how to confirm that quickly rather than burning weeks on Stage C.
