# rubiks-cube-solver-makefun

Deterministic Kociemba two-phase Rubik's Cube solver in TypeScript, for the make.fun bounty "Build the best Rubik's Cube solver, 6 December 2026" (https://make.fun/bounty/rubiks-cube-solver-01-run-20261206).

`main.ts` reads `/input/<id>/cube.txt` (a 54-letter facelet string, Kociemba order) and writes `/output/<id>/solution.txt` (moves separated by whitespace). It generates its twist/flip/slice and corner/edge pruning tables at startup, then searches phase 1 and phase 2 with IDA*, trying moves in heuristic order. No dependencies, no network, no randomness; the same input always gives the same output.

Self-test: `node main.ts selftest` (Node 22). Also tested in GitHub Actions (see the Actions tab).

v5.2 "Civil Pinnacle": same solutions as v5.1 on every test set, in about half the time — pass-2 tail-stop after the first improvement, pass 2 skips cubes already at length ≤17, smaller pooled probe budget (360k), tighter MITM polish (window 9, length ≥18 only) and a smaller variant budget (90k, one round). Practice set (6 December 2026 kit): 787,974 points in ~26 s local; two fresh random sets: 887,900 / 918,644. Two runs are byte-identical.
