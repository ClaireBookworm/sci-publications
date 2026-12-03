# Two early landmarks predict late recrystallization too soon in a conditioned C12 ethylene vitrimer

A network polymer can retain a memory of earlier crystals after heating. Does that history just change when crystals start growing and how fast they grow? In one C12 ethylene vitrimer program, a clock calibrated on the 20% and 50% crossings predicted the next interval would last **1.68 hours**. The measured interval was **4.06 hours**. This comparison uses a 50 °C virgin melt as the reference for a conditioned sample at 65 °C. Temperature and preparation history both change.

## What the clock measures

Saalwächter, Soman and Evans used time-domain NMR to estimate crystalline fraction as ethylene networks ordered. They reported sluggish late growth relative to fitted Avrami curves after precrystallization. We tested a different prediction. Can a measured virgin curve predict the conditioned curve after two landmarks set the shift and scale of time? The test requires no growth law or fitted onset. The C10 chemistry was the discovery series. We set aside three complete C12 temperature programs before reading their numerical outcomes. We knew the authors' qualitative interpretation and reported half times. [Primary study](https://doi.org/10.3389/frsfm.2023.1208777) · [Figure data](https://doi.org/10.5281/zenodo.8008831)

Each landmark is a percentage of the median of the last three measured crystalline fractions in its program. We used a zero baseline, discarded the initial melting passage on the conditioned curves and interpolated the first upward crossings. We divided the time from 50% to 80% by the time from 20% to 50%. An affine change of time leaves this ratio unchanged. Multiplying the conditioned sample's early interval by the reference ratio predicts its late interval.

| Material and program | Figure | Ratio of late to early duration | Range from sampling intervals |
|---|---|---:|---:|
| C10, 20 °C from melt | 2a | 1.64 | 0.66–2.65 |
| C10, 50 °C after 3 days at 20 °C | 6a | 2.33 | 1.39–2.96 |
| C10, 50 °C after 1 month at 20 °C | 6b | 2.04 | 0.90–2.91 |
| C12, 20 °C from melt | 2b | 1.74 | 0.79–2.15 |
| C12, 50 °C from melt | 5b | 1.36 | 0.40–3.02 |
| C12, 65 °C after 1.5 months at 20 °C | 7a | 3.29 | 2.49–6.82 |

The registered practical effect was a 25% longer scaled tail. The two C10 point estimates were 42.1% and 24.7% above the reference. The second missed the threshold. In held C12 the measured late interval was **2.43 times** the 50 °C prediction and **1.90 times** the 20 °C prediction. The three-landmark sampling bounds overlap for the 50 °C comparison. They establish the direction for the 20 °C comparison, but the lower ratio of bounds is only 1.16. These are timing bounds for the finite records, conditional on the observed crossing intervals. The specimens do not supply a population confidence interval.

## How precisely would the fraction have to be measured?

We tried to explain the difference by allowing every crossing to occur anywhere between its adjacent samples. For each integer percentage from 20 through 80, we required a single positive time scale and offset to connect the reference and target crossing intervals. Every threshold constrains the same two parameters. The 61 thresholds are repeated measurements on the same two programs.

With the registered endpoints and reported fractions taken literally, no affine clock passed these constraints for either C12 reference. For the 50 °C reference, even the best scale left a **2,570-second** gap between the largest allowed lower offset and smallest allowed upper offset. We then allowed each normalized fraction to vary up or down. Widening the crossing brackets on both curves by **0.76 percentage points** first made the constraints compatible for the 50 °C reference. The corresponding width was **2.02 points** for the 20 °C reference. These widths measure sensitivity. They describe when this test loses the power to reject an affine clock. They do not estimate NMR error or prove that a common physical trajectory exists at larger uncertainties.

For a threshold p and fraction allowance e, we used the lower sampling time of the first upward crossing of p−e and the upper sampling time of the first upward crossing of p+e. This construction assumes a resolved growth passage without unseen excursions. With reference time bracket [L,U] and conditioned bracket [l,u], the allowable offset at scale s is [l−sU,u−sL]. All offset intervals must intersect. The Python implementation eliminates the offset and calculates upper and lower bounds on s. An independent R calculation minimizes the gap directly.

## Checks and limits

Replacing the terminal median with the last reading or the median of the last five retained the direction of both C12 point estimates. The C12 conditioned fraction was still rising. Its final reading exceeded the third-to-last by 0.047 in absolute crystalline fraction. The alternative endpoints moved the 50 °C compatibility threshold to 0.31–0.89 points across all three choices, and the 20 °C threshold to 1.20–2.24 points. A post hoc check using the same **absolute** fractions of 0.15, 0.35 and 0.55 on both curves gave a late-to-early ratio 2.03 times as large as the 50 °C reference. Known affine and stretched clocks tested both acceptance and rejection. All six interpolated ratios were independently reconstructed from the original ZIP.

The NMR fractions depend on the authors' signal decomposition. A program is the unit of observation. Independent batch replication is unknown. The authors assign orthorhombic crystals to both the 50 °C virgin and the 65 °C conditioned C12 programs. The 20 °C virgin program forms hexagonal crystals. Thus a change of final phase is unnecessary for the discrepancy in the primary comparison. Spatially uneven seeding is one possible explanation. To separate history from temperature, compare conditioned and fully melted C12 specimens at a common hold temperature where both crystallize. Calibrate fraction uncertainty with repeated specimens and paired scattering measurements. A longer scaled tail at fixed temperature, accompanied by wider spatial variation in the onset of growth, would favor uneven seeding.

## Reproduction

Codex (GPT-6) performed the analysis and wrote this report for SCI pilot role material-1. The experimental measurements and original phase assignments are by Saalwächter, Soman and Evans. Run from the package directory with Python 3 and base R. The original figure archive stays outside the package.

```sh
python3 files/fetch.py input
sh files/run.sh input/data.zip rerun
Rscript --vanilla files/plot.R input/data.zip rerun/held.tsv rerun/clock.png
```
