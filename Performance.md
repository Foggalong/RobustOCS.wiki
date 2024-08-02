Aside from the [dimension analysis](https://github.com/Foggalong/RobustOCS/wiki/Examples#scaling-to-realistic-examples) done in the examples, it's also useful from a development perspective to see how the execution time as the code is improved.

In the table below is the solver time for the $n = 1,\!000$ example with each method at various commits. Timings, given in seconds (all shown to three significant figures), are the average of three runs, repeated five times with the best average taken. The first two solvers are standard non-robust optimization, and the last three are all robust optimization (conic or SQP).

| Commit  | Gurobi (standard) | HiGHS (standard) | Gurobi (conic) | Gurobi (SQP) | HiGHS (SQP) | Total |
| :-----: | ----------------: | ---------------: | -------------: | -----------: | ----------: | ----: |
| 7d866d8 |             0.688 |            0.197 |          2.690 |       24.400 |       1.700 | 492.8 |
| 90a6040 |             0.690 |            0.204 |          2.770 |       24.600 |       1.700 | 499.9 |
| 92ae275 |             0.676 |            0.204 |          2.750 |       24.600 |       1.680 | 507.3 |
| 48e645f |             0.675 |            0.205 |          2.750 |       24.600 |       1.680 | 508.7 |
| 3433097 |             0.676 |            0.204 |          2.760 |       24.400 |       1.700 | 508.1 |
| 64a9916 |             0.671 |            0.185 |          2.770 |       24.600 |       1.650 | 505.3 |
| 89911ee |             0.683 |            0.183 |          2.760 |       25.500 |       1.670 | 511.6 |

Data is gathered using the following bash script which leverages the [timeit](https://docs.python.org/3/library/timeit.html) Python command.

```bash
#!/usr/bin/env bash

LOOPS=3  # run the command this many times and take the average
REPS=5   # take the best average time from this many averages

# code block which sets up the problem, same across all three
SETUP='
import robustocs as rocs

sigma, mubar, omega, n = rocs.load_problem(
    "A1000.txt",
    "EBV1000.txt",
    "S1000.txt",
    issparse=True
)

sires = range(0, n, 2)
dams = range(1, n, 2)

lam = 0.5
kap = 1'

# array of solver commands to time
SOLVERS=(
    'rocs.gurobi_standard_genetics(sigma, mubar, sires, dams, lam, n)'
    'rocs.highs_standard_genetics(sigma, mubar, sires, dams, lam, n)'
    'rocs.gurobi_robust_genetics(sigma, mubar, omega, sires, dams, lam, kap, n)'
    'rocs.gurobi_robust_genetics_sqp(sigma, mubar, omega, sires, dams, lam, kap, n)'
    'rocs.highs_robust_genetics_sqp(sigma, mubar, omega, sires, dams, lam, kap, n)'
)

# run timing code for each solver command
for f in "${SOLVERS[@]}"; do
    echo -e "\033[1mTesting ${f}\033[0m"  # print command in bold
    python3 -m timeit -v -s "$SETUP" -n $LOOPS -r $REPS -u "sec" "$f"
    echo -e "\n"  # padding for readability
done
```
