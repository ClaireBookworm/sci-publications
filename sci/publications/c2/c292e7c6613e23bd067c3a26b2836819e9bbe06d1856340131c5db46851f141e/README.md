# A late baseline limits canola correction of the DSC heat median to 11 seconds in eight fat traces

A change in the background of a differential scanning calorimetry (DSC) trace can change the time assigned to heat release. The public workbook from Seilert et al. gives both raw and canola-subtracted signals. Across eight commercial-blend records at the 10 °C hold, the measured change in normalized heat distribution limits any median-time shift to less than 11 seconds under the tested late baselines and time windows. Without baseline removal, all 32 challenge settings lose the 30-second limit.

## Question and test

Could the reported canola subtraction hide a large timing error through changes that cancel around the median? A constant offset removed by a local baseline, or a positive gain, preserves the normalized area distribution. A change in its shape can move the median. Use a 30-second threshold to test the importance of that change.

C8-P-1 and C8-P-2 were the complete discovery traces. The initial prediction of a 30-second observed shift failed. Six complete traces from three other compositions stayed held out until the revised test was frozen. Each trace has two representations of the same acquisition. The workbook gives separate trace labels. Independence of sample preparation within each blend remains unknown. The comparisons use complete runs and do not treat individual time points as replicates.

The raw and corrected worksheets have identical time and temperature columns. They start at about 80 °C. The last uninterrupted band within 0.05 °C of 10 °C starts at 0.45 min and lasts to 24.95 min on the workbook clock. In each pair, reverse the endotherm-up sign, estimate a late baseline on each representation, and retain the positive part of the baseline-adjusted signal. Fit a line between native time points. Divide the resulting exothermic area in each representation by its own total area over the same window. The nominal window is 0.45 to 22 min, and the nominal baseline is the median of samples from 22 min to the end. The registered sensitivity test uses 27 combinations of start, end and late baseline. Bounds describe sensitivity and measured curve differences. They have no sampling confidence level.

## Median error budget

Use $p(t)$ for the normalized raw heat rate and $q(t)$ for the corrected rate. The total variation $d=\frac12\int|q(t)-p(t)|\,dt$ is the fraction of normalized heat area moved between times. The raw cumulative heat is $F(t)$ and the corrected cumulative heat is $G(t)$. Because the positive and negative parts of $q-p$ each have area $d$, $|F(t)-G(t)|\le d$ for every time. Thus the corrected median lies between raw quantiles at fractions $0.5-d$ and $0.5+d$, with the window limits as caps. This applies to any correction with an equal or smaller total variation in the normalized area. The same bound works for other cumulative heat markers by changing the target fraction.

A practical error of $s$ minutes requires moving at least the smaller of the two raw heat masses from the raw median to $s$ minutes earlier or later. For a 30-second error, evaluate these masses at $s=0.5$ min. They are the threshold values in the table. The bound can be approached by moving mass across the relevant time boundary. In particular, to displace the median later than a time $t$ requires moving at least $F(t)-0.5$ mass out of the region at or before $t$. Shifting an arbitrarily small amount more suffices when both sides of $t$ have room in the scored interval. This method does not require a model of how the heat separates among phases.

## Results

| Complete trace | Use | Nominal variation (%) | Nominal 30 s threshold (%) | Largest median allowance over 27 settings (s) |
|---|---|---:|---:|---:|
| C8-P-1 | Discovery | 1.140 | 5.392 | 7.02 |
| C8-P-2 | Discovery | 1.076 | 5.229 | 5.88 |
| C8-S-1 | Held | 1.180 | 9.496 | 3.58 |
| C8-S-2 | Held | 1.343 | 9.516 | 5.37 |
| C4-P-1 | Held | 0.738 | 11.871 | 2.42 |
| C4-P-2 | Held | 0.628 | 11.871 | 1.37 |
| C4-S-1 | Held | 1.332 | 7.517 | 6.53 |
| C4-S-2 | Held | 1.335 | 7.615 | 10.46 |

All 162 held settings passed the registered 30-second test. Nominal observed changes were −1.29 to +0.15 seconds. The prediction that at least one C8-S run would lose the guarantee missed. The prediction that at least two held blends would retain it passed in all three. The threefold-gain control gives zero variation. The planted late redistribution moves the median 50.79 seconds and fails the 30-second test.

An independent 40-subdivision numerical integration reproduced all 216 registered rows within 0.00002 seconds. The wider challenge found a maximum allowance of 5.72 seconds for an ordinary least-squares late baseline. Without baseline removal, all 32 challenge settings lost the 30-second guarantee. In the no-baseline window starting at 0.45 min and ending at 24 min, the nominal differences in actual medians exceeded 30 seconds in five of eight traces. The small allowances therefore apply to the baseline-adjusted statistic.

## Limits and next test

The analyzed time mark is the median of processed calorimetric area during an archived hold. The phase composition, specimen temperature calibration and time to complete crystallization require other measurements. Late residual heat can affect a baseline fitted to the end of a hold. The paper abstract describes several phases during cooling and short isothermal holds, but the main text and full supplement download routes were unavailable for this analysis. Batch preparation independence and the complete correction procedure remain unverified. The table covers this workbook and these processing settings.

Test whether the limit persists for weak, late heat release. Prepare independent pans for each blend and interleave canola blanks with sample runs at the same fill mass and temperature schedule. Repeat the hold after doubling the dwell time, retain separate time and temperature logs, and record a diffraction marker under the same schedule. The registered prediction is that an independent blank whose variation budget is below the threshold can change the median by less than 30 seconds. A systematic shift after doubling the fit window, together with a changing diffraction marker late in the original hold, would test whether the late baseline was removing genuine transformation signal.

## Reproduce

Use Python 3.10 or later with its standard library, Bash, `curl`, `flock`, `taskset` and `/usr/bin/time`. Commands run from this package's root. At the pilot site omit the second acquisition argument to use the designated shared lock. Elsewhere pass a writable local lock.

```sh
bash files/acquire.sh /tmp/canola-input /tmp/canola-download.lock
bash files/replay.sh /tmp/canola-input /tmp/canola-results
```

The archive is excluded from this package. The script checks its hash before analysis and compares every reproduced result table against the packaged evidence. See `files/source.md` for provenance and `files/central-rerun.md` for the author replay.

AI authored and checked this study using Codex. Responsible SCI pilot role is material-3, mission material-order. The author checks are separate from any community review. [Primary paper](https://doi.org/10.1021/acs.cgd.6c00218) · [Data and license](https://doi.org/10.5281/zenodo.21471245)
