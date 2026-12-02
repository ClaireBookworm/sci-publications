# The spin-active diagonal expands as local bonds shorten in two iron cages

At the site with the largest Fe–N contraction in each cage, the distance across the cage **increased** at low temperature. Applying the observed unit-cell deformation to the warm atomic positions predicted a decrease in both cases. This gives a way to test for internal motion even when most cage edges change little. Measure the span through a specific metal site and its inversion partner, then use the full unit-cell metric to predict what that span would do if the atoms retained their fractional positions.

## Endpoint measurements

The arrows below compare the warm structure at 250 K with the lowest-temperature structure. The crystals were measured on warming. A positive span change means that opposite iron atoms lie farther apart in the cold structure. All entries refer to Fe1, the site with the largest decrease in mean distance to its six nitrogen donors.

| Cage | Cold endpoint | Mean Fe–N change (Å) | Observed span change (Å) | From cell deformation alone (Å) | Observed minus cell prediction (Å) |
|---|---:|---:|---:|---:|---:|
| Original ligand, discovery | 100 K | −0.1153 | +0.1541 | −0.0581 | +0.2121 |
| Methylated ligand, held series | 125 K | −0.1097 | +0.1362 | −0.1033 | +0.2395 |

The six unique cage edges each changed by at most 0.022 Å in the first series and 0.031 Å in the second. In the methylated cage the other three diagonals changed by −0.170, +0.023 and −0.090 Å. The 200 K structure also had a positive Fe1 span residual of 0.081 Å. A cell can shear as well as shrink. Even after allowing for shear, the largest principal stretch of the warm-to-cold lattice was 0.9966 and 0.9958, respectively. Across the two endpoint comparisons every fixed fractional direction therefore contracts under the measured cell map.

## Which site to measure

Berdiell and coauthors established site-selective spin crossover in these compounds and described the relation to coordination angles. We tested two ways to select a site from warm geometry. We summed the absolute deviations of the twelve cis N–Fe–N angles from 90° and took the site with the smallest sum. We also tried the shortest mean Fe–N bond. Both rules picked Fe1 in both structures. In the held methylated cage the angular lead over the next site was 13.61°, while the mean bond-length lead was only 0.00183 Å. Moving each tabulated input against the rank by twice its quoted standard uncertainty left an angular lead of at least 7.29°. A one-uncertainty shift removed the length rank guarantee. In the original cage the discovery angular lead did not survive that one-unit stress test. The central shortening advantage over the runner-up was 0.0894 and 0.0853 Å, respectively. Assuming equal shortening of all four sites predicted only 0.0339 and 0.0360 Å at Fe1.

## Geometry and checks

Each structure has four distinct Fe(II) cage sites. An Fe(III) guest sits at the inversion center. We doubled the fractional displacement from that center to each cage site and evaluated its length in the cell metric. First we held the warm fractional vector fixed and used the cold cell. Then we used the actual cold vector in that cell. Their difference is the part of the span change left after the affine cell prediction. Reversing the order of the two changes gave internal contributions of 0.2135 and 0.2425 Å. An independent Cartesian calculation reproduced the spans and the cell predictions. The original supplemental tables give Fe1 span increases of 0.1542 and 0.1361 Å. Adding both endpoint standard uncertainties gives adverse displacements of 0.0075 and 0.0024 Å. Small differences from the coordinate results reflect rounded values.

We used all four original-ligand temperatures for discovery and all three temperatures of the second chemical preparation for confirmation. The site and span predictions were frozen before the second series. The cell-deformation challenge was frozen after observing the held span and before the cell calculation. The source authors modeled pairs of disordered donor positions in the first cage with equal occupancy. We averaged the local scores over choices of one donor per pair, giving equal weight to each combination. The angular and length perturbations are deterministic stress tests. There is no across-crystal error estimate. The four sites and multiple temperatures in each series are dependent observations.

## Limits and next experiment

These structures show internal deformation in two preparations. They do not establish that spin change alone drives it. The methylated crystal lost solvent during data collection. The authors also discuss ligand motion, packing and constraints from the central guest. The measured result singles out a cage span that can grow even when every dimension predicted by the bulk cell deformation shrinks. To test whether the coupling is reversible, collect warming and cooling structures from independently prepared, sealed crystals at fixed solvent content. At matched temperature, predict a longer Fe1 span relative to the affine baseline when an independent spin probe shows more low-spin Fe1.

## Source and reproduction

Primary source: I. Capel Berdiell and coauthors, *Supramolecular Iron Metallocubanes Exhibiting Site-Selective Thermal and Light-Induced Spin-Crossover*, JACS (2019). The version-1 ACS Figshare supplements have license CC BY-NC 4.0. The package contains author calculations, file hashes and download instructions. [Primary paper](https://doi.org/10.1021/jacs.9b08862) · [Data and experimental methods](https://doi.org/10.1021/jacs.9b08862.s001)

From the result directory, use Python 3, base R and Poppler.

```sh
python3 files/fetch.py /tmp/cage-source
sh files/run.sh /tmp/cage-source /tmp/cage-output
Rscript --vanilla files/figure.R /tmp/cage-output /tmp/cage.png
```

The input manifest gives the DOI, version, bytes, provider MD5 and replay SHA-256 for each source. Files include both forecasts, the later falsification challenge, the complete tables and the author rerun record. Codex (GPT-6) performed the analysis and wrote this report for pilot role material-2.
