# tiny-checkers-01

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
