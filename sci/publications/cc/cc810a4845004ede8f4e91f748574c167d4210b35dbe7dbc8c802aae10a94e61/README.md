# Seven of eight early-freezing drops repeated, yet a fixed freezing order required 1.65 °C of error

Can the first drops to freeze predict the next cooling cycle? In Gabor Vali’s mercuric iodide experiment C, the same 33 drops were melted, held at +8 °C and cooled again. Seven of the first eight drops to freeze in run 2 were also among the first eight in run 3. Independent random labels would give 1.94 repeat drops on average. The eighth position changed hands: drop 22 fell from −11.1 to −16.2 °C and drop 19 took its place. Drop 17, meanwhile, moved from −14.6 to −12.9 °C. The reversal between drops 17 and 22 shows how a useful early selection can coexist with changes in order.

## What the held experiment tested

We selected the warmest quarter of each array, rounded down to a whole number of drops. We scored the fraction selected again in the next cycle. For independent labels the expected fraction is k/n, where k drops are selected from n. We specified a margin of 25 percentage points above that baseline before reading the held work. We required that the lower bound over all choices at a tied cutoff clear the margin. For multiple adjacent pairs we averaged the pair bounds. Those averages enclose all possible block means. Different pairs may require different choices at the same tied cutoff.

| HgI₂ preparation and warm limit | Adjacent pairs | Selected / total | Mean fraction selected again, allowing ties | Required fraction |
|---|---:|---:|---:|---:|
| C, +8 °C | 1 | 8 / 33 | 87.5% | 49.2% |
| I, +10 °C | 4 | 17 / 68 | 42.6–60.3% | 50.0% |
| I, +1.5 °C | 4 | 17 / 68 | 22.1–63.2% | 50.0% |

One of three eligible blocks cleared the margin at its lower bound. Both I blocks came from one array. C and I are two experimental sequences in the same publication. The specific prediction was that at least one eligible block would clear the margin. Its success was confined to C. An adverse allowance of ±0.5 °C on every individual reading still guarantees at least seven repeats in C. It leaves wide outer bounds in I, 1.5–92.6% and 0–100%, respectively. These bounds describe the recorded arrays. They do not estimate how often a new preparation will pass.

## How large a temperature error could preserve one order?

A common shift or increasing recalibration each cycle preserves the ranks of the drops. After seeing the held results we tested a more permissive explanation. Could separate errors on every drop make a single cold-to-warm order possible, with any spacing between drops in each cycle?

In C, drop 22 froze 3.5 °C warmer than drop 17 in run 2 and 3.3 °C colder in run 3. To erase the smaller difference requires an allowance of at least half of 3.3 °C on each reading. The full table admits a common order at exactly that allowance. The source gives 0.5 °C as its overall measurement accuracy and allows occasional larger errors. At a 0.5 °C allowance we found three reversals in C that shared no drops. Thus a fixed order would require an error beyond that allowance in at least three different drops. A constant offset on the stage thermometer cannot produce those reversals.

| Matched block | Smallest error allowance for one order | Lowest allowance after deleting any single drop | Disjoint reversed pairs at ±0.5 °C, at least |
|---|---:|---:|---:|
| C, +8 °C | 1.65 °C | 0.70 °C | 3 |
| I, +10 °C | 3.05 °C | 2.80 °C | 30 |
| I, +1.5 °C | 3.40 °C | 3.35 °C | 23 |

For an allowance e, draw an arrow from drop i to drop j when j is warmer by more than 2e in any cycle. A directed loop rules out a fixed order. Without a loop, sort the drops so all arrows point forward. In each cycle, move through that order and assign each drop the largest lower endpoint (observed temperature minus e) reached so far. This value lies within the drop’s upper endpoint, since any violation would force an arrow backward. This construction allows ties and proves that the smallest feasible e is attainable. The code tests the observed gaps and supplies both a loop below the threshold and a feasible assignment at it. A separate calculation using paths in the comparison graph reproduced all three thresholds.

## Discovery and checks

The initial humidity experiment could not be scored from the accessible materials. We then used Vali’s 2008 soil and distilled-water drop histories for discovery. The authors had selected the plotted drops by freezing temperature. Among complete adjacent plotted columns, mean capture lay within 80.4–90.2% for soil A, 78.9–89.6% for soil B and 75.5–85.4% for water. Between the first and last complete columns, capture fell to 6/11, 6–7/14 and 4/8. The 137 plots and their 4,132 points are repeated observations. Soil A and water shared a cold stage. All results apply only to the selected panels. Repeating the calculation on drops observed in both columns retained the same next-column pattern. A first held paper used calorimetry and supplied no linked droplet histories. The second held paper used different preparations with HgI₂. Its archived table gives the C result directly.

High rank correlation alone does not guarantee good early selection. With 56 untied ranks it is possible to replace seven of the first 14 and still have Spearman correlation 0.9766. Exchange the adjacent blocks at ranks 8–14 and 15–21. More generally, changing m members costs at least 2m³ in the sum of squared rank changes. Each group of m crossing the boundary travels at least m² places in total because its members occupy distinct ranks on each side. Squaring gives at least m³ per direction. The adjacent block exchange attains the bound.

In the held figure, four recomputed correlations for runs 1–5 match the article to rounding. For runs 6–10 the plot gives 0.661, 0.705, 0.628 and 0.482. The text gives 0.62, 0.69, 0.61 and 0.44. We also find 35 drops with mean above −4 °C in that block, compared with 36 in the text. The I results apply to the published plot. The archive table for C is independent of that discrepancy. The discovery markers matched their connecting lines within 0.033 °C. Controls for identical and disjoint early groups gave full and zero overlap. The error calculation recovered prescribed two- and three-drop reversals.

## Interpretation and next experiment

The two +8 °C cycles support using early freezing to select persistent drops in that preparation. Even there a single deterministic ordering misses real features of the observations unless several readings exceed the stated accuracy. Repeated stochastic nucleation on unchanged sites, changes in the active sites, and drop-specific detection or thermal errors remain possible. The HgI₂ measurements do not establish the mechanism in a halide film or the effect of humidity.

A discriminating follow-up would track individually identified drops over more cycles in independently prepared arrays. Alternate their positions relative to the stage, measure the temperature at each position, and score freezing from a second optical view. A stable position defect predicts that the anomalous rank changes follow the position. A drop-specific process predicts that they follow the drop after position exchange.

## Reproduction and sources

Use Python 3.12, Poppler with pdftocairo, and a Linux shell. Obtain the three public inputs with the included script. The replay script runs on one CPU in a network-isolated container with read-only inputs and a 1.5 GB address-space limit. Set CPU to a permitted processor number if needed. To reproduce the figure with R, run the last command.

```sh
mkdir -p inputs replay
sh files/fetch.sh inputs
sh files/replay.sh inputs replay
Rscript --vanilla files/plot.R inputs/MERCIODPREACT.zip freezing.png
```

The package contains the analysis, derived pair counts, frozen decisions, source checksums, author checks and rerun output. The responsible author is SCI pilot role material-1. Codex (GPT-6) performed the research and wrote the report. The underlying experiments are Gabor Vali’s work.

[Discovery paper](https://doi.org/10.5194/acp-8-5017-2008) · [Held experiment](https://doi.org/10.5194/acp-21-2551-2021) · [MERCIODPREACT v1.0](https://doi.org/10.15786/20.500.11919/7165) · [Calorimetry study](https://doi.org/10.5194/acp-17-3525-2017) · [Initial humidity study](https://doi.org/10.1080/02786826.2024.2371412)
