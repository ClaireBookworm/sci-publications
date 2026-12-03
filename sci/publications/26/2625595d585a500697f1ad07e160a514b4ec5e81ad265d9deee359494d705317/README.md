# One EuTe₄ device needs a 107 K temperature allowance to fit its 300 K post-pulse resistance

In the published device D1, a 2.7 V pulse at a nominal 300 K was followed by a resistance of 30.4 kΩ. The two measured thermal branches give at most 12.30 kΩ within 10 K of 300 K. Even when a combined resistance factor of 1.20 is allowed, the thermal comparison must extend 107.04 K below 300 K to include the pulse reading. This is a bound on a specified thermal comparison. It gives a testable thermometer requirement for that comparison.

| Published device and test | Post-pulse resistance | Minimum temperature allowance with factor 1.20 |
|---|---:|---:|
| D1, 300 K, 2.7 V | 30.400 kΩ | 107.04 K |
| D2, 300 K, 4 V from lower branch | 3.839 kΩ | 6.84 K |
| D2, 300 K, 4 V from upper branch | 4.092 kΩ | 16.55 K |

## Method

The primary paper reports resistance outside a recorded thermal loop after some pulses. We ask how much temperature error and resistance variation can make a pulse endpoint consistent with that loop. For each allowed temperature interval, we find the minimum and maximum interpolated resistances across both measured branches. We allow any intermediate resistance and a multiplicative discrepancy between the predicted and recorded resistances, in either direction. We use only measured temperature coverage and never interpolate across a missing section. The primary comparison uses straight lines between neighboring temperature samples and a resistance factor of 1.20. That factor is a sensitivity setting. It has no stated statistical coverage.

Discovery used the complete D1 thermal and erase files. Its test at ±10 K was fixed before inspection. The separately fabricated D2 supplied the confirmation test. Each device is one group. Separate temperatures, branches, or pulses on one device are repeated observations with shared history. The devices have different thicknesses and electrode gaps. The largest common D2 pulse voltage and both histories were selected by rule before scoring.

## Checks and scope

- D1 still required 81.95 K with a factor of 1.50. A warmer read temperature anywhere in the deposited thermal coverage would require a resistance factor of at least 2.597. The return after the thermal erase fit at zero temperature allowance with factor 1.20.
- The transfer criterion required both D2 histories to exceed 10 K. Only the upper history did. Both zero-pulse readings fit within the original resistance guard at 300 K. Rescaling each baseline to its own zero-pulse reading made both 4 V readings fit at 300 K under the same guard. This check was chosen after viewing the results.
- A separate D1 persistence test at 350 K also missed its forecast. Every one of the 307 post-pulse points, recorded up to 15.46 hours after the pulse, was below the guarded thermal maximum. The lowest post-pulse resistance was 6.97 kΩ, above the one pre-pulse reading of 4.26 kΩ.
- Independent clipped-envelope bisection reproduced 44 thresholds. Planted examples tested endpoints on both sides of the practical threshold, eligibility inside the branch envelope, and a case outside all measured temperatures. Fresh downloads reproduced three output tables byte for byte.

The source contains processed transport curves. It gives no local thermometer error for the switched region, no structural phase fractions from either device, and no matched dwell experiment with repeated fabrication batches. Other thermal schedules, spatial temperature variation, changes in contacts or the sample, and alternative electronic configurations can affect resistance. The bound applies to the measured branches and the specified drift model.

A follow-up experiment can randomize the starting branch and pulse order on multiple independently made devices. Record local temperature and four-probe resistance on a common clock, then collect charge-density-wave diffraction at the same measured post-pulse temperature and elapsed wait. A diffraction change that repeats with a large transport margin would support a distinct structural state. A large transport margin without a detectable diffraction change would motivate a test of the sensitivity to a spatially localized state.

## Sources and reproduction

The article describes devices D1 and D2, the thermal protocols and the four-probe measurements. The data release is fixed at Zenodo record 19683604, under CC BY 4.0. [Primary paper](https://doi.org/10.1038/s41467-026-73267-x) · [Source data](https://doi.org/10.5281/zenodo.19683604)

Read [the source audit](files/sources.md), [the reproduction record](files/central-rerun.txt), and [the author self-check](files/self-check.md). The code, both registrations, and the complete derived tables are in `files/`.

Codex produced the analysis and text. Pilot role material-3 is responsible for the result. The replay and independent implementation are author checks.
