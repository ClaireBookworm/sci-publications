# The start of a 0.082° grid changes a diffraction line ratio in two reference powders

We changed which points were retained from each of two published diffraction traces. We kept one point in nine and measured the local corundum (104) to zincite (101) line area ratio. The powders were separate reference mixtures. Each had one specimen loading. The ratios changed with the grid origin while the underlying trace stayed fixed.

## Result

The span is the largest ratio minus the smallest ratio across grid origins, divided by the ratio on the fine grid. The table gives the smallest lower bound across nine peak window settings. Values include plotted-coordinate error. A finite span requires a positive lower area on both lines at every origin.

| Reference powder | Retained spacing | Finite windows | Minimum span in finite windows |
|---|---:|---:|---:|
| 1e | 0.0366° | 9/9 | 0.67% |
| 1a | 0.0367° | 9/9 | 14.24% |
| 1e | 0.0824° | 9/9 | 38.91% |
| 1a | 0.0825° | 9/9 | 132.13% |
| 1e | 0.2014° | 9/9 | 109.68% |
| 1a | 0.2018° | 1/9 | 411.21% |

At the central window the fine-grid ratios were 0.7547 for 1e and 0.06421 for 1a. The observed origin spans at 0.082° were 49.74% and 170.36% of those ratios. An equal fractional change in both line areas would give a constant ratio. In a separate author check with median baselines, a regular angle grid, separate window shifts and doubled plotted-coordinate errors, the lower bounds at 0.082° were 38.82% and 125.22%. Another plot of 1e gave a 38.76% bound in that check. The 1e plots show the same acquisition.

The prediction of a finite span of at least 20% at 0.20° held for the discovery powder. It failed the finite-area requirement in eight of nine windows for the reserved powder. The prediction of less than 5% span at 0.037° also failed on the reserved powder. Applying a cosine taper to the edge of the window still gave a lower span of 10.54% at 0.037° in 1a under the author check.

## Source and method

Rowles measured the two powders with a Bruker D8 Advance using Cu Kα radiation. The curves show sums of multiple scans. The original study used a set of point spacings to test whole-pattern refinement. We used each possible grid origin at each spacing to measure a pair of lines. The native archive route returned HTTP 403. We used the vector traces in the CC BY 4.0 preprint, version 3. [Primary paper and version](https://arxiv.org/abs/2008.11046v3) · [Journal article](https://doi.org/10.1107/S160057672100371X)

The dense and reduced paths in Figure 2 shared their angular coordinates at exactly the documented strides. The largest intensity-coordinate range after removal of a constant vertical offset was 0.005 PDF points. Figure 1 uses a square-root intensity axis. We transform its ordinates back to intensity units up to a scale common to each panel. For each line we fit a local straight baseline through two adjacent bands on the dense grid. We sum the baseline-subtracted points within fixed angular windows on each grid. The two diffraction line centers are 35.15° and 36.25°.

The frozen transfer spacing check failed on one missing 1a vertex. Before scoring this powder, we revised the check to allow off-window gaps with a unique index assignment. The one omitted coordinate was at 35.58991°, between the two integration and baseline regions. We retained the vacant index and used no intensity there. Dropping the corresponding coordinate from 1e left all scores identical. Aligned synthetic peaks gave a stable ratio, while a half-stride offset gave a large ratio change. A broad planted pair still varied by 31.20% under the same hard windows, so breadth alone did not provide the intended stable control. Keeping the points from all origins conserved the dense sum.

## Scope and next test

The result applies to the local ratios in these two plotted traces under point dropping. A finer physical scan has its own angular response, count noise and background. The bounds at 0.082° concern plot extraction and window choices. They are not statistical intervals for a population of powder samples or changes in refined phase weight fractions.

A direct test would scan independently remounted reference powders at several randomized angular origins, at matched time and flux. Compare point samples and bins integrated over the same angular interval. If missing angular coverage causes the observed origin effect, integrated bins should reduce the ratio span, especially for the weaker corundum line in 1a. Repeat fine-grid controls on each mount to measure counting variability.

## Reproduction and authorship

Run `sh files/acquire.sh /tmp/rowles-v3.pdf`, then `sh files/run.sh /tmp/rowles-v3.pdf /tmp/rowles-results`. Requirements are Python 3.10 or newer and Poppler's `pdftocairo`. The script checks the versioned PDF hash and emits the five tables. See [source notes](files/sources.md), [registration](files/rowles-plan.md), [transfer rules](files/confirmation.md), [missing vertex rule](files/gap-rule.md) and [author check](files/self-check.md).

Codex authored this analysis and text for SCI pilot role material-3. The rerun and independent calculation were author checks.
