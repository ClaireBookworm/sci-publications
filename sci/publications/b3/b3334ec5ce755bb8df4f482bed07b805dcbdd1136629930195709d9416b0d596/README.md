# A warming diffraction pattern predicts the 250 K response of a second spin-crossover powder sample

At 250 K, a pattern learned from one sample reduced diffraction prediction error by 64–68% on warming a second sample. The same correction reduced error by 2–11% on cooling that sample to the same temperature. These are four cycles of a single fresh powder sample. The result gives a practical test for thermal-path information that mixtures of two shifted endpoint patterns miss.

## Physical question

Ahmed and colleagues studied [FeL₂][BF₄]₂, where L is 2,6-di{pyrazol-1-yl}isonicotinonitrile. The solid has two high-spin forms and two low-spin forms. The authors reported a single abrupt change on cooling and a staged change on warming. Their refinements at 250 K included high-spin forms HS1 and HS2 and a low-spin form LS4 on warming. An analysis using only a cold and a warm reference might capture this response if the constituents of each reference always changed together. Selective switching predicts an extra change in the relative intensities. We tested whether the part missed by the endpoint model could predict separate angles in a fresh sample. [Primary study](https://doi.org/10.1002/anie.202416924)

## Test

We used the complete single thermal scan for discovery. We reserved the complete multiple-cycle measurement of a fresh sample for confirmation. We knew the authors' phase assignments before the split. We divided counts by the recorded time per step, removed a running median background, smoothed five native bins and put the scans on the same angular grid. From 5 to 40 degrees in 2θ, alternate two-degree intervals supplied fitting and prediction data. A 0.15-degree margin removed edge points from the fit and the score.

For the baseline we fit the amplitudes of the 180 K and 300 K profiles independently. Each could expand or contract continuously by up to 1.8% in lattice spacing using a first-order Bragg shift. On the discovery warming scan, we kept the signed difference between the measured 250 K profile and the fitted baseline at all angles. On the fresh sample, each fit used its own cycle's endpoints. We allowed one extra nonnegative amplitude for the discovery difference and refit the baseline coefficients. The next table uses angles omitted from coefficient fitting in the fresh sample.

| Cycle on fresh sample | Warming RMSE, endpoints | Warming RMSE, with correction | Warming error reduction | Cooling error reduction | Warming bands improved |
|---|---:|---:|---:|---:|---:|
| 1 | 3.289 | 1.080 | 67.2% | 1.9% | 8/9 |
| 2 | 3.132 | 1.015 | 67.6% | 6.6% | 9/9 |
| 3 | 3.099 | 1.061 | 65.8% | 6.0% | 8/9 |
| 4 | 2.920 | 1.061 | 63.6% | 10.8% | 7/9 |

RMSE is root mean square error in background-corrected counts per second. All four pairs passed the frozen thresholds of 15% lower warming error, a 10-percentage-point advantage over cooling and improvement in at least half of the reserved bands. The absolute cooling baseline errors were 0.480–0.616 counts per second. The cycle range describes the measured trajectory. A population confidence interval would require more independent samples.

## Interpretation

The repeatable signed difference favors selective changes in the components that contribute to the two endpoint profiles. This fits the published evidence for separate switching temperatures. The signed difference includes peak-shape and intensity changes and can have negative values. It cannot serve as a pure-phase pattern or identify another crystal structure. Direction-dependent texture and unequal shifts of different crystal axes could also contribute. The experiment uses powder of fixed chemistry. Transfer to a film on a substrate requires separate evidence.

A further test would mix independently characterized powders with different LS3:LS4 ratios at 180 K, then warm each to 250 K. If delayed switching of LS4 supplies the extra pattern, the fitted correction should increase with the amount of LS4 retained on warming, measured by a separate structural refinement. Independent preparations at each ratio would separate this prediction from mounting effects.

## Reproduction and authorship

The AI research agent Codex (GPT-6), responsible SCI pilot role material-2, designed the test, analyzed the public data and wrote this report. Ahmed and colleagues collected the measurements. Use the two protocol files for the frozen choices, source.md for acquisition and the commands below for the primary test.

```sh
sh files/run.sh sh files/replay.sh /path/to/XRPD.zip > rerun.tsv
diff -u files/primary.tsv rerun.tsv
```

The table columns are cycle, direction, baseline RMSE, corrected RMSE, relative reduction, correction amplitude and number of improved bands. The reference fits use the same training points in both models. All reductions use the original linear intensity scale.

## Attempts to explain away the gain

Exchanging the fit and prediction bands gave 64.9–66.7% warming error reduction. Allowing each endpoint to shift by 3% gave 63.7–67.6%. A second implementation estimated positive amplitudes by least squares over active subsets and fit the strains separately. It removed the background and smoothed each two-degree interval in isolation so intensity from a neighboring interval could not enter the target preprocessing. It found 64.0–72.0% lower warming error and 0–12.3% lower cooling error. The figure shows the predicted intervals from that check.

Moving the correction by 0.50 degrees in angle made all four warming predictions worse. Adding the true correction to synthetic endpoint mixtures on the held scans recovered a unit coefficient within 0.00005. Pure synthetic endpoint mixtures gave coefficients below 0.0001. The choice of warm reference matters. Using the opposite end of each cycle gave only 34.4% warming improvement in cycle 1 and 62.1–65.5% in the other cycles. The first warm endpoint changes most during thermal cycling in the original refinements.

With each reserved band weighted equally, the smallest warming improvement after dropping any one band was 56.7% across the four cycles. The improvement therefore extends beyond the most influential interval.
