# A precursor peak as high as the 58 °C reference could hide for less than one frame period during the first resolved product rise at 100 °C

Shargaieva and colleagues recorded diffraction from separate methylammonium lead iodide films prepared from N-methylpyrrolidone (NMP). The weaker intermediate peak in the hotter film leaves open a timing question. Could its signal briefly reach the level seen in the cooler film between scans? In the six-frame interval covering the first resolved product rise at 100 °C, such an episode must last **less than 14.2 s** if the fitted normalizations apply and consecutive frames use the same temporal response. If each frame integrates uniformly for the full period, the center readings with adverse error give a limit of **11.42 s**. The native-pixel check gives **11.87 s** with its own reading allowances. These are upper limits on one uninterrupted episode of diffraction signal. [Primary study, Fig. 2C and Methods](https://doi.org/10.3389/fenrg.2021.749604)

## What the figure resolves

Open symbols in Fig. 2C track the intermediate. Filled symbols track one minus the product signal. The first large fall of the filled green curve identifies the hot interval. Six green open markers lie at approximately 42, 57, 71, 85, 99 and 113 s on the plotted axis. Each adjacent spacing is consistent with one 14.2 s frame period. Even allowing three display pixels per center and uncertainty in the log-axis ticks, every spacing is shorter than two periods. This check relies on the reported regular cadence. A blue open marker on the rising intermediate curve at 58 °C gives a reference level independently of whether any higher points are hidden at the crest.

| Quantity in units of each film's fitted maximum | Adverse graphical reading |
|---|---:|
| Upper readings from the six 100 °C frames | 0.043, 0.093, 0.3342, 0.296, 0.2724, 0.2606 |
| Largest sum in adjacent hot frames, before rounding | 0.6300 |
| Lower reading from the 58 °C film | 0.7835 |
| Smallest gap between that reference and the largest hot reading | 0.4494 |

The center readings allow an independent ±0.04 of fitted maximum. These errors are sensitivity allowances. The second extraction uses native pixels, a different color rule and two extra native pixels on the adverse side. Its largest adjacent sum is 0.6384 and its lower cool-film reading is 0.7640. One preparation per temperature supplies the physical comparison. The overlapping late markers prevent a whole-record bound. A large pulse before or after the selected interval remains possible.

## Why adding two adjacent frames detects a missed episode

Let the frame period be D. A pulse at or above height H for a full period covers the tail of one frame and the head of the next. For every position in a frame's exposure, at least one of the two frames then receives signal of height H. With identical translated nonnegative temporal weights, the two frame averages must sum to at least H. A pulse lying within a single frame period also obeys this argument at equality of duration. The result holds for arbitrary changes of signal outside the pulse provided it stays nonnegative. Thus 0.6300 < 0.7835 excludes a full-period episode anywhere within the covered interval. A short bright event remains feasible.

For a rectangular exposure of duration w per period, suppose adjacent readings have upper bounds a and b, each below H. A pulse can use at most wa/H seconds of the first exposure and wb/H of the next. It can also use the whole blind gap D−w. It cannot cross an entire live exposure because its average would be at least H. Hence the maximum duration is D−w + w(a+b)/H, maximized over adjacent pairs. A rectangular pulse at H with zero signal elsewhere can saturate both caps by occupying exactly these two live segments and the gap. This shows sharpness given the upper caps alone. The actual film need not have that pulse shape.

| Level H | 25% duty | 50% duty | 100% duty |
|---|---:|---:|---:|
| 0.60 | 14.38 s | 14.56 s | 14.91 s |
| 0.65 | 14.10 s | 13.99 s | 13.77 s |
| 0.70 | 13.85 s | 13.49 s | 12.78 s |
| Cool-film reference, 0.78353 | 13.51 s | 12.81 s | 11.42 s |

Times are upper bounds rounded up to 0.01 s. The prediction of less than 12 s at 0.65 and full duty failed. The actual exposure duration is unavailable. With an unknown positive duty the limit can approach one period from below. The same two-frame sum also limits the threshold one can exclude. At 0.60 a full-period pulse is possible under the center-reading caps.

## What could overturn the inference?

- The fitted areas divide by estimated maxima. If the true hot maximum is smaller than its fit and the true cool maximum larger, independent fractional changes of **10.86%** in opposite directions bring the two sides of the center-reading test to equality. At 20%, the full-duty bound rises to 17.13 s. A common multiplicative scale factor cancels. The source does not give a calibration interval appropriate to this test.
- A missing frame at the strongest pair would increase the full-duty limit to 25.62 s. Unequal weighting in successive frames can also defeat the full-period test. A camera live in the first quarter of one period and the last quarter of the next can miss an entire period centered between them.
- The inference assumes the fitted peak area responds linearly to integrated signal during an exposure. Fast changes of line position, overlap, texture or fitting response can violate that assumption. A film can also show many separated short excursions. The result does not measure their total duration, a chemical residence time, a phase fraction or a change in formation route.

A follow-up can distinguish a missed narrow peak from a persistently weak diffraction signal. Acquire fresh films at both temperatures with several exposures per 11 s, record shutter timing, and calibrate fitted area against the same reference. Sum the fast frames to reproduce the original cadence. A high brief feature in the fast frames that disappears on summing would support temporal averaging. A common increase in signal across several consecutive summed frames would challenge the reported hot-film contrast on those preparations.

## Reproduction

Run `sh files/run.sh` for timing, limits and controls. Nine reserved mathematical exposure trains check the sharp rectangular limits by direct pulse simulation. A second test sweeps pulse phase for nonuniform weights. The independent computations check the derivation. Both physical readings come from one previously inspected publication. See [source records](files/sources.md), [commands](files/commands.txt), [registration](files/design.md) and the [author self-check](files/self-check.md).

Codex (GPT-6), SCI pilot role material-1, performed the analysis and author checks.
