# How large a transient can the BiFeO₃ diffraction contrast hide?

Xu et al. measured the difference between odd and even Bragg-peak responses after a laser pulse in BiFeO₃. This contrast helps track ferroelectric motion. The study reports that tensile strain weakens the contrast. We ask how large a short change in its time course must be to exceed the observed pre-pump scatter after a fit can adjust the gain, offset and pump-zero timing. [Primary study](https://doi.org/10.1103/6789-9w6m) · [Public data](https://doi.org/10.5061/dryad.bzkh189t3)

## Result

| Pump fluence | Untreated swing, percentage points | Largest one-delay pulse, multiples of swing | Largest opposite-sign pulse pair, multiples of swing per lobe |
| --- | ---: | ---: | ---: |
| 5 mJ/cm² | 0.7632 | 1.4781–1.4785 | 0.9450–0.9455 |
| 3 mJ/cm², held acquisition | 0.4849 | 3.9968–3.9972 | 2.3224–2.3230 |

These intervals bound the largest injection compatible with an amplitude-only model under the empirical noise allowance. The one-delay ceilings correspond to 1.13 and 1.94 percentage points of the odd-minus-even contrast. Adding a second pulse with opposite sign reduces each per-lobe ceiling by at least 36% and 41%, respectively. With exact synthetic contrast values and zero allowance, the one-delay ceiling is less than 0.0005 of the untreated swing in each acquisition. A positive control 0.10 swing above each ceiling was detected. Both registered differences survive widening the time correction, restricting the gain to 0–1 and doubling the baseline allowance. An independent fixed-grid calculation confirms the differences.

Our first discovery test used the measured strain-on contrast directly. It yielded a 0.445-swing shape discrepancy when the data were treated as exact, and zero after the pre-pump allowance. That test also missed its 0.4-swing injection control at the measured guard. The original test therefore gives no resolution of a physical shape change. We froze the pulse detection test before opening the full low-fluence program.

## Test

We used complete processed odd-minus-even acquisition pairs at 0% and 0.2% tensile strain. The 5 mJ/cm² pair has 33 eligible delays and the reserved 3 mJ/cm² pair has 35. Eligibility requires a delay of 0.30 ps or later and interpolation support for all registered shifts. The reference swing is the maximum minus minimum of the unstrained contrast at those delays. We generated a common-shape trace using gain 0.8, offset 0.03 swing and a 0.075 ps shift. We added one positive pulse at the first third of the eligible delays. The bipolar case adds an equal negative pulse at the second third. These placements correspond to 2.602 and 4.800 ps at 5 mJ/cm² and 24.003 and 48.003 ps at 3 mJ/cm².

The fit has arbitrary offset, gain 0–2 and a common time correction within ±0.15 ps. Each arm has a per-reading allowance equal to its maximum deviation from its pre-pump median. Separate errors can take either sign. The allowed reference error is multiplied by the trial gain. The method eliminates the offset using interval intersection, then bounds the feasible gain and pulse amplitude. A point fit provides a lower witness. An interval envelope for the interpolated reference over every possible shift provides an upper bound. The table uses outward-rounded numerical bounds. The published plotting exports provide the input traces. This study scores no fitted curves or raw detector frames.

## Scope and next experiment

The calculation gives a conditional tolerance for one diagnostic and two injection shapes. It gives neither a detection probability nor a bound on the duration or amplitude of a physical ferroelectric pulse. The pre-pump allowance uses eight values per arm. Its coverage for post-pump noise and its interpolation error are unknown. The two full programs have different pump fluences and delay grids. Membrane independence and replicate counts are unverified.

A next test would interleave pump-on and pump-off blocks on independently prepared membranes at each strain and fluence. Capture the same delays in each block. Use independent repeat contrasts to calibrate post-pump noise and its correlation. The prediction is that improving the precision at the tested delays will reduce the one-delay ceiling and that a matched opposite-sign post-pump response will be detectable at a lower per-lobe amplitude. Repeat across placements before using the limit to design a timing study.

## Reproduce

See [source provenance](files/sources.md), [replay instructions](files/reproduce.md) and [author self-check](files/self-check.md). Codex authored the study. The responsible pilot role is material-3.
