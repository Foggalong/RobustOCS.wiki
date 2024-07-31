```python
group_coancestry_fast(mu, lam, obj, w, kappa, z)
```

A quicker way to compute the group co-ancestry ($\mathbf{w}^{T}\Sigma\mathbf{w}$) of a particular selection of candidates ($\mathbf{w}$) in situations where the OCS problem has already been solved. Using this is several orders of magnitude faster than either using [`group_coancestry`](https://github.com/Foggalong/RobustOCS/wiki/group_coancestry) or `w.transpose() @ sigma @ w` in NumPy.

## Parameters

- **mu : _ndarray_**<br>
  Vector of expected returns ($\boldsymbol\mu$ or $\boldsymbol{\bar\mu}$) for candidates in the cohorts for selection.
- **lam : _float_**<br>
  Parameter $\lambda$ used when solving the OCS problem.
- **obj : _float_**<br>
  Value of the [objective function](https://github.com/Foggalong/RobustOCS/wiki/Modelling) for returned solution vector $\mathbf{w}$.
- **w: _ndarray_**<br>
  Portfolio vector $\mathbf{w}$ which a solver determined was part of a solution.
- **kappa : _float, optional_**<br>
  Parameter $\kappa$ used when solving the robust OCS problem. If not provided or $\kappa=0$ then assumes that it's solving the non-robust OCS problem. Default value is zero.
- **z : _float, optional_**<br>
  Auxiliary variable $z$ which a solver determined was part of a solution. If not provided or $z = 0$ then assumes that it's solving the non-robust OCS problem. Default value is zero.

## Returns

- **_float_**<br>
  The group co-ancestry of the selection.

## Examples

Given some optimal contribution vector

```python
>>> w
array([0.38225694, 0.38225694, 0.11774306, 0.11774306])
```

which came as the result of [solving an OCS problem](https://github.com/Foggalong/RobustOCS/wiki/Examples#solving-with-gurobi) (robust or non-robust), we can compute the group co-ancestry as

```python
>>> lam = 0.5
>>> kappa = 1
>>> robustocs.group_coancestry_fast(mubar, lam, obj, w, kappa, z)
0.319967597548084
```

It does this by rearranging the objective function

$$
  \text{obj.} = \boldsymbol{\mu}^{T}\mathbf{w} - \frac{\lambda}{2} \mathbf{w}^{T}\Sigma\mathbf{w} - \kappa z
  \qquad\Rightarrow\qquad
  \mathbf{w}^{T}\Sigma\mathbf{w} = \frac{2}{\lambda}\left(\boldsymbol{\mu}^{T}\mathbf{w} - \kappa z - \text{obj.}\right)
$$

To see that this is faster than using [`group_coancestry`](https://github.com/Foggalong/RobustOCS/wiki/group_coancestry) or `w.transpose() @ sigma @ w` in NumPy, we use various methods to compute the group co-ancestry one thousand times for the [_n_ = 1000 problem](https://github.com/Foggalong/RobustOCS/wiki/Examples#scaling-to-realistic-examples). Results are recorded in the table below with times for `expected_genetic merit` for comparison.

| Method                   | Time (seconds)
| :----------------------- | -------------:
| `expected_genetic_merit` | 0.001179
| `w @ sigma @ w`          | 1.093264
| `group_coancestry`      | 1.090704
| `group_coancestry_fast`  | 0.001812
