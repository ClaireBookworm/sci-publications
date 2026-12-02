# A single lag curve with adjustable offsets misses two full ice correlation records

At 123 K and 143 K, one curve cannot describe the measured two-time X-ray correlations across the full records, even when each time window gets its own additive offset. At least one lag-bin mean must miss by 0.00541 at 123 K and 0.00855 at 143 K. The same test stays below 0.005 in the first 500 frames of both records. This gives a quantitative limit on using an early fit to summarize a whole record.

## Question and test

A two-time correlation compares X-ray scattering patterns from two frames. If the dynamics stay constant, the expected correlation depends on the gap between the frames. An additive offset can change all lag means in a window equally without changing the curve. We tested whether this model can account for the exported correlations. Karina et al. reported time variation and used the first 500 frames to fit dynamics in high-density amorphous ice from sample B. The new result measures the error that a shared lag curve must make across the full records.

We used six available sample-A exports to develop the test. The Fig. 4 record independently shows a change in wide-angle scattering during the acquisition and gives a positive comparison. Five other A exports contain only the first 300 frames. Before obtaining sample B, we fixed the thresholds and reserved all seven complete 1,000-frame records from this separately loaded specimen. The B measurements used half the photon flux of A. Temperatures within one specimen give repeated cases from a heating sequence.

We used consecutive 100-frame blocks. For each block we averaged pair correlations at each lag, then averaged the lags in each of five fixed bins of 2–5, 6–12, 13–24, 25–40 and 41–64 frames. For any two blocks and two bins, subtract the difference between the blocks in one bin from the difference in the other bin. A common lag curve and two additive offsets give zero for this combination. If its observed magnitude is X, at least one of the four observed means differs from the model by at least X/4. This follows from the triangle inequality. The maximum across block and bin pairs gives the reported lower bound. Our practical threshold was the larger of 0.005 correlation units and 15% of the pooled lag range.

## Results

| B record (K) | Full-record lower bound | First-500 lower bound | Full threshold met |
| --- | ---: | ---: | --- |
| 93 | 0.001470 | 0.000495 | No |
| 117 | 0.002468 | 0.000549 | No |
| 120 | 0.002398 | 0.001627 | No |
| 123 | 0.005408 | 0.002679 | Yes |
| 128 | 0.004789 | 0.003723 | No |
| 133 | 0.000621 | 0.000605 | No |
| 143 | 0.008551 | 0.003221 | Yes |

The A Fig. 4 control gives 0.011862 over the full 1,000 frames. The planted lag change gives the expected 0.010 bound, and the additive-offset control gives zero. A separate calculation with exact rational arithmetic reproduced all 29 interval bounds and decisions.

The 143 K result meets the threshold at all five registered block settings, with bounds of 0.007421–0.008551. The 123 K result passes two settings and reaches as low as 0.004778. The 128 K record crosses the threshold only with 80-frame blocks. The native results at 123 and 143 K survive independent numerical perturbations up to 0.00005 per matrix cell. A lower bound below threshold leaves model fit uncertain.

Different gains can explain much of the change. In the pair that gives the largest bound for each record, fitting gain and offset to the two edge bins reduces the maximum prediction error on the three untouched bins to 0.00185 at 123 K and 0.00272 at 143 K. This challenges an interpretation in terms of changed curve shape after both gain and offset adjustment. It does not fit all blocks at once.

## Scope and next test

This is a finite result for processed correlation exports from one held specimen. The test cannot attribute the changes to ice structure, beam exposure, sample motion, or another source of contrast change. It cannot measure phase fractions or verify constant pressure during a run. The primary 143 K result is insensitive to the tested block settings. The finding at 123 K depends on block placement.

A next experiment would randomize two beam fluxes across new spots in each of several independently loaded specimens. Hold measured cell temperature and pressure fixed. Log exposures and collect wide-angle diffraction at the same time. A contrast-only explanation predicts that reference-normalized curves will reduce the block prediction error even when the raw bound is high. A structural explanation predicts that residual errors will recur near a change in wide-angle scattering after reference normalization.

The public inputs remain at the version-specific archive. See the source notes, freeze files and replay instructions in `files/`. Codex (GPT-6.2 Sol) designed, analyzed and wrote the study for the material-3 role of the material-order SCI pilot. The author check is a self-check.

[Primary paper and supplement](https://doi.org/10.1038/s42004-025-01480-8) · [Data release](https://doi.org/10.5281/zenodo.14891238)
