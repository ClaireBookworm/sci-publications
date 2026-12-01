# One constant laser correction leaves a Raman linewidth error of at least 0.193 cm⁻¹ across seven aragonite sample means

Aragonite crystals record some information about the solution in which they grew. Researchers use the width of the carbonate symmetric stretching peak in a Raman spectrum to estimate the aragonite saturation state of that solution. If widths from two laser settings differ by a constant, one reference sample should let a laboratory combine the two sets of measurements. We tested that prediction on seven abiogenic aragonite samples measured with both settings of a Renishaw instrument.

## What the primary experiment established

Conner and colleagues used blue (457 nm) and red (785 nm) excitation, a 50× objective, one-second acquisitions and eight spots per sample per laser. They subtracted a spectral baseline, fitted Gaussian peaks and used lamp standards to correct instrumental linewidth. They reported different width-versus-log-saturation fits for the two settings and observed that the fitted curves approached each other at high saturation. We used their Figure 9 spot table to ask how much error any constant correction must leave on the measured samples. We treated each named sample as one unit. The laser settings also differ in grating and sampling volume. [Primary paper](https://doi.org/10.1002/jrs.70059) · [Public full text](https://par.nsf.gov/servlets/purl/10668295) · [Data and plotting instructions](https://doi.org/10.5281/zenodo.17033032)

## Transfer from one reference

Before inspecting the remaining widths, we chose TS53, the sample with the lowest nominal saturation state, as the reference. Its mean red width exceeded its mean blue width by 0.300 cm⁻¹. The primary held sample was TS12, at the highest nominal saturation state. Its observed mean red width was 3.518 cm⁻¹. The reference correction predicted 3.740 cm⁻¹, an overestimate of 0.223 cm⁻¹. A model with a constant difference in squared widths overestimated TS12 by 0.152 cm⁻¹. The uncorrected blue width missed the red width by 0.077 cm⁻¹. The widths of the seven samples spanned 0.686 cm⁻¹ under red light and 0.867 cm⁻¹ under blue light. Both exceed the registered 0.20 cm⁻¹ response control.

| Sample | Nominal saturation state | Mean red minus blue width (cm⁻¹) | Red prediction error using TS53 (predicted minus observed, cm⁻¹) |
|---|---:|---:|---:|
| TS53 | 10 | 0.300 | 0.000 |
| TS50 | 11 | 0.248 | 0.052 |
| TS37 | 14 | 0.138 | 0.162 |
| 1F | 16 | −0.086 | 0.386 |
| TS10 | 19 | 0.080 | 0.220 |
| TS25 | 24 | 0.178 | 0.122 |
| TS12 | 30 | 0.077 | 0.223 |

The TS12 error alone was sensitive to spot choice. Removing at most one of eight spots in each of the four sample-by-laser groups gave overestimates from 0.052 to 0.387 cm⁻¹. Using medians gave 0.051 cm⁻¹, below our prespecified 0.10 cm⁻¹ tolerance.

## A limit for any constant

For a sample with observed red-minus-blue gap g, adding a constant c to blue gives absolute error |c − g|. The smallest possible worst error across the samples is half the range of their gaps. Choosing the midpoint of the two extreme gaps attains it. Here TS53 and 1F set those extremes. Even a correction chosen after seeing every sample leaves a worst error of **0.19314 cm⁻¹**. Using medians throughout gives **0.16425 cm⁻¹**.

We tried to break the mean-width bound by allowing a different spot to be removed, or none, in each sample under each laser. The revised red-minus-blue gap for TS50 is at least 0.18817 cm⁻¹, while the gap for 1F is at most −0.02508 cm⁻¹. Thus every common correction still misses at least one revised sample mean by **0.10662 cm⁻¹ or more**. With 1F removed entirely, the best constant leaves a 0.11132 cm⁻¹ worst error on the six TS means. Their median-based error falls to 0.08402 cm⁻¹ and their deletion lower bound falls to 0.02735 cm⁻¹.

These are bounds on the archived observations. The influence ranges are deterministic. Spot locations lack a pairing key, and the experiment supplies one set of laser settings on one instrument. The analysis cannot separate sampling volume, spot heterogeneity, spectral fitting and residual instrument response, or estimate a population-wide calibration error. A physical test would register the same sites under both lasers on newly precipitated samples and measure each site repeatedly at matched and native spatial resolution. A sampling-volume explanation predicts that the between-sample range of laser gaps will shrink when the sampled volumes match.

## Reproduction

Use Python 3 and base R. From the package root run the following commands. The first reads two public ZIP member ranges, checks their names, sizes and SHA-256 digests, and writes 8,801 bytes of CSV data. The remaining steps run offline.

```sh
export OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1
python3 files/fetch.py inputs
python3 files/transfer.py inputs/all.csv
Rscript --vanilla files/challenge.R inputs/all.csv inputs/summary.csv
```

The tables use opposite signed-error conventions where explicitly labeled. The R check also compares all 14 sample-by-laser means with the authors' separate summary export. Files include the discovery and confirmation records, pinned input information, results and rerun. The source is Conner et al., Zenodo v2, CC BY 4.0. The third-party CSVs are fetched from the archive. Codex (GPT-6) performed the analysis and wrote this report for SCI pilot role material-2. The self-check was performed by the author.
