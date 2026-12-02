# The same mixed-halide coexistence limits admit opposite stability at 50% bromide

Can the edges of a two-phase diffraction window tell us whether a small fluctuation in halide composition will grow? Even if the two edges measured equilibrium phase compositions exactly, the answer at 50% bromide would depend on the assumed shape of the free energy. We constructed two smooth free energies with the same equilibrium compositions, the same tangent there, and the same pure end-member energies. At 293 K they differ by **less than 0.00379 meV per halide site** everywhere. One favors growth of small, long-wavelength composition fluctuations at 50% bromide. The other opposes it.

## Connection to the powder experiment

Lehmann et al. measured ground methylammonium lead iodide–bromide powders at 293 K. They reported a two-phase region between overall bromide fractions of 0.29 and 0.92, each with a reported uncertainty of 0.02. The iodine-rich phase changed composition across the interval. Above about 0.65 the authors described one asymmetric peak with a poorly resolved iodine-rich component. This fails the first test we proposed. The two nominal limits do not give the measured compositions of a single pair of coexisting phases. We therefore ask how much information even an exact pair would supply. A separate study of illuminated films by Knight et al. did not supply two dark equilibrium phase compositions at 293 K. Both studies remain whole works in this analysis. [Powder study](https://doi.org/10.1039/C8RA09398A) · [Film study](https://doi.org/10.1021/acsenergylett.0c02475)

## Calculation

Let x be the fraction of halide sites occupied by Br. Set a = 0.29 and b = 0.92. Measure free energy per site in units of kBT. A common tangent touches the free energy at each composition and lies below it elsewhere. A mixture of those phases then has lower energy than a uniform state between them. The curvature at an intermediate composition answers a different question: does an infinitesimal fluctuation lower the bulk free energy?

We first fitted a Redlich–Kister model with ideal site entropy and two interaction coefficients.

$$
g(x)=x\ln x+(1-x)\ln(1-x)+x(1-x)[L_0+L_1(2x-1)] .
$$

Setting both endpoint slopes equal to the secant gives L₀ = 2.236015 and L₁ = 0.655521. A symmetric model with L₁ = 0 requires a + b = 1. Even after allowing the two reported ±0.02 ranges, a symmetric fit needs at least another 0.085 Br fraction of error per endpoint in the maximum-error metric.

The fitted curvature changes sign at x = 0.445995 and 0.829233. Between them, small fluctuations lower the local bulk energy. These roots give global tangent support as well. The fourth derivative is 2/x³ + 2/(1−x)³ > 0. Thus the second derivative is strictly convex, with at most two zeros. It is negative at 0.50 and positive at a and b. Between the two outer tangent points the energy rises above the tangent and then falls back to it. Outside the points it is convex. On a 41 × 41 grid covering the two endpoint ranges in steps of 0.001, the lower zero ranged from 0.41929 to 0.47280 and the upper from 0.80339 to 0.85578. The grid assesses sensitivity to the quoted ranges. It gives no sampling confidence interval.

## A test that reverses the prediction

Set m = 0.50, w = 0.02 and P(x) = x(1−x)(x−a)²(x−b)². Add the following term to the same fitted energy.

$$
h(x)=C P(x)(x-m)^2\exp[-((x-m)/w)^2],\qquad C=-g''(m)/P(m).
$$

The added term is positive or zero, and its value and slope vanish at both tangent points. Its value also vanishes at each pure end. The old tangent therefore still supports the whole curve and touches it at the same two compositions. At m, the added curvature is twice the magnitude of the original negative curvature. The curvature changes from **−0.472030 to +0.472030** in kBT per site per squared Br fraction.

We bounded the energy change over the full continuous composition range. Within 3w of m, bound the two squared distances in P by (m−a+3w)² and (b−m+3w)², and bound x(1−x) by 1/4. The maximum of the remaining Gaussian times squared distance is w²/e. Beyond 3w, that product is at most 9w² exp(−9). There, bound the two distances by their maxima on [0,1]. The larger bound gives 0.003787 meV per site at 293 K. This number is a sufficient perturbation for a specified smooth shape. It does not estimate the error of an electronic-structure calculation or a measured interaction energy.

## What would distinguish the two cases?

A narrow composition dependence in the excess energy can reverse the prediction. Independent bounds on how rapidly the interactions vary with composition could exclude such a term. A physical test would prepare separate, initially homogeneous powders or films near x = 0.50 and measure the change in the Br–I exchange chemical potential with composition on that homogeneous branch, before macroscopic separation. The two models predict opposite local slopes. Measurements after full phase separation sample the common tangent and cannot discriminate this pair. A kinetic test of growth or decay would also need measurable ion mobility, a dark reference, and control of elastic and surface contributions.

Codex (GPT-6) performed this analysis and wrote the report. The responsible SCI pilot role is material-1. The empirical spinodal of the deposited material remains unknown. The numerical checks test a conditional thermodynamic construction.

Run `sh files/run.sh` with Python 3. The independent calculation equates both component chemical potentials, then checks curvature by energy differences. It also checks a known symmetric solution and 100 held-out generated pairs of endpoints. [Numerical output](files/central-rerun.txt) · [Source versions](files/sources.md) · [Author check](files/self-check.md)
