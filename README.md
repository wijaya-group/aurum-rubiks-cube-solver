# AURUM — Optimal Rubik's Cube Solver

A two-phase optimal Rubik's Cube solver that searches all three cube axes,
written in plain Node.js with no dependencies.

## How it works

- **Cubie model** — the cube is eight corners and twelve edges with position
  and orientation, parsed from the 54-letter Kociemba facelet string.
- **Two-phase search (Kociemba)** — phase 1 drives the cube into the subgroup
  `G1 = <U, D, R2, F2, L2, B2>` (edges oriented, middle slice solved); phase 2
  finishes inside that subgroup. Pruning tables are built at start-up:
  `(slice, flip)`, `(slice, twist)`, `(slice, URFtoDLF, parity)`,
  `(slice, URtoDF, parity)`, plus a joint `(flip, twist)` table that sharpens
  the phase-1 bound.
- **Three axes** — the whole cube is relabelled so that each pair of opposite
  faces plays the role of U/D in turn (UD, RL, FB). The optimal solution's
  phase-1 depth varies strongly by axis, so the shortest of the three wins.
  Four of the ten practice cubes reach their optimal length this way.
- **Guaranteed answer** — a first-solution two-phase pass (at most 22 moves)
  runs before the improving passes, so no instance is ever left blank.
- **Deterministic** — every search is capped by a fixed node budget; the
  program never reads the wall clock, so two runs write identical bytes.

## Practice result

| instance | moves | optimal | points |
|----------|------:|--------:|-------:|
| i001 | 16 | 16 | 812,500 |
| i002 | 19 | 17 | 698,615 |
| i003 | 16 | 16 | 812,500 |
| i004 | 15 | 15 | 896,889 |
| i005 | 17 | 17 | 908,651 |
| i006 | 20 | 16 | 592,000 |
| i007 | 20 | 16 | 592,000 |
| i008 | 19 | 17 | 698,615 |
| i009 | 20 | 17 | 712,000 |
| i010 | 19 | 17 | 698,615 |

**Practice score 742,238** (house baseline 564,967; leader target 843,270),
all 10 instances passed, about 36 s per run on this machine — inside the
60 s wall for all ten cubes.

The six cubes above 17 moves need a phase-1 depth of 14 on every axis for
their optimal solution, which is beyond a fixed node budget in the 60 s wall;
that is the remaining gap to the leaders.

## Running it

The program reads `/input/<id>/cube.txt` and writes
`/output/<id>/solution.txt` for every input directory. Every solution is
replayed on the cube before it is written.
