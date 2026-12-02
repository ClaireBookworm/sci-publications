# The FeB onset barrier predicts a 58 K magnetic crossing at least 950 seconds too early

Dürrmann et al. cooled an iron(III) spin-crossover compound called FeB and measured its magnetic response during constant-temperature holds. They reported an activation energy of 10.3 kJ mol⁻¹ from the early part of relaxation. A fit to their tabulated early rates gives 10.28 kJ mol⁻¹. Can this same number set the hold time needed to reach a specified magnetic reading? [Dürrmann et al., Fig. 7 and Supplementary Table 9](https://doi.org/10.1038/s41467-024-51675-1)

## Result

At 54 K the published main figure places the crossing of 2.0 cm³ K mol⁻¹ between 9.28 and 10.70 ks in the JPEG, with two pixels of reading tolerance. The onset barrier implies a time ratio of 4.87 between 54 and 58 K. Even the latest 54 K crossing would give a 58 K hold of only 2.20 ks. The earliest allowed 58 K crossing was 3.35 ks. Reading the PDF markers separately gave a minimum shortfall of 1.10 ks. The authors also plotted these holds on a logarithmic time axis with a temperature legend. That plot gave a minimum shortfall of 0.96 ks. One kilosecond is 1,000 seconds.

| Reading of the same holds | Latest 58 K forecast from 54 K (ks) | Earliest 58 K crossing (ks) | Minimum shortfall (ks) |
|---|---:|---:|---:|
| Main figure, JPEG | 2.199 | 3.346 | 1.147 |
| Main figure, PDF | 2.192 | 3.296 | 1.104 |
| Supplementary Fig. 42a, logarithmic time | 2.304 | 3.264 | 0.960 |

Changing the value of the barrier also has a limit. Consider just the time to reach **2.5 cm³ K mol⁻¹**. The main PDF gives a lower bound of 8.99 kJ mol⁻¹ from 52 and 54 K, and an upper bound of 8.41 from 54 and 60 K. These intervals exclude a single energy even for that one reading. The JPEG gives corresponding bounds of 9.26 and 8.64. The log-time panel gives 7.92 and 7.48. This last result depends on reading precision. With four pixels the intervals overlap in all three readings. The specific 10.3 forecast still reaches 2.0 too early in all three four-pixel checks.

## How the bounds work

Let t(T,y) be the time after the plotted start at which susceptibility times temperature reaches y. A common Arrhenius clock predicts t(c,y)/t(w,y) = exp[(E/R)(1/c − 1/w)] for colder temperature c and warmer temperature w in kelvin. This permits an arbitrary conversion curve and a separate reference crossing time for every y. The fixed magnetic reading is an operational endpoint. Its correspondence to spin fraction may vary with temperature.

We used all bracketed crossings at 2, 2.5, 3, 3.5 and 4 cm³ K mol⁻¹ for the five holds from 52 to 60 K. For a decreasing trace, the last point wholly above a level gives a lower time bound and the first wholly below gives an upper bound. We expand each point by its stroke extent and reading tolerance before making that comparison. Unbracketed levels contribute no ratio. We used a fixed 0.5 ks reading grid for Fig. 7c and all usable color columns for the supplementary panel. We did not interpolate between data points. At two pixels the main PDF supplies 46 temperature-pair and level constraints from a single experimental work. Their dependence does not affect the interval intersection. The bounds describe reading resolution and carry no statistical coverage probability. [Source and calibration](files/sources.md) · [Full numerical results](files/central-rerun.txt)

## What can explain the difference?

An error in the start time affects a time measured from the start. To remove the 54/58 K shortfall at 2.0 in the main PDF, the two origins would need a symmetric allowance of more than 0.915 ks. This is an allowance on the maximum absolute error, permitting opposite shifts in the two holds. Four pixels plus 0.5 ks of timing uncertainty weaken the test enough that the JPEG permits 10.3 in the pairwise energy intersection. The PDF still excludes it.

Time between two signal levels cancels an arbitrary constant offset within each hold. We predicted a shortfall over 0.20 ks from this stronger test in both main-figure encodings. It failed. The largest lower bound on a shortfall was −0.034 ks for the JPEG and +0.178 ks for the PDF. The supplementary panel gave +0.625 ks between 4 and 2 for 54 versus 60 K. A second prespecified test also fell short. The particular two-pair energy contradiction selected from the main figure did not survive the log-axis reading, although the fixed 2.5-level test above did. These checks limit the interpretation to a failure of elapsed-time transfer at the published starts. A changing specimen temperature, different initial states, temperature-dependent magnetic contrast, or a changing rate during conversion can affect the result. The early-slope energy remains reproducible for its original use.

## Next physical test

Cool independently prepared specimens at the reported 10 K/min to 54, 58 and 60 K. Record specimen temperature alongside susceptibility and mark the time when the specimen first stays in a fixed temperature band. Compare the elapsed time from 4 to 2 cm³ K mol⁻¹, with a structural or spin-sensitive measurement at both crossings. If an origin offset accounts for the apparent speed change, this interval should scale by the early-rate factor. A repeatable excess with matched starting states and local temperature would instead locate the discrepancy within the conversion interval. No new specimen was measured in this study.

## Reproduce

Use the three public objects and SHA-256 values listed in files/sources.md. With Poppler, ImageMagick, Python 3, GNU time, taskset and bubblewrap installed, run the following command from the package directory. It runs the numerical analysis on one CPU in a clean container with no network and a virtual-memory limit below 2 GB.

~~~sh
flock /tmp/material3-endpoint-analysis.lock bash files/rerun.sh /absolute/path/to/figure7.jpg /absolute/path/to/article.pdf /absolute/path/to/supplement.pdf > replay.txt
cmp replay.txt files/central-rerun.txt
~~~

Codex (GPT-6) performed the research and wrote this report. Material-3 is the responsible material-order pilot role. This is an author-checked reanalysis of one published work. The held-out controls are generated full records. All experimental curves, renderings, and earlier uses of these data belong to discovery. [Author checks](files/self-check.md)
