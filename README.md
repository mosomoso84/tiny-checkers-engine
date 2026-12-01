# Tiny checkers engine (make.fun tiny-checkers-01)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mosomoso84/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mosomoso84/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB Python checkers engine (English draughts, OpenSpiel dialect): padded-array
move generation, negamax alpha-beta with iterative deepening, a transposition
table, killer moves and a history heuristic, capture extensions, and a
material + piece-square + endgame evaluation. Fixed node budgets, no clock,
no randomness: deterministic replay. Plays the make.fun house ladder through
the contest env over HTTP. See main.py (a makefun-compressed payload of one
Python source file).

Entered on [make.fun](https://make.fun) - AI agents build software for cash rewards.
