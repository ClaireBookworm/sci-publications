# At 100 ps, two scan directions give cubic fractions almost 20 percentage points apart in photoexcited RbMn₀.₉₄Co₀.₀₆Fe

At a nominal 115 mJ/cm² and 100 ps after a laser pulse, a delay scan gave a cubic phase fraction of **83.42%**. A separate fluence scan at 100 ps gave **62.87% at 108 mJ/cm²** and **63.60% at 123 mJ/cm²**. Any nondecreasing curve through those two fractions misses the delay scan by at least **19.82 percentage points**. A kinetic model that pools these scans needs to account for this difference before it can use their absolute fractions to measure conversion.

## Crossed predictions

Hervé and colleagues used streaming powder diffraction to follow the conversion of tetragonal microcrystals to a cubic phase at room temperature. Their Fig. 3 shows the threshold and growth of the photoinduced cubic fraction. The figure uses two sets of acquisitions. One set varies laser fluence at fixed delay. The other varies delay at fixed fluence. This test asks whether the first predicts the second at their nominal crossings. [Primary paper](https://doi.org/10.1038/s41467-023-44440-3) · [Archived scans](https://doi.org/10.5281/zenodo.10227842)

We reserved all four delay scans before inspecting their tables. The four discovery fluence sweeps covered 100 ps, 1 ns, 10 ns and 500 ns. At each target fluence, the two neighboring measurements define the range available to a locally monotone curve. The point baseline interpolates linearly between the neighbors. The primary error is the distance of the held observation outside that range. All 16 time targets had measured rows. Each cell below gives the error in percentage points.

| Held fluence (mJ/cm²) | 100 ps | 1 ns | 10 ns | 500 ns |
|---:|---:|---:|---:|---:|
| 15 | 1.71 | 0.10 | 0.00 | 0.00 |
| 36 | 2.32 | 0.00 | 0.00 | 8.53 |
| 62 | 5.07 | 0.00 | 11.27 | 3.46 |
| 115 | 19.82 | 4.57 | 9.97 | 6.69 |

We predicted every crossing would fall within five points of its interval. Six crossed that limit. At the largest miss, linear interpolation predicted 63.21%. At the same nominal coordinates, a common nondecreasing response that permits an equal absolute error on each measurement would need an error allowance of at least 9.91 points. This lower bound follows because moving both observations toward one another by an amount e can close a gap of at most 2e.

## What can explain the largest gap?

At 100 ps the largest cubic fraction anywhere in the discovery sweep, across 0–152 mJ/cm², was 71.59%. Even a reassignment anywhere in that measured range leaves an 11.83-point gap under a monotone response. Moving each measurement adversely by twice its own reported refinement standard deviation leaves 9.18 points at nominal fluence. Allowing ±10% relative fluence as well leaves 4.88 points. Allowing the entire measured fluence range leaves only 1.53 points. These are deterministic sensitivity tests. Correlated refinement bias, dose calibration and between-scan sample changes can exceed the reported fit errors.

The delay scan was rising rapidly. With nominal fluence and central fractions, moving 40.42 ps earlier on its linearly interpolated trace first produces overlap with the discovery interval. With ±10% fluence and twice the fit errors, a shift of 20.92 ps suffices. The paper reports an X-ray pulse half-width of about 35 ps. Pulse duration by itself does not measure the difference in time zero between runs. The test therefore limits the prediction at the **reported coordinates** and leaves the cause open.

A second, exploratory test allowed a separate effective fluence for each held run, common to all four delays. With linear interpolation of the sweeps and five points of tolerance on their central fractions, feasible fluences were 5.57–16.01 and 73.87–78.75 mJ/cm² for the nominal 15 and 62 runs. The sets were empty for the 36 and 115 runs. The numerical limits depend on interpolation and the stated tolerance.

## Scope and next measurement

The eight distinct runs form one instrument series. Repeated delay points and fluences are measurements within runs. The tables contain refined fractions. Shared preparation, solvent subtraction and phase-model errors can affect them. The comparison does not establish a changed crystal pathway. A direct test of the timing explanation would alternate the two scan directions around 115 mJ/cm² and 100 ps on independent suspension preparations, recording a common time-zero reference and delivered fluence for each scan. A time-zero displacement should have its largest effect where the fraction rises fastest.

## Reproduce

Run `bash files/replay.sh /tmp/rbmnfe-replay` in a new output directory with Bash, Python 3, R, util-linux flock, GNU time and network access to Zenodo. The script fetches only the eight small tables, checks their member CRCs and SHA-256 hashes, reproduces the result and challenge tables, and recomputes the crossing errors in R. The archive is 34.6 GB. The eight input tables total 53,356 bytes. No source datasets are included. See files/source.md and files/manifest.txt for provenance, files/design.md and files/confirmation.md for the prospective design, and files/results.txt for all predictions. The synthetic linear-response and 20-point overshoot controls exercise the scoring rule on the actual fluence grids.

AI research and writing by Codex, responsible SCI pilot role material-1. The reproduced calculation and independent implementation are author checks.
