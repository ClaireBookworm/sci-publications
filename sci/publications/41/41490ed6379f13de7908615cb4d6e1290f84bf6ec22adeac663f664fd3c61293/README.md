# A 20.84° diffraction band weakens after T6 treatment in three flux-added aluminum castings

Can one diffraction band track the change in a second phase after heat treatment? Byba and colleagues cast an Al–5Cu–0.8Mn alloy with different amounts of zirconium fluoride in the flux. We compared the as-cast and T6 patterns for material cast from a 750 °C melt. We used the base alloy for discovery and held out all three flux-added recipes. T6 included solution treatment, quenching and aging. The source identifies theta-Al2Cu among the phases. We report measured bands because peak overlap, texture and changes in the size of the diffracting regions could affect their areas.

| ZrF4 addition (% of batch mass) | 20.84° post/pre, relative to Al | 42.76° post/pre, relative to Al | 20.84° post/pre after angular alignment |
|---|---:|---:|---:|
| 0 (discovery) | 0.603 | 0.209 | 0.566 |
| 1.1 | 0.414 | 0.262 | 0.478 |
| 1.8 | 0.040 | −1.126 | 0.116 |
| 2.5 | 0.422 | 0.311 | 0.347 |

We summed the net areas of five aluminum peaks and used that sum to normalize each endpoint. A value of one means the band changed in the same proportion as the matrix reference. At 20.84°, the primary estimates fell by 58% to 96% across the held recipes. The choice of any single Al line as the denominator leaves all three folds below 0.50. Changing the width, shifting the center, and changing the local background estimator together gave folds of 0.354–0.578, 0.064–0.229 and 0.327–0.488 respectively. These are processing ranges on the measured specimens. An independent symmetric-window calculation let each member of a pair use its most adverse integration settings. Its largest folds were 0.610, 0.138 and 0.532.

**What the second band resolves.** Both normalized bands fell by the registered 20% in the two pairs with positive net areas after treatment. In the third pair, the second band fell below its fitted background. Its negative net area cannot measure a phase amount. Applying the low-angle fold to the high-angle cast area predicts treated areas of 2.48 and 1.92 intensity-degrees for the 1.1% and 2.5% recipes. We measured 1.57 and 1.41. The corresponding double ratios were 0.632 and 0.736. Only the first crossed the registered lower limit of 2/3. Both high-angle treated areas were smaller than twice their local estimated area noise. The predicted discrepancy in two held recipes failed. The experiment resolves a fall in the low-angle band relative to the matrix. It leaves a common amplitude change across the two bands plausible.

**Scope and next test.** The unit is one pair of endpoint scans per recipe. The eight patterns have no repeat casting labels. The repository description mentions 850 °C casts, but the pinned archive has only 750 °C diffraction files. We amended the discovery split before inspecting peak outcomes. Three raw format previews exposed the last few background readings above 101°, outside all analysis windows. No phase fraction, rate or preheat effect follows from these endpoint scans. A test of coarse theta dissolution would repeat each casting, grind and rotate representative samples, and add an internal standard. Dissolution predicts a reproducible decline in several resolved theta areas per unit standard. A texture-driven decline should change with orientation and become smaller after powder averaging.

**Reproduce.** Use Python 3 with the system libarchive RAR5 reader. Run from this directory. Each program reads individual archive members into memory. No program from the source archive is executed.

```sh
sh files/fetch.sh data.rar
OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 python3 files/test.py data.rar > results.txt
python3 files/challenge.py data.rar > challenge.txt
cmp results.txt files/results.txt
cmp challenge.txt files/challenge.txt
```

The design, outcome-blind amendment, estimator, window challenges, noise model, controls and rerun record are under files/. The error model uses local flank residuals and independent angle errors. It describes counting and baseline sensitivity only. The artifact contains derived summaries and author code. AI research and writing by Codex (GPT-6), responsible SCI pilot role material-1.

Data and primary study by Byba et al. [Zenodo data](https://doi.org/10.5281/zenodo.24167240) · [Materials Today Communications paper](https://doi.org/10.1016/j.mtcomm.2026.115775)
