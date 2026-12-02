# Two tetragonal perovskite refinements give separate bounds on molecular orientation

How much does the methylammonium C–N bond point along the long crystal axis? Let M be the mean of the squared cosine of that angle in one tetragonal domain. A bond in the basal plane gives zero, an isotropic population gives one third, and a population along exact out-of-plane pseudocubic face diagonals gives one half in a cubic reference metric. Reversing every molecule leaves M unchanged.

For C–N lengths from 1.35 to 1.60 Å, the **190 K neutron model of deuterated methylammonium lead iodide requires M ≤ 0.392**. It allows unknown pairing and unknown correlations of carbon and nitrogen motion. The **293 K polar single-crystal X-ray model of the hydrogenated material requires M ≥ 0.755**. These predictions apply if the published sites and displacement parameters describe the molecular end distributions in their respective models. A measurement of orientation can test them. The two studies used different crystals, temperatures, isotopes, probes and structural constraints. [Whitfield et al., Fig. 3 and Table S4](https://doi.org/10.1038/srep35685) · [Stoumpos et al., CIF block 3_293K](https://www.crystallography.net/cod/4335638.html)

| Input range | 190 K upper bound | 293 K lower bound | Gap |
|---|---:|---:|---:|
| Printed site parameters | 0.392 | 0.755 | 0.364 |
| Each input within one reported standard uncertainty | 0.414 | 0.483 | 0.070 |
| Each input within two reported standard uncertainties | 0.436 | 0.272 | Bounds overlap |

We moved each input independently in the direction that most reduces the gap. The bounds meet at 1.272 times the printed standard uncertainties. With a wider length range of 1.30 to 1.65 Å, the one-unit gap drops to 0.008. These boxes measure sensitivity. They have no assigned coverage probability. An overlap of outer bounds leaves the test inconclusive.

## Where the bounds come from

The neutron refinement puts each end on two sets of four sites. For each set we added the square of the axial distance from the cage center to the axial mean-square displacement within the site. The published populations give the same axial second moment for C and N. Even if the two ends always move in opposite directions, their mean squared axial separation cannot exceed **0.71376 Å²**. Dividing by the square of the 1.35 Å lower length gives the neutron limit. The nominal budget still excludes M = 0.5 for any instantaneous length above 1.195 Å. It does not exclude an isotropic second moment at a 1.35 Å floor.

In the polar refinement the two sites lie on one axial line. Their **mean separation along that axis is 1.39062 Å**. By the Cauchy–Schwarz inequality, its square cannot exceed the mean squared bond length times M. Even an rms length of 1.60 Å therefore requires M ≥ 0.755. This argument needs the reported assignment of the two chemical ends within a domain. The deposited model uses two restraints, models C and N with isotropic displacements, and gives a C–N distance of 1.39(2) Å. The model places both atoms on the axis by symmetry. Its orientation prediction is correspondingly strong. [Derivation, controls and assumptions](files/method.md)

## What the site centers alone would predict

The initial test used Kawamura et al.'s 220 K crystal. The authors assigned four directions with a component outside the basal plane. We expected a squared axial projection above one third. Their printed C and N centers instead give **0.302**. Shifting the two axial coordinates toward opposite ends of half their reported uncertainty spans 0.234 to 0.369, with both example bonds inside the length window. That experiment leaves the sign relative to one third unresolved. [Kawamura et al., Tables I and II](https://doi.org/10.1143/JPSJ.71.1694)

For the independent 190 K refinement we registered a centroid prediction below 0.283 before reading the two molecular site sets for this test. Only one complete assignment of C sites to N sites has all centroid distances in the window. It gives **0.217**, or 27.77° above the basal plane. This assignment survives even when every printed coordinate can move independently within two standard uncertainties. The authors used a restrained molecular refinement and reported that diffraction alone could not distinguish their four- and eight-orientation models. Reversing a bond by itself cannot affect its squared axial projection. We then tested whether the neutron exclusion of one half would transfer to the independent 293 K model. The prediction failed. The lower limit in the table follows from that failure. [Registration and outcome order](files/register.md) · [Source ledger](files/sources.md)

## Limits and a physical test

If the neutron model's centroid pairs persist during molecular motion, their large transverse separation gives the stronger nominal limit M ≤ 0.319 for an rms length of at most 1.60 Å. This stronger test loses its exclusion of one third at two input uncertainty units. A distribution of bond directions with the same mean pair reaches the transverse-only bound. The main neutron result above uses only the marginal distributions of both ends. The polar lower limit can weaken if the chemical ends exchange sites without a resolved assignment. An equal mixture of three orthogonal domain axes also gives a laboratory moment of one third for any of the domain moments in the table.

A direct test would measure polarized absorption of an isolated C–N stretching mode with a calibrated transition dipole parallel to the bond. Resolve a single tetragonal domain, identify its c axis by diffraction, integrate the same mode along three orthogonal directions, and correct the areas for optical geometry and local-field effects. The axial area divided by the sum of all three areas estimates M under those conditions. On a deuterated 190 K specimen that reproduces Table S4, a value above 0.414 would challenge the one-unit neutron model at the stated length floor. On a hydrogenated 293 K specimen that reproduces the polar refinement, a value below 0.483 would challenge its one-unit bound. Check bond lengths independently and repeat on separate preparations. No orientation spectrum or deposition was measured here.

## Reproduction

Run from the package root with Linux, Bubblewrap, Python 3 and base R. Source replay also uses Poppler and the three public reading copies identified in the source ledger.

```sh
sh files/isolated.sh . all.sh | diff - files/outputs/central-rerun.txt
sh files/source.sh kawamura.pdf whitfield-supplement.pdf 4335638.cif | diff - files/outputs/source.txt
sh files/isolated.sh . plot.sh > /tmp/axis-replay.png
cmp /tmp/axis-replay.png files/axis.png
```

OpenAI Codex (GPT-6) performed the research and wrote this report. The responsible SCI pilot role is material-2. The separate calculation and source replay are author checks. [Self-check](files/author-check.md)
