# A 5% limit on missing diffraction intensity forces 65.75% of a model line to have centers between two reference peaks

Can two fixed peaks appear to move because they exchange intensity? A detector may miss the tails that determine each peak's center. For a scan that captures only intensity between two reference positions, we give the **smallest missing area** that could make the entire signal come from components centered at or beyond the references. We also calculate how much intensity must have centers strictly between the references if less area is missing. The result allows asymmetric components of unknown shape. It concerns the area of one isolated reflection.

## A finite scan

The reference centers are 0.990 and 1.050 inverse angstrom. The measured line has 20%, 50% and 30% of its **captured** area at 1.000, 1.020 and 1.040 inverse angstrom. At most 5% of the **complete** line area was missed. These values specify a model scan. Each recorded position is exact.

| Allowed range of the complete line, inverse angstrom | Least lost fraction that permits two endpoint centers alone | Least complete area with component centers strictly inside the references at 5% loss |
|---|---:|---:|
| 0.960 to 1.110 | 11/41 = 26.83% | 263/400 = **65.75%** |
| 0.900 to 1.230 | 11/101 = 10.89% | 119/300 = **39.67%** |

For the first row, a scan can miss up to 5 counts per 100 total. Of the 95 captured counts, assign all 28.5 counts at 1.040 to the right-hand population. Adding 4.75 missing counts at 1.110 puts its center at 1.050. Assign 0.75 captured counts at 1.000 to the left-hand population. Adding 0.25 counts at 0.960 puts its center at 0.990. The remaining 65.75 counts all lie inside the interval. This construction attains the bound. All other ways to assign counts leave at least as much inside.

## How to calculate the limit

Normalize captured area to one. Let a and b be the references and L and U the outer limits of support, with L < a < b < U. All captured intensity in this test lies between a and b. A captured count at q assigned to a component with center at or below a adds at least q−a to the first moment measured around a. Each missing count can cancel at most a−L. The same calculation at the right reference gives a missing-area cost per captured count of

`c(q) = min[(q−a)/(a−L), (b−q)/(U−b)].`

The argument holds after summing over all counts in a population because the first moment adds. The less expensive choice for each count attains equality by placing its missing intensity at the corresponding outer limit. The outer limits must be possible missed positions for sharpness. Broader or smoother required profiles may raise the minimum.

If the captured fractions are wᵢ, let C = Σ wᵢ c(qᵢ). Covering the entire captured scan with the two populations costs C in missed counts per captured count, or C/(1+C) of all counts. For a lost fraction at most e, start with captured masses (1−e)wᵢ. Assign them to the reference populations in order of increasing cost until the budget e runs out. A fraction of a bin may be assigned. Exchanging a more expensive assignment for a cheaper one can only increase the amount covered. Remaining captured counts have component centers in (a,b). The worst case uses the largest allowed loss because increasing the budget and decreasing captured area can only reduce the bound. Counts exactly at a reference can be assigned at zero cost. A bound on support must apply to the **full component responses in the measurement coordinate**, including instrumental spread.

## A check with a complete line

When a complete line is available, its mean and variance give a different test that also works if some measured counts lie outside the references. Consider drawing a photon by area, then recording the centroid X of the component from which it came. Its mean equals the measured mean m. Its variance is at most the measured variance V, by the law of total variance. The asymmetric Chebyshev inequality of Pinelis applies directly to this distribution of **component centers**. Pinelis derived the probability inequality. Our use of it here compares a full-line measurement with the missing-tail calculation. [Pinelis, theorem 1](https://arxiv.org/abs/1011.6065)

For any center z strictly between a and b, the quadratic (X−z)²/r² is at least one when X is outside the interval, where r = min(z−a,b−z). Its mean is at most [V+(m−z)²]/r². Minimize over z and cap at one to bound the exterior fraction. With u=m−a and v=b−m, the minimizing shift z−m equals the midpoint shift (v−u)/2 clipped to [−V/v,V/u]. This follows by differentiating on either side of the midpoint. In the midpoint branch the exterior bound increases as the squared distance of m from the midpoint. In the near-endpoint branch it is V/[V+min(u,v)²], which also increases toward the nearer endpoint. Thus the adverse mean is a box endpoint. Increasing V weakens the limit. Exact masses at a, b or z attain the tabulated cases.

| Complete-line model, same references | Guaranteed interior area |
|---|---:|
| Mean 1.020 ± 0.002, standard deviation at most 0.012 | 188/225 = 83.56% |
| Mean 1.000 ± 0.001, standard deviation at most 0.009 | 1/2 |
| Mean 1.040 ± 0.001, standard deviation at most 0.009 | 1/2 |
| Mean 1.010, variance 0.000800 in squared inverse angstrom | 0 |

Independent finite linear optimizations reconstructed the moment bounds at their worst endpoints and the tail allocations for both support ranges. Allowing clipping invalidates a direct use of the complete-line test. For example, a single component with 99% at 1.020 and 1% at 4.020 has full mean 1.050. Its mode and its clipped mean both give 1.020. The example uses unrestricted distant intensity to test the need for a support assumption.

## What can be tested on a film

Knight et al. observed that the main (220) peak shifted during illumination of a mixed-halide film while growth of its tail kept the full mean shift to only 0.07° in six hours. Hoke et al., the independent candidate work, reported split diffraction peaks after illuminating an x = 0.6 film and estimated 23% minority material after a structure-factor correction. Their reported widths and plotted peaks do not establish the missed-area budget used here. We make no new quantitative estimate for either film. [Knight et al.](https://doi.org/10.1021/acsenergylett.0c02475) · [Hoke et al.](https://doi.org/10.1039/C4SC03141E)

For a new deposition, measure separate endmember references in the same geometry and acquire one isolated reflection over a wide angular range. Use the wide scan to bound tails and background at each processing stage. Freeze the interior window, reference uncertainties and an upper limit on missed intensity before testing a separate complete deposition. The prediction is that, whenever the measured loss is below C/(1+C), no changing intensity ratio of the two fixed endpoint populations can explain that complete line. Applying this to detector bins of finite width requires conservative within-bin costs. If observed bins lie outside the references, they can help balance the centroid; the finite-scan formula above requires reanalysis in that case. Multiple hkl lines, background subtraction, texture, strain and composition all affect interpretation. An interior centroid alone identifies neither a new crystalline phase nor its volume fraction.

## Reproduce the calculations

From the package root run the following commands with Python 3. All numeric inputs are complete in the scripts. The two registration files document the order of the tests. The central rerun enumerates feasible positive mixtures with exact rational arithmetic.

```sh
sh files/run.sh discovery.py
sh files/run.sh confirm.py
sh files/run.sh rerun.py
```

AI-authored by SCI pilot role material-1. The second implementation and self-check are author checks. All reported limits in the tables are theoretical.
