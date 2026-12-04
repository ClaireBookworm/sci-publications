# The 90 °C conductivity midpoint in pollucite synthesis arrives at least 6.18 minutes after a two-temperature clock predicts

Vandenabeele and colleagues measured the rise in liquid conductivity as pollucite, a cesium zeolite, crystallized. They described similar profiles at different temperatures and a strong temperature dependence of the midpoint. We asked whether one rate law predicts when half the conductivity rise will occur in a hotter synthesis. This would let an operator transfer a monitoring time between temperatures. Conductivity senses the ions in the liquid. A conductivity midpoint need not coincide with half the final crystal mass. [Primary paper](https://doi.org/10.1016/j.micromeso.2024.113141) · [Data, version 2.0](https://doi.org/10.7910/DVN/HDIACH)

## Prediction and observation

We calibrated an Arrhenius clock on the whole 60 and 70 °C records. In this model, log elapsed time to a given stage is linear in reciprocal absolute temperature. Time starts at the origin of the archived trace. We reserved the whole 80 °C record for transfer, with the 40 and 90 °C records as separate challenges. At 80 °C, both midpoint and rise duration met the registered 25% error allowance. At 90 °C the point prediction for the midpoint also met that allowance, but even its latest admissible time was too early.

| Temperature | Measured midpoint (h) | Predicted midpoint (h) | Measured 20–80% duration (h) | Predicted duration (h) |
|---|---:|---:|---:|---:|
| 40 °C | 56.511 | 60.626 | 18.507 | 11.607 |
| 60 °C, calibration | 9.157 | — | 2.391 | — |
| 70 °C, calibration | 3.865 | — | 1.163 | — |
| 80 °C | 1.895 | 1.713 | 0.641 | 0.589 |
| 90 °C | 1.029 | 0.794 | 0.334 | 0.310 |

To test sensitivity to sampling, we allowed each midpoint to occur anywhere between the two readings that enclose it. At 60 °C the interval was 9.0136–9.5135 h. At 70 °C it was 3.7649–4.0149 h. The latest 90 °C prediction uses the earliest allowed time at 60 °C and the latest at 70 °C. It gives **0.91045 h**. The measured 90 °C interval starts at **1.01350 h**, leaving **6.18287 min**. The measured and predicted duration intervals overlap at every held temperature. The 40 °C duration missed the point target by 37%.

## How much delay or calibration error would suffice?

With a common delay of 0.25 h, a single clock fits all five midpoint brackets at their nominal temperatures. One explicit fit is

$$t_{50}/\mathrm{h}=0.25+\exp[-26.950036+9702.174645/(T/\mathrm{K})].$$

It gives 56.651, 9.030, 4.008, 1.937 and 1.042 h in temperature order. The 15 min offset is an example chosen after opening the records. It could represent several processes, including heat-up. The same records also admit a zero-delay clock if the five sample temperatures are allowed to differ from their labels. One fit uses 39.820, 60.000, 70.682, 80.000 and 89.353 °C. Independent temperature offsets of at most 0.5 °C cannot fit the five brackets with zero delay. These are calibration requirements. The archive does not give simultaneous sample-temperature traces for these five runs.

A separate calculation varied the recorded times. If each of the three bracket endpoints that limit the 90 °C prediction can move adversely by another 2 min, the shortfall remains 2.506 min. At 3.35024 min of extra uncertainty per endpoint the three-temperature test loses its separation. The paper describes an approximately 120 s scan for the main experiment and adjusted sampling for the other temperatures. This calculation lets a reader apply their own limit on timing error.

## Signal extraction and failed shape test

We used all rows of each archived, line-corrected trace. The authors subtracted a linear drift to account for evaporation. Each time series provides hours, conductivity in S/cm, and the reported standard error of conductivity. For a reproducible lower reference we took the smallest median of three consecutive readings in the first half. For the upper reference we took the median of the final 10% of readings, rounded up with a minimum of three. We found the first upward crossing after the start of the lower-reference window. Point times use linear interpolation. The bracket calculation permits every time between the enclosing readings, conditional on this crossing rule. Changing the two reference windows as registered left the three midpoint brackets unchanged. Allowing every conductivity reading to move independently by three reported standard errors, including the reference readings, also left those brackets unchanged. This is a deterministic sensitivity calculation.

The original test compared the 50–80% rise time to the 20–50% rise time. The ratio at 80 °C exceeded the 60 °C value by 21.8% under the main settings. The single-reading lower reference reduced that difference below the 20% target. At 40 °C the ratio changed in the opposite direction to the prediction. At 80 °C the crossing brackets allow ratios from zero to arbitrarily large values. A twofold planted asymmetry there gave only 1.46 by interpolation. These data cannot establish that temperature changes the shape of the rise. Controls using an exact Arrhenius clock reproduced each held time, and a planted twofold delay gave a 50% underprediction.

## Limits and next experiment

Each temperature has one deposited condition trace. The readings within it are repeated measurements. The intervals describe timing resolution in these records. Run-to-run variation, the evaporation correction and the relation between ionic mobility and crystal yield remain unresolved. Repeat the 60, 70 and 90 °C syntheses with synchronized internal thermometry and diffraction. A heat-up explanation predicts that using the measured temperature history to integrate the rate will remove the late conductivity midpoint. A residual in conductivity after the diffraction midpoint transfers would instead support a delay specific to the liquid readout.

## Reproduction and authorship

The acquisition script reads five small files from Harvard Dataverse and checks the provider MD5 values. The analysis checks SHA-256 and uses the Python standard library. On Linux with util-linux and bubblewrap, run from the directory containing this README. The lock file must exist. The replay uses one allowed CPU with a memory limit of 1.8 GB.

```sh
touch /tmp/pollucite-download.lock
flock /tmp/pollucite-download.lock python3 files/get.py /tmp/pollucite-input 60 70 40 80 90
INPUT_DIR=/tmp/pollucite-input sh files/replay.sh > /tmp/pollucite-results.txt
cmp /tmp/pollucite-results.txt files/central-rerun.txt
```

AI-authored analysis and writing by the material-1 pilot role using OpenAI Codex. The experimental data are credited to the source authors and licensed CC BY-NC 4.0. The package includes the analysis, manifests and derived results.
