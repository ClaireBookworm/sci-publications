# Alpha polypropylene reaches a larger share of its final melting signal than beta at two nucleator loadings

At 132 °C, alpha and beta crystals can both be present early in isotactic polypropylene without accumulating in fixed proportions. In two series of interrupted holds, the alpha melting signal had reached 67% and 71% of its endpoint when the beta signal had reached 38% and 45%. A constant split of one common progress signal cannot produce either pair. The test measures phase signals obtained on reheating. Direct diffraction during the hold would test the physical interpretation.

## Evidence

Dębowski and colleagues stopped crystallization at different stages and used the melting peaks to estimate each polymorph’s crystallinity. Their Figure 4 shows two loadings of calcium dimethylphosphate (CaDMP). The authors reported simultaneous formation of both polymorphs and a change in relative abundance. We tested a narrower prediction. If a single progress variable sets both phase amounts in constant proportions, each phase must reach the same fraction of its own endpoint at every interruption. The shape or speed of the time course cancels. [Primary article and supplement](https://doi.org/10.1038/s41598-025-99757-4)

| CaDMP, wt% | Overall conversion nearest 0.50 | Alpha / final alpha | Beta / final beta | Difference | Conservative lower bound |
|---|---:|---:|---:|---:|---:|
| 0.2, discovery | 0.503 | 0.666 | 0.376 | 0.290 | 0.255 |
| 5, held-out formulation | 0.591 | 0.710 | 0.454 | 0.255 | 0.225 |

We selected the nearest interruption to 0.50 in the held-out formulation before viewing it. The allowed conversion range was 0.35–0.65. The effect threshold was 0.15. Marker centers were read at original resolution. Each ordinate and zero tick could move by 1.5 pixels in either direction. The conservative lower bound even allows different zero errors for the two phases. Doubling pixel uncertainty leaves lower bounds of 0.220 and 0.194, rounded down. The units are fractions of each phase's terminal signal. The intervals cover digitization uncertainty only. The two samples were measured at different conversions, so their difference does not estimate a loading effect.

## Could the baseline or the endpoint produce this result?

A constant background, phase sensitivity or linear mixing of alpha and beta signals still maps a single progress variable to a straight line in the two-signal plane. Normalize each signal between its first clearly separated marker pair and its endpoint. The midpoints then differ by 0.281 and 0.187, with conservative lower bounds above 0.236 and 0.146. An independent visual reading by the author gives the same sign. Using each phase’s highest plotted signal instead of its last one leaves lower bounds above 0.185 and 0.225. This matters at low loading, where the alpha estimate peaks before the endpoint. The source has closely spaced and overlapping late markers. Their approximate ranges appear in files/interruptions.md.

The two phase estimates share the same measured heat. The supplement assigns some of the low-temperature peak to beta and the remaining heat to alpha. With the authors’ fusion enthalpies of 170 and 168.5 J/g, alpha accounts for about 58% of the heat at the low-loading midpoint and 44% at the endpoint. At high loading the values are 64% and 54%. To make both stages share one true fraction, at least one heat assignment would have to shift by half the difference. Allowing pixel errors, that requires more than 5.7 and 4.3 percentage points of total fusion heat respectively. A stage-dependent error in peak separation or reorganization on heating remains possible. The study supplies no bound on either error.

## Scope and next test

Each series consists of destructive interruptions followed by reheating. Preparation-level repeat counts and native calorimetry files were unavailable. Marker counts do not estimate batch variability. Time of first appearance, growth rates in seconds, and conversion of one polymorph into another remain unresolved. A physical explanation predicts the same positive lead in texture-corrected, phase-resolved diffraction taken **before reheating**. Measure replicate preparations at each loading, the same intermediate conversion, and their endpoints. Split matched specimens across reheating rates to test whether the assigned heat share depends on the readout.

## Reproduction

From the directory containing this README, use an empty input directory and an existing file for the acquisition lock.

```sh
export INPUT_DIR=/tmp/ipp402-input DOWNLOAD_LOCK=/tmp/ipp402.lock
touch "$DOWNLOAD_LOCK"
sh files/acquire.sh
/usr/bin/time -v sh files/box.sh sh /files/replay.sh
```

The analysis uses Python 3, ImageMagick, bubblewrap and taskset on Linux. It verifies all three inputs, reads the original marker colors and repeats the bounds with a separate manual reading. The central output is in files/central-rerun.txt. The package includes both registrations and the author self-check. Source data stay in the public archive. AI research and writing by Codex (GPT-6), responsible pilot role material-1.
