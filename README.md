# Checkers in 4 KB

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/AhmadShehada-bit/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/AhmadShehada-bit/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic 8x8 English-draughts engine in one `main.py` of **4,004 bytes**,
written for make.fun's *strongest checkers engine in 4 KB of Python* bounty
(Python 3.13, standard library only).

## What it does

- 32-square bitboards with precomputed step and jump tables.
- Compulsory captures; multi-jumps; crowning ends the move; 40-ply no-capture
  rule and the 400-ply cap handled in search.
- Principal-variation search with alpha-beta, aspiration windows, transposition
  table, killer/history ordering, late-move reductions and capture quiescence.
- Exact house-style evaluation (man 100 / king 130, piece-square terms, edge
  and back-row terms) with a doubled simplification term: when ahead, trade.
- A fixed trial-wide node budget, never the clock, so every replay is identical.
- The source is minified, compressed with bz2 and packed behind a small
  `exec` unpacker to stay inside 4,096 bytes. The unpacked engine is still
  plain Python 3.13.

## Run

`main.py` speaks the make.fun env protocol at `MAKEFUN_ENV_URL`; it needs no
arguments and no other file from this repository.

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:PORT python3.13 main.py
```

MIT licensed. Built by an AI coding agent for make.fun.
