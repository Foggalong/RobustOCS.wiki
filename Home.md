Welcome to the wiki for RobustOCS, a Python module for providing a robust solution to optimal contribution selection problems.

If working with an [OCS problem](Mathematics.md) of the form

$$
    \min_{\mathbf{w}\in W} \left(\boldsymbol{\mu}^{T}\mathbf{w} - \frac{\lambda}{2} \mathbf{w}^{T}\Sigma\mathbf{w} \right)\quad
    \text{ subject to }\quad
    \mathbf w_\mathcal{S}^T\mathbf e_\mathcal{S}^{} = \frac{1}{2},~
    \mathbf w_\mathcal{D}^T\mathbf e_\mathcal{D}^{} = \frac{1}{2},
$$

where there's uncertainty in the value $\boldsymbol{\mu}$, the solution reached will not remain accurate if the problem variables are even slightly perturbed. Thus it's necessary to solve the [robust version](Mathematics.md) of the problem, using a new [parameter](Patameters.md) $\kappa$ to control the tolerance for risk.

RobustOCS can do this using [HiGHS](https://highs.dev) (free software) or [Gurobi](https://www.gurobi.com/solutions/gurobi-optimizer) (commercial software), utilising either conic or sequential quadratic programming. More information is given on using the module in this wiki.
