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