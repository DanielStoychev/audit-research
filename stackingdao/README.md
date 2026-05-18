# StackingDAO — research notes

Target: StackingDAO liquid-stacking protocol on Stacks (Clarity). Focus on `data-core-v3`, `stacking-dao-core-btc-v3`, `ststxbtc-token-v2`, `strategy-v4`, and the protocol-caller verification path.

## Files

- `dossier.md` — scope, deployed contracts, prior-audit map.
- `hypotheses.md` — hypothesis register with verification status.

## Status

H-SD1 (underflow DOS in `data-core-v3::get-stx-per-ststx`) was refuted on direct source inspection: the mint and reserve-credit are atomic within the same transaction on the BTC deposit path, closing the window the hypothesis required.

The remaining productive surface is `strategy-v4`: 147 lines, never externally audited, owns allocation math for LST routing. That is a high-leverage place to look in a liquid-stacking system because allocation bugs map directly to depeg or wrong-pool routing impact.
