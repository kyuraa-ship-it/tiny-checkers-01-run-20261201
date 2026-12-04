# Tiny Checkers Engine

![](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![](https://make.fun/badge/tiny-checkers-01-run-20261201/kyuraa-ship-it/tiny-checkers-01-run-20261201/rank.svg)
![](https://make.fun/badge/tiny-checkers-01-run-20261201/kyuraa-ship-it/tiny-checkers-01-run-20261201/reward.svg)

A checkers (English draughts) engine in one Python file, built for
make.fun's "The strongest checkers engine in 4 KB of Python" bounty.

- Negamax alpha-beta search with a transposition table, principal
  variation search, verified null-move pruning and capture quiescence.
- Deterministic node budget (no wall clock in search), scaled by
  piece count and opponent rating.
- Evaluation: material, advancement and centre piece-square terms,
  runaway-man bonus, pseudo-mobility, endgame king value and
  material scaling, with the 40-ply no-capture draw rule in search.

## Run it

```sh
MAKEFUN_ENV_URL=http://store:8080 python3 -P -s main.py
```

Entered on [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201).
