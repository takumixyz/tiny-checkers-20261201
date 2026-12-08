[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/takumixyz/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/takumixyz/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers — make.fun entry

A 4,096-byte checkers engine for the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201)
(8x8 English draughts, OpenSpiel dialect). `main.py` is the whole entry:
a compressed bitboard alpha-beta search.

## Engine

- Bitboard move generation (men/kings, compulsory multi-jump captures,
  crowning ends the move).
- Alpha-beta with transposition table, quiescence through forced captures,
  killer + history ordering, late-move reductions, iterative deepening with
  a fixed 16,000-node budget per depth (never a clock — replays are
  byte-identical).
- Evaluation: the house's material + piece-square tables and endgame
  trade term.
- `main.py` (2,812 bytes) is the `makefun compress` LZMA packing of the
  readable source; the source itself is not part of the submitted tree.

## Verified grades (practice trials, kit `grade-local --worktree`)

| version | trial-0 | trial-1 | mean |
|---|---|---|---|
| v1 (6,000 nodes/depth) | 1079 | — | — |
| v2 (12,000 + root best-first) | 1160 | — | — |
| v3 (16,000, frozen) | 1217 / 1168 | 1310 | **1232** |

Frozen v3: Elo 1217, 1168, 1310 across three practice trials (mean 1232);
every trial replayed byte-for-byte and L1-regraded byte-for-byte, 0
nondeterministic trials. Clock use 266 s of the 360 s trial clock,
max 0.67 s per move (limit 10 s). It beats depth-8 (1235) and draws
nodes-32k (1285) in individual games.

## Limits

- `main.py` 2,812 bytes (cap 4,096); whole tree under the 8,192-byte
  snapshot cap; Python 3.13, standard library only, no network.
- Submitted to make.fun on 2026-12-08.
