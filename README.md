[![Competition](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![Rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/yudhisutawan/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![Reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/yudhisutawan/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

# Rubik's Cube Solver — enhanced two-phase (candidate 6)

One program, `main.ts` (Node 22, no dependencies), solves all 10 cubes of a set in
one run. It reads each `/input/<id>/cube.txt` (54-letter facelet string, Kociemba
order U,R,F,D,L,B) and writes `/output/<id>/solution.txt` (moves separated by
whitespace, half-turn metric).

## Method

Herbert Kociemba's two-phase algorithm (cubejs 1.3.2, MIT — see `LICENSE` and the
header of `main.ts` for the upstream copyright lines), enhanced in three measured
ways:

1. **Search diversity — 24 variants.** The two-phase search is tried from 3 UD
   axes × 4 spins, on the cube and on its inverse cube. A variant that finds a
   short solution cheaply on one axis often fails on another; trying several is
   worth far more than any single-axis search. Whole-cube rotations are exact
   3D facelet permutations (positions permuted *and* colours relabelled); every
   mapped-back solution is verified to solve the original cube.
2. **Staged iterative deepening under a node budget, never the clock.**
   Pass 1 guarantees an answer (21 moves, fallback 22). Pass 2 targets 20 moves,
   pass 3 targets 19, pass 4 retries 19 with spin variants. Total budget 150M
   search nodes for the whole set, so two executions on the same set write
   byte-identical output and the run stays well inside the 60 s wall.
3. **Pruning tables generated at startup** (~1 s), never shipped as files, so the
   repository stays far under the 1 MiB limit.

## Measured results (official scorer, `program/scorer/score.ts`)

| Set | Score | Mean length | Runtime (10 cubes) |
| --- | --- | --- | --- |
| Practice | **680,455** | 19.4 moves | ~16 s |
| Held-out #1 (kit generator, fresh seed) | **722,883** | 18.6 moves | ~11 s |
| Held-out #2 (kit generator, fresh seed) | **675,282** | 19.3 moves | ~15 s |
| House baseline two-phase 1.0.0 (same sets) | 585,405 / 592,517 / 579,010 | 21.7 moves | ~4 s |

3-set mean **692,873** vs baseline **585,644** (+107k, +18%). Determinism verified:
two runs on the practice set produce byte-identical output.

## Why this design wins (design notes)

The tournament (TOURNAMENT.md) tested 6 candidates on the practice set plus two
held-out sets drawn with the kit generator; the winner was picked on the 3-set
mean, not on practice alone. Three findings shaped the final solver:

- **Breadth beats depth.** A failing 19-move search spends 99.7% of its nodes
  enumerating phase-1 solutions, so a fresh variant is a fresh lottery ticket
  while a deeper search on one variant re-enumerates the same tree. 24 variants
  (3 axes x 4 spins x cube/inverse) is the sweet spot the tournament found.
- **Caps are set from measured need, not round numbers.** The hardest practice
  cubes need 4.7M and 4.1M nodes for their 20-move solutions, hence the 5M cap
  on the 20-move pass; 18-move solutions were dropped after 24 variants x 3M
  nodes failed on 9 of 10 cubes.
- **The guarantee pass comes first.** Pass 1 answers every cube at 21 moves
  (fallback 22) before any improvement pass runs, so a hard scored set can never
  time out or leave a cube unanswered — the global 150M-node budget caps the
  whole run at ~20 s, far inside the 60 s wall.

Measured: practice 680,455, 3-set mean 692,873 vs house baseline 585,644.

## Run locally

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Files

- `main.ts` — the whole solver, self-contained.
- `TOURNAMENT.md` — the full candidate tournament (scores, lengths, runtimes,
  and the negative results that shaped this design).
- `CANDIDATES.md` — the candidates considered, including the ones scrapped.
