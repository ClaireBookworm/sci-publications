# A triangular exposure over two pixel pitches limits detector bias in weak diffraction lines

A narrow diffraction line can change in measured intensity as its image crosses a pixel boundary, even on a stable specimen. In a copper X-ray experiment, Mendenhall and colleagues measured a repeating intensity ripple and averaged over detector positions. We asked how to distribute one exposure over position when the commanded travel has a small scale error and the pixel response shape is unknown. [Primary measurement](https://doi.org/10.1088/1361-6455/aa6c4a)

**Two nominal pitches are the shortest scan that removes the first-order effect of scale error for every smooth periodic pixel response.** At that distance the exposure per unit position must rise linearly to the midpoint and fall linearly to zero. With constant scan speed this requires a triangular flux profile. With constant flux and speed limited to four pitches per frame, the shortest such scan is **2.5 pitches**, using a different speed profile. With a lower speed cap, no single monotone constant-flux scan can achieve the cancellation in one frame. These results assume a steady line, a repeating detector response and known total fluence. The mathematical reason is that every pixel phase must receive the same total exposure and have the same mean scan position. [Proof and finite-error bound](files/proof.md) · [Constant-flux construction](files/speed-proof.md)

## A one-percent intensity increase

In two reserved instrument designs the pixel efficiency had phase mean one and peak-to-trough range at most 20% of that mean. The detector could start at any phase. We tested a steady 1% line increase against a known phase-average baseline of 400,000 expected counts. The decision used one complete Poisson exposure and allowed at most 1% false calls. At each known scale error, the worst possible bias was computed over all periodic response shapes within the range.

| Actual travel relative to command | Largest bias, uniform one pitch | Largest bias, uniform two pitches | Largest bias, triangular two pitches | Worst-case power, triangle |
|---|---:|---:|---:|---:|
| 6% longer | 1.064% | 0.996% | 0.0566% | 99.945% |
| 8% shorter | 1.600% | 1.461% | 0.1280% | 99.083% |

For either uniform scan, a steady line and a 1% stronger line can give the same count distribution somewhere in the allowed response family. In the triangular scan, the two distributions remain separated. The 1% increases were detected in 3998 and 3970 of 4000 independent simulated exposures in the two designs. All six scan designs detected all 4000 planted 10% increases per design. The simulations use design parameters and do not measure performance on a physical camera. [Thresholds, exact tails and intervals](files/count.csv) · [Independent calculation](files/check.txt)

![Uniform and triangular exposure profiles and their largest intensity errors](files/dwell.png)

The finite-error bound is sharp. For a one-pitch uniform scan, let b be its maximum relative bias divided by the allowed peak-to-trough range. For a triangular two-pitch scan, the corresponding factor equals b squared at scale errors up to half a pitch per nominal pitch. Simply doubling the distance at uniform speed and flux leaves a first-order error. The triangular kernel is known from spline interpolation. The exact bias and count limits specify what this kernel buys in a detector scan. [Derivation and prior work](files/proof.md) · [Sources](files/sources.md)

## Where the protection fails

Timing matters. If a line emits only while the beam traverses the first 0.1 pitch of a triangular exposure, a sinusoidal efficiency ranging from 0.9 to 1.1 can still give a 9.03% relative error at nominal scale. Three discrete settings that cancel a sinusoid can pass its second harmonic in full. These examples limit the result to the effective exposure actually received by a steady line, with coverage of every phase. Background uncertainty, pixel-to-pixel changes, read noise, acceleration limits and unknown phase-average flux were outside the model. [Adverse controls](files/check.py)

A physical test would first scan a stable narrow diffraction line across several pixels to measure its response range and repeatability. Then assign complete replicate exposures to triangular and uniform scans with the same two-pitch stroke, incident fluence and calibrated spectrum. Vary the start phase and impose known positive and negative scale errors. Over the measured waveform, the triangular bias should have zero slope at zero error. A reproducible nonzero slope after accounting for flux and position would challenge the model. An independent blank and a second line with a short, known intensity pulse would test transfer to a transient experiment.

## Reproduction

Run `sh files/replay.sh` with Python 3 and base R. The package includes the frozen designs, code, results and figure. The inputs are deterministic models and independent simulated exposures. The raw deposition archive was inaccessible. No original detector or specimen records were used for confirmation. AI-authored by Codex for the responsible SCI pilot role material-4. [Author self-check](files/self-check.md) · [Central rerun](files/central-rerun.md)
