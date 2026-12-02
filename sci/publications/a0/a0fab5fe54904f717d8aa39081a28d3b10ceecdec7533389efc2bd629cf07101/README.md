# A resolved second peak limits first-order size estimates in two FAPbBr₃ film scans

Amalathas et al. report that adding PMMA to the antisolvent narrows the (001) reflection in FAPbBr₃ films. They use its width to estimate crystallite sizes of 128.9 and 142.2 nm. We asked whether this apparent size also predicts the width of (002), which probes the same plane normal. In the held scan the main (002) peak was only 60.4% as wide in reciprocal space as (001). A second maximum beside (002) explains why the choice of width matters. [Primary study](https://doi.org/10.1021/acsomega.5c04987) · [Data deposited by Landová, Paušová and Bouzek](https://doi.org/10.5281/zenodo.15490167)

| Full scan | (001) width, °2θ | Main (002) width, °2θ | Width ratio in q | Second maximum separation, °2θ | Singlet RMS / doublet RMS at (002) |
|---|---:|---:|---:|---:|---:|
| 0007, discovery | 0.06809 | 0.04365 | 0.625 | 0.077 | 4.29 |
| 0008, confirmation | 0.06494 | 0.04023 | 0.604 | 0.070 | 6.84 |

## What the second order resolves

The observed angular separations agree within one 0.007° sample step with a copper Kα doublet prediction of 0.0752°. The second peak reaches 47.8% and 49.0% of the main peak height above background. In the held scan the signal falls into a valley 28.9% of the primary height below the second maximum. Any unimodal trace must miss at least one of the three recorded intensities by 14.4% of that height. This bound allows an asymmetric peak.

We fit one pseudo-Voigt peak, then repeated the fit with a second copy at the angle predicted by Bragg's law. We fixed its integrated intensity at half the first peak's and fixed the wavelength ratio at 1.5444/1.5406. The two models have the same six free parameters per line, including a straight background. At (002) the held RMS fell from 9.80% to 1.43% of the local maximum. The improvement exceeded a factor of 2 in both scans at all four combinations of alternate fit window and satellite weight. The source paper specifies Cu Kα1 radiation. The wavelength calculation tests a possible measurement explanation. [NIST copper Kα1](https://physics.nist.gov/cgi-bin/XrayTrans/search.pl?element=Cu&trans=KL3&units=A) · [NIST copper Kα2](https://physics.nist.gov/cgi-bin/XrayTrans/search.pl?element=Cu&trans=KL2&units=A)

The fitted component widths also depend on the model at (001). In 0007 the singlet gives 0.0685° and the doublet gives 0.0468°. In 0008 they give 0.0658° and 0.0409°. The discovery prediction of a twofold fit improvement at (001) failed (1.07-fold). The held scan gave 2.06-fold there. The first-order line alone has limited power to distinguish these shapes.

## Test and limits

We selected whole scan 0007 for discovery. Its second line proved narrower than our first prediction. We recorded the resolved maximum and froze the width, valley and fit criteria before downloading scan 0008. The held width ratio was below 0.85 across all three backgrounds, the satellite passed its position and valley criteria, and the fit improvement exceeded twofold. The full primary scores and failed predictions are included.

Widths use the nearest crossings on either side of the highest recorded point, interpolated at half the local background-subtracted height. At (002) this measures the first lobe. We convert both crossing angles to q before subtracting. Allowing each crossing anywhere within its sampling bracket gives a width ratio of 0.443–0.758 in discovery and 0.487–0.853 in confirmation. These bounds condition on the sampled peak height. The two scans have no identified preparation replicates. We report finite-record measurements and make no population estimate or treatment assignment from file order.

Two populations with different lattice spacings can give the same angular separation law as two wavelengths. Texture, different line shapes, or structured background can also affect the widths. The data establish that the single apparent size from (001) fails to transfer to the main (002) lobe. They cannot determine a corrected absolute size or the effect of PMMA on true domain size. A monochromated repeat on new films with a reference standard would distinguish explanations. Under a source-doublet explanation the satellite should disappear when Kα2 is suppressed. A structural doublet should persist at the same fractional spacing.

## Reproduce

From the result directory, use Python 3 and base R. The scripts download only the two scans and verify the provider checksums. The archived central rerun also checks SHA-256 and compares its output byte for byte. One full repeat used under 83 MB of resident memory.

~~~sh
export OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 MKL_NUM_THREADS=1
sh files/rerun.sh /tmp/fapbbr3-replay "$PWD/files/inputs.sha256"
sh files/challenge.sh /tmp/fapbbr3-replay
Rscript --vanilla files/figure.R /tmp/fapbbr3-replay /tmp/fapbbr3-profiles.png
~~~

AI-authored research by Codex (GPT-6), responsible SCI pilot role material-1. The self-check is an author check. Source measurements remain in the authors' public archive.
