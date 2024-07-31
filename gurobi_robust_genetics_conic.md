```python
gurobi_robust_genetics_conic(sigma, mubar, omega, sires, dams, lam, kappa, dimension, upper_bound, lower_bound, time_limit, max_duality_gap, model_output, debug)
```

Solve the robust optimal contribution selection problem using Gurobi. Consider a breeding cohort whose relationships are modelled some matrix $\Sigma$, and whose expected breeding values have mean $\boldsymbol{\bar\mu}$ and variance $\Omega$. This function uses [conic programming](https://github.com/Foggalong/RobustOCS/wiki/Modelling#robust-problems) the contribution $\mathbf{w}$ which maximises expected breeding value subject to considering the worst case for group co-ancestry under some constraints.

## Parameters

- **sigma : _ndarray or spmatrix_**<br>
  Relationship matrix $\Sigma$ for the candidates in the cohort. This can either be a dense NumPy array or a sparse SciPy matrix, but either way must be symmetric and positive definite. If an estimated model is being used then any correction should be done before use here.
- **mubar : _ndarray_**<br>
  Vector $\boldsymbol{\bar\mu}$ of expected values of the expected returns for candidates in the cohort for selection.
- **sigma : _ndarray or spmatrix_**<br>
  Covariance matrix $\Omega$ for expected returns for candidates in the cohort. This can either be a dense NumPy array or a sparse SciPy matrix, but either way must be symmetric and positive definite. If an estimated model is being used then any correction should be done before use here.
- **sires : _Any_**<br>
  An object representing an set of indices for all sires (male candidates) in the cohort. Type is not restricted, so could be a NumPy array, a set, a list, an iterator like `range`, etc.
- **dams : _Any_**<br>
  An object representing an set of indices for all dams (female candidates) in the cohort. Type is not restricted, so could be a NumPy array, a set, a list, an iterator like `range`, etc.
- **lam : _float_**<br>
  Controls the balance between risk and return, with lower values giving riskier selections and higher more conservative ones. This can take any real value, but $\lambda<0$ effectively corresponds to rewarding inbreeding so should not be considered.
- **kappa : _float_**<br>
  Controls how resilient the solution must be to variation in expected breeding values. Can take any positive real values, with higher values representing a higher tolerance for uncertainty. Taking $\kappa = 0$ corresponds to assuming is known exactly, while $\kappa = \infty$ corresponds to unlimited tolerance for uncertainty.
- **dimension : _int_**<br>
  Number of candidates in the cohort, i.e. the dimension of the problem. While strictly speaking this is evident from the other parameters, it's asked for as a convenience to prevent repeated calculation.
- **upper_bound : _ndarray or float, optional_**<br>
  Upper bound on how much each candidate can contribute. This can be an array of differing bounds for each candidate, or a float which applies to all candidates equally. This value should be such that $0\leq l_i \leq u_i \leq 1$ and the default is, $\mathbf{u} = \mathbf{1}$, enforced by the contributions $\mathbf{w}$ being a vector proportions rather than absolute values.
- **lower_bound : _ndarray or float, optional_**<br>
  Lower bound on how much each candidate can contribute. This can be an array of differing bounds for each candidate, or a float which applies to all candidates equally. This value should be such that $0\leq l_i \leq u_i \leq 1$ and the default is, $\mathbf{l} = \mathbf{0}$, enforced by the contributions $\mathbf{w}$ being a vector proportions rather than absolute values.
- **time_limit : _float, optional_**<br>
  Maximum amount of time in seconds to give Gurobi to solve the problem. Optional, with the default being no time limit.
- **max_duality_gap : _float, optional_**<br>
  Maximum allowable duality gap to give Gurobi when solving the problem. Optional, with the default being to not allow any duality gap.
- **model_output : _str, optional_**<br>
  Name to use if saving the model file to the working directory. If given, the string is used as the file name, '{model_output}.mps'. This is optional, and by default the file isn't saved.
- **debug : _bool, optional_**<br>
  Flag which controls whether Gurobi prints its output to terminal. Default value is `False`.

## Returns

- **_ndarray_**<br>
  Portfolio vector $\mathbf{w}$ which Gurobi has determined is a solution.
- **_float_**<br>
  Auxiliary variable $z$ corresponding to uncertainty associated with the portfolio vector which Gurobi has determined is a solution.
- **_float_**<br>
  Value of the [objective function](https://github.com/Foggalong/RobustOCS/wiki/Modelling#robust-problems) for returned solution.

## Examples

If a problem had been [loaded into Python](https://github.com/Foggalong/RobustOCS/wiki/load_problem), then usage of this function might look like

```python
>>> w, z, obj = robustocs.gurobi_robust_genetics_conic(
...     sigma, mubar, omega, sires, dams, lam=0.5, kappa=1, dimension=4)
>>> w
array([0.38199858, 0.38199858, 0.11800142, 0.11800142])
>>> z
0.37923871642022844
>>> obj
0.7768401180910653
```

Note that due to differing methods this need not give exactly the same solution as [`gurobi_robust_genetics_sqp`](https://github.com/Foggalong/RobustOCS/wiki/gurobi_robust_genetics_sqp) or [`highs_robust_genetics_sqp`](https://github.com/Foggalong/RobustOCS/wiki/highs_robust_genetics_sqp), though they should be similar to some tolerance.