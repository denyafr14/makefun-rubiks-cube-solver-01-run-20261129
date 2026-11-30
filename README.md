[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/denyafr14/makefun-rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/denyafr14/makefun-rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

# Three-axis Kociemba solver

A Rubik's Cube solver for make.fun's `rubiks-cube-solver-01-run-20261129`:
one run answers all 10 cubes of a set, as short as it can, in the half-turn
metric.

## How it works

Herbert Kociemba's two-phase algorithm, implemented from scratch in a single
`main.ts` (Node 22, standard library only, no network). Phase 1 drives the
cube into the subgroup H = <U, D, R2, F2, L2, B2>; phase 2 solves inside H.
Coordinates are the standard ones (corner twist, edge flip, slice and
UD-slice permutations, URF-to-DLF and UR-to-DF permutations, corner parity);
move tables and pruning tables are generated at run time, so the repository
ships no lookup tables.

Two things make it stronger than a first-solution two-phase run:

1. **It keeps searching.** It does not stop at the first solution: it keeps
   the shortest solution found within a fixed budget of 10,000,000 search
   nodes per orientation, only ever accepting strictly shorter ones.
2. **It searches three orientations.** Phase 1's subgroup depends on which
   axis is U/D, so the cube is also solved with the R/L axis and the F/B axis
   on top (whole-cube relabelling of the facelet string), and the shortest
   solution over the three axes wins.

The budget is counted in nodes, never in wall-clock time, and there is no
randomness and no environment input, so two runs on the same set write
byte-identical outputs.

## Practice score

Practice set (10 cubes, par 14-16): **684,838** — solutions
16, 19, 20, 20, 17, 20, 20, 19, 20, 20 moves. The house baseline
(two-phase 1.0.0, first solution up to 22 moves) scores 564,967 on the same
set (21, 22, 22, 22, 22, 22, 22, 22, 22, 21 moves).

## Run

```
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` reads `/input/<id>/cube.txt` (or `$MAKEFUN_INPUT_DIR`) and writes
`/output/<id>/solution.txt` (or `$MAKEFUN_OUTPUT_DIR`) for each instance.
