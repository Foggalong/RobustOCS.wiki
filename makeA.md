```python
makeA(pedigree)
```

Constructs Wright's Numerator Relationship Matrix (WNRM) from a given pedigree structure. This is a symmetric positive-definite matrix which represents the relationships between candidates in the cohort.

## Parameters

- **pedigree : _dict_**<br>
  Pedigree structure in an `{int: [int, int]}` dictionary format, such as that returned from [load_ped](https://github.com/Foggalong/RobustOCS/wiki/load_ped).

## Returns

- **_ndarray_**<br>
  A dense NumPy array which is equal to Wright's Numerator Relationship Matrix.

## Examples

Consider an [example cohort with four candidates](https://github.com/Foggalong/RobustOCS/wiki/load_ped#examples), which when loaded into Python produces the following dictionary representing the pedigree structure

```python
>>> robustocs.load_ped("example.ped")
{1: [0, 0], 2: [1, 0], 3: [1, 2], 4: [1, 3]}
```

If we apply an algorithm, set out in papers such as Henderson [\[1\]](https://github.com/Foggalong/RobustOCS/wiki/makeA#references), to form this into WNRM ($A$). For the $t^\text{th}$ candidate with parent indices $p$ and $q$,

1. If both parents are known, _i.e._ $p > 0$ and $q > 0$,
   1. $a_{ti} = a_{it} = \frac{1}{2}(a_{ip}, + a_{iq})$ for $i = 1, 2, \ldots, t - 1$,
   2. $a_{tt} = 1 + \frac{1}{2}a_{pq}$.
2. If only one parent is known, _i.e._ $p > 0$ and $q = 0$,
   1. $a_{ti} = a_{it} = \frac{1}{2}a_{ip}$ for $i = 1, \ldots, t-1$,
   2. $a_{tt} = 1$.
3. If neither parent is known, _i.e._ $p = 0$ and $q = 0$, 
   1. $a_{ti} = a_{it} = 0$ for $i = 1, \ldots, t-1$,
   2. $a_{tt} = 1$.

We can apply this to the above example, populating the matrix $A$ from the top left entry outwards.  Since candidate 1 has unknown parentage, $(p, q) = (0, 0)$, we simply have $a_{11} = 1$. Candidate 2 has half-known parentage, $(p, q) = (1, 0)$. Thus we have

$$
\begin{align}
    a_{21} &= a_{12} = \frac{1}{2}a_{11} = \frac{1}{2} = 0.5, \\
    a_{22} &= 1.
\end{align}
$$

Candidate 3 has known parentage, $(p, q) = (1, 2)$. Thus we have

$$
\begin{align}
    a_{31} &= a_{13} = \frac{1}{2}(a_{11} + a_{12}) = \frac{1}{2}\left(1 + \frac{1}{2}\right) = \frac{3}{4} = 0.75, \\
    a_{32} &= a_{23} = \frac{1}{2}(a_{21} + a_{22}) = \frac{1}{2}\left(\frac{1}{2} + 1\right) = \frac{3}{4} = 0.75, \\
    a_{33} &= 1 + \frac{1}{2}a_{12} = 1 + \frac{1}{2}\cdot\frac{1}{2} = \frac{5}{4} = 1.25.
\end{align}
$$

Candidate 4 also has known parentage, $(p, q) = (1, 3)$. Thus we have

$$
\begin{align}
    a_{41} &= a_{14} = \frac{1}{2}(a_{11} + a_{13}) = \frac{1}{2}\left(1 + \frac{3}{4}\right) = \frac{7}{8} = 0.875, \\
    a_{42} &= a_{24} = \frac{1}{2}(a_{21} + a_{23}) = \frac{1}{2}\left(\frac{1}{2} + \frac{3}{4}\right) = \frac{5}{8} = 0.625, \\
    a_{42} &= a_{34} = \frac{1}{2}(a_{31} + a_{33}) = \frac{1}{2}\left(\frac{3}{2} + \frac{5}{4}\right) = 1, \\
    a_{44} &= 1 + \frac{1}{2}a_{13} = 1 + \frac{1}{2}\cdot\frac{3}{4} = \frac{11}{8} = 1.375.
\end{align}
$$

Thus our final matrix is

$$\Sigma = \begin{bmatrix}
   a_{11} & a_{12} & a_{13} & a_{14} \\
   a_{21} & a_{22} & a_{23} & a_{24} \\
   a_{31} & a_{32} & a_{33} & a_{34} \\
   a_{41} & a_{42} & a_{43} & a_{44}
\end{bmatrix} = \begin{bmatrix}
   a_{11} & a_{12} & a_{13} & a_{14} \\
   a_{12} & a_{22} & a_{23} & a_{24} \\
   a_{13} & a_{23} & a_{33} & a_{34} \\
   a_{14} & a_{24} & a_{34} & a_{44}
\end{bmatrix} = \begin{bmatrix}
   1.000 & 0.500 & 0.750 & 0.875 \\
   0.500 & 1.000 & 0.750 & 0.625 \\
   0.750 & 0.750 & 1.250 & 1.000 \\
   0.875 & 0.625 & 1.000 & 1.375
\end{bmatrix}.$$

This matrix can then be used as $\Sigma$ in [optimal contribution selection](https://github.com/Foggalong/RobustOCS/wiki/Modelling) problems.

## References

- [\[1\]](https://www.jstor.org/stable/pdf/2529339.pdf) Henderson (1976), _A Simple Method for Computing the Inverse of a Numerator Relationship Matrix Used in Prediction of Breeding Values_, Biometrics 32:1, pg. 69-83.