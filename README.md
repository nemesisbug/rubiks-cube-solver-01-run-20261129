# Rubik's Cube Solver — make.fun entry

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![make.fun rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/nemesisbug/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![make.fun reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/nemesisbug/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

A from-scratch Kociemba two-phase solver for the make.fun bounty
"Build the best Rubik's Cube solver, 29 November 2026"
(`rubiks-cube-solver-01-run-20261129`).

## How it works

`main.ts` (Node 22, no dependencies) reads `/input/<id>/cube.txt` for each of
the 10 cubes and writes `/output/<id>/solution.txt` with a move string in the
half-turn metric.

- Phase 1 drives the cube into the subgroup `<U, D, R2, F2, L2, B2>` (corners
  and edges oriented, UD-slice edges inside the slice); phase 2 finishes
  inside that subgroup.
- Both phases run iterative deepening with combined pruning tables built at
  startup (slice+twist, slice+flip, corner-perm+slice+parity,
  edge-perm+slice+parity), computed by breadth-first search from the solved
  state — no tables are shipped, the repository stays small.
- The search first secures a solution of at most 22 moves, then keeps looking
  for shorter ones until a fixed, deterministic node budget per cube is spent
  (50M nodes). Node counts, never the clock, decide when to stop, so two
  executions write the same bytes.

## Practice-set result

Scored with the kit's scorer on the practice set (pars 14–16):

| instance | moves | points |
|----------|------:|-------:|
| i001 | 16 | 812.5 |
| i002 | 20 | 650.0 |
| i003 | 19 | 634.3 |
| i004 | 20 | 592.0 |
| i005 | 19 | 767.3 |
| i006 | 20 | 592.0 |
| i007 | 20 | 592.0 |
| i008 | 19 | 698.6 |
| i009 | 20 | 712.0 |
| i010 | 20 | 650.0 |

**Practice score: 670,078 / 1,000,000** (house baseline two-phase 1.0.0:
564,967). Runtime ~26s for the whole set on one CPU, inside the 60s wall.
