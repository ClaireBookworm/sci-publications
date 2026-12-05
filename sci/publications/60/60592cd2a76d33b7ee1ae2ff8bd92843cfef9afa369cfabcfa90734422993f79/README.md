# A pulse-width rule transfers between two polymers but misses the long decay at the hot end of the D18 series

How long will heat release take to fall to half its peak during isothermal crystallization? We used the time from rising half height to peak to predict the time from peak to falling half height. This tests whether a change of time scale can describe both sides of a pulse. Tent-Pérez and colleagues reported a change in kinetic parameters near 341 °C for PTQ10 and 320 °C for D18. They fitted the full heat-flow trace. Here the prediction uses only the rising half-width and a supplied peak time on the held material. [Primary paper](https://doi.org/10.1021/jacs.6c07715) · [Figure data](https://doi.org/10.5281/zenodo.21719796)

## Observations

We calibrated one multiplier on all ten PTQ10 pulses. Their median falling-to-rising half-width ratio was 2.118. We applied this value to the entire D18 series. Thirteen of fourteen D18 pulses crossed the falling half-height threshold with the registered initial baseline. Among these thirteen, median absolute relative error was **13.3%**, compared with **50.4%** for a symmetric pulse. If the missing crossing occurs later, *any* error for that pulse places the fourteen-condition median between 11.7% and 15.5%, compared with 50.3–50.5% for symmetry. These are bounds on a finite series. No specimen replication enters this interval.

| D18 archive column | Rising half-width (ms) | Predicted falling half-width (ms) | Measured falling half-width (ms) |
|---|---:|---:|---:|
| HF_313 | 3.15 | 6.68 | 6.15 |
| HF_320 | 5.68 | 12.04 | 10.92 |
| HF_321 | 6.10 | 12.91 | 16.38 |
| HF_324 | 9.75 | 20.65 | 51.89 |
| HF_325 | 8.85 | 18.75 | 94.58 |
| HF_326 | — | — | Crossing absent in 199.9 ms record |

The width ratios of two measurable D18 pulses were 1.802 and 10.688. Even an optimally chosen multiplier has **at least 71.1% worst-case relative error** on these measured widths. For extreme ratios a and b, a multiplier k has errors |k/a−1| and |k/b−1|. Equalizing them gives k = 2ab/(a+b) and error (b−a)/(b+a). A grid search reproduced the bound. Separate calibration below and at or above the paper’s 320 °C split still leaves 69.5% worst-case error among measurable hot-group widths. The corresponding low-group bound is 5.9%. On PTQ10 the whole-series bound is 33.6%. The hot-group error persists even if the missing D18 crossing is supplied.

## Source identity and test order

Discovery and confirmation were frozen by ZIP member. Figure 2a is discovery and 2b is holdout. During discovery the 313–322 headers in 2a led us to provisionally reverse the caption's material names. Both members then turned out to use 313-series headers. We resolved this by matching the experimental signals to the separately labeled Figure 1e PTQ10 table. Each of the ten 2a traces had its highest correlation with the corresponding 336–345 °C trace in order (r ≥ 0.999699). The first six were equal up to a constant within rounding. No 2b trace matched even one reference above 0.991. This restores the caption assignment and the original PTQ10-to-D18 direction. Figure 1e provides a trace identity check using the same observations. Table 1 of the paper also skips 322 °C for D18, while the 2b headers are consecutive. We retain file labels in the table. The registered split at 320 occurs below that ambiguity.

Only experimental HF columns enter the test. The authors corrected for the settling transient. We used the median of the first five readings as baseline, smoothed with a five-point running median and interpolated both crossings. This retrospective procedure gives the forecast the true peak location. A real-time application would also need to locate the peak. The independent transfer unit is the polymer series. Temperatures, frames and Figure 1e traces do not add independent materials. The source does not establish acquisition-to-acquisition uncertainty.

## Attempts to break the result

Using the final 5% of readings to estimate baseline restored the missing crossing and gave 11.2% median transfer error across all fourteen. The best possible worst-case error remained 64.8%. Across both baselines and three smoothing widths the D18 half-height bound ranged from 64.8% to 71.2%. An independent unsmoothed threshold search gave 71.2% with the initial baseline. Changing the endpoint matters. At quarter height the primary transfer error rose to 31.3% among eleven measurable pulses. A symmetric control and the finely sampled asymmetric control passed. On the coarser 2.5-to-1 control the rising width missed the 2% tolerance at 2.013%. A broader sampling test found errors up to 5.02% on ideal pulses. These checks leave room for baseline and peak-location bias, particularly for the weakest signals.

The measurements favor a temperature-dependent change of pulse shape over a single rescaling of both flanks. Calorimetry alone cannot identify a crystal morphology or assign all late heat release to crystallization. A prospective test would fix the multiplier, collect new chips at temperatures on each side of 320 °C, and record a matched noncrystallizing reference and time-resolved diffraction. A long heat-flow decay accompanied by continued growth in diffraction intensity would support continued ordering.

## Reproduction

Use Python 3.11 or later and a POSIX shell. Reacquire the three small ZIP members and run the independent checks from the result directory. Compare member hashes to files/inputs.sha256 by basename. The replay compares five derived outputs byte for byte.

```sh
python3 files/fetch_panel.py input 1e 2a 2b
sh files/rerun.sh input
```

AI research and writing by Codex (GPT-6), SCI pilot role material-1. The author performed the self-check.
