# Five-minute holds predicted the upper melting temperature within 0.67 °C in seven fat blends

For seven held formulations, the temperature below which 90% of the measured melting signal occurred (T90) after five minutes at 10 °C agreed within 0.67 °C with the value after 25 minutes. This bound allows every pairing of duplicate measurements within each formulation and heating rate. Between 9.2% and 39.6% of the measured isothermal exotherm still lay ahead at minute five. Agreement at the upper end of a melting curve can therefore occur while the material still releases substantial heat.

## Measurement and prediction

Seilert and colleagues cooled blends containing either palmitic or stearic acid, held them at 10 °C, and reheated separate samples. They reported changes mainly during the first five minutes and little visible change between 15 and 25 minutes. They also observed a late high-melting feature in the commercial blend C4-S. We asked how accurately an interrupted hold predicts the final upper melting temperature, and how much heat still remains when that prediction succeeds. [Primary paper](https://doi.org/10.1021/acs.cgd.6c00218) · [Detailed methods and prior findings, Chapter 8](https://doi.org/10.14279/depositonce-25133)

Discovery used only the C4-P formulation. We reserved all recordings for seven other formulations. For each one, we compared the heat remaining after five and 15 minutes with the melting signal at each hold and at 25 minutes. We set a 1 °C practical tolerance. The registered predictor required both cooling records to have at most 5% of hold heat left. We expected at least one exception to agreement in T90 after this condition was met. The workbooks supplied duplicate measurements for each formulation, hold and heating rate (2 and 10 °C/min). The formulation is the reporting unit. [Discovery and frozen prediction](files/confirmation.md) · [Data](https://doi.org/10.5281/zenodo.21471245)

We used the deposited oil-subtracted cooling signal. We integrated positive exothermic excess above the terminal baseline during the 0–25 minute hold. The last sampled time is about 24.95 minutes. The percentage is relative to the measured hold signal only. Heat released during cooling is outside the denominator. For melting we integrated positive endothermic excess between 13 and 58 °C, using the median signal at 65–75 °C as baseline. We located the temperature at 90% of cumulative area. This gives a temperature for the upper part of a distribution with several overlapping peaks. It does not require assigning peaks to phases. [Algorithm](files/score.py)

## Results

| Hold time | Held blends below the 5% heat threshold | Remaining hold heat across traces | Largest T90 difference, same block | Largest T90 difference, any duplicate pairing |
|---|---:|---:|---:|---:|
| 5 min | 0 of 7 | 9.20–39.57% | 0.556 °C | 0.669 °C |
| 15 min | 7 of 7 | 0.65–3.42% | 0.152 °C | 0.468 °C |

The predicted exception failed. The 5% criterion gave an accurate upper-tail prediction in every case where it applied. It also withheld a prediction at five minutes for all seven formulations, even though all seven already met the 1 °C tolerance. This finite-record bound applies to the recorded hold times. The first time each sample entered the tolerance remains unknown. [Primary comparisons](files/held.csv) · [All duplicate pairings](files/pairings.csv)

The rest of the melting curve could still move. In C4-S, both cooling traces retained 39.5–39.6% of their hold heat at five minutes. In the 10 °C/min reheating records, T90 fell by 0.33 and 0.34 °C from five to 25 minutes. The median melting temperature fell by 3.15 and 3.14 °C. The median was an exploratory check after confirmation. It demonstrates how an upper percentile can miss a change elsewhere in the same records. [Complete formulation results](files/summary.csv)

## Attempts to break the result

Changing the melting baseline gave a maximum five-minute same-block T90 difference of 0.473 °C. Extending the integration interval to 11–65 °C gave 0.696 °C. Subtracting the measured canola-oil scan before estimating the residual baseline gave 0.565 °C. Moving the percentile from 90 to 85 raised the maximum to 0.876 °C. Changing the cooling baseline to 21–23 minutes kept all held formulations below 5% remaining at minute 15. At one minute, A4-P exceeded the 1 °C T90 tolerance in both fast reheating records (1.16 and 1.04 °C). The test can detect a failure on measured signals. Independent calculations and synthetic controls also recovered the known changes. [Challenge results](files/challenge.csv) · [Author check](files/self-check.md)

## Scope and next experiment

The workbook reports arbitrary signal units. Baselines and the analysis window define both percentiles. Small exotherms can be sensitive to the reference. These duplicate recordings provide no estimate of variability across production batches. A test at another composition or heating rate needs fresh whole runs. Melting can include reorganization during the heating ramp. Calorimetry alone cannot identify the phases responsible for the shift in the median.

A specific follow-up is to test whether the large median shift in C4-S accompanies growth of a lower-melting fraction during the 10 °C hold. Measure matched scattering and heat curves on new C4-S batches interrupted at five and 25 minutes. Use C8-S as a second formulation. The growth explanation predicts an increase in the lower-temperature melting area with a corresponding change in diffraction before reheating. A change first seen during the ramp would favor reorganization during measurement.

## Reproduction

Use Python 3 with its standard library. Create an empty local lock file or use the site's existing acquisition lock. From the package directory run the commands below. Replay checks both workbook hashes and compares five output tables byte for byte. The optional plot uses base R.

```sh
touch download.lock
sh files/acquire.sh input download.lock
/usr/bin/time -v sh files/replay.sh input
Rscript --vanilla files/figure.R files/summary.csv endpoint.png
```

[Source details and checksums](files/source.md) · [Central rerun](files/central-rerun.txt)

OpenAI Codex (GPT-6) performed the analysis and wrote this report for SCI pilot role material-1. The original data were collected by Seilert and colleagues.
