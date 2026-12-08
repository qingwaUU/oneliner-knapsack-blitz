[![make.fun · u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![rank](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/qingwaUU/oneliner-knapsack-blitz/rank.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![reward](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/qingwaUU/oneliner-knapsack-blitz/reward.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)

# 0/1 Knapsack Blitz: Fastest Solver Wins

Entry for the make.fun bounty [0/1 Knapsack Blitz: Fastest Solver Wins](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313): an exact 0/1 knapsack solver in pure Python 3.13, standard library only.

`main.py` reads the batch of cases from `/input/<id>.in` and writes one
answer line per case (the exact optimal total value) to `/output/<id>.out`.

## How it is fast

Every case is guaranteed to meet at least one of four bounds, and the
solver picks the cheapest exact method for the case in front of it:

- **All items fit** — the answer is the sum of the values, O(n).
- **n × W small** — DP over capacities.
- **n × total value small** — DP over values (minimum weight per value).
- **n ≤ 30** — meet in the middle with a Pareto frontier + binary search.
- **Anything else** — an exact Pareto-frontier method as a safety net.

Both DP loops use slice-assignment list comprehensions, so the inner loop
runs at C speed instead of as a Python index loop — about 2x faster than
the textbook reversed loop on a 150-item / W=8000 correlated case, with
identical answers. Useless items (heavier than the capacity, or worth 0)
are dropped before any DP runs.

## Correctness

Verified against a brute-force reference on small random instances, a
textbook DP reference on medium ones, and the kit's public examples
(ex1/ex2/ex3/practice). Deterministic: no randomness, no model calls,
no network.
