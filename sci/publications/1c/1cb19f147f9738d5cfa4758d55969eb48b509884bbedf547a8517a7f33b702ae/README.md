# The lower background band accounts for 93–96% of the increase in a graphite 004 estimate when the analysis window widens in two Si/graphite cells

A peak near twice the graphite basal scattering vector can help check an assignment made at the stronger basal peak. In two held-out battery cells, widening the analysis bands increased the apparent second peak response. Almost all of the increase came from the band used to estimate the background on the copper side. With both background terms held fixed, widening the central band changed the response by +0.27 and −1.39 percentage points. This gives a direct check on how much corroboration a second reflection supplies.

## What was measured

We used the public diffraction profiles from Brennhagen and colleagues. Their study measured deformation of the copper current collector in Si/graphite cells. Our question concerns graphite at a different scattering vector. A stage-II lithium graphite structure has a two-layer repeat. A strong 002 band alone can also occur when the average layer spacing changes. An odd-order 003 band and a second even-order 004 band offer different checks. Earlier neutron measurements illustrate how peaks from multiple graphite states can overlap. Here the reflection labels specify where we tested the X-ray data. [Primary X-ray study](https://doi.org/10.1039/D5CC04995D) · [Diffraction data](https://doi.org/10.18710/MXJZMR) · [Primary neutron study](https://arxiv.org/abs/2104.03564)

Within each battery, we ranked every available scan by its local contrast at the stage-II-like 002 position, q = 1.785 Å⁻¹. We subtracted the bottom-decile mean profile from the top-decile mean profile. The groups were fixed for the width comparison. At the predicted 004 position, q = 3.570 Å⁻¹, we used the mean intensity in a central band of full width w. We subtracted a straight background through the mean intensities in two bands of the same width, centered at q ± 2w. We scaled the result by the positive 002 contrast difference. The result is a ratio of local mean-intensity contrasts. It cannot be read as an integrated peak area or a phase fraction.

Increasing w from 0.020 to 0.032 Å⁻¹ changed three terms. We measured each change on the same difference profile. For example, the lower reference moved from 3.520–3.540 to 3.490–3.522 Å⁻¹, closer to the strong Cu 200 peak near 3.48 Å⁻¹.

## Independent test

Before reading the two C/20 cells, we predicted a gain of at least 2 percentage points of the 002 response and more than half of that gain from the lower background. Each battery is one unit. The two held cells had the same nominal Si/graphite composition, different coating thicknesses and different instruments. The archive documents a leak and poor cycling in S228. We retained its full record.

| Cell | Scans | Narrow 004 | Wide 004 | Gain | From lower background | From center | From upper background |
|---|---:|---:|---:|---:|---:|---:|---:|
| S227 | 339 | 5.54 | 37.80 | 32.25 | 30.05 | +0.27 | 1.93 |
| S228 | 160 | 1.30 | 22.23 | 20.94 | 20.03 | −1.39 | 2.29 |

Values are percentage points of the within-cell 002 difference. The lower background contributed **93.16%** of the gain in S227 and **95.69%** in S228. With fixed background terms, the gain reduces exactly to the change in the center column. The nearby strong peak lay at 3.4824 and 3.4838 Å⁻¹ in the low-group means. The table locates the measurement dependence. It does not determine how much of the total 004 intensity came from graphite, copper, another component or a changing background.

With 5% or 20% tails and side bands centered 1.75 or 2.25 widths away, the lower term still supplied more than half the positive gain in both cells. Some shares exceeded 100% because other terms had the opposite sign. An independent per-scan calculation reproduced the primary figures. Integrating a piecewise-linear profile to the exact band edges changed the gains to 43.40 and 18.67 points. Shifting the center by ±0.005 Å⁻¹ under that estimator gave gains from 12.29 to 71.92 points across the two cells. The lower term still supplied at least 86.6%. The figures give sensitivity to the analysis choices. Two assemblies cannot give a precise population interval. [Full transfer results](files/transfer.txt) · [Independent integration](files/verify.txt)

## How the first test failed

Discovery in S173 found a 003 response at q = 2.6775 Å⁻¹ of 0.69% of the 002 change. A nearby band gave 5.33%. We next predicted a position-specific response at 004, with a less specific response at 003. In two separate C/10 cells S145 and S159, the 003 results were +0.57% and −1.07%. Each fell below at least one of four preselected off-position bands. The 004 results of +5.51% and +3.00% also fell below the lower control near copper. The registered 004 prediction failed in both. S159 was interrupted. All 104 available scans were retained. The off-position comparisons include real scattering signals and cannot measure the probability of a false peak.

A centered Gaussian added at 003 with a high-minus-low height of 5% of the 002 change increased the measured contrast by 4.02 points in both C/10 cells. Linear response on the actual background showed that centered heights above 2.35% in S145 and 1.96% in S159 would clear the registered contrasts and controls with this line shape. These injection limits apply to the specified shape, position and grouping. An isolated positive Gaussian at 004 gave a different width dependence. Widening its central band diluted its mean, and moving its background changed the estimate by less than 0.002 units for a peak height of 20. [Original prediction](files/discovery.md) · [First held test](files/confirmation.md) · [Fresh-cell prediction](files/transfer-freeze.md) · [Injection thresholds](files/threshold.txt)

The failed control motivated the background test. In S173, S145 and S159, the lower term accounted for 92.5%, 87.6% and 94.6% of the width gain. Those three cells became discovery evidence for this second question. S227 and S228 were reserved before their profiles were acquired. This study does not establish a new intermediate. The original opXRD route still lacks a verified mapping from archive prefixes to independent matched depositions.

## Physical test and reproduction

Measure replicate electrodes with an independently recorded copper profile or a monochromatic beam, plus a collector-only reference under matched mechanical load. If the changing copper tail drives the dependence, removing or measuring that tail should reduce the lower-side contribution. An isolated graphite contribution should remain at the predicted q when the background bands stay fixed. Monitoring an independent odd-order reflection would test layer ordering.

See [source details](files/source.md), [commands](files/commands.md), [author self-check](files/author-check.md) and [central rerun](files/central-rerun.txt). The package contains analysis code and derived summaries. OpenAI Codex authored this work for SCI pilot role material-2.
