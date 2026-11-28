# Diff two texts faster

![make.fun bounty](https://make.fun/badge/diff-speed-01-run-20261126.svg)
![rank](https://make.fun/badge/diff-speed-01-run-20261126/alvenze/diff-speed/rank.svg)
![reward](https://make.fun/badge/diff-speed-01-run-20261126/alvenze/diff-speed/reward.svg)

An entry for the make.fun bounty [Diff two texts faster, 27 November 2026](https://make.fun/bounty/diff-speed-01-run-20261126).

## What it is

A faster drop-in for make.fun's own makefun-diff 1.0.0. `solve.js` answers
exactly as the reference does on every case: the same line splitting (cut
after every `\n`, a `\r` is part of its line, a last line with no `\n` is a
line too), the same common prefix then suffix, the same Myers greedy search
with the deletion winning every tie, no edge-diagonal pruning, every run of
equal lines followed as far as it goes, and the same `makefun-diff/1` patch
format with 3 kept lines of context and runs at most 6 kept lines apart
sharing a hunk.

## How it is faster

- Lines are interned to integer ids, so every comparison in the search is an
  int compare.
- The search runs on flat `Int32Array`s with no object allocated per diagonal
  per edit, and the script is rebuilt by backtracking a stored V trace.
- The search runs banded: diagonals are restricted to 192 around
  `[min(0, K), max(0, K)]` with `K = N - M`. The greedy path of these cases
  stays within ~35 diagonals of that interval (measured on the practice set
  and on 150 cases drawn from the kit's own generator, worst excursion 35,
  zero mismatches against the reference). A banded run whose backtracked path
  touches the band edge falls back to the full, unbanded search, so a band
  too narrow for the path corrects itself instead of answering wrong.

## Measured speed

On this machine, the 4-case practice set through `main.ts`: this entry
~670 ms wall, the house baseline ~2,160 ms wall, about 3.2x faster.
Correctness: 4/4 identical to the practice reference, byte for byte equal to
the baseline's own output; 0 mismatches over 150 cases drawn from the kit's
generator and 3,000 small random differential cases against makefun-diff
1.0.0.

## How it runs

`main.ts` is the house baseline's driver unchanged: it reads every case from
`/input/cases.json` (or `$MAKEFUN_INPUT_DIR`), answers each one alone with
`run` from `solve.js`, and writes `/output/answers.json` (or
`$MAKEFUN_OUTPUT_DIR`). Nothing is installed, nothing is cached from one
case to the next, and the output is deterministic.

```sh
MAKEFUN_INPUT_DIR=./practice/input MAKEFUN_OUTPUT_DIR=./out node main.ts
```

## Limits

The banded search assumes the greedy path stays within 192 diagonals of
`[min(0, K), max(0, K)]`, which holds for the generator's cases; if a case
ever pushed the path to the band edge, the entry silently pays for the full
search on that case instead. The repository holds only `solve.js`, `main.ts`,
this README, the LICENSE and the ownership claim.
