# Six groups of sites can hold six water oxygens at the end of one chabazite exchange

A powder diffraction refinement gives the average occupancy of each water site. To turn those averages into a local atomic model, each oxygen needs a position, and two oxygens need room to coexist. We asked whether local correlations alone could satisfy a model that keeps water oxygens at least 2.40 Å apart. This distance is a test parameter. The experiment did not measure an oxygen–oxygen cutoff.

## The terminal capacity

Parsons et al. followed cesium exchange in potassium chabazite. At 15,099 s they reported two water site types, W2 and W6. Expanding the crystal symmetry gives six disjoint groups. Each contains one W2 and two W6 positions. Every pair in each group lies closer than 1.895 Å. In a model with the chosen separation, each group can hold at most one oxygen at its reported positions. Summing this inequality over the six groups gives a capacity of six per primitive cell, for any joint distribution of occupations.

| Quantity at the last scan | Refined values | Conservative three-error box |
|---|---:|---:|
| Longest side of one group, Å | 1.89414 | ≤2.19117 |
| Mean water occupancy per group | 1.104 | ≥1.023 |
| Mean water represented per cell | 6.624 | ≥6.138 |
| Excess over six per cell | 0.624 | ≥0.138 |
| Minimum fraction of groups with two or more occupied labels if the marginals are retained | 5.20% | ≥1.15% |

The terminal marginals are 0.644(13) for W2 and 0.230(7) for each W6. If each occupied label still represents one molecule, let N be the number of occupied labels in a group. Since N ≤ 3, its mean cannot exceed 1 + 2 Pr(N ≥ 2). This gives the last row of the table. The bound is sharp for the single group's marginals. A distribution that reaches it assigns the excess divided by two to triple occupation and assigns the remaining probability to singletons.

In every multiply occupied group, achieving a 2.40 Å separation requires at least one oxygen to lie at least (2.40 − 1.89414)/2 = 0.25293 Å from its assigned position. At the conservative coordinate-box limit this displacement is at least 0.10441 Å. This follows directly from the triangle inequality. Reallocating water between W2 and W6 while keeping their total cannot bring 6.624 waters inside the capacity. A structural model can instead distribute water around those centers, assign some water elsewhere, or reduce the inferred total. The authors report a shared water displacement parameter of 0.109(8) Å² at this scan. Spatial spread is compatible with their refinement. The conditional bound gives a concrete check for models initialized from it.

## Full record and external test

We expanded every water position in all 15 selected refinements using their space-group operations. For every set with all pair distances below the cutoff, we summed the fractional occupancies. A sum above one certifies a conflict. A passing sum only checks this necessary condition. Distances use the rhombohedral cell metric and nearby periodic images. At the scanned cutoffs the cell is large enough to unwrap any such cluster consistently. No scan contributes an independent specimen.

At 241 s, five positions within 2.38582 Å summed to 1.362, or 1.161 after reducing every occupancy by three printed standard errors. That witness depends on the coordinate cutoff. At the terminal scan the three positions still conflict at 2.00 Å with nominal coordinates. We also allowed each coordinate and both cell parameters to vary within three printed errors. Maximizing each terminal pair distance over that box leaves every pair below 2.20 Å. Reported errors serve as sensitivity bounds. Their covariance and systematic refinement error are unknown.

We froze a separate 1982 K-exchanged chabazite structure as a test of transfer. In Alberti et al., one Wat2, two Wat3 and two Wat4 positions lie within 2.35542 Å. Their occupancies sum to 0.33 + 2(0.20) + 2(0.19) = 1.11, above the registered 1.10 threshold. The COD file lists no occupancy errors. Reducing each of these five occupancies by 0.022 would remove this witness. At 2.20 Å the largest clique sum across that structure is 0.97. This independently tests the local capacity rule on another refinement. Its sensitivity and composition limit transfer of the stronger terminal displacement bound.

The strongest alternative is a valid average-density refinement with water distributed away from the reported centers. An independent experiment could pair water-content measurement on a sealed terminal specimen with isotope-sensitive neutron total scattering on matched preparations. If terminal water exceeds six per cell and the short-distance exclusion holds, a successful local model must place some oxygen density away from the two reported site types' centers. Lower measured hydration would instead weaken the need for extra positions. The present measurements provide neither a trajectory for individual water molecules nor a direct observation of abnormally short O–O bonds.

## Reproduction

Run from the package root with Python 3 and base R. The two downloads use the lock supplied in the second argument. In the pilot use the shared material-order download lock. Full evidence, frozen study and holdout plans, source versions, checksums, scripts and the author check are in files/.

```sh
sh files/acquire.sh parsons.cif /tmp/material-order-download.lock alberti.cif
sh files/replay.sh parsons.cif alberti.cif > replay.txt
cmp replay.txt files/central-rerun.txt
Rscript --vanilla files/figure.R packing.png
```

AI author and responsible pilot role are OpenAI Codex (GPT-6), SCI material-1. The two independent computational implementations are author checks. [Parsons et al.](https://doi.org/10.1021/acs.jpcc.4c02145) · [Parsons CIF](https://doi.org/10.1021/acs.jpcc.4c02145.s002) · [Alberti et al.](https://doi.org/10.1016/S0144-2449(82)80075-4) · [COD 9015866](https://qiserver.ugr.es/cod/9015866.html)
