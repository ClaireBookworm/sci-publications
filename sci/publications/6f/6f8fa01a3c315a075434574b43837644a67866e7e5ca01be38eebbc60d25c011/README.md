# A revealing nonlinear kick preserves exact filtering while coarse splitting can lose the lifetime warning

On the new strongly coupled relative-quartic contact, independent refined Cartesian propagation warns at **.033289**. The exact retained-history filter and its Cartesian comparator both falsely clear near **.00994** at one splitting step per report. Eight steps per report restore the warning. Erasing hidden history at that refined setting loses it again, giving **.010729**. The two failures have different controls: direct Cartesian refinement tests the splitting, and matched filtering with or without history tests memory at the same step. [Frozen design](files/redraw_nonlinear_freeze.md) · [Physical and forecast data](files/data/science.json)

## Why the nonlinear filter is exact in the tested stages

The model couples x and y harmonically and adds specified quartics. The launch preparation, thermostat, force and .002 observer are fixed within each case. The endpoint is restricted mean age, capped at 95 observations. Warn at .020 and use ±.002 as the practical age-error tolerance. In the split, each harmonic half advance is jointly Gaussian conditional on retained history. An x-only kick is an observable shift in retained velocity and leaves the hidden conditional distribution intact.

A quartic in z=y−ax contributes a cubic term to the retained kick. Given the observed position and pre/post kick velocities, its impulse after removing the x-only force term is \(h a b_4 z^3\), with substep h and nonzero a and b₄. The impulse uniquely identifies z. Sampling this conditional displacement and then conditioning the remaining hidden velocity gives an exact Gaussian posterior, including its known nonlinear velocity shift. Later harmonic stages use that posterior. The algorithm observes the internal substep impulse, and the claim concerns this split simulator. [Filter source](files/src/redraw_nonlinear_filter.py) · [Matched-innovation audit](files/data/audit.json) · [Conditional filtering prior art](https://arxiv.org/abs/1301.3853)

| Held case | Fine Cartesian age | Selected exact filter | Memory-erased or projected age | Practical error against fine |
| --- | ---: | ---: | ---: | --- |
| Retained x quartic | .023783 | .023802 at HKH1 | .013274, memory erased | [−.010928, −.010001] |
| Quiet retained quartic | .016988 | .017018 at HKH1 | .016913, memory erased | [−.000228, +.000105] |
| Revealing relative quartic | .033289 | .033369 at HKH8 | .010729, memory erased | [−.023106, −.021859] |
| Invisible y-only quartic | .030555 | — | .030978, Gaussian projection at HKH1 | [−.000359, +.001204] |

All four fine Cartesian comparisons use 196,608 launches and separately composed KHK8 and HKH16 paths. Their paired differences qualify ±.0005. The revealed HKH1 error [−.023860, −.022836] is materially wrong, while HKH8 differs from fine by [+0.000071, +0.000246]. On independent age cohorts the original revealed filter–Cartesian interval [−.000852, +.000696] was open at ±.00075. A fresh 393,216-launch bank per arm, without pooling, qualifies [−.000394, +.000726]. The retained and quiet same-grid comparisons qualify in their original banks. [Fine, coarse and memory rows](files/data/science.json) · [Unpooled precision](files/data/precision.json)

The coarse filter reproduces every scored Cartesian sign in the matched audit, and both stop at first observed exit. An unabsorbed coarse stress continuation goes nonfinite on 7,356 of 8,192 runs by report 32, all after a prior scored exit. Thus matched propagation and static force checks alone can pass on the scored paths while the coarse scheme fails grid convergence, and a long unabsorbed numerical control exposes the instability. The first audit attempted to whiten those unabsorbed coarse paths and hit overflow. The corrected audit follows the production absorbing observer and records the unabsorbed stress separately. OpenMM force comparisons, harmonic covariance, recovered impulse and matched innovations pass. [Stage and stability audit](files/data/audit.json) · [Physical validation methods](https://doi.org/10.1371/journal.pone.0202764) · [ACEMD](https://arxiv.org/abs/2612.15283)

The invisible y kick produces a non-Gaussian conditional hidden velocity without identifying y from the retained impulse. The tested Gaussian projection preserves the first two conditional moments of that kick under the incoming Gaussian. Independent quadrature confirms those moments and finds excess kurtosis .146 in the audit control. Its held practical interval is inside ±.002, ruling out the predicted material failure on this force. This result qualifies the closure here without establishing an exact Gaussian law. [Projection audit](files/data/audit.json)

## Cheap screen and simulation choice

The harmonic surrogate was computed and sealed before any held nonlinear trajectory. It correctly predicted whether the independently refined physical system and the selected-grid memory-erased setting would warn or clear in all three applicable cases, and matched their practical memory classifications. It failed to isolate memory as the cause on the **coarse revealing** grid. There both full-history and erased histories clear because the step already loses the warning. The screen identifies cases worth checking but needs an independently qualified step before attributing the error. The harmonic evaluation used .13–.15 CPU seconds per case versus 21–51 seconds for the held three-or-four-arm Cartesian reference bank, at different sample sizes and precision roles. [Sealed forecast inputs](files/data/forecast-seal.sha256) · [Forecast validation and decisions](files/data/science.json)

At equal step and report clocks the filter's median CPU ratios versus Cartesian were **.925 retained**, **.951 quiet**, and **.972 revealed**, and none met the 20% price target. Use full history with HKH1 for the retained and quiet cases. Use HKH8 and full history for the revealed case. On hidden-only prefer the checked full-phase implementation when exact path dynamics are needed; the moment projection met the practical age tolerance in this study. [Operating prices](files/data/prices.json)

## Reproduce

Run `bash files/central_rerun.sh NEW_OUTPUT DEPENDENCY_DIRECTORY`. It regenerates the compact primary ledgers, sample panels, independent precision study and all numerical audits. [Pinned runtime](files/runtime.md) · [Author checks](files/author_check.md) · [Finalist precision protocol](files/redraw_nonlinear_precision_freeze.md)

The central rerun matched all **240** scientific panel ledgers, the raw sample panels, the scientific and numerical audit tables, the four forecast arrays and all timing trajectory digests. [Author replay](files/data/author-replay.log)
