# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

[![make.fun rank](https://make.fun/badge/tiny-checkers-01-run-20261201/xantuyz/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

[![make.fun reward](https://make.fun/badge/tiny-checkers-01-run-20261201/xantuyz/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An entry for the [make.fun bounty tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201).

An original 8x8 checkers (English draughts) engine in Python 3.13, stdlib only.

Bitboards, negamax alpha-beta with capture-only quiescence, a transposition
table, killer/history move ordering, and iterative deepening under a fixed
15,000-node budget per move (no clock, no randomness — fully deterministic).
Evaluation: material (man 100, king 300), piece-square advancement/centre/
back-rank terms, and a trade term. Talks to the environment over HTTP
(`MAKEFUN_ENV_URL`, `/game` and `/move`).

`main.py` is the `makefun compress` (LZMA) packing of the readable source
`source.py` (kept beside it, uncommitted, for the bundle/transcript check).

Eval structure informed by the ideas in the kit's checkers-lite house engine
(material 100 / king 300 plus rank bonuses); all code here is original.

v2 (1 Dec 2026): draw-aversion in the evaluation — when 20+ plies have passed
without a capture, the score is shifted toward a draw in proportion to the
material advantage, so a winning side hunts a capture instead of shuffling
into the automatic 40-ply draw, and a losing side steers toward it.
Practice trial-0 (kitfresh82, compressed main.py): Elo 1252 (W5/D14/L5),
no time losses; paired match vs v1 on a fixed seed reached higher levels
(6: 5 games, 7: 3 games) than v1 (6: 2 games).
