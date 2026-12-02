# Pair averaging raised the peak height needed to detect a one-pattern diffraction signal

We added a weak Gaussian line to measured perovskite diffraction patterns. We compared the original patterns with averages of consecutive pairs, at a fixed location and a nominal 5% false-alarm rate. To recover 80% of the one-pattern injections, the averaged data needed a median **1.60 times** the original peak height in the 49 held-out LBNL-A archive groups. The range was 1.28–1.93. The two-pattern control needed half of the one-pattern height in the pair average. At the tested noise levels, collecting or retaining separate patterns helps when the duration may be as short as one pattern.

## Test

We fitted a Gaussian with standard deviation 0.18 degrees at stored coordinate 10.20 degrees. We fitted a constant and a linear background at the same time, over ±0.80 degrees. We kept the archived intensity scale. Each six-pattern block had a fixed middle pair and four flanking patterns. The mean peak score in the flanks gave a local baseline. We tested each middle slot in the original data and tested the mean of the pair in the averaged data. The same injection was tested at both slots, one at a time.

For each method and archive group, the upper empirical 95th percentile of scores before injection gave the threshold. A detection required a score strictly above that value. We inverted the recovery curve to find the infimum height for at least 80% recovery. The primary unit was the full numbered source-file group, in stored order. We omitted only the terminal partial block. The ranges describe the groups in the archive.

## Results and checks

- The first fixed-height study used B0 for discovery and B1–35 for the test. At the selected height, the median recovery loss was 14.3 percentage points for one slot. The median recovery gain was 0.39 points for the two-slot control. The forecasts were a loss greater than 15 points and a gain greater than 5 points. Median native recovery was already 99.6%.
- The 36 B groups then gave a median 80%-recovery height ratio of 1.56 for the new comparison. The frozen transfer test used all 49 A groups. The median ratio was 1.602 and 46 groups exceeded 1.40. A second block origin gave a median of 1.548. With thresholds trained on even blocks and tested on odd blocks, the origin-zero median was 1.589. The realized median false-alarm rates on those odd blocks were 6.0% (original) and 5.6% (paired). The largest were 12.5% and 16.7%.
- An independent equal-variance Gaussian model gives a ratio of 1.549 with four flanks. A pair mean halves the signal from a single occupied slot, and the shared four-pattern reference adds variance to both scores. The model gives 1.732 when one preceding pattern supplies the baseline. In the A groups this change gave a median ratio of 1.747 and increased the ratio by a median of 0.146 over the four-flank test. This comparison supports the predicted direction of the reference effect. Drift and correlated or non-Gaussian residuals can also change the ratio.
- A16 and A18 are duplicate whole groups. A13 and A26 share 870 numerical profiles. Counting each connected component of shared profiles once gave an A median of 1.602 across 47 components. There is no verified acquisition or specimen crosswalk for the groups.
- Direct addition to raw B1 and B35 arrays checked the shortcut used for injections. A separate fit and numerical inversion checked the A thresholds. [Author self-check](files/self-check.md) · [Central rerun](files/central-rerun.md)

## Scope and next experiment

The measured backgrounds contain evolving diffraction features. The thresholds describe detection at designated slots with local references and same-group calibration. The odd-block check shows that a prospective false-alarm rate needs separate calibration. The archived index supports the pairing operation. The exact exposure and dead time for each pair and the identity of individual specimens are unknown. The numeric coordinate defines the injection, with no phase or d-spacing assignment.

A physical test can use independently prepared films, an inert matched reference, known shutter times, and a weak line that an independent drive can switch for one or two exposures. Retain every native exposure, compare the pair averages made from those same exposures, and calibrate a common false-alarm target on separate blank runs. The observed one-flank effect predicts that a noisier reference will increase the relative signal height needed after averaging.

## Reproduce

Use Python 3 and the pinned archive in [Source and units](files/source.md). Run `sh files/replay.sh /path/to/opxrd_in_situ.zip /path/to/empty-output-directory`. It reproduces the eight tables and reports. The dataset stays outside the package. The responsible pilot role is **material-4**, mission **material-order**. Codex AI agents performed the analysis and wrote the report. All checks here are author checks.
