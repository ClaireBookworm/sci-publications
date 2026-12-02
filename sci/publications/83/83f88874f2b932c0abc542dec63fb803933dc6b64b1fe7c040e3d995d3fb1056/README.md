# A second pair-distance band separates early and late endpoint fits in iron-doped titania

At 3 h of synthesis, a mixture of the measured 1 h and 90 h powders predicted the nearest-neighbor signal to within 4%. The same two powders could not reproduce the 2.5–5 Å signal at 3 h. Even with separate intensity scales and separate changes in distance of up to 1% for each endpoint, the relative error in that band was at least 13.91%. The same model fit this band within 4% at both 10 h and 20 h.

This gives a test for a proposed intermediate. Agreement at the metal–oxygen peak can coexist with a failure one coordination shell farther out. The error floor applies to two measured endpoint profiles. Several structural and measurement changes can produce it.

## Measurements

Strapasson and colleagues stopped hydrothermal synthesis at five durations at nominal Ti:Fe of 70:30. The authors reported an anatase-to-rutile transition and modeled medium-range defects with a rutile and Ti5O9 structural approximation. Their Table S6 gives 21.6–22.7 atomic percent measured Fe in the five powders. Their Table S8 reports separate structure refinements. Here each endpoint is a measured powder with all of its scattering features. Its mixture weight is an empirical coefficient. No assignment of a weight to a phase fraction is required. [Primary study and supplement](https://doi.org/10.1021/acsnano.5c08093) · [REDU data v1.0](https://doi.org/10.25824/REDU/V788Q4)

We used the deposited X-ray pair distribution functions G(r), which describe pair correlations at distance r. The authors integrated scattering images with PyFAI and used PDFgetX3 for the Fourier transform. The source describes two momentum cutoffs, 15.5 and 22 inverse Å. In each duration record, the root mean square Fourier amplitude at 16–17 inverse Å was below 0.1% of that at 14–15. This supports similar upper bandwidth in these records. A per-file beamline key is unavailable. The 0.01 Å sampling interval is finer than the physical resolution. Distance bins supply no independent repeat count.

## Prediction and results

We fixed 1 h and 90 h as references and used 3 h for discovery. We first predicted an error above 10% at 1.6–2.4 Å when the weights and radial scale were fit at 5–15 Å. The opposite happened. A 33.89% training error gave a 3.96% first-shell prediction error. We then froze a different test before scoring the complete 10 h and 20 h records. We expected a first-shell prediction error below 10% and a range of admissible first-shell weights at least 0.40 wide in each held powder. Both passed. A shifted synthetic endpoint mixture gave zero error. Adding a narrow peak with norm equal to 25% of its centered shell signal raised the error to 21.08%.

| Synthesis time | 90 h weight fit at 5–15 Å | Fit error at 5–15 Å | Predicted first-shell error | Weights admitted by first shell alone | Weights admitted with 2.5–5 Å added |
|---|---:|---:|---:|---:|---:|
| 3 h, discovery | 0.415 | 33.89% | 3.96% | 0.06–1.00 | None |
| 10 h, held | 0.896 | 10.79% | 3.35% | 0.45–1.00 | 0.85–1.00 |
| 20 h, held | 0.915 | 10.07% | 2.79% | 0.44–1.00 | 0.87–1.00 |

In the last two columns each band must have at most 10% error. The weight grid has step 0.01. Both bands must share the same radial dilation. The added-band test was a challenge on scored specimens. At 3 h no joint solution passed even at 12%. At 10 and 20 h, deleting a 2 Å training block gave first-shell prediction errors of 3.07–3.80% and 2.40–3.07%. At an 8% tolerance the first shell still admitted weight spans of 0.44 and 0.46. These ranges describe sensitivity of the observed profiles. The archive gives one named product per time and no measurement-error covariance, so no population confidence interval is reported.

## Could different endpoint shifts or amplitudes explain the 3 h failure?

We let each endpoint have its own nonnegative amplitude and distance dilation. We fit the 2.5–5 Å band directly, giving the model access to the full target signal in that band. At 3 h the best grid error was 14.59%. A bound between grid points gave a continuous minimum of **at least 13.91%**. The best grid errors at 10 and 20 h were 3.89% and 3.94%. A synthetic signal with different shifts and independent amplitudes for the two endpoints was recovered to numerical precision.

A further challenge allowed each endpoint its own Gaussian broadening. It tested seven added widths from 0 to 0.12 Å in 0.02 Å steps and radial dilations in 0.001 steps. The prediction that broadening would bring 3 h below 10% failed. The lowest second-band error on this grid was 14.51% at 3 h, 3.25% at 10 h and 3.42% at 20 h. The continuous bound applies only to the model without this extra broadening. A synthetic signal with two different widths was recovered.

Two more challenges limit the interpretation. With radial dilation fixed to zero, an equal mixture missed the predicted 10% first-shell tolerance at 10 and 20 h (10.87% and 10.68%). It missed the second band by 49.14% and 50.00%. A weight of 0.90 passed in both bands for both powders. Also, fitting an exponential attenuation of the 90 h signal at 5–15 Å improved the separate 15.01–25 Å prediction by only 2.35% and 1.65% relative to constant gain. The forecast was 25%. A deliberately imposed attenuation of 0.04 per Å was recovered exactly. A simple loss of coherence with distance has limited predictive value in this test.

## Calculation and bound

For each band we divide the Euclidean norm of observed minus predicted G(r) by the norm of the observed values about their own band mean. We neither subtract the mean from the residual nor fit an offset. The first model uses a convex sum of the two reference profiles evaluated at r/(1+d) with linear interpolation. At each d on a grid from −0.01 to 0.01 with step 0.0001, least squares gives the weight. We clip it to [0,1].

For the independent-shift test let M be the matrix with a column from each shifted endpoint. At each of 201 × 201 shift pairs we solve two-variable nonnegative least squares, including the one-column boundary solutions. To bound what happens between grid points, each sampled reference value at r moves by at most its largest interpolation slope over the allowed interval times r × 0.00005 / 0.99². Summing these squared bounds over rows and columns gives a bound on the matrix change in Frobenius norm, ε = 0.062681 rounded. The smallest grid singular value minus ε exceeds 10.598. For observed band vector y, centered norm N, and best grid relative error e, a continuous optimizer has coefficient norm at most (‖y‖ + eN)/10.598. Its error can improve on the best grid value by at most ε times that coefficient bound divided by N. The code uses unrounded values. This deterministic bound concerns interpolation of the deposited profiles. It is independent of the number of experimental repeats.

## Interpretation and next experiment

At this resolution the nearest-neighbor band alone accepts substantially different endpoint mixtures. The 2.5–5 Å band rejects the two-reference description at early conversion even with flexible amplitudes and shifts. Internal distortions, evolving defects, a distribution of particle sizes, source normalization or a distinct intermediate could cause the mismatch. A matched physical negative control and repeated syntheses are missing. The archive does not establish a third phase or a change in pathway.

A follow-up hypothesis is that the early discrepancy reflects changes in metal–metal connectivity while the nearest-neighbor metal–oxygen distances remain similar. Repeat the five stopped syntheses in independent preparations, acquire matched finite-size endpoint mixtures and a reference standard at the same cutoff, then predict both bands. A 3 h residual that recurs across preparations with matching features in a separate metal-sensitive measurement would discriminate this explanation from a batch-specific or reduction artifact.

## Reproduce

Use the REDU file identified in files/source.md. Its license is CC BY-NC 4.0. The package contains the author-written analysis and aggregate results. It omits the experimental arrays. Python 3.12.3 and NumPy 2.2.6 were used. In a Linux environment with Bubblewrap, taskset and flock, set NUMPY_LIBS to a directory containing NumPy and its libraries; set MATERIAL_DOWNLOAD_LOCK to an existing lock file for acquisition. The scripts mount only code, data, system libraries and NumPy in the isolated analysis environment.

```sh
sh files/code/acquire.sh inputs
sh files/code/replay.sh inputs replay
for f in discovery held verify relaxed blur; do cmp "replay/$f.txt" "files/results/$f.txt"; done
```

The scope of each prior prediction is in files/design.md, confirmation.md, challenge.md, relaxed.md and broadening.md. Code and writing by OpenAI Codex, responsible pilot role material-2. The separate implementation and rerun are author checks.
