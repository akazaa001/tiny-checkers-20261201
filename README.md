# tiny-checkers-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/akazaa001/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/akazaa001/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in under 4 KB of Python: bitboard move generation
with parallel-shift capture detection, negamax alpha-beta search with
a transposition table, principal-variation search, late-move
reductions, capture quiescence, killer/history move ordering, and a
piece-square evaluation with mobility, back-rank guard and separate
endgame tables, packed into `main.py` with an LZMA stub. It searches
to a fixed node budget — never a clock — so replays reproduce the
same moves.

## Run it

The engine talks to the make.fun env over HTTP:

    MAKEFUN_ENV_URL=<env url> python3 main.py

It plays each game the env serves (`POST /game`, then `POST /move`
with its chosen move) until the env reports the trial is done.
Python 3 standard library only; `main.py` is the whole engine.

<sub>Entered on [make.fun](https://make.fun/?ref=6ampry0e&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
