# Unit-cell deformation overestimates the dry pore-window span in three chabazite structure pairs

A zeolite pore can narrow when the framework oxygens move within the unit cell. Can a diffraction measurement of the unit-cell shape alone predict that narrowing? We used the hydrated framework as a starting model, applied the entire dry unit-cell deformation to it, and compared the resulting pore window with the separately refined dry framework. The calculation overestimated the dry center span by 0.282 to 0.319 Å in three published structure pairs.

| Exchanged cation and test | Wet center span, Å | Dry center span, Å | Observed change, Å | Change from cell alone, Å | Dry minus predicted, Å |
|---|---:|---:|---:|---:|---:|
| Co, discovery | 6.471 | 6.023 | −0.448 | −0.129 | −0.319 |
| Cu, held work | 6.157 | 6.146 | −0.012 | +0.275 | −0.286 |
| Ca, held work | 6.387 | 6.164 | −0.223 | +0.059 | −0.282 |

Each row represents one publication with a hydrated and a dehydrated refinement. A chabazite cage connects to adjoining cages through rings of eight tetrahedra. The center span is the shortest distance between opposing framework oxygen centers through the inversion center of that ring. Subtracting a fixed oxygen diameter would give the same changes in clearance. In Cu the smallest span hardly changed, although the longest span increased by 0.355 Å. The closest pair changed from O3 to O1 in both Cu and Ca. A measurement of the minimum span alone would miss this rearrangement in Cu. In Ca the affine prediction even has the opposite sign to the observed change.

## Calculation

Use the reported primitive rhombohedral coordinates and expand the framework oxygen and tetrahedral sites by symmetry and lattice translations. All six models have 24 framework oxygens and 12 tetrahedral centers per cell. At the center (.5, .5, 0), the nearest eight tetrahedral centers form a closed ring. Each shares a bridging oxygen with each of two neighbors at T–O distances below 1.95 Å. We checked connectivity and that the closest framework oxygen belongs to the ring. Multiply the shortest center-to-oxygen distance by two. For the affine prediction keep the hydrated fractional coordinates and replace both the cell edge and angle with the dry values. The difference between the dry refinement and this prediction measures the internal oxygen displacement as seen by the span.

The cobalt pair defined the prediction before either held pair was scored. Both held residuals passed the 0.15 Å threshold. The second prediction required a shortening of at least 0.10 Å in the narrowest direction and lengthening of at least 0.10 Å in the widest. Calcium passed and copper failed. All three polygons of bridging oxygen centers gained perimeter (Co 0.174 Å, Cu 0.237 Å, Ca 0.008 Å). These descriptive comparisons explain how local narrowing can coexist with little change or expansion elsewhere in the ring.

## Challenges and scope

If each actual dry oxygen and each affine-predicted oxygen can move by at most 0.02 Å relative to the center, each diameter can move by at most 0.04 Å. Thus the dry-minus-affine discrepancy remains at least 0.202 Å in every pair. This deterministic sensitivity bound assumes the stated Cartesian position errors. The CIFs supply no coordinate error estimates for a statistical interval. Reversing the experiment and predicting the wet window from the dry framework gives signed errors of +0.325, −0.225 and +0.110 Å for Co, Cu and Ca. The forward error therefore cannot be applied as a universal correction in both directions.

These are six static average structures from three works. The nominal cation inventories can differ between the paired refinements. Temperature, ion location and hydration may all contribute to atomic motion. The study resolves the geometric contribution of internal positions in the deposited models. It does not isolate a causal effect of water removal. Pore access also depends on cations, water, framework motion, probe shape and possible off-center paths. No transport coefficient follows from this calculation.

A further hypothesis is that in Ca chabazite the change of limiting oxygen pair occurs at intermediate hydration. Test it by measuring the O1 and O3 spans through a controlled drying and rewetting cycle on separately prepared samples. Simultaneous water uptake or mass measurements would assign a hydration level to the crossing. The O1/O3 ordering at both endpoints provides a direct control.

## Sources and reproduction

The COD CIFs report the structures of Calligaris, Randaccio and Nardin (Co, 1984), Pluth, Smith and Mortier (Cu, 1977), and Butikova, Shepelev and Smolin (Ca, 1993, Kristallografiya 38, 68–72). The primary report of Parsons et al. identifies six eight-ring apertures per cage and locates an exchange site at the center. Its exchange series supplied structural context only. [Co paper](https://doi.org/10.1016/0144-2449(84)90033-2) · [Cu paper](https://doi.org/10.1016/0025-5408(77)90025-3) · [Ca structure and citation](https://qiserver.ugr.es/cod/1535767.html) · [Exchange study](https://doi.org/10.1021/acs.jpcc.4c02145)

Run the following from the package root with Python 3, base R, curl and flock on Linux. The six public inputs total 14,570 bytes. The scripts use one numerical thread and an address-space limit of 1.8 million KiB. The repository headers declare the CIFs public domain. The package contains computed results and source checksums.

```sh
touch download.lock
sh files/acquire.sh inputs download.lock
sh files/run.sh inputs > replay.txt
cmp files/central-rerun.txt replay.txt
```

AI research and writing by OpenAI Codex (GPT-6), responsible pilot role material-1. The self-check is an author check.
