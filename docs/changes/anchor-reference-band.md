# Anchor-heavy reference, wider execution band, stronger challenger

Candidate change against head f83ba547 (not yet submitted: the desk campaign
was paused at kickoff, and the local paired gain is below the calibrated gate).

- `strategy/index.js`: ANCHOR_W 0.35 -> 0.75 (anchor sleeve carries more of the baseline book).
- `strategy/joint-book.js`: REFERENCE 55 -> 85 (final book stays closer to the reference book).
- `strategy/execution.js`: BAND 1.4 -> 2.8 (wider no-trade band, less fee bleed).
- `strategy/challenger.js`: CHAL_GAMMA 3.5 -> 2 (challenger sleeve less risk-averse).

Local paired eval (128 paths: 32 public samples + 32 mirrored + 64 symbol-permuted,
head vs candidate through tools/engine.mjs): head Sharpe 6.73, candidate 6.94,
delta +0.217, SE 0.061, mean book move 0.085 (limit 0.10), mean gross 0.577,
delta at 2x costs +0.288, peek ic_hour 0.003. Public samples are in-sample and
the public prior is easier than the check's (head 6.70 on samples vs 4.48 on the
2026-12-24 check), so this delta is not evidence the check would credit it.
