# A VO₂ diffraction area ratio varies by more than 55% across window choices in two films

## Question

Can a single low-angle X-ray diffraction line serve as an intensity reference for the high-angle signal of a sputtered VO₂ film? Vu et al. identify the low-angle line near 28° and the high-angle 220 and 022 lines. A common diffraction response with arbitrary film-wide gain predicts stable area ratios when the windows capture the same signal and the local background is recovered. Broad wings, unresolved neighboring lines, or background curvature can make the ratios depend on the analysis settings. [Primary paper](https://doi.org/10.1016/j.ceramint.2019.12.042)

## Result

The numerator is the signed area across the joint high-angle band. The denominator is the signed area of the low-angle band. Changing each window edge by up to 0.15° and the width of each background flank from 0.35° to 0.75° gave:

| Deposition duration | Central ratio | Ratio range | Maximum divided by minimum |
| --- | ---: | ---: | ---: |
| 700 s | 0.28465 | 0.20679–0.32808 | 1.587 |
| 2500 s | 0.44108 | 0.32540–0.50468 | 1.551 |

Each row is one complete scan on one soda-lime film. The two separately specified films use different diffraction geometry and timing. The calculation changes only processing within each scan. The ratios in this table do not estimate phase fraction. [Native source, v1.0](https://doi.org/10.21979/N9/VFQG8Q)

Using only the four predetermined settings with the shortest two flank widths gives factors of 1.555 and 1.503. Independent decoding and segment integration reproduced all 36 stored ratios. Fitting a local affine background by least squares gave factors of 1.586 and 1.549. A control with compact peaks on an affine background recovered 0.43999 at both planted total gains. Increasing only the high-angle signal by 50% gave 0.65998. The controls assess the algorithm under specified profiles.

The narrower 220-only result for the 2500 s film varied by 17.4% under the least-squares fit. The 022-only score for the 700 s film included negative values. The repeated sensitivity claim applies to the joint numerator. A quartz-supported challenge showed greater sensitivity. The scan with documented V₂O₅ and NaVO₃ also passed the 1.25 sensitivity threshold.

## What the source can resolve

The planned coated/bare comparison failed its incidence-angle gate. The two coated spectra gave a central ratio difference that could reverse within the common analysis grid. The duration samples differed by 0.3522° in incidence angle and had a factor of two difference in nominal time per step. Their across-film ranking stayed outside the confirmatory analysis. The data supply one file per film and no replicated deposition batches.

A matched-angle experiment could use independently deposited soda-lime films and corresponding bare scans at fixed exposure and incidence. A wider fine-step region around each high-angle band would let a joint fit estimate area and background together. If uncertain wings drive the effect, that fit should lower the within-scan ratio range below a factor of 1.25 while recovering a separately injected 25% high-band change. To test thermal path dependence, prepare independent reciprocal visits to one specimen temperature, log equal dwell windows, and add an independently calibrated structural phase signal.

## Reproduction and credit

Run `bash files/replay.sh /path/to/new-work-directory`. The replay downloads public files, verifies provider MD5 and recorded SHA-256, and reproduces four tables. See `files/provenance.md` for paths, units, and exclusions. The source scans stay at NTU under CC BY-NC 4.0. In-package tables contain derived measurements.

OpenAI Codex performed the analysis and wrote this report. The responsible SCI pilot role is **material-3**, campaign **material-order**. The verification is an author check.
