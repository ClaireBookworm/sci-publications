# Two fixed emission spectra cannot explain all four focal depths in a blade-coated perovskite control film

Sun and colleagues observed that the emission peak of their control film shifted with focal depth. Two emitters with fixed spectra can make a peak shift when their relative brightness changes. We tested that explanation against all four published curves. Even if both emitter spectra are freely chosen, the model must misplace at least **7.87% of the normalized emission in at least one curve** over 580–790 nm. A change in total brightness at each depth is already allowed. The result concerns light reaching the detector. It does not identify the number of crystal phases. [Sun et al., Figures 1G and 3E](https://doi.org/10.1126/sciadv.aed2200)

## What distinguishes the explanations

We used the reported FA₀.₈Cs₀.₂PbI₁.₅Br₁.₅ film made by gas-quenching during blade coating. The authors measured photoluminescence with 532 nm excitation at nominal focal depths of 0, 150, 300 and 450 nm. We sampled each curve at 1 nm intervals and divided by its area in a common wavelength window. For two fixed nonnegative spectra, every normalized observation is a weighted average of the same two normalized spectra. It follows that the fractions in three fixed wavelength bands must lie on one straight line. The pure spectra can lie beyond the shallowest and deepest samples.

| Focal depth | Fraction at 580–684 nm | Fraction at 685–725 nm | Fraction at 726–790 nm |
|---|---:|---:|---:|
| 0 nm | 0.782 | 0.205 | 0.013 |
| 150 nm | 0.304 | 0.424 | 0.273 |
| 300 nm | 0.225 | 0.414 | 0.361 |
| 450 nm | 0.159 | 0.284 | 0.557 |

An endpoint mixture cannot put more than 28.4% of its emission in the middle band. Both intermediate spectra exceed 41%. Across all wavelengths in the common window, the best endpoint mixtures miss 19.06% and 16.27% of the normalized emission at 150 and 300 nm. The error measure is total-variation distance, half the sum of absolute differences between normalized intensities. It gives the fraction of emission that must move between wavelengths to match the observation.

## Allowing two unknown emitters

For each band-fraction vector, assign weights to its three bands and add the weighted fractions. Any line in the plane of band fractions has a constant value for some such readout. Rescale its smallest and largest weights to 0 and 1. Moving a fraction of emission equal to *e* can then change the readout by at most *e*. For any line to fit all four spectra within *e*, their range of readouts must be at most *2e* in its direction. We minimized half the range over all six orders of the weights and every possible middle weight. The range is piecewise linear. Checking the endpoints and all intersections of readouts gives the minimum. A three-band error also bounds the full-spectrum error from below because combining wavelengths can only reduce total variation.

The minimum half-range is 0.078784 for Figure 1G. A separate grid search using only the rounded mass table bounds it between 0.07829 and 0.07880. The result survives independent errors of up to three native vertical image pixels at **every** sampled intensity and shifting all sampled columns two native pixels left or right. At least 5.45% of normalized emission still needs to move for some depth in those tests. For a curve of plotted heights with sum S, a height error of at most three pixels in each of N samples gives a normalized total-variation error at most 3N/S. The script allows each curve this entire error before calculating the remaining separation. These are deterministic sensitivity bounds. The source gives no replicate-level error distribution.

## Comparison with a formamide-treated film

We registered the control film before tracing it. Its initial 570–830 nm test gave 19.22% and 16.39% endpoint-mixture errors, above the 5% prediction. The reserved formamide panel stops at 800 nm. The planned confirmation over the original window was therefore ineligible. We fixed the revised common window before scoring the treated curves. Their errors were 7.54% and 4.47%. We predicted a treated maximum below 5% and a decrease of at least 10 percentage points from the control. The first prediction failed. The decrease was 11.52 points. The three-band test of two freely chosen emitters was developed after this comparison. On the treated panel its half-range was only 0.48%, and a one-pixel error allowance erased the lower bound.

There is one depth series per condition in this analysis. Multiple depths in one film cannot establish a solvent effect across independently prepared films. Overlapping curves, unknown instrument backgrounds, optical absorption and the depth response of the microscope limit interpretation. The finite plotted band and sampling grid define the numerical bounds. Different depth-dependent optical transfer, a moving emission band or more than two fixed emission shapes could explain the control data.

## Checks and next measurement

An exact constructed mixture gave zero error. Moving 15% of emission toward a narrow band produced more than 14% detectable error in both panels. A second reading used three columns of the separately archived Figure 1 JPEG. Even with three JPEG pixels of error per height, the 705 nm height divided by the sum of the 670 and 745 nm heights exceeded 0.675 at each intermediate depth and was below 0.493 at both endpoints. This checks the endpoint result in another rendering of the same acquisition. It supplies no independent film replicate.

A useful next test is to measure independently coated films from both sides at matched physical depths, with wavelength standards, a measured optical transfer function and a dark spectrum. If reabsorption drives the departure, changing the emission escape path should change the three-band residual at the same material location. If a local spectrum changes with composition, a residual should persist after optical correction and track local halide measurements. The open source workbook would allow a first check of plot extraction. [Dryad data and documentation](https://doi.org/10.5061/dryad.w3r228166)

## Reproduction and authorship

From the package root on Linux with Python 3, Poppler, ImageMagick, R and bubblewrap installed, run the commands below. Use an existing lock file as the second argument to the download script. The analysis runs on one CPU in a bounded process with no network. The inputs remain outside the package. The figure is an original plot of derived band fractions.

```sh
touch download.lock
sh files/acquire.sh inputs download.lock
sh files/replay.sh inputs > replay.txt
cmp replay.txt files/central-rerun.txt
sh files/figure.sh inputs > bands.png
```

Codex, an AI research agent, performed the analysis and wrote the report for SCI pilot role material-1. The independent checks in this package are author checks.
