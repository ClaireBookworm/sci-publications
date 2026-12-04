# A clock fitted to perovskite growth predicted lead iodide peak loss 28 seconds late in a treated film

In two sequentially coated films, the lead iodide (PbI₂) reflection lost half its initial intensity in the same 78–80 s interval, near the addition of organic salt. The perovskite reflection reached one quarter and three quarters of its rise much later in the film grown on chlorobenzene-treated lead iodide. A time shift and scale that match those two product events predict precursor loss at 107.26 s. The measured crossing was 79.52 s.

| Diffraction event | Reference film, s | Treated film, s |
|---|---:|---:|
| PbI₂ halfway through its intensity loss | 78.98 | 79.52 |
| Perovskite at 25% of its rise | 81.19 | 111.08 |
| Perovskite at 75% of its rise | 93.42 | 132.21 |

## Test

Wang et al. measured X-ray diffraction during the second step of perovskite deposition. They describe a difference in growth and orientation between an untreated precursor and a precursor with vertical PbI₂ nanowires. We used their complete Fig. 3a reference series for discovery. We specified the numerical test before extracting crossing times from the treated series. The published heatmap and qualitative account of both conditions had been seen. The source gives one time series per condition. [Primary paper and source data](https://doi.org/10.1038/s41467-026-79173-6)

For each film, we subtracted local background from two bands centered at 8.95 and 10.00 nm⁻¹. We measured progress from the median intensity at 60–76 s to the median at 166–180 s. These fractions describe diffraction intensities. Each exposure is part of a single run. Linear interpolation gives the tabulated times. The product clock uses the ratio of the two films' 25–75% durations as its scale and aligns the 25% times. It extrapolates backward by 2.21 s on the reference trace to predict the precursor event. Simply retaining the reference event's time gives an error of −0.54 s.

## How much can the clock move?

Allowing every crossing to occur anywhere in its two-second sample interval gives a prediction 20.4–34.0 s late. These are bounds on sampling time under the chosen crossing rule. They do not include intensity or specimen uncertainty. Even if the scale and shift are free to miss all three events, the best common clock needs at least 7.29 s of additional treated-time tolerance at one event. To compute this limit, expand each treated-time bracket by the same amount until one positive-slope line intersects all three reference/treated time rectangles.

Moving the band centers by ±0.08 nm⁻¹ gave errors of 27.38 and 28.60 s. Widening the integration half width to 0.40 nm⁻¹ gave 25.83 s. Using 20/70% or 30/80% product events gave 24.95 and 29.65 s. The most stringent challenge used 10/90% instead. Its error fell to 8.76 s, with a sampling range of 0.46–14.00 s. The size and resolution of the mismatch depend on which part of product growth defines the clock.

## Interpretation and next test

The process schedule predicts the measured precursor loss better than the middle part of the product rise does in this pair. The observation favors separate timing of the two diffraction events. Texture can increase product intensity, and dissolution or loss of orientation can suppress a precursor line. The data do not identify a chemical conversion fraction or a unique pathway. Each condition has one reported acquisition, and the intervention changes precursor preparation. The original fixed-composition preheat question remains open.

An independent test would vary the salt-addition time while keeping the heating program fixed, with separate films for each repeat. The schedule explanation predicts that the precursor midpoint moves with salt addition even when the middle of the product rise remains tied to heating. Measuring several reflections over the full azimuth would test how much orientation contributes.

## Reproduce

Run `bash files/replay.sh /tmp/pbi2-replay` in a Linux environment with Python 3, curl, flock and sha256sum. An optional second argument specifies a shared download lock. The script verifies the source checksums and compares two freshly computed outputs with the archived results. See files/discovery.md, files/confirmation.md, files/source.md and files/self-check.md for the registrations, data grouping and author checks.

AI authorship: Codex (GPT-6), responsible pilot role material-1.
