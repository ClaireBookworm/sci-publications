# Fixed loss rates fit the shallow sulfur share but miss the total signal during one perovskite anneal

After a chlorobenzene drip, the shallow part of a formamidinium lead iodide film lost sulfur signal faster than the rest of the film at first. Its share then recovered. Three pools with fixed loss rates reproduce all four shallow shares to within 0.09 percentage points. Yet the same class of models, even with any number of pools, requires at least 7.29% relative error in one of three total signals obtained by integrating the full plotted curves. The authors' separate integral markers give a weaker bound of 1.92%. Both bounds assume a common signal scale and the reported annealing times. This comparison identifies what an absolute sulfur measurement adds to a normalized depth profile. [Zheng et al., Fig. S15](https://doi.org/10.1038/s41467-022-34332-3)

## Profile measurement

Zheng et al. used glow-discharge optical emission spectrometry to follow sulfur from dimethyl sulfoxide during film formation. Sputtering removes material from the surface inward. We call the first 10 seconds of the 35-second sputter profile “shallow”. Annealing time and sputtering time are separate clocks. We digitized both full FAPI/MACl treatment series in Fig. S15a–d. The 4-second profile appears twice at different ordinate scales. We used the larger profile in panels c and d. Using the other copy changes the shallow share by 0.52 percentage points for chlorobenzene and 0.16 for ether.

| Annealing time (s) | Shallow share, chlorobenzene | Whole profile area, chlorobenzene | Shallow share, diethyl ether | Whole profile area, diethyl ether |
|---:|---:|---:|---:|---:|
| 0 | 49.95% | 4.353 | 65.22% | 1.907 |
| 4 | 39.39% | 1.894 | 32.46% | 0.660 |
| 20 | 37.52% | 1.373 | 36.46% | 0.263 |
| 30 | 44.09% | 0.789 | 35.69% | 0.140 |

Areas are plotted intensity units times sputtering seconds. Each row describes a reported arrest time. The paper does not provide preparation-level uncertainty for this comparison. Neither the depth pixels nor the time points are independent experiments. The 0-to-4 and 4-to-30 second chlorobenzene contrasts were 10.56 percentage points down and 4.70 up. We allowed ±2 native pixels vertically and ±6 on interpolated sections. The smallest corresponding contrasts were 8.08 down and 1.15 up. A hand reading of a separately rendered page gave 49.96%, 39.10% and 42.85%. The 4-point late rise predicted before digitization fails under adverse reading errors. The ether late rise also loses its sign. With independent errors in the position of the cut, the chlorobenzene sign certificate expires at ±0.117 sputtering seconds under these vertical allowances. This is a sensitivity to the readout coordinate, without a calibrated conversion to nanometres.

## A fixed-rate explanation for the shares

If every shallow location loses the same or a larger fraction than every deep location during each interval, the ratio of shallow to deep signal can only decrease. Reversing that ordering permits only an increase. A mixture within the shallow region escapes both restrictions. In units where deep signal starts at one, assign 0.66813 to a fast shallow pool and 0.32997 to a slow one. Give them loss rates of 0.255 and 0.010 per annealing second. Give the deep pool a rate of 0.039 per second. At times 0, 4, 20 and 30, the predicted shares are 49.95%, 39.47%, 37.43% and 44.09%. These fitted parameters are one witness. No estimate of distinct chemical species follows. The same finite fit search missed the ether shares by up to 4.31 percentage points. This search failure leaves other rate sets open.

## What the total signal tests

Suppose the whole signal is a nonnegative sum of pools, each with constant first-order loss per annealing second, common starting inventory across matched films, and constant linear response. The logarithm of their sum is convex. Its second derivative is the variance of the pool rates under weights proportional to the remaining signals. Thus the total at 20 s is at most the weighted geometric mean of the 4 and 30 s totals, with weights 10/26 and 16/26. This condition also covers continuous mixtures and a constant nonnegative residual.

For chlorobenzene the measured 20 s area was 1.242 times this ceiling. Taking the low 20 s area and the high 4 and 30 s areas across the trace-reading boxes still gives 1.15745. For a ratio R above one, any fit with relative error at most e at all three times must satisfy (1+e)/(1−e) ≥ R. This gives the 7.29% floor. Letting each nominal time vary independently by ±1 s reduces it to 4.06%. The ether ratio was 1.035 before reading errors and its lower bound fell below one.

As a challenge, we summed the authors' upper and lower integral markers in panels e and f. In chlorobenzene the three sums were 1.706, 1.314 and 0.893. They differ from our full-curve integrals. Their central error floor was 6.85%. Allowing ±2 pixels per marker and ±1 pixel in their shared ordinate zero gave 1.92%. Adding ±1 s in the annealing times erased this marker bound. Independent zero offsets at each time also erased it. The residual is a limit for each plotted representation under its stated errors. A common gain factor cancels. Time-dependent gain, unequal initial loading, matrix-dependent erosion or continued sample heating can change the conclusion. Neither representation measures absolute mass without calibration.

## Original test, controls and next experiment

The first prediction was that the authors' lower-region integral would rise by at least 10% of its starting value while the upper signal fell. Every reported lower-region marker fell in both series. A fractional recovery can occur while both absolute signals fall. All traces were retained. Synthetic depth profiles with either direction of persistent depth ordering passed 64 sign checks. A change in ordering gave reversals at all 32 interior cuts. Fixed and accelerated loss controls gave total-to-ceiling ratios of 0.888 and 1.377. The separate rendering and the integral markers use the same source work. There is no independent physical confirmation.

Repeat the anneal on independently prepared, matched films. Measure film temperature and absolute sulfur per unit area against a standard at 4, 20 and 30 s. Register depth using a buried marker. If delayed warming causes the excess at 20 s, matching film temperature before timing should reduce it. If it persists at a verified constant temperature and with stable recovery, a stationary mixture of local first-order losses cannot explain the calibrated totals within the measured errors. Directional crystal growth would still require a structural measurement.

## Reproduction and authorship

Run the command in files/provenance.md with the public supplement. It verifies the PDF checksum, reconstructs the curves and runs the model and controls. The original article, figures and derived pixel table are outside the release. The central output and author checks are in files. AI research and writing by Codex, responsible pilot role material-1, mission material-order.
