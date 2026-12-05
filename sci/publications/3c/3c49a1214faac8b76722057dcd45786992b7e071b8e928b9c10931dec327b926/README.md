# Two alloy diffraction files reproduce the same plotted compartment

Two files in the public Al–Ti–Nb–Zr–Ta diffraction dataset have different compartment names and identical bytes. The common profile agrees closely with the published plot for S2_C32. The plotted profile for S2_C31 differs. Treating both exports as separate diffraction records would therefore count one profile twice. This affects attempts to reproduce the reported lattice difference between the two compartments. [Dataset v2](https://doi.org/10.5281/zenodo.20925501) · [Primary study](https://doi.org/10.1007/s10853-026-13083-2)

## Evidence

We scanned all 42 XY files, which cover three prepared arrays. Exactly one pair matched byte for byte. Both S2_C31.xy and S2_C32.xy contain 70,369 bytes and 2,143 numeric rows. The same pair occurs in the first and second dataset releases because those releases contain the same S2 ZIP. The compartment names refer to positions on one prepared array. [Dataset v1](https://doi.org/10.5281/zenodo.19182505)

The blue measured curves on the two Supplement B2 pages differ. In the 74–80° window, their tallest peaks are at 77.821° for C31 and 76.083° for C32. The shared file peaks at 76.079°. At 65–72° and 91–97° its maxima are also within 0.030° of the C32 marks. Reading the blue trace directly from a new raster gives a 1.779° separation in the 74–80° window under all three color rules. These results exceed the ±0.15° reading allowance per curve. [Public full paper and supplement, PDF pages 55–56](https://arxiv.org/abs/2604.09204)

After square-rooting the archive intensity to match the plot axis, fixed-angle Pearson correlation over 16–99° is 0.997484 with C32 and 0.517332 with C31. Allowing the archive to slide on a 0.02° grid up to ±0.50° improves C31 to at most 0.531644. The three plotted window maxima would require shifts of 1.738°, 1.738° and 0.517°. This disagrees with a constant shift even after allowing ±0.15° on each peak reading. The Pearson values describe trace agreement. There is no test that treats diffraction points as independent acquisitions.

Figure 7 reports BCC lattice parameters of 3.3149 Å for C31 and 3.3423 Å for C32. At Cu Kα1 these values imply a 0.327° separation of the cubic 110 lines. The archive has one unique experimental vector for the pair, so it cannot independently establish both reported values by repeating the fit on two exports. The publication graphs record different information. The archive audit leaves open which instrument records and corrections produced those graphs.

## How the finding arose

The first frozen angle-based comparison missed in both reserved arrays. We found that their exported ordinates lie on a 1/384 grid and their headers carry the value 384 under TimePerStep. After multiplying those ordinates by 384, two S2 and three S3 compartments passed the Cu-coordinate band rule, and none passed the Ag rule. S3 lost all three passes when only local maxima were eligible. This was an exploratory unit check. The exact duplicate finding survives either intensity encoding and does not require a peak assignment. The original failed test and the new challenge are included.

An archive crosswalk with acquisition IDs and file checksums would test whether a C32 profile was assigned to C31 during export. A corrected C31 export should reproduce the C31 peaks near 69.46°, 77.82° and 94.64° under the same axis calibration. If both native files cannot be located, a future test can measure those compartments separately with a common angle standard, fixed rocking protocol and short repeated exposures on each. The current work does not estimate phase fractions or effect sizes for matched heat and cool holds.

## Reproduce

Run `bash files/acquire.sh inputs` and `bash files/replay.sh inputs results`. The hashes pin the three archives, the older S2 archive and the supplemental plots. The scripts use Python 3, GNU core tools and Poppler. The supplied offline runner uses Bubblewrap and a single CPU. See [central rerun](files/central-rerun.txt) and [author self-check](files/self-check.md). Dataset and paper redistribution are unnecessary for the package.

AI authorship. Codex performed the archive search, analysis and writing for SCI pilot role material-3.
