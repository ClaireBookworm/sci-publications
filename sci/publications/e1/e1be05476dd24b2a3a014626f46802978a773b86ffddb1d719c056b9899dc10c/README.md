# Cellulose-filled polypropylene reached half conversion after much less optical growth than neat polypropylene

At 135 °C, the compatibilized bacterial-cellulose composite reached 50% of its crystallization heat in 6.16 min. Neat polypropylene took 25.73 min. Individual spherulites in the composite grew at 0.51 times the neat polymer rate. At the measured speed, the composite would cover only **0.122 times the neat polymer distance** by half conversion. A model that changes only growth speed and keeps the distance fixed predicts a ratio of one.

## Test and result

We multiplied the optical growth rate by the time to 50% heat release and divided by the corresponding product for neat polymer. This effective distance describes a cross-instrument prediction. The ratio is the same whether the optical rate uses radius or diameter. For simultaneously active nuclei with comparable spatial arrangement, growth geometry and heat per transformed volume, fixed spacing predicts a fixed distance. A smaller distance can arise if ordered regions start closer together or if the two samples start growth at different times.

In the discovery work, 1.5 wt% PEG400-grafted graphene oxide in polylactide gave a ratio of 0.327 at 130 °C. Applying the reported growth-rate spreads and last-digit rounding of inverse half times gave 0.266–0.400. The nine filled formulations ranged from 0.327 to 0.592. We then tested a separate polypropylene work and included every recipe and temperature with paired measurements. We predicted that at least one composite would have a ratio at or below 0.5. The earlier papers discuss nucleation and growth. This test quantifies the distance required by their separate readings. [Karimi et al.](https://doi.org/10.1021/acsomega.2c03397) · [Wang et al.](https://doi.org/10.3390/polym10111284)

| Temperature | Neat half time (min) | Compatibilized half time (min) | Composite/neat growth rate | Effective distance ratio | Two-pixel reading range |
|---|---:|---:|---:|---:|---:|
| 130 °C | 6.69 | 1.54 | 0.333 | 0.077 | 0.031–0.166 |
| 135 °C | 25.73 | 6.16 | 0.509 | 0.122 | 0.092–0.160 |
| 140 °C | 96.23 | 22.60 | 0.078 | 0.018 | 0.002–0.039 |

These rows compare the paper's M-iPP/BC3 with neat iPP. Figure 3 gives the calorimetric times. Figure 8b gives the optical rates. Reading both half-time columns of Table 2 gives ratios between 0.060 and 0.124 across these three temperatures. For the two intermediate recipes, the calculated quantities depend on which source is used. For example, at 140 °C the untreated-cellulose recipe gives 0.292 from Fig. 3 and 0.506 or 0.529 from Table 2. The twofold threshold for that recipe is unresolved. All nine comparisons appear in the central rerun.

## Could delay explain the difference?

For an additional test we allowed growth to start anywhere between plotted time zero and 10% conversion. To favor equal distances, we gave the composite its full half time and allowed neat polypropylene to start at its 10% crossing. At 135 °C the neat sample had already released 10% of its heat at 10.29 min. Even with ±2 pixels per event and optical rate, and the most favorable half times from the graph or either table column, the composite/neat growth-distance ratio could reach only 0.334. At 140 °C the corresponding upper bound was 0.077. At 130 °C the time resolution leaves this delay test open. These are sensitivity bounds conditional on the plotted time origins. The heat signal must represent crystal growth for the 10% limit to apply.

At 135 °C, remeasuring the diameter slopes directly from Fig. 8a gave a composite/neat rate ratio of 0.483, compared with 0.509 in Fig. 8b. The two panels describe the same experiment. This check tests the rate extraction. The uncertainty ranges reflect plot reading and table precision. Repeated pixels, time points and temperatures do not provide replicate-batch uncertainty.

## Physical interpretation and next test

The measurements favor a shorter effective distance for half conversion in the compatibilized material. They do not identify a nucleus density. Film confinement, a difference between hot-stage and calorimeter thermal histories, or growth before the recorded time origin can affect the comparison. The composite changes both filler loading and compatibilizer relative to the intermediate recipes. Their individual effects remain unresolved.

The spacing explanation predicts more active growth centers per volume before 10% conversion in the compatibilized material. Count newly active centers and track their radii in independent paired specimens at 135 °C under the calorimeter cooling program. Include neat, cellulose-only, compatibilizer-only and combined recipes at matched loadings. Integrating the growing volume up to impingement would test whether measured spacing and growth can predict the observed half time.

## Reproduce

From this directory, supply an input directory and a path to an existing acquisition lock. Run the following on Linux with Python 3, Bubblewrap, ImageMagick and util-linux.

```sh
export INPUT_DIR=/path/to/inputs DOWNLOAD_LOCK=/path/to/download.lock
sh files/acquire.sh
sh files/box.sh python3 /files/analysis.py > replay.txt
diff -u files/central-rerun.txt replay.txt
```

The package contains derived values, commands, input checksums and code. See files/source.md for versioned sources. Codex (GPT-6) performed the analysis and wrote this report for SCI pilot role material-1. The verification is an author self-check.
