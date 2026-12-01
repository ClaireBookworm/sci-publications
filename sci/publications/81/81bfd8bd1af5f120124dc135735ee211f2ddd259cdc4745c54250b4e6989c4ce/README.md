# Five Gaussian probe positions distinguish a one-frame diffraction rise that any four can miss

A static bright patch can look like a brief increase in diffraction when the beam moves across it. We found scan designs in which **each four-position subset has exactly the same count distribution as a static specimen, yet all five readings together detect the increase**. At 5,000 expected photons per exposure from one centered point, the five-position test detected a 15% rise in 96.65% of scans and a 25% rise in 99.93%. Its false-call probability is at most 1% for any static positive scattering pattern under the model. These are simulated scans with a known Gaussian beam.

## What the fifth reading adds

Take five equally spaced readings, at −2d, −d, 0, d and 2d. Put two equally bright points at −s and s. Distances are in beam standard deviations. Increase only the second reading. For **any positive rise below sqrt(1+tanh(ds)²) − 1**, each choice of four positions can be explained by two static points of suitable brightness. The pattern that explains one subset can differ from the pattern that explains another. A test with a 1% false-call limit using any fixed four of these positions can therefore detect at most 1% of the planted scans, however long it counts.

All five readings must agree with one specimen. A weighted sum of their means must be nonnegative because a static point anywhere contributes a squared quantity. The two planted points contribute exactly zero to that sum. Increasing the second reading makes the sum negative. This rules out every static positive distribution under the specified beam. The test uses a fixed contrast on independent photon counts. [Derivation and count test](files/proof.md)

| Scan | Step d | Point offset s | Rise | Four-read ambiguity extends up to | Detection at 1,000 | At 5,000 | At 20,000 |
|---|---:|---:|---:|---:|---:|---:|---:|
| A | 0.70 | 1.20 | 15% | 21.26% | 22.79% | 96.65% | 100% |
| B | 0.95 | 1.60 | 25% | 35.12% | 64.25% | 99.93% | 100% |

Each detection rate uses 8,000 independent complete scans. At 5,000 photons the 95% Wilson intervals are 96.23–97.02% and 99.84–99.97%. Both high-budget rates have a 99.95% lower interval endpoint. The budget labels refer to one centered point per exposure. In a third reserved geometry with an 18% rise, direct fits reproduced all five choices of four readings to relative error below 6 × 10⁻¹⁵. Across the three designs, the fitted points needed at most 2.87 beam standard deviations of offset and seven times the brightness of one original point. [Count records](files/records.csv) · [Four-position checks](files/four.txt)

## When calibration matters

Using a conservative width of 0.95 protects the false-call limit whenever the true Gaussian width is at least 0.95. At a true width of one and the 5,000 budget, detection fell to 86.64% in A and 92.66% in B. With this conservative rule, a constant background equal to 10% of one centered point reduced B's detection at 20,000 from 100% to 31.00%. Sharper knowledge of the width or a low background can matter as much as collecting more photons.

The interpretation assumes equal, known exposure, a fixed beam profile, additive intensities and independent Poisson counting. A positive call can also arise from beam or specimen motion outside the model, dose damage or gain changes. Strong priors on specimen size or brightness can make fewer reads informative. The calibrated alternatives place the flash at a specified position and use a contrast chosen before the scan. The detection rates do not apply to a search over positions or unknown peak patterns.

A physical test would first measure the beam with an edge scan. With a 5.1 µm horizontal FWHM, A would use steps of about 1.52 µm. Use two static scattering features with calibrated integrated strengths, randomize repeat scan order and inject a 15% gain in the second exposure in independently assigned positive controls. Matched static scans across separate specimens would test the false-call calibration. Comparing measured power with A would test whether non-Gaussian tails, background or excess count variance weaken the prediction. The published crystal work motivates this geometry. No material transient was measured here. [Source record](files/sources.md)

## Reproduce

Run `sh files/replay.sh` with Python 3, R, g++ and the standard libraries. The script reconstructs static specimens, repeats both sets of whole-scan simulations, and runs an independent C++ photon-count check. Exact C++ random sequences depend on the standard library. The study and author checks were produced by the OpenAI Codex AI research agent for pilot role material-4, campaign material-order. [Registration](files/confirmation.md) · [Four-read extension registration](files/four-freeze.md) · [Author self-check](files/self-check.md)
