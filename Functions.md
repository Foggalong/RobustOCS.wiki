**⚠️ under construction ⚠️**

This page serves as the documentation of all functions available through the module via

```python
import robustocs
```

Similar documentation can be obtained within a Python interpreter by using the `help` command, for example

```python
help(robustocs.makeA)
``` 

It assumed some understanding of the basic concepts discussed in the [Examples](https://github.com/Foggalong/RobustOCS/wiki/Examples) and [Modelling](https://github.com/Foggalong/RobustOCS/wiki/Modelling) pages, though if anything here is unclear please do [open an issue](https://github.com/Foggalong/RobustOCS/issues/new?assignees=&labels=documentation&projects=&template=documentation.md&title=).

## Loaders

Genetics data can be presented in multiple formats, so we provide several functions for loading these into RobustOCS correctly. These can be used by importing the full module or this submodule via

```python
from robustocs import loaders
```

### load_ped

```python
load_ped(filename)
```

Function for reading pedigree files into a Python dictionary.

#### Parameters

- **filename : _str_**<br>
  The filename of the pedigree to be loaded, including the extension (not necessarily `.ped`) and full path from the current working directory.

#### Returns

- **_dict_**<br>
  A Python dictionary which represents the pedigree structure. Integer keys give the index of each candidate and an (integer, integer) value tuple gives the indices of that candidates parents. An index of zero in the latter signifies unknown parentage for that candidate.

#### Examples

Consider an example cohort with four candidates:

1. a sire with unknown parentage,
2. a dam parented by the first and an unknown dam,
3. a dam parented by the first and the second,
4. a dam parented by the first and the third.

We can represent these relationships using a digraph,

![the above  data represented as a pedigree tree](https://user-images.githubusercontent.com/5920259/92502551-f7831300-f1f7-11ea-9a1a-e1f260045314.png)

which is associated with the pedigree file `example.ped` shown below. 

```csv
i,p,q
1,0,0
2,1,0
3,1,2
4,1,3
```

This can be loaded into Python to produce the following dictionary

```python
>>> robustocs.load_ped("example.ped")
{1: [0, 0], 2: [1, 0], 3: [1, 2], 4: [1, 3]}
```

The input file can contain an additional column of optional candidate labels which will be ignored by `load_ped`. For example

```csv
i,p,q,label
1,0,0,S05_sam
2,1,0,D13_pat
3,1,2,
4,1,3,D23_charlie
```

is still a valid pedigree input file.

### load_problem

```python
load_problem(sigma_filename, mu_filename, omega_filename, sex_filename, nnz_sigma, nnz_omega, dimension, pedigree, issparse)
```

Used to load variables for a robust or non-robust optimal contribution selection problem into Python.

#### Parameters

- **sigma_filename : _str_**<br>
  Filename for a file which encodes $\Sigma$, whether that's stored in sparse coordinate format or pedigree format ([see more](https://github.com/Foggalong/RobustOCS/wiki/File-Formats#relationship-matrix-%CF%83)). This must include the extension (not necessarily `.ped`) and full path from the current working directory.
- **mu_filename : _str_**<br>
  Filename for a file which encodes $\boldsymbol\mu$ if working with a non-robust problem and $\boldsymbol{\bar\mu}$ when working with a robust problem, with a [single value per line](https://github.com/Foggalong/RobustOCS/wiki/File-Formats#expected-breeding-values-%CE%BC-%CE%BC%CC%84). This must include the extension (not necessarily `.ped`) and full path from the current working directory.
- **omega_filename : _str, optional_**<br>
  Filename for a file which encodes $\Omega$, which will be in [sparse coordinate format](https://github.com/Foggalong/RobustOCS/wiki/File-Formats#ebv-covariance-%CF%89). This does not have to be provided (if for example, you're working with a non-robust problem) or can be skipped by providing `None`. 
- **sex_filename : _str, optional_**<br>
  Filename for a file which encodes the [sex data](https://github.com/Foggalong/RobustOCS/wiki/File-Formats#candidate-sexes-s-d) and labels for candidates in the cohort, used to populate $\mathcal{S}$ and $\mathcal{D}$. This does not have to be provided (if for example, you're working with a non-robust problem) or can be skipped by providing `None`. 
- **nnz_sigma : _int, optional_**<br>
  Number of non-zeros in the $\Sigma$ being loaded, which is used to pre-allocate the SciPy sparse matrix it will be stored in if `issparse=True`. This is optional, but if it's not provided and `issparse=True` then its value will be computed using an internal function with additional computational overhead.
- **nnz_omega : _int, optional_**<br>
  Number of non-zeros in the $\Omega$ being loaded, which is used to pre-allocate the SciPy sparse matrix it will be stored in if `issparse=True`. This is optional, but if it's not provided and `issparse=True` then its value will be computed using an internal function with additional computational overhead.
- **dimension : _int, optional_**<br>
  The size of the problem, _i.e._ $n$, the number of candidates in the cohort. Specifying this aids in the pre-allocation of all other problem variables, though it is optional. If not provided it will be worked out explicitly from the $\boldsymbol\mu$ or $\boldsymbol{\bar\mu}$ loaded.
- **pedigree : _bool, optional_**<br>
  Signifies whether $\Sigma$ is stored as a pedigree structure (`True`) or in sparse coordinate format (`False`). Default value is `False`.
- **issparse : _bool, optional_**<br>
  Signifies whether $\Sigma$ and $\Omega$ should be loaded into dense NumPy arrays (`False`) or sparse SciPy matrices (`True`) in compressed sparse row format. Default value is `False`.

#### Returns

- **_ndarray or spmatrix_**<br>
  Covariance matrix of candidates in the cohort ($\Sigma$).
- **_ndarray_**<br>
  Vector of expected values of the expected breeding values of candidates in the cohort ($\boldsymbol\mu$ or $\boldsymbol{\bar\mu}$).
- **_ndarray or spmatrix_**<br>
  Covariance matrix of expected breeding values of candidates in the cohort ($\Omega$). If a filename was not provided via `omega_filename`, the returned value is `None`.
- **_int_**<br>
  Dimension of the problem ($n$).
- **_ndarray_**<br>
  Array of indices of sires in the cohort ($\mathcal{S}$). If a filename for sex data was not provided via `sex_filename`, the returned value is `None`.
- **_ndarray_**<br>
  Array of indices of dams in the cohort ($\mathcal{D}$). If a filename for sex data was not provided via `sex_filename`, the returned value is `None`.
- **_ndarray_**<br>
  Array of names given to the original candidates in the cohort. If a filename for sex data was not provided via `sex_filename` (which also includes name data), then the returned value is `None`.

#### Examples

In cases where all variables are needed, example usage may look like

```python
sigma, mubar, omega, n, sires, dams, names = robustocs.load_problem(
    sigma_filename="examples/04/A04.txt",
    mu_filename="examples/04/EBV04.txt",
    omega_filename="examples/04/S04.txt",
    sex_filename="examples/04/SEX04.txt",
    issparse=True
)
```

In cases where only some of the variables are needed (and the corresponding input parameters omitted), the outputs can ignored using the underscore with Python as so 

```python 
sigma, mubar, omega, n, _, _, _ = rocs.load_problem(
    sigma_filename="example.ped",
    mu_filename="example.ebv",
    omega_filename="example.omega",
    pedigree=True
)
```

### makeA

_TODO: complete this entry_

## Solvers

There are various [models and methods](https://github.com/Foggalong/RobustOCS/wiki/Modelling) that can be used to solve optimal contribution selection problems, each of which has a corresponding function here. These can be used by importing the full module or this submodule via

```python
from robustocs import solvers
```

### gurobi_robust_genetics

_TODO: complete this entry_

### gurobi_robust_genetics_conic

_TODO: complete this entry_

### gurobi_robust_genetics_sqp

_TODO: complete this entry_

### gurobi_standard_genetics

_TODO: complete this entry_

### highs_robust_genetics

_TODO: complete this entry_

### highs_robust_genetics_sqp

_TODO: complete this entry_

## Utilities

Aside from the core loading and solving functions, there are additional utility functions the module provides for analysing, checking, and presenting output from the solvers. These can be used by importing the full module or this submodule via

```python
from robustocs import utils
```

### check_uncertainty_constraint

_TODO: complete this entry_

### expected_genetic_merit

_TODO: complete this entry_

### group_coancestry

_TODO: complete this entry_

### group_coancestry_fast

_TODO: complete this entry_

### print_compare_solutions

_TODO: complete this entry_

### solveROCS

_TODO: complete this entry_