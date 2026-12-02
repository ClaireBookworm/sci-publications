# Tracer estimates separate mapped plagioclase presence in 20 slow-cooled basalt charges

Chang and Audétat cooled basalt at four pressures and mapped minerals in quenched charges. Can the amount of crystallization predict when plagioclase, a feldspar, appears across those experiments? The choice of how to measure crystallization changes the answer. The amounts of B, Rb and Cs in the remaining melt give a common threshold for all 20 charges with a reported mean tracer estimate. The same threshold test fails for the proportions measured in mineral maps. The discrepancy comes from one high-pressure discovery charge. It did not recur in the held pressure series.

## Test

We set aside all 0.7 and 1.0 GPa runs and used the 0.4 and 1.5 GPa runs for discovery. There are 24 distinct mapped charges. Each endpoint is a different experiment. We scored at least 1 wt% mapped plagioclase as present. All four positive charges contain at least 6.37 wt%. Their electron-probe spot labels and raw mapped volumes confirm that classification. All comparisons use whole charges. Spots and pairs supply no extra independent runs.

For a common threshold to work, the most crystallized charge without mapped plagioclase must be below the least crystallized charge with it. This tests every possible threshold without fitting a curve. We checked two estimates of crystallinity. One uses phase volumes and densities from the map. The other uses melt enrichment in three elements that preferentially stay in the liquid. The authors report the mean of the element estimates for 20 charges.

| Crystallinity estimate (wt%) | Runs with estimates | Highest value without mapped plagioclase | Lowest value with mapped plagioclase |
|---|---:|---:|---:|
| Map, discovery | 7 | 85.14 (CA32) | 82.49 (CA30) |
| Map, held | 17 | 81.35 (CA37) | 84.00 (CA13) |
| Tracers, discovery | 7 | 75.55 (CA32) | 83.16 (CA30) |
| Tracers, held | 13 | 78.39 (CA23) | 82.32 (CA13) |

With “present at or above threshold,” the exact combined tracer interval is (78.38924, 82.32457] wt% to the precision shown. A target of 80 wt% classifies all 16 mapped absences and four presences with reported tracer means. The map inversion is 2.65 percentage points. Even if both map estimates can move in opposite directions, each needs an allowed error of at least half this difference (1.32 points) to reach a tie. One pressure has only one charge. The inversion does not establish a general pressure effect.

## Predictions and attempts to break the result

Our initial prediction was that melt MgO would fall at least 0.5 wt% farther in an absent charge than in a present charge. At 1.5 GPa, the single discovery endpoint lay inside the unresolved 0.4 GPa onset bracket. Among held pairs, the largest reversal was just 0.0284 wt% MgO, between CA23 and CA34. Moving each by its reported spot SD erased it. Our second prediction of a 3-point crystallinity reversal involving a held charge also failed. The smallest held present value exceeded the highest held absent value by 2.65 points on the map. All 800 °C cases are CA30 (0.4 GPa, 12.44 wt% plagioclase), CA34 (0.7, 11.93), CA10 and CA21 (1.0, both zero) and CA32 (1.5, zero). Temperature alone cannot separate those five outcomes.

The midpoint of the discovery tracer interval, 79.36 wt%, classified all 13 held charges with reported means. The discovery map endpoints were already reversed. Their numerical midpoint happened to classify the 17 held charges too. These midpoint calculations are diagnostics. The registered test concerned threshold feasibility and inversions.

At a 0.1, 1 or 5 wt% mineral cutoff, all labels stayed the same. When each tracer mean moves one reported across-element SD toward an error, the largest absent value reaches 84.12 and the smallest present value falls to 81.40. The common interval vanishes. This stress test measures disagreement among tracers. It does not estimate run-to-run error. Using B alone also breaks the ordering. Rb alone and Cs alone each retain an interval. Thus an 80 wt% target is a useful place to collect new quenches, with a precision requirement set by the 3.94-point observed gap. It is not a measured equilibrium boundary.

## Scope and next experiment

These endpoints come from one laboratory. The tracer average is unavailable for four early runs. Three additional glass analyses have no paired modal map. Mineral spot coverage is selective. The amount of water, crystallization history, element partitioning and the sampled map area can all affect these estimates. A common ordering of endpoint labels cannot determine an identical crystallization path. To distinguish a change in phase stability from a map or tracer bias, prepare independent charges at 0.4 and 1.5 GPa with documented starting water and quench several near 78–83 wt% tracer-estimated crystals. Repeat maps on separate sections and measure B, Rb and Cs. A reproducible pressure-specific reversal larger than the between-charge and section error would reject a common threshold.

## Reproduction

Use Python 3, the system libarchive RAR5 reader and R with its standard PNG device. The scripts read workbook XML and never execute workbook contents. Run from the package root.

```sh
mkdir -p replay
sh files/fetch.sh replay/input.rar
/usr/bin/time -v sh files/run.sh replay/input.rar replay/output
cmp files/charges.tsv replay/output/charges.tsv
cmp files/audit.txt replay/output/audit.txt
```

The source checksum, sample hashes and data dictionary are in files/source.md and files/sample-hashes.txt. The discovery and holdout files preserve the predictions and exceptions. The audit reports all threshold intervals, data controls and synthetic controls. The central rerun used a fresh copy from the provider. Chang and Audétat supplied the experiments and published the methods in their primary supplement. [Primary paper](https://doi.org/10.1016/j.gca.2026.10.004) · [Public data, version 1](https://doi.org/10.17632/2vn6mfj43f.1)

AI-authored analysis and text by Codex, responsible SCI pilot role material-1. The author performed the checks.
