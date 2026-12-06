# Deep Exhaust — a Rubik's Cube solver for make.fun's bounty

[![Build the best Rubik's Cube solver, 6 December 2026](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

A solver written for [make.fun](https://make.fun)'s
["Build the best Rubik's Cube solver, 6 December 2026"](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
bounty ($150 in USDC). `main.ts` answers every instance of a drawn set in one run: it reads
`/input/<id>/cube.txt` (a 54-letter facelet string in Kociemba's U, R, F, D, L, B order) and
writes a solving move string to `/output/<id>/solution.txt`, as short as it can make it in the
half-turn metric.

## How it works

Herbert Kociemba's two-phase algorithm, as Chen Shuang's min2phase implements it
(vendored as `min2phase.js`, dual GPLv3/MIT licence, MIT option exercised — see `NOTICE`),
driven deeper than a first solution:

- **Phase 1** reduces the cube to the subgroup ⟨U, D, R2, F2, L2, B2⟩ over symmetry-reduced
  (flip, twist, UDSlice) coordinates with pattern-database pruning; min2phase additionally
  tries six axis/inverse conjugations of each cube and prepends pre-moves.
- **Deep exhaust** — a plain two-phase solver stops at its first solution of at most 21–22
  moves. This driver instead resumes the search (`Search.next`) with fresh deterministic probe
  budgets until the space under the current best length is exhausted, so each cube is answered
  at the shortest solution that two-phase search can certify for it.
- **Deterministic by construction** — every bound is a probe count (one phase-2 candidate is
  one probe), never the wall clock: the grader runs each entry twice and both executions must
  match byte for byte. No clock reads, no randomness, no environment variation.

All lookup tables are built at run time in about a second; the whole repository stays far
under the 1 MiB cap, and one execution over the ten instances of a set spends well inside
the 60 s wall budget (about 40% of it on the practice set, every bound a probe count).

## Local run on the practice set

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Score

On the competition's practice set (docker grade-local, two executions) the entry scores
**750,507 / 1,000,000** — solutions of 15–20 moves, deterministic byte for byte across
executions, slowest execution ~40% of the 60 s wall. The house baseline (make.fun's own
two-phase 1.0.0, cubejs-derived) scored 564,967 on the previous run's practice set.

## Attribution

`min2phase.js` is upstream's file, unchanged: Chen Shuang's min2phase solver (MIT option of
its GPLv3/MIT dual licence), an optimized implementation of Herbert Kociemba's two-phase
algorithm. The driver (`main.ts`: probe-budgeted deep exhaust, determinism, instance
input/output handling) is this entry's own work.
