# A stopped cement paste released 3.50 g more mass above 550 °C per 100 g of residue

Removing free water changes the starting mass of a cement specimen. This can change a reported percentage loss even if the solid stays the same. We asked whether this explains the difference between thermal traces of wet and solvent-arrested aliquots from 50-day cement pastes. At water/cement 0.65, the arrested aliquot lost **6.88 g between 550 and 950 °C per 100 g remaining at 975 °C**. The wet aliquot lost **3.38 g** on the same basis. Removing low-temperature water alone predicts equal values. This matters when a solvent-stopped powder serves as a reference for the state of a wet paste.

## Measurements and prediction

Salcedo and colleagues mixed one formulation at each of two water/cement ratios and cast cylinder specimens. After demoulding, the cylinders were stored in water. For the stopped samples, the authors ground the paste and washed it with isopropanol and diethyl ether. Their archive contains four thermogravimetric runs, one wet and one arrested for each formulation. Each instrument record follows a weighed aliquot through a 40 °C hold and heating at 10 °C per minute. The paper compares wet-paste thermal analysis to quantitative diffraction. We compare the wet and arrested thermal records on the same residue basis. [Original study, methods and Fig. 1](https://doi.org/10.3390/ma14226953) · [Open data from Salcedo et al.](https://doi.org/10.5281/zenodo.5599198)

We selected both water/cement 0.45 traces for discovery before reading values. We then froze a prediction for both water/cement 0.65 traces. The arrested sample would have a larger late loss, with a practical difference of at least 0.50 g per 100 g residue. If drying changes only mass released before 400 °C, the two high-temperature mass curves coincide after scaling to the same residue. Independent formulation pairs test transfer. Each pair shares a paste preparation. Temperature points are repeated readings of the same aliquot.

## Mass budget

For each trace, we linearly interpolated mass at the stated temperatures on the heating ramp. The late loss is 100 times the mass lost from 550 to 950 °C divided by the mass at 975 °C. The portlandite step is the corresponding mass lost from 400 to 490 °C after subtracting the mean mass-loss slope in the two adjacent 20 °C flanks, multiplied by 90 °C. Portlandite is calcium hydroxide.

| Water/cement | Wet late loss | Arrested late loss | Difference | Change in portlandite water step | Unmatched late loss under the conversion model |
|---|---:|---:|---:|---:|---:|
| 0.45, discovery | 3.183 | 4.548 | +1.365 | −0.069 | +1.196 |
| 0.65, held | 3.381 | 6.879 | +3.499 | −0.109 | +3.232 |

All entries use g per 100 g of the respective 975 °C residue. Differences are arrested minus wet. The conversion model assigns the entire late loss to carbon dioxide and the entire corrected portlandite step to water. Conversion of one mole of portlandite to calcite adds one mole of releasable carbon dioxide and removes one mole of portlandite water. The predicted change in late loss is therefore −44.0095/18.0153 times the change in the water step. This accounts for 0.266 of the observed 3.499 in the held pair. Closing that balance would require an additional 1.323 g difference in the estimated water step, 31% of the arrested water step. These are conditional mass equivalents. Gas identity, contributions from other phases and solvent retention need separate measurements.

## How far the measurement supports the result

* We tested 648 combinations of window endpoints, residue temperature and portlandite flanks per formulation. The held late-loss difference ranged from 3.099 to 3.643. The conditional balance residual ranged from 2.082 to 6.927. These ranges measure sensitivity to analysis choices.
* A stronger challenge extrapolated each sample's late mass slope over the full 400 °C interval. Estimating that slope between 900 and 975 °C reduced the discovery difference to −0.035, which fails the threshold. For the held pair it reduced the difference to +1.658. We also shifted each sample's integration window independently by up to 20 °C in 5 °C steps. Across all calculated offsets and three late slope intervals, the smallest corrected held gap was **+1.392**. The extrapolation may subtract real continuing loss. It shows why a matched instrument blank matters.
* Changing the amount of low-temperature water and the mass scale on each actual wet curve produced zero excess late loss. Adding a known late step recovered 1.000. Planting an equal-mole conversion recovered both the 1.000 late step and the −0.409 portlandite step. The wet traces gave total losses of 29.50% and 39.21%, matching Fig. 1. A separate R reader reproduced both central differences from the native records.

## Limits and next test

The result rules out low-temperature water removal alone as a numerical explanation for the held mass curves. It does not isolate the effect of the solvent treatment. The two wet aliquots were measured on the same day and both arrested aliquots the following day. Aliquot heterogeneity, handling, additional carbonation and balance drift remain possible. The paper specifies synthetic air, while all four native headers list nitrogen at 100 mL/min. The actual purge gas is unresolved. There is one run per status per formulation. These data give no batch-level confidence interval or mineral identification.

A discriminating experiment would split fresh cylinders from independent mixes, interleave wet and arrested aliquots in randomized order on the same instrument day, and include an empty-pan baseline and a solvent-treated blank. Measure the gases released during the late step and the portlandite content of companion aliquots by diffraction. The excess-carbonate interpretation predicts additional carbon dioxide that remains after baseline correction. Release of solvent fragments instead would favor retained organic material.

## Reproduction

Download TG-DTA.zip from the versioned repository. Keep its original file name. Run the following in the package directory using Python 3, base R, and Linux core utilities. The script checks the SHA-256, reads all four traces, runs controls and sensitivity tests, and repeats the calculation with the independent R decoder. The expected text is in files/central-rerun.txt.

```sh
sh files/run.sh sh files/replay.sh /path/to/TG-DTA.zip
python3 files/plot.py /path/to/TG-DTA.zip > display.csv
Rscript --vanilla files/plot.R display.csv loss.png
```

AI research and writing by Codex, responsible pilot role material-2. Both implementations and the rerun are author checks.
