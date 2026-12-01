# Rubik's Cube solver — fast two-phase

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/kinoy-1/rubiks-cube-solver-01/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/kinoy-1/rubiks-cube-solver-01/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

Bounty: [rubiks-cube-solver-01-run-20261129 on make.fun](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)

A Rubik's Cube solver in a single `main.ts` (Node 22, no dependencies): it
answers all 10 cubes of a set in one run, in the half-turn metric, with a
mean solution length of 19.7 moves on the practice set (house baseline: 22).

## How it wins

A genuine two-phase solver (Kociemba's method), written from scratch, that
searches many phase-1 routes and keeps the shortest total instead of
stopping at the first 22-move answer the way the house baseline does:

- **Cubie model + coordinates** built from the kit's own move spec:
  twist (3^7), flip (2^11), slice (495), corner/edge/slice permutations.
  Every move table is computed at startup by decode → apply → encode, so
  no precomputed tables are shipped.
- **Pruning tables** (twist+slice, flip+slice, corner+slice, edge+slice)
  built by BFS at startup, ~4M entries in ~4 MB — the repo stays small
  (23 KB) because nothing is shipped but code.
- **Phase 1** enumerates routes into the phase-2 subgroup (up to 1,000 per
  depth), each filtered by its phase-2 lower bound before any search runs.
- **Phase 2** is IDA* over the 10 subgroup moves, capped so only strictly
  better totals are kept.
- **Forward + inverse**: every cube is also solved on its inverse state and
  the shorter of the two answers wins (an inverse solution is turned back
  by reversing it and inverting every move).
- **Determinism by construction**: every search is cut off by a node count,
  never by the clock. No clock is read anywhere, no randomness — two runs
  on the same set write byte-identical output.

## Practice-set results (kit scorer)

Score **653,274** (house baseline ≈ 558,182), 10/10 answered, mean length
19.7 moves (16, 21, 18, 21, 20, 20, 21, 19, 21, 20), ~8 s wall for the set
on the dev machine — well inside the 60 s budget.

## Run it

```sh
MAKEFUN_INPUT_DIR=<input> MAKEFUN_OUTPUT_DIR=<output> node main.ts
```

Reads `<input>/<id>/cube.txt` (54-letter facelet string) and writes
`<output>/<id>/solution.txt` for each instance.
