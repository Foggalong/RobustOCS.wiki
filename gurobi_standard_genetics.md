```python
gurobi_standard_genetics(sigma, mu, sires, dams, lam, kappa, dimension, upper_bound, lower_bound, time_limit, max_duality_gap, model_output, debug)
```

Solve the non-robust (_i.e._ standard) optimal contribution selection problem using Gurobi. Consider a breeding cohort whose relationships are modelled some matrix $\Sigma$ with and whose expected breeding values $\boldsymbol\mu$. This function uses [quadratic programming](https://github.com/Foggalong/RobustOCS/wiki/Modelling#definitions) the contribution $\mathbf{w}$ which maximises expected breeding value subject to considering the worst case for group co-ancestry under some constraints.

## Parameters

- **sigma : _ndarray or spmatrix_**<br>
  Relationship matrix $\Sigma$ for the candidates in the cohort. This can either be a dense NumPy array or a sparse SciPy matrix, but either way must be symmetric and positive definite. If an estimated model is being used then any correction should be done before use here.
- **mu : _ndarray_**<br>
  Vector $\boldsymbol\mu$ of expected breeding values for candidates in the cohort for selection.
- **sires : _Any_**<br>
  An object representing an set of indices for all sires (male candidates) in the cohort. Type is not restricted, so could be a NumPy array, a set, a list, an iterator like `range`, etc.
- **dams : _Any_**<br>
  An object representing an set of indices for all dams (female candidates) in the cohort. Type is not restricted, so could be a NumPy array, a set, a list, an iterator like `range`, etc.
- **lam : _float_**<br>
  Controls the balance between risk and return, with lower values giving riskier selections and higher more conservative ones. This can take any real value, but $\lambda<0$ effectively corresponds to rewarding inbreeding so should not be considered.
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
  Value of the [objective function](https://github.com/Foggalong/RobustOCS/wiki/Modelling#definitions) for returned solution.

## Examples

If a problem had been [loaded into Python](https://github.com/Foggalong/RobustOCS/wiki/load_problem), then usage of this function might look like

```python
>>> w, obj = robustocs.gurobi_standard_genetics(
...     sigma, mu, sires, dams, lam=0.5, dimension=4)
>>> w
array([7.40340335e-11, 7.40340335e-11, 5.00000000e-01, 5.00000000e-01])
>>> obj
1.8749999998889488

```

Note that due to differing methods this need not give exactly the same solution as [`highs_standard_genetics`](https://github.com/Foggalong/RobustOCS/wiki/highs_standard_genetics) though they should be similar to some tolerance.