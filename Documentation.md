This page outlines all functions available through the module via

```python
import robustocs
```

with links to a full breakdown of input parameters, return values, and example usages. Similar documentation can be obtained within a Python interpreter by using the `help` command, for example

```python
help(robustocs.makeA)
``` 

It assumed some understanding of the basic concepts discussed in the [Examples](https://github.com/Foggalong/RobustOCS/wiki/Examples) and [Modelling](https://github.com/Foggalong/RobustOCS/wiki/Modelling) pages, though if anything here is unclear please do [open an issue](https://github.com/Foggalong/RobustOCS/issues/new?assignees=&labels=documentation&projects=&template=documentation.md&title=).

## Functions

### Loaders

Genetics data can be presented in multiple formats, so we provide several functions for loading these into RobustOCS correctly. These can be used by importing the full module or this submodule via

```python
from robustocs import loaders
```

Functions provided are:

- [`load_ped`](https://github.com/Foggalong/RobustOCS/wiki/load_ped)
- [`load_problem`](https://github.com/Foggalong/RobustOCS/wiki/load_problem)
- [`makeA`](https://github.com/Foggalong/RobustOCS/wiki/makeA)

### Solvers

There are various [models and methods](https://github.com/Foggalong/RobustOCS/wiki/Modelling) that can be used to solve optimal contribution selection problems, each of which has a corresponding function here. These can be used by importing the full module or this submodule via

```python
from robustocs import solvers
```

Functions provided are:

- [`gurobi_robust_genetics`](https://github.com/Foggalong/RobustOCS/wiki/gurobi_robust_genetics)
- [`gurobi_robust_genetics_conic`](https://github.com/Foggalong/RobustOCS/wiki/gurobi_robust_genetics_conic)
- [`gurobi_robust_genetics_sqp`](https://github.com/Foggalong/RobustOCS/wiki/gurobi_robust_genetics_sqp)
- [`gurobi_standard_genetics`](https://github.com/Foggalong/RobustOCS/wiki/gurobi_standard_genetics)
- [`highs_robust_genetics`](https://github.com/Foggalong/RobustOCS/wiki/highs_robust_genetics)
- [`highs_robust_genetics_sqp`](https://github.com/Foggalong/RobustOCS/wiki/highs_robust_genetics_sqp)
- [`highs_standard_genetics`](https://github.com/Foggalong/RobustOCS/wiki/highs_standard_genetics)

### Utilities

Aside from the core loading and solving functions, there are additional utility functions the module provides for analysing, checking, and presenting output from the solvers. These can be used by importing the full module or this submodule via

```python
from robustocs import utils
```

Functions provided are:

- [`check_uncertainty_constraint`](https://github.com/Foggalong/RobustOCS/wiki/check_uncertainty_constraint)
- [`expected_genetic_merit`](https://github.com/Foggalong/RobustOCS/wiki/expected_genetic_merit)
- [`group_coancestry`](https://github.com/Foggalong/RobustOCS/wiki/group_coancestry)
- [`group_coancestry_fast`](https://github.com/Foggalong/RobustOCS/wiki/group_coancestry_fast)
- [`print_compare_solutions`](https://github.com/Foggalong/RobustOCS/wiki/print_compare_solutions)
- [`solveROCS`](https://github.com/Foggalong/RobustOCS/wiki/solveROCS)

## Parameters

Across the functions the module provides, particularly the solvers, many of the parameters are held in common. Below is a top-level summary of these and what each of them do, though specific function documentation pages should be consulted for order and usage.

### Problem Variables

These are passed as parameters and are outlined below with their name in the module, their mathematical symbol, and usage notes.

Name | Symbol | Notes
:--- | :----: | :----
`sigma` | $\Sigma$ | Covariance matrix of the candidates in the cohorts for selection. This must be symmetric positive definite; if using an estimated model any correction should be done before being passed to RobustOCS.
`mubar` | $\boldsymbol{\bar{\mu}}$ | Vector of expected values of the expected returns for candidates in the cohort for selection. In the non-robust problems this is `mu` ($\boldsymbol{\mu}$).
`omega` | $\Omega$ | Covariance matrix for expected returns for candidates in the cohort for selection. This must be symmetric positive definite; any estimation or correction should be done before being passed to RobustOCS.
`sires` | $\mathcal{S}$ | Identifies sires (male candidates) in the cohort.
`dams` | $\mathcal{D}$ | Identifies dams (female candidates) in the cohort.
`lam` | $\lambda$ | Controls the balance between risk and return, with lower values giving riskier selections and higher more conservative ones. This _can_ take any real value, but $\lambda<0$ effectively corresponds to rewarding inbreeding so should not be considered. Note that the parameter is specifically **not** `lambda` because this is a [Python keyword](https://docs.python.org/3/reference/expressions.html#lambda).
`kappa` | $\kappa$ | Controls how resilient the solution must be to variation in expected breeding values. Can take any positive real values, with higher values representing a higher tolerance for uncertainty. Taking $\kappa = 0$ corresponds to assuming $\boldsymbol{\mu}$ is known exactly, while $\kappa = \infty$ corresponds to unlimited tolerance for uncertainty.
`dimension` | $n$ | Number of candidates in the cohort, i.e. the dimension of the problem. While strictly speaking this is evident from the other parameters, it's asked for as a convenience.
`upper_bound` | $\mathbf{u}$ | Upper bound on the proportion each candidate can contribute, so $0\leq l_i \leq u_i \leq 1$.
`lower_bound` | $\mathbf{l}$ | Lower bound on the proportion each candidate can contribute, so $0\leq l_i \leq u_i \leq 1$.

RobustOCS doesn't support passing arbitrary linear constraints $A\mathbf{w} = \mathbf{b}$ at this time.

### Control Variables

In addition, there are parameters which control the running of the optimization tools themselves.

Name | Notes
:--- | :----
`time_limit` | How many seconds to give the solver. Note this is applied as a limit on each sub-problem for SQP (see [#16](https://github.com/Foggalong/RobustOCS/issues/16)
`max_duality_gap` | Maximum absolute difference allowed between primal and dual values. This is Gurobi specific at present.
`max_iterations` | A limit on how many constraints the SQP method may add if it does not converge.
`robust_gap_tol` | Maximum absolute difference allowed between $z$ and $\sqrt{ \mathbf{w}^T \Omega \mathbf{w} }$ in the robust constraint.

### Debug Variables

Finally, there are parameters which control how much output the user receives.

Name | Notes
:--- | :----
`model_output` | Filename to save the model file to, if desired. Uses the [MPS format](https://en.wikipedia.org/wiki/MPS_(format)).
`debug` | Boolean which specifies whether to spew output to the terminal.
