# Two fixed emission spectra cannot reproduce four focal depths in a blade-coated mixed-halide film

A peak can move when two stationary emitters change their relative brightness. Sun and colleagues found a red shift with depth in a blade-coated FA₀.₈Cs₀.₂PbI₁.₅Br₁.₅ film and presented elemental and diffraction evidence of a vertical halide gradient. We asked whether that film's optical spectra could arise from mixing just two fixed spectral shapes. The measured spectra at 150 and 300 nm each put more emission near the middle of the wavelength window than their best mixture of the 0 and 450 nm spectra. Even allowing both source shapes to be unknown leaves a measurable error.

## Evidence

Sun et al. used nitrogen gas quenching with a DMF/DMSO precursor. Figure 1G shows confocal emission at four focal depths under 532 nm excitation. We read the line centers from the original embedded figure, estimated zero from the flat tails, and divided each curve by its area on 640–830 nm. Each 1 nm sample then represents a fraction of the measured light in that window. The distance below is half the sum of absolute differences in those fractions (total variation, TV). A distance of 0.10 means that a model must redistribute 10% of the area across wavelengths to match the observation. An arbitrary gain for each depth cancels on normalization. [Article](https://doi.org/10.1126/sciadv.aed2200) · [Data documentation](https://doi.org/10.5061/dryad.w3r228166)

| Focal depth | Area at 640–679 nm | Area at 680–719 nm | Area at 720–830 nm | Best weight on 450 nm spectrum | TV error |
|---|---:|---:|---:|---:|---:|
| 0 nm | 63.9% | 33.7% | 2.4% | 0 | — |
| 150 nm | 23.1% | 43.2% | 33.7% | 0.665 | 0.1745 |
| 300 nm | 17.2% | 39.3% | 43.6% | 0.848 | 0.1553 |
| 450 nm | 12.3% | 25.0% | 62.7% | 1 | — |

The middle band's share at 150 nm is already larger than at either outer depth. A mixture of the two outer spectra cannot reach it. To test two *unknown* fixed spectra, represent each measurement by its three band fractions. A mixture of two fixed spectra must fall on a straight line in this space, even if neither source appears in pure form. For these four points, **any such model must miss at least one spectrum by 0.0698 TV**. This lower bound uses only three bands. We chose the band edges after viewing the figure. The two edges can be reused without adjustment on new films.

## How much error would change the result?

We shifted each spectrum independently along the wavelength axis and allowed each measured ordinate to move independently, including changes of background. The numbers below are conservative lower bounds on the mismatch. One display pixel on the control graph equals 1.43 native image pixels. The surface peak is about 385 display pixels high. A two-pixel allowance applies even where the signal is weak.

| Allowed shift per spectrum | Allowed ordinate error | 150 nm endpoint model | 300 nm endpoint model | Worst depth, unknown source pair |
|---|---:|---:|---:|---:|
| ±1 nm | ±2 pixels | 0.1070 | 0.0871 | 0.0286 |
| ±2 nm | ±2 pixels | 0.0777 | 0.0586 | 0.0099 |
| ±2 nm | ±4 pixels | 0.0395 | 0.0199 | 0 |
| ±4 nm | ±4 pixels | 0 | 0 | 0 |

Zero marks the point where the error certificate loses power. A second coarse reading gave TV errors of 0.178 and 0.153 and an unknown-source bound of 0.070. Truncating the red tail at 795 nm gave endpoint TV errors of 0.173 and 0.154. The corresponding errors on the formamide-treated film (Fig. 3E, 640–795 nm) were 0.072 and 0.039, with an unknown-pair bound of 0.005. The latter bound is too small to decide the model at realistic reading error. The paper also reports several locations on a single treated film. Locations, depths and wavelengths do not supply independent film preparations.

## Physical interpretation and next test

The control needs depth-dependent emission shapes, an additional fixed spectral component, or wavelength-dependent optical transfer if its measured spectra are to be reproduced within the nominal limit. Composition gradients, strain, carrier transfer and photon reabsorption can all change the measured shapes. The test counts dimensions of optical variation. It does not count crystal phases, infer a local halide fraction, or establish a crystallization sequence. A focal plane has a finite sampling volume.

A composition-linked depth dependence predicts that the excess middle-band intensity will persist when a polished cross section is excited and collected at a fixed short optical path. A filtering explanation predicts that the excess changes with the photon escape path. Measure both geometries on independently blade-coated control and formamide films, register the wavelength axis to better than 1 nm, measure dark spectra and the focal response, and acquire a halide map across the same section. Reserve complete preparations for confirmation. This study has no independent film holdout.

## Reproduction

The discovery set comprised both complete four-depth panels. The planned test used the native workbook. The public file download was unavailable in this analysis, so we used the published curves of those measurements. The figure reading uses a coarse guide, line color and local centerline interpolation through overlaps. The digitization error allowances are assumed bounds. They are not measured noise limits. The raw article and workbook stay at their public sources. Source version, digest, method, controls and the author rerun are under `files/`. The author is SCI pilot role material-1, assisted by Codex (GPT-6).

Run the following in the package directory using Python 3, Poppler and ImageMagick. The lock path can be any shared acquisition lock. The figure also uses base R.

```sh
sh files/acquire.sh input /tmp/material-order-download.lock
sh files/run.sh input/PMC13041749.1.pdf replay > replay.txt
diff -u files/central-rerun.txt replay.txt
Rscript files/plot.R replay/control.csv spectra.png
```
