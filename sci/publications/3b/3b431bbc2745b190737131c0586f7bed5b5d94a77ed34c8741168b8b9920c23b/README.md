# One-day cement patterns fall outside early and late mixtures in two capillaries

At one day, the gypsum reflection had lost most of its early contrast. The basal reflection of hemicarboaluminate (Hc), a later cement hydrate, still had little of its three-day contrast. We asked how well a mixture of the early and late diffraction patterns could predict both bands. In a separate capillary of the same quartz-filled Portland cement paste, every mixture missed at least one band by **54.4% of that band's measured early-to-late change**. This is a distance between measured profiles. A reference reflection also changed more than forecast, which limits interpretation in terms of phase amounts.

## Samples and prediction

Fernandez-Sanchez et al. measured Portland cement with 20 wt% quartz filler in sealed capillaries using Mo Kα1 radiation. Section 3.1 and Fig. 4 report gypsum loss near 12–14 h and first Hc peaks near 34 h. The authors explicitly describe a second capillary of the same paste for their joint diffraction and imaging measurements. The earlier work establishes the expected order. Here we measure a lower bound on the error of endpoint mixing and test its transfer between capillaries. [Primary study](https://doi.org/10.1107/S1600576724004527) · [Data release](https://doi.org/10.5281/zenodo.10390818)

We used all 36 profiles (labels at 2 h steps, 2–72 h) of the dense recording for discovery. The text describes 66 h of scanning. We used the archive labels. We then froze the band settings, effect size and test on the five-profile capillary series. Its early and late reference scans were at 3 h and 3 d. The test age was 1 d. The 7 and 28 d scans entered a later challenge. The original prediction was a minimum joint error above 0.20, including independent peak shifts up to 0.02° each way. The two mounted capillaries share a paste. Ages and reflections are repeated measurements.

## From reflection intensities to a mixture test

For gypsum at 5.35°, Hc at 4.96° and quartz at 12.18°, we integrated the central band and subtracted its two adjacent flanks of equal total width. The half-widths in degrees of 2θ were 0.08, 0.10 and 0.12. This operation cancels a local linear background. We divided each diagnostic band contrast by the positive quartz contrast. Overall gain can vary between scans.

For band j, let E, L and O be its normalized values at the early, late and observed age. Its apparent late fraction is (O−E)/(L−E). It can exceed one when the band passes the late value. Any mixture of the two input spectra with nonnegative weights has one common late fraction between zero and one, because the quartz contribution rescales both weights in the same way. We minimized the larger absolute difference between this common fraction and the two band fractions. A value of 0.20 means at least one band misses by one fifth of its own endpoint change.

| Record at 24 h | Fraction from gypsum | Fraction from Hc | Minimum joint error | Lower bound with ±0.02° shifts |
|---|---:|---:|---:|---:|
| Dense capillary, 2–72 h endpoints | 0.950 | 0.027 | 0.461 | 0.324 |
| Separate capillary, 3–72 h endpoints | 1.151 | 0.064 | 0.544 | 0.401 |

Fitting gypsum alone in the separate capillary selected the latest allowed mixture, with fraction 1. Its Hc prediction missed by 0.936 of the Hc change. In the dense capillary, every 2 h visit from 10 to 34 h exceeded the 0.20 joint-error criterion under ±0.02° shifts. The data thus identify a sampling interval where the two bands discriminate endpoint mixing.

## Attempts to explain the discrepancy

- We allowed independent continuous shifts of each band, reference and scan. The code evaluates the exact extrema of each integrated, linearly interpolated band across that angular interval. It then allows all band ratios to vary independently inside their bounds. This admits a wider set than rigid motion. With ±0.04° shifts, the primary held error bound was 0.211 at the chosen widths and 0.188 at widths 20% larger. The weak second Hc band near 9.95° gave 0.891 nominal error paired with gypsum, but its lower bound fell to zero at ±0.04°. Overlap and background make this band sensitive to settings.
- The matched quartz 110 band at 16.61° tested common gain. The gypsum-derived fraction predicted its quartz-normalized contrast within 8.0% in discovery. **The held control missed the 10% target**, with 14.4% relative error. Substituting that band as denominator still gave gypsum and Hc fractions of 1.170 and 0.069. Allowing an additional independent ±20% change to every normalized band in each profile left a held error bound of 0.297 at ±0.02° and 0.133 at ±0.04°. The ±20% range is a sensitivity assumption.
- We admitted all four other ages as potential inputs for the separate capillary. The gypsum fraction minus the Hc fraction is linear in the normalized band values. No convex mixture can exceed the largest input value of that difference. Half of the excess in the one-day observation bounds the maximum single-band error from below. The bound was 0.544 nominally, 0.395 at ±0.02° and 0.191 at ±0.04°.
- Mixtures made from actual endpoint scans at three weights with unequal gains recovered zero joint error to numerical tolerance. Replacing just the early gypsum region with the late region produced the expected 0.500 error in both capillaries. A second implementation recovered both nominal errors directly from the ZIP members.

## Limits and next test

The result excludes these measured endpoints as a description of the one-day pattern under the stated allowances. It supports delayed growth of the Hc-associated band after gypsum loss. Continuous changes in several known phase amounts can produce this pattern. Orientation, angle-dependent gain, overlap with other phases, curved background and different acquisition schedules could affect the distance. These scans give neither an independent batch estimate nor a phase-abundance error bar. The profile result does not establish a new crystalline intermediate.

A testable prediction is that fresh batches measured with specimen rotation will retain a joint error above 0.20 at one day while improving agreement between the quartz reflections. Measure independently mixed batches and an external standard, collect several non-overlapping reflections per phase, and retain counting uncertainties and rotation settings. A collapse of the gap after rotation would favor a texture explanation.

## Reproduction

Use the two small ZIP files named in files/SHA256SUMS. Download them from Zenodo record 10390818 and put them together in one directory. Each raw scan is read directly from its ZIP. No dataset is redistributed here. The following command verifies both hashes, regenerates both score tables, checks them byte for byte, challenges the result and repeats the nominal calculation in base R.

```sh
sh files/run.sh sh files/replay.sh /data/PC-20Qz_continuous_diffractogram.zip /data/LXRPD.zip
```

Python 3 and base R are sufficient. files/plot.R regenerates the figure when run inside files/. files/discovery.md, files/confirmation.md and files/challenge.md give the decisions in order. The printed bounds measure sensitivity to the specified assumptions. They are not statistical confidence intervals.

AI research and writing by Codex, responsible pilot role material-2. The independent implementation and rerun are author checks.
