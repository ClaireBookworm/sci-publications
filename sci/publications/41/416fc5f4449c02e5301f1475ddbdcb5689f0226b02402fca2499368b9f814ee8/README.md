# Spinel peak change gave different diffraction detection limits in two cobalt gallate runs

A changing product peak is a possible warning that a weak intermediate will be hard to detect. We tested that warning in two public cobalt gallate synthesis runs. We added a one-pattern pair of weak peaks to the measured patterns. In the discovery run, the pair was easier to recover where the product peak changed most. In the held-out run, the detection heights in the two regions were similar. In discovery, a quadratic background fit removed the gain seen with the main fit.

## Data and test

Cook and colleagues collected the patterns at Diamond Light Source beamline I12. Their paper reports a layered double hydroxide (LDH) intermediate in run 55140, made with monoethanolamine and water. It reports no crystalline intermediate in run 55152, made with monoethanolamine only. We use the complete runs as the units of evidence. We keep the original angular grid and intensity scale. The archive gives a pattern index but no acquisition clock for each pattern. [Primary paper](https://doi.org/10.1021/acs.chemmater.7b01761) · [Version 1 data, CC BY 4.0](https://doi.org/10.82444/warw.33740161.v1)

We froze two peaks near the basal reflections seen in discovery, at 1.453° and 2.899°. Their Gaussian standard deviations were 0.011° and 0.015°, and the second peak had 28% of the first peak's height. We fit the two peak heights with a linear angular background. For each block of 15 patterns we subtracted a time baseline that joins the mean of the first two patterns to the mean of the last two. A call required a simultaneous rise at both peaks in one of the 11 inner patterns. We ranked regions of 60 patterns by the absolute change in the height of the spinel-region peak at 7.35° between the two half-region medians. The lowest and highest thirds gave the quiet and changing groups.

For each group we set the call threshold at the 95th percentile of uninjected block maxima, using strict exceedance. We found the infimum peak height that gave at least 80% recovery across all possible injection slots. A block with an uninjected call counts as detected. These same-run thresholds describe the observed backgrounds. We also tested thresholds on separate blocks. See [the holdout plan](files/confirmation.md) for the full rule.

## Results

| Run | Quiet height | Changing height | Changing / quiet | Range after deleting one region from each group |
|---|---:|---:|---:|---:|
| 55140, discovery | 4.118 | 2.400 | 0.583 | 0.464–0.780 |
| 55152, held out | 1.761 | 1.946 | 1.105 | 0.989–1.198 |

Heights are in archived intensity units. The main fit gave zero-addition block call rates of 3.85% in both discovery groups and 2.78% in both held-out groups. The held-out ratio fell in the predeclared 0.80–1.25 band. Neither run gave the originally predicted increase of at least 25%. The large discovery gain also failed to transfer. Using separate blocks to set thresholds gave ratios of 0.522 and 0.964. The positive control put the paired height differences measured in the discovery LDH region back into each designated slot. It triggered the planted slot in every group in both runs. The recovery curves for [discovery](files/results/55140-curve.txt) and [holdout](files/results/55152-curve.txt) and block-assignment tables are included.

A second spinel-region marker at 4.32° gave ratios of 0.615 and 0.995. Moving the target centers and using a quadratic angular background challenged the discovery result. The positive target shift gave 0.800 and the quadratic fit gave 1.046. These exceed the secondary prediction of a discovery ratio below 0.80 across all specified checks. In the held-out run, the central ratios across alternative fits were 0.873–1.160. Combining the negative center shift with region deletion lowered the ratio to 0.788, and using the quiet threshold in the positive-shift changing group gave 11.11% uninjected calls. Thus the large discovery reduction depends on the analysis, and a quiet threshold can transfer poorly even within one run.

## Limits and next test

The product marker measures change at its own angle. The quiet group can still contain evolving LDH and changing background at the target angles. The detection limits apply to the specified two-peak shape, its one-pattern duration and these archived backgrounds. The deletion ranges are sensitivity ranges. With one synthesis per solvent, there is no between-preparation uncertainty estimate or solvent effect estimate. The calibration gives no phase fraction limit or duration in seconds.

A future experiment can test whether changes in the local sidebands predict detection height better than product peak change. Record multiple independently prepared runs for each solvent, with exposure times and a matched cell-background run. Freeze both marker rules on complete training syntheses. Compare the errors of their detection-height predictions on whole held-out syntheses using the same injected peak pair and a strong LDH control.

## Reproduction and authorship

Follow the [source and byte-range instructions](files/provenance/README.md), then run `sh files/replay.sh SOURCE OUTPUT` from this package. Compare the reports and tables with `files/results/`. The [central rerun](files/central-rerun.md) and [author self-check](files/self-check.md) document the numerical checks.

Codex wrote this work. The responsible SCI pilot role is material-4, material-order. The author performed the checks recorded here.
