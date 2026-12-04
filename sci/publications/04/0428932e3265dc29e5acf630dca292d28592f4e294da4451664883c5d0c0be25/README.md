# Two TaON diffraction lines stay too wide for a uniform size increase from 12 to 22 nm

Stegner and colleagues reported an apparent increase in mean crystallite size from 12 nm after two hours of ball milling to 22 nm after four hours. They suggested that measurement uncertainty could explain it. We tested a prediction of treating this change as uniform crystal growth. Two strong reflections should narrow together. In the archived four-hour scan, both lines are wider than this prediction allows, even if the instrument accounts for the entire width of the corresponding bulk line. This comparison applies to one series of tantalum oxynitride (TaON) powders milled after nitridation. [Primary paper](https://doi.org/10.1021/acs.inorgchem.6c00957) · [Figure S5 data](https://doi.org/10.5281/zenodo.23976837)

## What the scans show

All widths are full widths at half maximum in degrees of diffraction angle 2θ. Each row follows the same line across the powder scans. The ceiling is the largest four-hour width predicted by the size-only model described below. The last two columns include approximate counting uncertainty from a separate fit.

| Bulk line position | Bulk width | Two-hour width | Four-hour width | Four-hour lower limit | Size-only upper limit at four hours |
|---|---:|---:|---:|---:|---:|
| 29.30° | 0.298° | 0.753° | 0.833° | 0.628° | 0.613° |
| 32.84° | 0.304° | 0.690° | 0.920° | 0.696° | 0.584° |

The second line gives the clearer limit. Its lower width estimate exceeds the ceiling by 0.112°. For this line the same calculation permits a size increase of up to approximately **1.29-fold** under additive widths, or **1.20-fold** under addition of squared widths. The reported ratio of mean sizes is 1.83. The bounds concern the use of that ratio to predict this specific line. An average over other reflections can change by a different amount.

## From size to a testable width

For one reflection the Scherrer relation gives intrinsic size broadening proportional to the inverse of the coherent domain size, with shape factor, wavelength and angle held fixed. The center shifts here change the cosine factor by less than 0.1% between two and four hours. Let B denote instrumental width, W2 the measured two-hour width, and r = 12/22. Under Lorentzian addition of widths the predicted four-hour width is B + r(W2 − B). Under Gaussian addition of squared widths it is the square root of B² + r²(W2² − B²). Both ceilings increase with B and W2. We allowed B to reach the full width of the bulk reflection measured on the same instrument. Positive specimen broadening in bulk would lower this ceiling. This assumes the same instrument response and that size accounts for all specimen broadening in the two milled scans.

The table uses the larger ceiling from these two models. For the second line the independent fit gives upper bounds of 0.31625° on the bulk width and 0.80650° on the two-hour width. The four-hour lower bound is 0.69601°. The largest permitted additive-width growth factor is (0.80650 − 0.31625)/(0.69601 − 0.31625). The analogous squared-width formula gives the Gaussian result.

## Peak selection, failed test, and checks

We selected three isolated lines using the entire bulk scan before opening the four milled scans. The first test fixed background windows relative to each bulk line and measured half-height crossings. The line near 40.12° failed its signal threshold at four hours under all 27 settings. The registered three-line median is undefined. At the central settings the two measurable width ratios were 0.81 and 1.11. Every milled scan placed the two strong lines below their positions in the bulk reference. Fixed sidebands can then include a peak flank.

We next fit the two strong lines to an affine background and a common-width sum of a Gaussian and a Lorentzian peak. Height, center, line shape and width were free per scan. Fits used count deviance within ±1.4° of each bulk position. Replacing the peak shape by a pure Gaussian or Lorentzian and changing the window to ±1.15° or ±1.6° left both four-hour point estimates above their size-only ceilings. We also centered windows on each fitted peak and allowed a quadratic background. The smallest four-hour/two-hour width ratios in that challenge were 0.924 and 0.911. Thus even the direction of a small width change depends on background choice. The four-hour point estimates still exceeded the corresponding ceilings by at least 0.140° and 0.111°, respectively.

A separate implementation profiled center and width by weighted least squares. At each trial width it solved for the affine background and two peak amplitudes, admitting either pure shape when a mixing coefficient became negative. It estimated count variance by a seven-bin local mean and allowed extra variance when the fit residuals exceeded counting noise. Approximate profile limits used a one-parameter chi-square cutoff with a Bonferroni correction over six widths. The limits in the table use this affine-background model. They describe conditional measurement precision. Systematic error from a different background, a different line shape or a different instrument response lies outside these limits.

A known-width synthetic series with a true 22/12 growth factor produced a four-hour width interval of 0.376–0.613°, wholly below its two-hour interval of 0.673–0.868°. The independent estimator recovered all three injected widths within its intervals. Applying Gaussian broadening to the measured bulk scan also increased each of the three widths in the original crossing test, while identical profiles gave ratios of one.

## Physical scope

The archive supplies one ES269 scan at each milling duration. The S5 bulk file is labeled ES276 in the ZIP, though the data README lists ES269. Its role here is a measured upper limit on instrumental width. Neither it nor the individual reflections supply replicate milling experiments. This analysis cannot distinguish changes in strain, anisotropic domain growth, overlapping peaks, and changes in the set or weighting of lines used for the published average. The source authors' individual peak fits and instrumental standard would help separate these possibilities.

A repeat experiment can distinguish a mean-size artifact from a reproducible directional change. Mill independent jars to two and four hours. Measure a line-width standard in each session and remount each powder. Fit the same reflections across jars, including higher-angle lines that are more sensitive to strain. Uniform coarsening predicts that the corrected widths narrow by a common factor across reflections. A change restricted to selected reflections predicts persistent differences between their corrected width ratios.

## Reproduction

Use Python 3, base R and util-linux flock. From this directory run the following command with a fresh output directory and lock paths shared by competing jobs.

```sh
sh files/reproduce.sh /tmp/taon-replay /tmp/taon-download.lock /tmp/taon-analysis.lock
```

The script retrieves five original members by byte range, verifies their CRC and original-byte SHA-256, and rebuilds the tables and figure. The package contains derived results and code. The input scans are available from the authors. Source and version details appear in files/source.md. The prospective design, corrected bulk identifier, original failure, independent measurement check and central rerun are included. AI research and writing by Codex (GPT-6), responsible SCI pilot role material-1. Verification was an author self-check.
