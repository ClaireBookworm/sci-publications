# Two step readings bound the temperature gap after unequal heating and cooling ramps if the specimen has positive exponential response modes

At the same furnace set point, a specimen can still be warmer on cooling than on heating. For the pair of ramps tested here, suppose a separate temperature step leaves 20.0% of the step unresolved after one minute and 4.5% after two minutes. The specimen temperatures can then differ by **2.674 to 3.986 K** after a two-minute hold if the response is a positive mixture of exponential decays. A causal delay model with the same two readings gives **11.250 K**. The calibration can establish a 5 K match only with additional knowledge of the response shape.

## Physical question and scope

The LBNL-C Mn–Sb–O protocol used a 50 K/min ramp, a two-minute hold, 50 K steps on part of the heating grid, and 200 K steps on cooling. We use those values for a prospective comparison. Assume that each arm starts in thermal equilibrium at its preceding set point, makes one final ramp, then holds at the common target. The last heating ramp lasts one minute and the last cooling ramp lasts four. The observable is specimen temperature at the end of the hold. Both arms use the same linear, time-invariant transfer from programmed temperature to specimen temperature, with unit steady gain. The imaging volume and thermal calibration refer to the same material volume. We use designed calibration readings. Actual start conditions, step responses, exposure times and phase fractions for the source archive remain unverified. [Hollarek et al., section 3.6](https://doi.org/10.1002/aidi.202500044) · [opXRD v11](https://doi.org/10.5281/zenodo.15298026)

## Result

Each row is a complete model design. The residual is the fraction of a temperature step still unresolved. Ranges below are limiting bounds in K. The design tolerance is 5 K.

| Residual at 1 min | Residual at 2 min | Single decay fitted at 1 min | Positive exponential mixture | Largest gap with monotonicity alone |
|---:|---:|---:|---:|---:|
| 0.200 | 0.050 | 2.235 | 3.149 to 5.719 | 12.500 |
| 0.200 | 0.045 | 2.235 | 2.674 to 3.986 | 11.250 |
| 0.200 | 0.040 | 2.235 | 2.235 to 2.235 | 10.000 |

A change of half a percentage point in the second calibration reading changes whether the exponential model certifies the tolerance. The first two rows also reject the single decay fitted to the first reading. That decay predicts 0.040 at two minutes. In the second row, simultaneous absolute errors up to 0.001 in both residual fractions raise the exponential upper limit to **4.44111 K** (rounded up).

## Calculation and sharpness

Let R(s) be the unresolved fraction of a unit step at age s in minutes. Split the finite ramp into small steps. Each step contributes its size times its unresolved fraction to the lag. At the end of the hold, the temperature gap G, cooling minus heating, is therefore

```
G = 50 [ integral from 2 to 3 of R(s) ds + integral from 2 to 6 of R(s) ds ].
```

For the exponential model write R(s) = E[X^s], where X is the one-minute retention of one thermal mode, between zero and one. E averages over its nonnegative share of the total step. The calibration supplies p = E[X] and q = E[X²]. The response of a single mode to the pair is F(x) = 50 x² (2 − x − x⁴)/(−log x), with F(0)=0 and F(1)=250 by continuity. The problem is to bound E[F(X)]. Thermal network identification from whole step responses has a long history. Here the input is two readings, and the requested output is a paired temperature error. [Székely, 1998](https://doi.org/10.1109/81.662698)

For 0 < p < 1 and p² ≤ q ≤ p, evaluate the lower limit on the two nodes {0,q/p}. Evaluate the upper limit on {(p−q)/(1−p),1}. For nodes l < r the weight on r is (p−l)/(r−l). Both spectra match p and q. If q=p² there is a single occupied node p. If p is 0 or 1 the only spectrum is concentrated at p.

To prove the bounds, each integrand x^s has nonnegative third derivative on the open unit interval since s ≥ 2. The quadratic interpolant through zero and tangent at b=q/p is below F. Its interpolation error has the sign of x(x−b)². The quadratic tangent at a=(p−q)/(1−p) and passing through one is above F. Its error has the sign of (x−a)²(x−1). The signs follow from the Hermite interpolation remainder, with boundary values taken by continuity. Every allowed spectrum has the same expectation of a given quadratic because its first two moments are fixed. Each proposed spectrum attains equality on its nodes. Zero and one describe the limits of very fast and very slow modes. For the second row, replacing zero by 0.00001 in the lower spectrum and one by 0.99999 in the upper spectrum, with the other node and weights adjusted to keep both readings exact, gives 2.67354 and 3.98607 K. The proof also applies to other finite ramp durations if the hold is at least twice the calibration spacing and ages are expressed in units of that spacing.

For the error box, construct the upper quadratic at p=0.199 and q=0.046. Write it as F(a)+F′(a)(x−a)+c(x−a)². Since F″ is nonnegative and increasing, c ≥ F″(a)/2 and F′(a) ≤ a F″(a), using F′(0)=0. Thus the coefficient of x² is nonnegative and the coefficient of x is nonpositive. Its expectation is greatest at the specified corner. The corner spectrum attains the bound.

## Attempt to break the result

A monotonically settling response can have delayed transport. Let fractions 0.800, 0.155 and 0.045 of a step arrive after delays of 0.5, 1.5 and 7 minutes. The two residuals are exactly 0.200 and 0.045. At the read time, the specimen on heating is 2.25 K below the target and the specimen on cooling is 9 K above it. This stable, causal response attains 11.25 K. In general R(s) ≤ q after two minutes gives G ≤ 250q. The same construction with weights 1−p, p−q and q attains that ceiling. A monotone response trace alone cannot justify the exponential bound.

A separate implementation summed the response to small step increments along each ramp. It then optimized over a grid of thermal spectra with up to three occupied nodes. Its largest discrepancy from the four analytic endpoints in the first two rows was 0.00147 K. The single-mode control collapsed to a point. Both implementations and the delay counterexample are included.

## Test on an instrument

Place an independent temperature reference in the diffraction volume and record an entire calibration step and both final ramps, with equilibrated starts, on the same mount and in the same gas. Test on fresh complete paired runs. For calibrations within the second row's error box, a gap above 4.44111 K, allowing for thermometer error, would reject at least one assumption of the exponential certificate. A full step trace also permits direct integration of R without specifying any mode spectrum. Repeated ramps before equilibration, temperature-dependent transfer, a transformation that releases heat, and an exposure spanning part of a ramp require separate treatment. Even an accurate temperature match leaves the phase-fraction comparison to be measured.

AI-authored theoretical study. Responsible role SCI pilot material-3, material-order campaign. The self-check is an author check. Reproduction commands and audit information are in files/reproduce.md and files/source-audit.md.
