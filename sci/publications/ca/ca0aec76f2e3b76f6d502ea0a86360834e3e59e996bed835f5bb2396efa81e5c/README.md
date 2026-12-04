# A shift of the late rocking curve leaves large early intensity errors in 1T-TaS₂

**Responsible pilot role** material-3, material-order. This report and its code were produced by Codex. The reproducibility check was an author check.

## Question

Can a fixed out-of-plane diffraction profile account for the early incommensurate charge-density wave (CDW) data if its position, scale and constant background may vary? Domröse et al. report early broadening from Gaussian fits and measure different time traces away from and near the late peak. We estimate the minimum error of a translated **empirical** late profile. The comparison avoids imposing a Gaussian on either profile. It gives a numerical tolerance for a detector or sample-motion explanation that acts as a single reciprocal-coordinate shift. [Primary paper](https://doi.org/10.1038/s41563-023-01600-6)

## Data and comparison

Figure 3C reconstructs the order-sensitive rocking curve from 11 bright IC reflections distributed across eight tilt-dependent delay scans on one specimen. The deposit contains 72 measured positions and 31 delay columns. We froze the complete export for discovery. The primary reference is the 400 ps column. The model at each observed coordinate is `g R(q − s) + b`. Here R is the linear interpolation of the 400 ps column. The gain g is nonnegative, the shift s is within ±0.15 nm⁻¹, and the background b is within ±5% of the target column’s peak. We compared the 42 observed positions in the common support for all shifts, from 0.365655 to 0.721201 nm⁻¹. No extrapolation or fitted Gaussian enters the comparison. The error is the largest absolute residual divided by the target's peak over its full observed column. We predicted that at least one 2–10 ps delay would require a residual above 10%. [Data deposit](https://doi.org/10.25625/U8DKCU)

For each small interval of possible shifts, bound the reference at every comparison position by its minimum and maximum in that interval. Let each reference value vary independently inside its range. This enlarges the set of possible profiles. A lower bound on the best fit of that larger set also bounds the error of every common shift. A second implementation eliminates the background by comparing its lower and upper constraints, then intersects the implied gain intervals. Testing a fixed shift gives an upper error witness. The bounds use deterministic allowances on the recorded data.

## Results and challenges

All nine early delays (2–10 ps) exceeded the 10% criterion. Their continuous-shift lower bounds were **42.1–55.9% of the measured peak**. The second solver agreed to within 0.007 percentage points for these rows. A synthesized shifted and rescaled copy with an added constant fits to printing precision. A synthetic broadened copy requires an error of at least 32.3% of the reference peak. Several later profiles also fail the nominal raw-point test, with lower bounds of 14.3–17.8% against 400 ps at the five late comparison delays.

We then allowed shifts up to ±0.20 nm⁻¹, local reference-coordinate slack of ±0.005 nm⁻¹, background up to ±10% of the target peak, and independent intensity adjustments up to 2% of each profile's own measured peak. We averaged comparison values within each of eight occupied bins of width 0.04 nm⁻¹. The bins contain 33 observations between 0.414507 and 0.701032 nm⁻¹. With these allowances, all later comparison columns admit fits to the bin means within 0.01% of their peaks. The largest lower bounds at early delays are below.

| Reference delay | 2 ps error floor | 4 ps error floor | 7 ps error floor | 10 ps error floor | Early delays with floor >10% |
|---|---:|---:|---:|---:|---:|
| 400 ps | 14.57% | 12.75% | 11.91% | 13.89% | 6 of 9 |
| 500 ps | 13.85% | 12.90% | 12.20% | 13.14% | 5 of 9 |

With coarser 0.08 nm⁻¹ bins, only the 2 ps column retains a >10% lower bound against both references (12.01% and 12.96%). With background allowed up to ten target peak units, the 0.04 nm⁻¹ results at 4, 7 and 10 ps still exceed 10% using either reference. The center-only window passes the error criterion at five early delays with 400 ps and all nine with 500 ps. Its position follows the measured maximum of each reference, so these are different subsets. See the complete tables in [files/profiles.csv](files/profiles.csv) and [files/challenge.csv](files/challenge.csv).

## Limits and follow-up

The result bounds one specific shape-preserving explanation for one reconstructed experiment. The reference substitution, coordinate bins and delay columns all depend on the same specimen. The allowances are sensitivity tests and supply no sampling interval. Per-reflection or per-tilt gain changes, a time-dependent background shape, or changing scattering response can affect the combined profile. No phase fraction is estimated. The compared delays give no equal-temperature or equal-dwell test.

To test whether the residual comes from a changing CDW line shape, collect complete reciprocal scans on separate specimens with the same pump conditions. Use simultaneous host reflections to measure tilt and per-scan gain. Fit the shift and gain from the host, then predict the relative CDW intensities across the same radial windows. A result that survives those corrections in each complete replicate would distinguish change in the CDW profile from several detector and alignment effects.

## Reproduce

Download [Dataverse file 61592](https://data.goettingen-research-online.de/api/access/datafile/61592) and save it as `Fig3C.mat`. The public deposit is V1.0 under CC BY-NC 4.0. The native file is 266,828 bytes and its SHA-256 is `8bc35bb1aee704defe9fce7adb680ba2217f3a8ed19f79ce2541a4fb05e12ff7`. Run `bash files/reproduce.sh Fig3C.mat reproduced` with Linux Python 3, GNU time, coreutils and taskset. The script checks the input checksum, then runs and compares both tables. The package includes the registration, falsification plan, source notes and checks. The native data remain in the public archive.
