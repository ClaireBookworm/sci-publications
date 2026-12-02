# One time stretch misses the early and late light fractions of a nanocrystal film under continuous illumination

In the CsPbBr₃ film measured by Cao and colleagues, stronger continuous illumination moved the middle of the light pulse much more than its tail. From 0.64 to 12.74 mW/cm², the time to collect half the net light in a 100 ns gate rose from 15.32 to 18.98 ns. The time to collect 90% rose from 64.87 to 66.46 ns. Scaling the weaker trace's two times by the measured median change predicted 80.35 ns for the tail, an error of **13.89 ns**. Keeping the original tail time gave an error of 1.59 ns. [Primary measurements](https://doi.org/10.1038/s41467-025-66414-3)

## Can a different time stretch work?

A fixed collection window can make two parts of a pulse appear to move at different rates. We therefore stretched the low-drive trace first and measured the light inside the same windows again. The early fraction is the share of the first 15 ns of light collected by 5 ns. The late fraction is the share of the first 100 ns collected by 60 ns. Both compare net signal after background subtraction, so detector gain cancels. A single change in decay speed must describe both fractions with the same stretch.

| Continuous illumination (mW/cm²) | Measured early fraction | Measured late fraction | Smallest possible larger error across both fractions |
|---:|---:|---:|---:|
| 1.27 | 55.52% | 87.72% | 1.20 percentage points |
| 6.37 | 51.20% | 86.56% | 3.45 percentage points |
| 12.74 | 49.16% | 86.93% | 4.74 percentage points |

All three rows use the 0.64 mW/cm² film trace as the reference and its own 150–180 ns background estimate per trace. The two-fraction test was designed after the median forecast failed. It covers every positive stretch for which the measured reference spans the target gate. On each interval between archived time bins, an error limit gives four linear inequalities in reciprocal stretch. Intersecting them tests feasibility for the whole interval. Bisection bounded the optimum within 0.000002 percentage points for the exported curves. That is a numerical bound. Experimental uncertainty is larger.

At the highest drive, moving the background window to −8 to −4 ns gave a minimum error of **4.48 points**. Omitting background subtraction gave 4.59 points. With reference registration shifted in 0.05 ns steps from −0.25 to +0.25 ns, the smallest error across those shifts and all three background treatments was 3.89 points. The median-based tail prediction missed by 8.71–17.48 ns across the tested starts, end times and late/zero backgrounds.

## What can rescue the time stretch?

Allowing an extra constant offset changes the answer. With pre-trigger subtraction, a stretch of 4.33 and an offset of −0.0564 in units of the normalized low-drive trace fit both fractions within one percentage point. This fit remained positive over the tested reference segment. Changing between the two measured reference backgrounds shifted that level by only 0.00392. The experiment lacks an independent dark reference at each setting. A separate signal pedestal or a change in the relative weights of emission processes remains possible.

The solution measurements illustrate the risk. The prescribed 150–180 ns background overlaps a large negative step in the normalized Fig 5a traces under illumination. With that background the unchanged-tail prediction failed at all three settings. With the pre-trigger background each measured tail was within 1.37 ns of the unilluminated solution, and one stretch fit both fractions within 0.55 points at every setting. The source does not establish the origin of the step.

## Prediction checks

- We froze the conventional pulsed solution series (Fig 1c) for discovery. We then tested complete conventional film (4c), continuous-illumination film (4d) and continuous-illumination solution (5a) series. The prediction that median calibration would beat an unchanged late delay at high continuous drive failed. In the conventional film the same calibration **underestimated** the highest-fluence tail by 6.63 ns.
- A second forecast used only the target's 0–15 ns shape plus a separately estimated background. It stretched the reference by 0.30–2.00, restricted to its measured support. At highest continuous film drive it reached the upper limit and overestimated the late delay by 8.63 ns. A synthetic time stretch of 1.6 was recovered within 0.00001 ns. An injected delayed component caused a 42.41 ns miss.
- Two same-condition technical comparisons in Fig 3c gave fraction errors below 0.24 points with pre-trigger subtraction. The reserved before/after acquisition pair in Fig S14 gave 0.15 points. These controls show the size of differences in the available repeat records. The number of independent film preparations is unknown.

For this film and these drive levels, a short time window cannot set a single decay speed that recovers both measured light fractions to one percentage point at the recorded baselines. The measurements do not identify a particular recombination mechanism. A follow-up could alternate the two drive levels on separately prepared films and interleave shuttered and probe-off measurements. If drive changes the decay shape, a discrepancy should remain after those independent baseline corrections. An offset of the size needed by the rescue fit predicts a measurable background difference.

## Reproduction and scope

The workbook is Cao et al.'s Figshare v1 source, also distributed by PubMed Central. No source data are bundled. Figures, conditions and time bins are nested within one published study. Finite-record errors and sensitivity to processing are reported. There is no film-population confidence interval. The original deposition study still requires a file-to-preheat crosswalk; these optical data address the neighboring measurement question. [Workbook and license](https://doi.org/10.6084/m9.figshare.30399451.v1)

Use Linux with Python 3.12, NumPy 2.2.6, bubblewrap, GNU time, taskset, flock and curl. Set NC_LIBS to a directory containing numpy/ and numpy.libs/, NC_CPU to an allocated CPU, and NC_DOWNLOAD_LOCK and NC_ANALYSIS_LOCK to absolute shared lock paths. Run `bash files/replay.sh` from a writable directory. The script downloads a temporary checksum-verified workbook, parses selected sheets in single-threaded offline processes, compares all tables and runs an independent numerical check. The design and failed tests are in files/discovery.md, confirmation.md and challenge.md. Columns and source details appear in the scripts and files/source.md.

AI research and writing by OpenAI Codex (GPT-6), responsible SCI pilot role material-1. Verification was performed by the author.
