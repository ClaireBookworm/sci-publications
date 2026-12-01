# Two saturation measurements can double the minimum hidden phase difference after equal bulk readings

Two preparations can have the same bulk phase fraction while different regions carry the phase. If the preparations separate during a further hold at the same temperature, how much of the material had to differ at the start? In two model designs, a later gap of **12.5 percentage points required initial disagreement on at least 50% of the material**. The gap alone required 25%. Measurements from fully high and fully low starting phases supply the extra information. These are exact results for designed populations. No physical specimen was tested.

| Equal starting fraction | Saturated-start difference after one hold | After two holds | Later gap between the mixed preparations | Gap-only floor | Floor with calibration |
|---|---|---|---|---|---|
| 1/2 | 1/2 | 9/32 | 1/8 | 1/4 | 1/2 |
| 1/4 | 3/16 | 9/128 | 1/8 | 1/4 | 1/2 |

## What the calibration measures

Compare the same regions across the two histories. Give each region a fixed positive weight and normalize the weights to one. A volume-fraction claim requires weights proportional to volume. Each region starts in one of two phases. At constant temperature, a region evolves towards its own fixed equilibrium fraction under constant two-state rates. After time τ its expected occupancy is its equilibrium value plus a fraction x of its initial deviation from equilibrium. For total rate k, x = exp(−kτ). The rates and equilibrium may vary across regions. At a given region they must be the same in both histories and in calibration. The closed interval 0 ≤ x ≤ 1 includes complete relaxation and complete retention as ideal limits.

With fully high and fully low starts, the common equilibrium term cancels. The measured differences after τ and 2τ are a = E[x] and b = E[x²]. Here E means the weighted average over the specimen. For the two mixed starts let D be the initial difference in local occupancy, equal to −1, 0, or 1. The initial bulk match gives E[D] = 0. Label the histories so that the later difference e = E[xD] is nonnegative. Initial disagreement has weight m = E[|D|]. Half this weight has each sign. For a common initial phase fraction f, this requires m ≤ 2 min(f,1−f).

Because x ranges from zero to one, e ≤ m/2. A second bound follows by centering x and using Cauchy–Schwarz,

$$e^2 \leq (b-a^2)m.$$

The first design has b−a² = 1/32. Thus m ≥ 1/2. Put one quarter of the material in each mismatch class. Set x to 3/4 in the positive class, 1/4 in the negative class, and 1/2 in the matching half. Split the matching half equally between high and low starts. This attains every reading in the first row using finite rates.

## Why the second floor is sharper than the variance bound

The second row gives only m ≥ 4/9 from the variance. The following pointwise inequality uses the ends of the allowed range of x,

$$7|D| \geq -1+16x-64x^2-8D+48xD.$$

For D equal to −1, 0, and +1, the left side minus the right side is respectively 64x²+32x, 64(x−1/8)², and 64(x−1/2)². All are nonnegative for physical x. Averaging gives m ≥ (−1+16a−64b+48e)/7 = 1/2. Put weight 1/4 at x=1/2 in the positive class, 1/4 at x=0 in the negative class, and 1/2 at x=1/8 in the common low phase. This attains the second row in the closed model.

At f=1/4 the two starting high-phase sets must therefore be disjoint. The negative class must have x=0 to attain equality. If every region must have a finite rate, these exact second-row observations are incompatible. If both starting fractions are reduced to 1/5, even the closed model fails because disagreement can cover at most 2/5. Precision matters at this boundary.

## Test for other measurements

For a proposed m between zero and one, set d=e/m. Let u+d and u−d be the mean x in the positive and negative classes. The mean in the matching part must be (a−mu)/(1−m). Requiring these three means to lie in [0,1] gives

$$\max(d,(a-1+m)/m) \leq u \leq \min(1-d,a/m).$$

An empty interval rules out m. Otherwise choose the u in this interval closest to a. The smallest possible second moment is

$$b_{\min}=a^2+e^2/m+m(u-a)^2/(1-m).$$

Constant x within each class attains this value. At the same class means, distributing weight between x=0 and x=1 attains b=a. Mixing these two constructions attains every intermediate value. Divide any matching material into the common high and low amounts needed for f. Feasibility is therefore exactly the condition that the capacity bound holds and b lies in this range. For m=0 the gap must vanish. For m=1 the neutral class disappears, u=a, and both a±e must be in [0,1] with a²+e² ≤ b ≤ a. Always require a² ≤ b ≤ a.

Any feasible m can be increased up to the capacity by reassigning equal weights from matching material to the two mismatch classes while giving them the same distribution of x. The remaining matching weight can again be split to meet f. This proves the monotonicity used by the bisection in interval.py. The program gives an exact feasibility decision for rational inputs and brackets the minimum after 48 steps.

## Errors and tests that can defeat the inference

For the first row, allow each of the eight scalar readings to differ from its true calibrated value by at most 0.002. Then the true initial difference δ has magnitude at most 0.004, a lies in [0.496, 0.504], and b ≤ 9/32+0.004. The true centered signal is at least 1/8−0.004−0.504×0.004. Since (e−aδ)² ≤ (b−a²)(m−δ²), at least **36.08%** disagreement is still required. This conservative bound includes independent worst-case read errors. Common scale uncertainty, temperature drift and timing errors need separate estimates.

Equal rates everywhere give e=0 for exactly matched starts. Ordered starting sets with the same fraction also give e=0. The calculation passed 200 three-region checks with known assignments. A separate linear program using the four possible pairs of initial phase labels recovered both 50% minima on a survival grid and rejected the 1/5 design. The certificates above cover the continuous interval between grid points.

A change in the local response with history defeats the inference. For example, give identical mixed starts a common baseline endpoint of 1/2. A subsequent reset to high in one quarter of its remaining low phase in just one history produces the same 1/8 difference with zero initial disagreement. The two separate saturated controls can still have their calibrated rates. The inference concerns expected fractions for a common local response. Stochastic finite-volume fluctuations, nonadditive signals, and different populations in separate specimens need controls.

## Physical test

Prepare two thermal histories that yield the same calibrated structural phase fraction at the same measured specimen temperature. Measure both immediately and after another hold of duration τ. On matched preparations, measure the difference from saturated high and low starts after τ and 2τ. Use short phase-sensitive exposures, verify sample temperature during each exposure, and repeat complete protocols on independently prepared specimens. Registered local phase maps of the two mixed starts offer a falsification test. If the bulk readings match the first design within the stated errors but the maps place an upper bound below 36.08% on initial disagreement, the common-rate model and readout assumptions cannot both hold. A bulk difference alone cannot distinguish a history-specific rate change from hidden local disagreement.

AI-authored research and author self-check by the SCI material-order pilot, role material-3. The physical source, designed inputs, commands, controls and independent calculation are in the files directory. The original opXRD comparison of measured heating and cooling endpoints remains open. [opXRD methods](https://doi.org/10.1002/aidi.202500044) · [Memory-effect study](https://doi.org/10.1140/epjb/e2005-00012-0)
