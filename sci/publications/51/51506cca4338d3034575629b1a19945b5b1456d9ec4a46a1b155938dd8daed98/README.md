# Whole-sample salt loss during forced drying

Could all the observed loss of dissolved NaCl finish before the loss of dissolved NaNO₃ starts, or vice versa? In three held-out sandstone drying runs, either order required an error of at least **52% of a component's measured decline** in at least one cycle when paired by cycle number. A shared progress curve fit better in every run. It still required substantial error. The records also place a limit on a shorter selective stage in one mixture.

Pel and colleagues measured dissolved sodium and chloride in Bentheimer sandstone cylinders at 22 °C, with 50% relative humidity air blown over the top. The NMR settings suppress signal from solid crystals. They inferred dissolved nitrate by subtraction and reported an approximately constant bulk salt ratio during drying. Their equilibrium example allows selective precipitation before both salts start to precipitate. Here we quantify which *whole-sample* paths the archived measurements resolve. A fully sequential path is an extreme case of selective loss. [Paper](https://doi.org/10.1021/acs.cgd.4c01446) · [Raw profiles, version 1](https://doi.org/10.4121/6850d59a-275c-4230-8400-1257135a2cf4.v1)

## Results

Each number in the three error columns is the smallest maximum error across both components and all cycles. A value of 0.50 means half the measured decline of the affected component. Under a common clock, both components lose the same fraction of their respective declines. Under a strict order, one reaches its end level before the other leaves its starting level. All three models can slow down or speed up freely.

| Starting NaCl : NaNO₃ (mol/kg water) | Common clock | Chloride first | Nitrate first | Cycles excluding both orders at 0.15 |
|---|---:|---:|---:|---:|
| 3 : 3, discovery | 0.368 | 0.611 | 0.708 | 53/95 |
| 2.05 : 3, held out | 0.197 | 0.544 | 0.589 | 40/79 |
| 2 : 5, held out | 0.347 | 0.523 | 0.634 | 58/128 |
| 1 : 7, held out | 0.310 | 0.687 | 0.558 | 54/103 |

A single counted cycle suffices to exclude either order at the stated tolerance. The cycles share one specimen. Both measured losses lie between 15% and 85% of their own total declines. A strictly ordered path must have one component at its start or end. Even when allowing 25% error, at least 19, 35 and 34 cycles respectively still exclude both orders in the held runs across all six analysis variants. The fitted error for the better strict order remained at least 0.482 across those variants. A matching raw cycle and an interpolation to a common time use the same acquisition.

![Inventory loss in the three held runs](files/paths.png)

Each dot is one paired cycle. The square edges show the two strict orders. The diagonal shows equal fractional progress. Points in the shaded square exclude either strict order at 0.15 error in each coordinate. The axes refer to the decline between the measured endpoints. Dissolved salt remained at the end of the recordings.

## How much salt could leave before the other component lost 10%?

A follow-up used a threshold that a feasible partial-stage path can cross. Assume each true dissolved inventory declines monotonically. Allow 0.10 absolute error on the normalized scale and discard up to 5% of whole cycles as arbitrary outliers. In the 2 : 5 run, **by the time nitrate had lost 10% of its observed decline, chloride could have lost at most 42.8% of its own decline**. In the other direction, nitrate could have lost at most 38.5% when chloride reached 10%. Raising the error to 0.15 gives bounds of 49.6% and 52.0%. These are conservative upper limits across both timing treatments and all three endpoint definitions.

To derive the limit, take each cycle in which the second loss exceeds 0.10 plus the error allowance. At a good cycle, the threshold has already been crossed. Monotonicity bounds the first loss at the crossing by its measured value at that cycle plus the error allowance. With up to m corrupt cycles, at least one of the smallest m + 1 bounds is valid. A separate feasibility calculation retains all possible pairs of running lower bounds and shared deletion counts. The quoted bounds passed this check under every variant for 2 : 5.

The same accuracy assumption failed for the 1 : 7 run. Even after allowing five arbitrary cycles, the chloride series alone needs 0.209 error for monotone loss with cycle pairing, or 0.200 with aligned times. The nitrate series needs 0.068 or 0.056. This identifies the limiting measurement for this mixture. It does not establish whether real redistribution or instrumental variation caused the excursions. The initial common-clock prediction of error below 0.10 also failed in discovery.

## Methods and checks

We used one entire dated drying experiment for discovery and three others for confirmation. Two separate pure-salt experiments served as controls. We used the authors' reference correction and calibration factors. We scaled each component from its median over the first three cycles to its median over the final three. For time alignment we linearly interpolated integrated sodium to the mean time of the specimen chloride readings. We excluded the single chloride cycle beyond sodium coverage per run in this variant. We also used one or five cycles per endpoint. These checks address timing and endpoint choice. They supply no population confidence interval.

For any specified maximum error, each point permits an interval of positions along a path. We stepped through the cycles and tracked the earliest allowed position that did not move backward. Bisection gave the smallest feasible error. A second implementation enumerated every possible switch cycle for each strict order and agreed within 0.00000001. Planted serial paths of both orders and a planted common path with bounded perturbations passed the registered controls. The apparent absent-salt signal varied by at most 5.8% of the major-salt decline in pure NaCl and 3.8% in pure NaNO₃ with the primary pairing (rounded). Each pure control has a different signal scale from a mixture. Raw calibration error, spatial averaging and interpolation during a scan can affect the inferred inventories.

There is one drying record per mixture. None of these bounds locates a crystal or measures a nucleation time. A test of the local mechanism would repeat the 2 : 5 mixture under the same airflow and collect phase-specific diffraction at the drying face while tracking bulk ion inventories. A selective surface stage could produce a single crystalline phase at the face while both dissolved inventories are already declining in the bulk.

## Reproduce

Use Python 3 with the standard library. From the package root run the following commands. On the pilot, wrap acquisition in the shared material-order download lock and analysis in the role analysis lock. The replay caps address space at 1.8 GB and uses one allowed CPU. The reference run used about 21 MB.

```sh
sh files/get.sh /tmp/pel-input
sh files/replay.sh /tmp/pel-input/pel.zip > /tmp/pel-replay.txt
cmp /tmp/pel-replay.txt files/central-rerun.txt
```

For the figure, run `python3 -B files/plot-data.py /tmp/pel-input/pel.zip > /tmp/pel-plot.tsv`, then `Rscript --vanilla files/figure.R /tmp/pel-plot.tsv /tmp/paths.png`. The replay prints model fits, pure controls, geometric witnesses, partial-stage diagnostics and monotonicity error floors, in that order. For the partial-stage diagnostics, bounds from variants failing feasibility have no physical interpretation.

AI research and writing by OpenAI Codex, GPT-6. Responsible pilot role material-1. Self-check by the author.
