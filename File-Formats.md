RobustOCS works with a standard set of file formats to read in problem data. These can be generated through the [AlphaSimR](https://github.com/gaynorr/AlphaSimR) package for simulation experiments.

## File Descriptions

Below are file descriptions for each of the problem variables, using the [toy $n = 4$ problem](https://github.com/Foggalong/RobustOCS/wiki/Examples) as an example. All files have the standard text file `.txt` extension unless specified otherwise.

### Candidate Sexes ($\mathcal{S, D}$)

The sex of each candidate in the cohort is stored in a [space-separated values files](https://en.wikipedia.org/wiki/Delimiter-separated_values). Each row of the file has an integer index of a candidate in the first column and a string for the sex of that candidate in the second column. Male candidates (sires) are denoted by an `M` and female candidates (dams) are denoted by an `F`. See an $n = 4$ example below.

| Variable | File Contents |
| :------: | :------------ |
| $\mathcal{S} = \lbrace 1, 3\rbrace$ <br> $\mathcal{D} = \lbrace 2, 4\rbrace$ | `1 M`<br>`2 F`<br>`3 M`<br>`4 F` |

### Expected Breeding Values ($\boldsymbol{\mu}, \boldsymbol{\bar\mu}$)

EBVs, regardless whether actual ($\boldsymbol{\mu}$) or average ($\boldsymbol{\bar\mu}$), are simply stored with one value per line. Unlike the sex file, here the line number indicates the candidate index rather than storing a separate index column. See an $n = 4$ example below.

| Variable | File Contents |
| :------: | :------------ |
| $\boldsymbol{\mu} = \begin{bmatrix} 1 \\ 2 \\ 1 \\ 2 \end{bmatrix}$ | `1`<br>`2`<br>`1`<br>`2` |

### EBV Covariance ($\Omega$)

The covariance matrix for expected breeding values (_i.e._ the $\Omega$ when $\boldsymbol{\mu}\sim N\!(\boldsymbol{\bar\mu}, \Omega)$) is stored in [sparse matrix coordinate format](https://en.wikipedia.org/wiki/Sparse_matrix#Coordinate_list_(COO)) (COO). This is another space-separated values file, where each line represents a non-zero value in the matrix. For a given entry $\omega_{ij}\neq0$ of $\Omega$, there's a line with first value $i$ (the row index of the entry), second value $j$ (the column index), and third entry $\omega_{ij}$ itself.

Note that the filetype indexes the matrix rows and columns from one, _not_ zero as is the case in Python. See an $n = 4$ example below.

| Variable | File Contents |
| :------: | :----------- |
| $\Sigma = \begin{bmatrix} \frac{1}{9} & 0 & 0 & 0 \\ 0 & \frac{1}{9} & 0 & 0 \\ 0 & 0 & 4 & 0 \\ 0 & 0 & 0 & 4 \end{bmatrix}$ | `1 1 0.11111111111111`<br>`2 2 0.11111111111111`<br>`3 3 4.0`<br>`4 4 4.0` |

### Relationship Matrix ($\Sigma$)

There are two standard formats that RobustOCS can work with with the relationship matrix, with which we use depending how we choose to model relationships in the cohort. Firstly, we can model the relationships using a covariance matrix in which case $\Sigma$ is stored in [COO format](https://en.wikipedia.org/wiki/Sparse_matrix#Coordinate_list_(COO)) (as $\Omega$). See an $n = 4$ example below.

| Variable | File Contents |
| :------: | :------------ |
| $\Sigma = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$ | `1 1 1`<br>`2 2 1`<br>`3 3 1`<br>`4 4 1` |

We can also model the relationships using a pedigree tree, which can be stored in a `*.ped` datafile, a [CSV file](https://en.wikipedia.org/wiki/Comma-separated_values) with columns `i`, `p`, and `q`, where unknown parents are represented by a zero. Note that for computing WNRM it doesn't matter whether each of $p$ and $q$ is a sire or dam, but the labelling must be such that $p < q$.

Consider an example with four candidates:

1. a sire with unknown parentage,
2. a dam parented by the first and an unknown dam,
3. a dam parented by the first and the second,
4. a dam parented by the first and the third.

We can represent these relationships using a digraph, the with associated pedigree file shown below. Once the tree loaded RobustOCS generates $\Sigma$ as Wright's Numerator Relationship Matrix (WNRM) using [Henderson's algorithm](https://www.jstor.org/stable/2529339).

| Variable | Pedigree Tree | File Contents |
| :------: | :---: | :------------ |
| $\Sigma = \begin{bmatrix} 1 & 0.5 & 0.75 & 0.875 \\ 0.5 & 1 & 0.75 & 0.625 \\ 0.75 & 0.75 & 1.25 & 1 \\ 0.875 & 0.625 & 1 & 1.375 \end{bmatrix}$ | <img style="float:right" src="https://user-images.githubusercontent.com/5920259/92502551-f7831300-f1f7-11ea-9a1a-e1f260045314.png"> | `i,p,q`<br>`1,0,0`<br>`2,1,0`<br>`3,1,2`<br>`4,1,3` |

## Realistic Data Generation

As [mentioned](https://github.com/Foggalong/RobustOCS/wiki/Examples#scaling-to-realistic-examples), the examples with 50, 1000, and 10,000 candidates are generated using [AlphaSimR](https://github.com/gaynorr/AlphaSimR) to have a realistic structure. The original simulation was of a 12,000 candidate cohort. Based on that simulated data we constructed:

- $\boldsymbol{\bar\mu}$, a vector of length 12,000 computed as the posterior mean over 1000 samples of the expected breeding values,
- $\Sigma\in\mathbb{R}^{12,000\times12,000}$, a 12,000-by-12,000 matrix measuring co-ancestry between individuals based on the pedigree data,
- $\Omega\in\mathbb{R}^{12,000\times12,000}$, the a 12,000-by-12,000 covariance matrix between those 1000 EBV samples.

In each case for the 50, 1000, and 10,000 examples we then took the $n$ youngest individuals from the full generated cohort of 12,000. The implications of this non-random example are unknown.
