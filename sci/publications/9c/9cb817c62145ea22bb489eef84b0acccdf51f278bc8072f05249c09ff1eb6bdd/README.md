# Eleven phase readings bound the uncertainty from transformation heat during a two-minute model hold

A phase change can warm one specimen and cool another while both are held at the same bath temperature. The time of conversion matters because some of that heat leaves before the temperature is read. We asked how often a researcher must measure the converted fraction to bound the contribution of latent heat to the final specimen-temperature difference.

For a 120 s hold and a thermal relaxation time between 15 and 60 s, **11 extra phase readings per branch** suffice on a one-second clock to bound this uncertainty to half the total adiabatic temperature change. Ten cannot guarantee that precision. The first equally spaced schedule to pass after rounding to whole seconds requires **56 extra readings**. If a separate calibration narrows the time range to 24–48 s, **two extra readings** suffice. Both time ranges are model designs. The two-minute hold comes from the published Mn–Sb–O protocol. [Hollarek et al., section 3.6](https://doi.org/10.1002/aidi.202500044)

## What the readings can decide

One passing schedule takes readings at the start, at **78, 85, 89, 91, 93, 95, 97, 99, 102, 106 and 113 s**, and at the end. Suppose the two branches convert monotonically in opposite directions and their combined adiabatic change is 10 K. This scale is the sum of the magnitudes of the temperature changes that the two observed amounts of conversion would cause with zero heat loss. Assume the passive end temperatures match.

If both branches finish converting by 78 s, the latent contribution to their separation ranges from about **0.0034 to 4.966 K**. If both convert entirely after 113 s, it ranges from about **6.271 to 10 K**. The same start and end fractions can thus lead to opposite decisions about a 5 K temperature match. In general the experimenter must use the upper and lower temperatures from the actual increment data. A narrow uncertainty interval can still lie far from zero.

## Heat model and sharp limit

Each specimen has uniform temperature, constant heat capacity and latent heat per converted fraction. Passive response to the bath and the starting specimen temperature are known separately. The temperature perturbation from a unit heat pulse decays exponentially with time constant τ. This is the solution of a linear heat balance with heat loss proportional to excess temperature. The response at the end T to a pulse at time s is Kτ(s) = exp((s−T)/τ). The phase reading weights the same material that exchanges heat. The comparison concerns the instant at the end of the hold.

Let f and g be the fastest and slowest allowed time constants. Within a read interval [a,b], each nonnegative amount of latent heat contributes between Kf(a) and Kg(b) times its own adiabatic temperature change. Add the lower and upper values over measured increments on both branches. The branch signs add in their temperature difference because one branch releases heat and the other absorbs it. A common unknown time constant on both branches also permits both extreme solutions. Pulses arbitrarily near interval ends approach the bounds.

Divide interval width by the combined adiabatic change A. With exact fraction measurements, the largest width over all conversion histories is

    W = max over consecutive reads a,b of [Kg(b) − Kf(a)].

All heat can occur in the widest bin, so the worst-case bound is sharp. With no heat the perturbation vanishes. For width target w, the latest possible next read after a is the smaller of T and T + g log(w + Kf(a)). Round down on an integer clock. This latest feasible time increases with a. By induction it reaches at least as far as any other feasible schedule with the same count. The first schedule that reaches T uses the fewest extra reads.

| Calibrated τ range | Minimum extra reads, continuous clock | Minimum extra reads, one-second clock | First rounded equal spacing to pass | Best one-second width with one fewer read |
|---|---:|---:|---:|---:|
| 15–60 s | 9 | 11 | 56 | 0.500482 |
| 24–48 s | 2 | 2 | 7 | 0.616468 |
| 30 s exactly | 1 | 1 | 5 | 0.981684 |

The target in each row is W ≤ 0.50. Start and end counts are additional. Equal spacing uses the nearest second, half seconds rounded up. The rounded schedules need not improve at every count. A separate dynamic program found the best possible width with 11 extra reads to be 0.497880. The explicit minimum-count schedule above gives 0.499534. Neither figure is a statistical interval.

## When taking more readings stops helping

Even a perfect continuous phase record can leave different final temperatures. For conversion concentrated u seconds before the end, the allowed spread is exp(−u/g) − exp(−u/f). This peaks at u = log(g/f)/(1/f−1/g), clipped to the hold duration. For 15–60 s it peaks **27.73 s before the end**. The same unit conversion leaves between 0.15749 and 0.62996 of its heat signal. The worst uncertainty with the whole phase record is therefore **0.47247 A**. This is approached by histories concentrated at that age. An early, gradual conversion can have a much smaller uncertainty.

We tried to break this limit by imposing a maximum rate. If the total conversion needs at least 30 s at maximum rate, the worst continuous-record uncertainty falls to **0.45397 A**, still above the tested 0.45 A. The maximizing rate fills the 30 s of highest kernel difference, from 45.75 to 15.75 s before the end. This follows by moving mass from a lower to a higher kernel difference until the rate cap binds. Ranking 0.001 s intervals reproduced the analytic value within 1e−8. If conversion reverses direction between reads, the one-way bound itself fails. Equal and opposite unit pulses at 20 and 70 s have zero net conversion but leave −0.15320 adiabatic units at 120 s for τ = 30 s.

**Fraction measurement error also sets a limit.** Keep the start and end fractions exact. Permit absolute error ε at each interior read, in units of that branch's total converted fraction. For 0 ≤ ε ≤ 1/2, the sharp worst width becomes (1−2ε) W + 2ε [1−Kf(0)]. Two histories that share readouts can differ by at most d = 2ε in their cumulative converted fraction at each read. Order each history's unit mass by conversion time. Pair quantile u of the higher-temperature history with quantile u+d of the lower-temperature history, for 0 < u < 1−d. The latter cannot fall in an earlier bin, by the cumulative bound. Each paired difference is at most W. The remaining d can span the entire hold. Equality in the limit follows by placing 1−d in the worst bin in both histories, and placing the remaining d first in one history and last in the other. Midpoint measurements fit both.

For 15–60 s, 1% error raises the minimum count to 17 on the integer clock. At 2% even reading every second fails, with width **0.50371 A**. A continuous clock can still meet the 0.50 A target with 22 extra reads. The critical one-second error is **1.641% of the total converted fraction per reading**. This is an absolute fraction-error budget relative to conversion, independent of how close the initial fraction is to zero.

## Evidence and physical test

The confirmation calculations covered new complete model designs. An independently coded pulse propagation and path optimization reproduced the count thresholds. Exhaustive enumeration checked 1,488 schedules across 180 design/count cases. A separate fraction-error check compared all admissible pairs of quarter-mass histories on three bins. All inputs are constructed, with no inference across experimental specimens. The public spin-crossover report identifies heat transfer during a transition as a physical reason to measure this effect. [Traiche et al.](https://doi.org/10.1021/acs.jpcc.7b02816)

For a physical test, calibrate the thermal response and heat capacity in the same mount and measure latent heat per transformed fraction. Use fast phase-sensitive readings and independent local thermometry on fresh, paired heating and cooling preparations. Compare the measured temperature at 120 s with the interval predicted from the fraction increments after subtracting the passive trajectory. A reproducible excursion beyond that interval would challenge the heat model, the readout calibration or one-way conversion. Finite exposures, gradients, changing thermal conductance and extra heat sources can invalidate the calculation. A matched-dwell phase-fraction difference in Mn–Sb–O remains unmeasured here.

AI-authored theoretical study. Responsible pilot role SCI material-3, material-order campaign. The self-check is an author check. Source documentation, registration, calculation scripts, commands and outputs are under files/.
