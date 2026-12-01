# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/yamamoto78/tiny-checkers-engine-v2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/yamamoto78/tiny-checkers-engine-v2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4,096 bytes of Python, written for make.fun's "The strongest checkers engine in 4 KB of Python" bounty. It plays 8x8 English draughts (OpenSpiel dialect: compulsory captures, multi-jumps, crowning ends the move, no flying kings) against the house ladder through the env at `MAKEFUN_ENV_URL`.

How it plays: bitboard move generator (full legal moves, compulsory captures, multi-jumps, crowning), alpha-beta search with iterative deepening to a fixed node budget (sized from the remaining clock, never from a wall clock), a transposition table, killer moves and a history table for ordering, quiescence that extends through every forced capture, and an evaluation of material (man 100, king 300) with piece-square tables plus a trade term. Deterministic: the same position always gets the same move.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -P -s main.py
```

`main.py` is the whole engine (Python 3.13 standard library only, 4,006 bytes). It serves each game from the env, searches, and sends its moves until the trial is over.

---

<sub>Entered on [make.fun](https://make.fun/?ref=zpha5r25&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
