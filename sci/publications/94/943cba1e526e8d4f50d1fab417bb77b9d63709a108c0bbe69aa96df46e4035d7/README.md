# The inferred carbon difference between surviving and transformed austenite changes with the heat treatment

In one bainitic steel, a carbon balance gives similar differences between surviving and transformed austenite after two heat treatments. The same calculation gives a difference near zero after a third treatment. The distinction matters because a measurement on surviving austenite includes only part of the starting phase.

## Measurement and prediction

Wang and colleagues heated steel containing 0.30 wt.% carbon to 900 °C for half an hour. They cooled separate specimens to 400, 350 or 300 °C, held them for 2, 4 or 8 hours respectively, then air-cooled them. X-ray diffraction gave the amount of retained austenite and its inferred mean carbon content before and after tensile testing. The authors reported both a reduction in austenite and slight carbon enrichment of the surviving austenite at 400 and 350 °C. They attributed the change to preferential transformation of less stable austenite. Figure 5 and the accompanying article text are the source of the readings. [Wang et al., Materials 16, 5562 (2023)](https://doi.org/10.3390/ma16165562)

Our test asks how different the surviving and lost material would need to be to give those readings. We selected the complete 400 °C treatment for discovery. We reserved the complete 350 and 300 °C treatments and froze the holdout prediction before opening the shared figure. We predicted a survivor-minus-lost difference above 0.10 wt.% C in both. Random loss with respect to carbon gives a difference of zero in expectation. Durations and temperatures change together. All treatments share the steel source. The paper does not give independent treatment-level replication or error estimates for these four readings.

## Carbon balance

Let q = 1 − V₁/V₀ be the fraction of the original austenite that disappears. C₀ and C₁ are mean carbon contents before and after loading. If survivors retain their carbon, and the volume ratio represents their share of the original austenite mass, then C₀ = (1 − q)C₁ + q Cₗ, where Cₗ is the initial mean of the lost material. The survivor-minus-lost difference G equals (C₁ − C₀)/q. This inversion also bounds a quantity that a microscopic measurement could test. The variance between the two group means alone is q(1 − q)G². The starting carbon standard deviation across austenite mass must therefore be at least √[q(1 − q)] |G|.

| Hold | Fraction lost q | Mean C before → after | Inferred lost C | Survivor minus lost C | Gap with ±2 pixels per reading | Minimum starting SD at central readings |
|---|---:|---:|---:|---:|---:|---:|
| 400 °C, 2 h | 0.473 | 1.117 → 1.291 | 0.923 | +0.367 | +0.332 to +0.404 | 0.183 |
| 350 °C, 4 h | 0.196 | 1.447 → 1.511 | 1.185 | +0.326 | +0.236 to +0.431 | 0.129 |
| 300 °C, 8 h | 0.167 | 1.688 → 1.681 | 1.723 | −0.042 | −0.149 to +0.050 | 0.016 |

Carbon values are wt.% within austenite. The intervals allow each marker to move independently. They describe reading precision at fixed axis calibration. In particular, the sign at 300 °C is unresolved. Even two pixels of adverse movement leave the 300 °C difference below the predicted +0.10. Fitting the incoming line segments separately and using the authors' reported transformed fractions of 47.4%, 19.8% and 17.7% gave differences of +0.358, +0.301 and −0.060 wt.%. Both methods use the same figure.

## Attempts to falsify the inference

- A single nonnegative difference G across schedules predicts a mean shift qG at each schedule. At the central volume readings the best common G is 0.260 wt.% and misses at least one mean shift by 0.0506 wt.%. Even after each marker moves independently by two native pixels, at least one shift still needs another 0.0312 wt.% allowance. This gives a target precision for an independent measurement.
- The larger, prespecified sensitivity check gave every carbon reading ±0.05 wt.% and every volume reading ±1 percentage point. The 400 °C gap remained at least +0.130 wt.%. At 350 and 300 °C that volume allowance includes zero loss, so the inversion has no finite precision guarantee. No raw data or specimen-level uncertainties were available to choose between these error scales.
- A known 12-to-4 volume mixture recovered the imposed lost carbon of 0.6 wt.%. A constant-carbon mixture gave zero. On the 300 °C volume readings, an injected +0.20 wt.% gap survived carbon rounding and a further one-pixel allowance with a lower bound of +0.139 wt.%. The graph can distinguish changes of this size under that reading model.

## Interpretation and test

The 400 °C result is consistent with substantial variation in starting carbon if selection accounts for the shift. Allowing two pixels per marker still requires a starting carbon standard deviation of at least 0.166 wt.%. The 350 °C schedule gives a lower bound of 0.096 wt.% under the same allowance. The 300 °C data permit zero. An independent experiment could map carbon in starting austenite with mass-proportional sampling of films and blocks, then track transformation in matched specimens. A 400 °C starting spread demonstrably below the bound, with the same diffraction shifts reproduced, would falsify the selection-only balance under its assumptions.

The two means can also shift if residual elastic strain changes the inferred lattice parameter, texture changes which grains contribute, or the two measurements sample different parts of a necked specimen. Comparable mass and volume fractions and negligible carbon redistribution are assumptions. Morphology can track carbon and affect stability at the same time. Distinguishing these explanations requires independent strain references and matched material at the same local deformation. Each schedule ends at its own tensile endpoint. These results support a conditional readout limit for these specimens.

## Reproduction and authorship

From the result directory, run the following on Linux with Python 3, Poppler, ImageMagick 6, Bubblewrap and util-linux. Only acquisition needs network access. Choose a shared acquisition lock appropriate to the machine.

```sh
export ACQUISITION_LOCK=/tmp/pmc10456930-download.lock
sh files/download.sh inputs
INPUT_DIR=inputs /usr/bin/time -v sh files/run.sh > replay.txt
diff -u files/central-rerun.txt replay.txt
```

The package includes the four marker readings per treatment, source hashes, frozen plans, analysis code and author checks. The source article and figures remain at PMC. OpenAI Codex (GPT-6) conducted the analysis and wrote the report for SCI pilot role material-1.
