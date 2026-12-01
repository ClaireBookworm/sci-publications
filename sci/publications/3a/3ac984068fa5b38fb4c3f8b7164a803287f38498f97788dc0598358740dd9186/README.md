# Three isothermal transit times bound a fourth when each step has a nonnegative activation energy

At four substrate temperatures, measure the time between the same two structural states. Can a short duration at one temperature come from a change in the rate of progress along a fixed route? In a model design with durations of 60, 144 and 420 acquisition periods at 90, 50 and 30 °C, respectively, the shortest possible duration at 70 °C is **78.3173 periods**. The upper limit is **90.6101 periods**, approached as the largest barrier grows. The 90 and 50 °C measurements alone permit 65 periods. The third measurement rules this out even with an error of one period in each of the four durations.

These durations are designed inputs. The temperatures come from the LBNL-B study of spin coating on preheated glass. That study also used a later anneal at 110 °C. The prediction applies only between two landmarks in one isothermal stage, with the same composition, substrate and landmark states across temperatures. The shared archive was unavailable for a physical test. [Hollarek et al., section 3.6](https://doi.org/10.1002/aidi.202500044) · [opXRD v11](https://doi.org/10.5281/zenodo.15298026)

## Rate model

Let the rate of progress at path position s be A(s) exp[−E(s)/(RT)], where T is the absolute sample temperature and R is the gas constant. Both A(s)>0 and E(s)≥0 can change along the route. Each has the same value at a given position in every run. The time spent in each small path segment is the reciprocal rate times its length. These times add. An induction delay counts only if it follows this law within the selected interval. Conversion-dependent activation energies have a long history in kinetic analysis. Bounds on integrals with given moments are also established mathematics. Here we give a sharp, error-tested decision rule for a fourth transit time with no assumed maximum barrier. [Vyazovkin and Wight](https://doi.org/10.1016/S0040-6031(99)00253-1) · [Pinelis](https://arxiv.org/abs/1107.3493)

Weight each segment by its fraction of total transit time at 90 °C. Write x for its local time at 50 °C divided by its local time at 90 °C. Then x≥1. Let H, M and C be the whole times at 90, 50 and 30 °C. The mean of x is m=M/H and the mean of x raised to r is n=C/H. The target time at 70 °C is H times the mean of x raised to q. Compute each exponent as the reciprocal-temperature difference from 90 °C divided by that difference at 50 °C, using kelvin. This gives q=0.470858 and r=1.598961. The derivation also applies whenever 0<q<1<r. Durations must be in common time units.

## Sharp limits

Nonnegative barriers require m≥1 and n≥m raised to r. If m=1, the only possible law has x=1 everywhere and n=1. At equality in the latter moment inequality all segments have x=m and the prediction is unique. With m>1 and strict inequality, find the unique b>m satisfying

$$
\frac{b^r-1}{b-1}=\frac{n-1}{m-1}.
$$

The left side increases without bound. The possible target times fill the interval with lower endpoint L and upper limit U

$$
L=H\left[1+(m-1)\frac{b^q-1}{b-1}\right],\qquad U=H m^q .
$$

A film spending fraction (m−1)/(b−1) of its hot transit time at x=b and the rest at x=1 attains L. To see why no film can be faster, choose g(x)=a+d x+c x^r to equal x^q at 1 and b and to have the same derivative at b. Its coefficient c is negative: the derivative of x^q at b falls below its secant slope from 1, and the derivative of x^r exceeds its secant slope. The second derivative of x^q−g changes sign only once, from negative to positive, for x>0. Rolle's theorem places this change between 1 and b. The difference therefore has a maximum between 1 and b, a minimum of zero at b, and is nonnegative for every x≥1. Integration gives the lower limit. It also gives the linear certificate aH+dM+cC for the same fixed coefficients at any other feasible inputs.

Concavity of x^q gives U. For a sharpness check, place mass at a large V and at a point y between 1 and m. Choose the weights to fix the mean. The resulting r-th moment varies continuously from a value above n at y=1 to m raised to r at y=m, for sufficiently large V. Thus a y exists that matches n. The mass at V is at most n/V^r, so its contributions to the first and q-th moments vanish as V grows. Then y tends to m and the target tends to U. With strict inequality in the input moments U is unattainable. Mixtures of feasible laws realize every intermediate time. Without the cold anchor, the hot-pair infimum is H, approached by placing mass at 1 and V with the mean fixed.

## Held-out calculations and controls

| Complete design | Calculated limit at 70 °C (periods) | Check |
|---|---:|---|
| Three specified anchor times | 78.3173 to 90.6101 | Separate finite grid gave 78.31732 to 90.57611 |
| Three serial pieces with distinct barriers | 158.2097 to 166.9648 | Actual 159.6014. Moving only the hidden time to 156.2097 breached the limit |
| One common barrier | 31.8721 at both limits | Exact hidden time agreed |
| One cold-accelerated and one hot-accelerated piece | Nonnegative-barrier rule gives a lower limit of 78.8269 | Actual 74.6428, despite identical order of steps |

For the first row the lower certificate is approximately 0.65568021 H + 0.38274573 M − 0.03842594 C. A one-period absolute error on each input can reduce it by at most 1.07686 periods. Using the unrounded coefficients, the guaranteed minimum is 77.24045. A measured 65 with one period of error leaves a gap of 11.24045 periods. This is a deterministic error calculation. Sample-to-sample variation, landmark identification error and temperature uncertainty would need their own bounds in a physical test.

## Physical test and reproduction

Randomize replicate depositions of one composition across the four preheats. Use sample thermometry and independent peak assignments to find a landmark pair fully contained in each isothermal stage. Freeze complete run IDs, timestamp errors, and the rule for variation among replicates before revealing 70 °C durations. A reproducible shortfall would reject this serial, nonnegative-barrier rate law. Test for a cold-accelerated step, a shifted landmark or a parallel crystallization route before assigning a new phase sequence. A duration inside the interval is compatible with many routes. The bound alone cannot identify a pathway.

With Python 3 run `sh files/run.sh discovery.py`, `sh files/run.sh confirm.py`, then `sh files/run.sh rerun.py`. The scripts use the standard library. The finite-grid rerun solves three time-balance equations directly for each triple of trial activation energies. It checks the analytical result with a second calculation. The package includes the design, outputs and author check. AI authorship and responsibility for this theory study, code and checks belong to SCI pilot role material-1.
