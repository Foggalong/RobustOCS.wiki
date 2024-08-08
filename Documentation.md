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

The functions contained are:

- [`load_ped`](https://github.com/Foggalong/RobustOCS/wiki/load_ped) : _read pedigree files into a dictionary_,
- [`load_problem`](https://github.com/Foggalong/RobustOCS/wiki/load_problem) : _load an optimal contribution selection problem_.

### Pedigree

One of the options for modelling the relationships with $\Sigma$ is to use [Wright's Numerator Relationship Matrix](https://github.com/Foggalong/RobustOCS/wiki/File-Formats#relationship-matrix-%CF%83). Doing so enables some additional tricks, particularly where the inverse $\Sigma^{-1}$ is needed, which we include here. These can be used by importing the full module or this submodule via

```python
from robustocs import pedigree
```

The functions contained are:


- [`makeA`](https://github.com/Foggalong/RobustOCS/wiki/makeA) : _form Wright's Numerator Relationship Matrix_.
- [`make_invA`](https://github.com/Foggalong/RobustOCS/wiki/make_invA) : _form the inverse of Wright's Numerator Relationship Matrix_.

### Solvers

There are various [models and methods](https://github.com/Foggalong/RobustOCS/wiki/Modelling) that can be used to solve optimal contribution selection problems, each of which has a corresponding function here. These can be used by importing the full module or this submodule via

```python
from robustocs import solvers
```

The functions contained are:

- [`gurobi_robust_genetics`](https://github.com/Foggalong/RobustOCS/wiki/gurobi_robust_genetics) : _solve robust OCS with Gurobi_,
- [`gurobi_robust_genetics_conic`](https://github.com/Foggalong/RobustOCS/wiki/gurobi_robust_genetics_conic) : _solve robust OCS with Gurobi using conic programming_,
- [`gurobi_robust_genetics_sqp`](https://github.com/Foggalong/RobustOCS/wiki/gurobi_robust_genetics_sqp) : _solve robust OCS with Gurobi using sequential quadratic programming_,
- [`gurobi_standard_genetics`](https://github.com/Foggalong/RobustOCS/wiki/gurobi_standard_genetics) : _solve non-robust OCS with Gurobi_,
- [`highs_robust_genetics`](https://github.com/Foggalong/RobustOCS/wiki/highs_robust_genetics) : _solve robust OCS with HiGHS_,
- [`highs_robust_genetics_sqp`](https://github.com/Foggalong/RobustOCS/wiki/highs_robust_genetics_sqp) : _solve robust OCS with HiGHS using sequential quadratic programming_,
- [`highs_standard_genetics`](https://github.com/Foggalong/RobustOCS/wiki/highs_standard_genetics) : _solve non-robust OCS with HiGHS_.

### Utilities

Aside from the core loading and solving functions, there are additional utility functions the module provides for analysing, checking, and presenting output from the solvers. These can be used by importing the full module or this submodule via

```python
from robustocs import utils
```

The functions contained are:

- [`check_uncertainty_constraint`](https://github.com/Foggalong/RobustOCS/wiki/check_uncertainty_constraint) : _assess the gap between_ $z$ _and_ $\sqrt{\mathbf{w}^{T}\Omega\mathbf{w}}$ _in the robust problem (see [modelling](https://github.com/Foggalong/RobustOCS/wiki/Modelling#robust-problems))_,
- [`cond`](https://github.com/Foggalong/RobustOCS/wiki/cond) - _compute the condition number of a matrix_,
- [`eigmax`](https://github.com/Foggalong/RobustOCS/wiki/eigmax) - _compute the maximum eigenvalue of a matrix_,
- [`expected_genetic_merit`](https://github.com/Foggalong/RobustOCS/wiki/expected_genetic_merit) : _compute the expected genetic merit,_ $\mathbf{w}^{T}\boldsymbol\mu$,
- [`group_coancestry`](https://github.com/Foggalong/RobustOCS/wiki/group_coancestry) : _compute the group co-ancestry_, $\mathbf{w}^{T}\Omega\mathbf{w}$,
- [`group_coancestry_fast`](https://github.com/Foggalong/RobustOCS/wiki/group_coancestry_fast) : _compute the group co-ancestry quicker using solution data_,
- [`print_compare_solutions`](https://github.com/Foggalong/RobustOCS/wiki/print_compare_solutions) : _formatting for printing two solution alongside each other_,
- [`solveROCS`](https://github.com/Foggalong/RobustOCS/wiki/solveROCS) : _wrapper for quick-starting RobustOCS_,
- [`sparsity`](https://github.com/Foggalong/RobustOCS/wiki/sparsity) : _give the sparsity of a NumPy or SciPy matrix_.

## Parameters

Across the functions the module provides, particularly the solvers, many of the parameters are held in common. Below is a top-level summary of these and what each of them do, though specific function documentation pages should be consulted for order and usage.

### Problem Variables

These are passed as parameters and are outlined below with their name in the module, their mathematical symbol, and usage notes.

Name          | Symbol                   | Notes
:------------ | :----------------------: | :----
`sigma`       | $\Sigma$                 | Covariance matrix of the candidates in the cohorts for selection. This must be symmetric positive definite; if using an estimated model any correction should be done before being passed to RobustOCS.
`mubar`       | $\boldsymbol{\bar{\mu}}$ | Vector of expected values of the expected returns for candidates in the cohort for selection. In the non-robust problems this is `mu` ($\boldsymbol{\mu}$).
`omega`       | $\Omega$                 | Covariance matrix for expected returns for candidates in the cohort for selection. This must be symmetric positive definite; any estimation or correction should be done before being passed to RobustOCS.
`sires`       | $\mathcal{S}$            | Identifies sires (male candidates) in the cohort.
`dams`        | $\mathcal{D}$            | Identifies dams (female candidates) in the cohort.
`lam`         | $\lambda$                | Controls the balance between risk and return, with lower values giving riskier selections and higher more conservative ones. This _can_ take any real value, but $\lambda<0$ effectively corresponds to rewarding inbreeding so should not be considered. Note that the parameter is specifically **not** `lambda` because this is a [Python keyword](https://docs.python.org/3/reference/expressions.html#lambda).
`kappa`       | $\kappa$                 | Controls how resilient the solution must be to variation in expected breeding values. Can take any positive real values, with higher values representing a higher tolerance for uncertainty. Taking $\kappa = 0$ corresponds to assuming $\boldsymbol{\mu}$ is known exactly, while $\kappa = \infty$ corresponds to unlimited tolerance for uncertainty.
`dimension`   | $n$                      | Number of candidates in the cohort, i.e. the dimension of the problem. While strictly speaking this is evident from the other parameters, it's asked for as a convenience.
`upper_bound` | $\mathbf{u}$             | Upper bound on the proportion each candidate can contribute, so $0\leq l_i \leq u_i \leq 1$.
`lower_bound` | $\mathbf{l}$             | Lower bound on the proportion each candidate can contribute, so $0\leq l_i \leq u_i \leq 1$.

RobustOCS doesn't support passing arbitrary linear constraints $A\mathbf{w} = \mathbf{b}$ at this time.

### Control Variables

In addition, there are parameters which control the running of the optimization tools themselves.

Name              | Notes
:---------------- | :----
`time_limit`      | How many seconds to give the underling solver (not RobustOCS overall) to find a solution.
`max_iterations`  | A limit on how many constraints the SQP method may add if it does not converge.
`robust_gap_tol`  | Maximum absolute difference allowed between $z$ and $\sqrt{ \mathbf{w}^T \Omega \mathbf{w} }$ in the robust constraint.

### Debug Variables

Finally, there are parameters which control how much output the user receives.

Name              | Notes
:---------------- | :----
`solution_output` | Filename to save the solution portfolio to, if desired. Uses the CSV format.
`model_output`    | Filename to save the model file to, if desired. Uses the [MPS format](https://en.wikipedia.org/wiki/MPS_(format)).
`debug`           | Boolean which specifies whether to spew output to the terminal.
