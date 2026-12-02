# Two full detector rings 41.74° apart minimize worst-case orientation variance for cubic scattering

Two exposures can sample more of a rigid specimen's scattering pattern by tilting the specimen between exposures. For a uniformly random initial orientation and an unknown cubic angular intensity at fixed scattering vector magnitude, the best fixed separation of **two complete planar ring normals is 41.7393°**. The mean of the two ring intensities retains at most **4.5236%** of the orientation variance at one scattering direction. Two independently randomized normals retain up to 7.0313% on average. The fixed tilt reduces that worst-case variance by 35.67%. These are fractions of variance, in squared intensity units. A constant intensity has zero orientation variance under every protocol.

| Two equally weighted exposures of the same volume | Largest retained fraction of directional orientation variance |
|---|---:|
| Same ring twice | 14.0625% |
| Independent random normals, averaged over choices | 7.03125% |
| Perpendicular normals | 9.6680% |
| Normals separated by 41.7393° | 4.5236% |
| Setting within 1° of 41.7393° | Below 5% |

The tilt is the angle between the beam directions in specimen coordinates. Spinning an isotropic holder about the incident beam leaves the ring normal fixed in the specimen if that spin is the only motion. Both exposures must see the same rigid particles. The result assumes a uniform initial three-dimensional orientation, uniform coverage around each ring, and the small-angle limit in which scattering directions lie in a plane. It gives a bound on one component of uncertainty. Size variation, a change in illuminated volume, absorption, counting noise and changes during acquisition need their own estimates. The bound applies to the full class of square-integrable angular intensities with inversion and cubic rotation symmetry. A specific family of particle shapes or a known angular spectrum can admit a better setting.

## How the tilt controls variance

At fixed q, remove the mean intensity on the sphere. Decompose the remainder into spherical harmonics, which describe angular variation at different degrees l. Cubic rotations remove degree two because a symmetric quadratic form invariant under these rotations is proportional to the identity. Inversion removes all odd degrees. For a complete ring with normal b, averaging a degree-l harmonic around the ring gives its value at b times the Legendre polynomial P_l(0). With b on the z-axis this follows by integrating over azimuth. It holds for other axes by rotation.

Under a uniform rotation the cross-covariance for two directions at separation t, normalized by that degree's single-direction variance, is P_l(cos t). This follows by rotation invariance and the spherical harmonic addition theorem. Each ring supplies one multiplier P_l(0). The variance retained by the mean of the pair is therefore

$$r_l(t)=P_l(0)^2[1+P_l(\cos t)]/2.$$

Different degrees have zero covariance under this rotation average. Each pattern's retained fraction is a weighted mean of the r values with weights given by the single-direction power in each degree. Conservative bounds may include all even degrees starting at four. Crucially, degrees four and eight really can occur. For either degree, sum P_l over the dot products of the observation direction with the three cube axes. The sum has cubic symmetry and is nonzero along a cube axis because 1+2P_l(0) is nonzero. Adding a sufficiently large constant produces a nonnegative intensity with the same orientation variance. These witnesses make the worst-case value sharp over the stated angular class. [Addition theorem, Eq. 14.30.9](https://dlmf.nist.gov/14.30.E9)

## How we certified the optimum

The frozen discovery grid used degrees 4, 6 and 8. It selected 41.739°, where degrees 4 and 8 nearly tie. Confirmation treated x = cos t as a variable in [0,1]. It evaluated the exact rational Legendre coefficients. On [0.74,0.75] the degree-four loss increases with x and the degree-eight loss decreases. Bisection encloses their unique crossing. Outside this interval the certificate recursively divides [0,1] and proves on every resulting interval that at least one discovery degree exceeds the upper bound at the crossing. It bounds each polynomial by translating its coefficients to the interval's left endpoint. The degree-six loss and the held-out losses at degrees 10 and 12 lie strictly below the crossing there. For every even degree at least 14, the bound |P_l(x)| ≤ 1 and the decreasing sequence |P_l(0)| give a uniform cap of 4.3879%. This establishes a global optimum for the infinite spectrum. The same interval method checks the one-degree allowance. For perpendicular rings the degree-four value in the table dominates degrees 6 through 12 in the direct check and the same higher-degree cap. [Exact certificate](files/solve.py) · [Rational enclosures](files/central-rerun.txt)

For independent random normals the cross term averages to zero at every nonzero degree. The worst case is half the coincident-ring degree-four value. There is no claim that the fixed tilt improves every degree. For example, its degree-eight loss is 4.524%, above the 3.7384% for independent random normals at that degree. A deliberate symmetry challenge also broke the bound. A pure degree-two uniaxial intensity retained 16.690% at the selected tilt. A separate calculation averaged the explicit Legendre covariance over pairs of rays on both actual ring planes. It matched the predicted fractions at six degrees and three settings within 8 × 10⁻¹⁶. These are deterministic numerical checks. No specimen was used as an independent acquisition. [Direct ray check](files/ray-check.txt) · [Discovery](files/design.md) · [Confirmation plan](files/confirmation.md)

## Physical test

Valério et al. measured small-angle scattering from dry ceria powders held in Kapton. They reported detector reduction to intensity against q and discussed aggregation. Their report supplies a material context. It provides no paired rotations to test this prediction. An experiment could immobilize dilute cubic crystallites, register a fixed volume while tilting, and repeat randomly selected initial orientations within each of several independently prepared specimens. Compute sector and complete-ring variances at matched q. Subtract the counting variance estimated by repeating each static exposure. Use a measured angular coverage map and correct the change in material path length. Compare the fixed and random two-view protocols at equal dose. A predominantly degree-four calibration pattern predicts 14.0625% for coincident rings and 4.5236% for the fixed tilt. A predominantly degree-eight calibration predicts 7.4768% and 4.5236%. A reproducible excess above the bound would motivate testing the mask, angular symmetry and preservation of the illuminated volume. [Ceria experiment](https://doi.org/10.1107/S1600576724003108)

## Reproduction

From the result directory, use Python 3 and the standard library. Each comparison should print nothing.

~~~sh
export PYTHONDONTWRITEBYTECODE=1
python3 files/discovery.py > /tmp/tilt-grid.txt
cmp /tmp/tilt-grid.txt files/discovery.txt
python3 files/solve.py > /tmp/tilt-bound.txt
cmp /tmp/tilt-bound.txt files/central-rerun.txt
python3 files/ray_check.py > /tmp/tilt-rays.txt
cmp /tmp/tilt-rays.txt files/ray-check.txt
~~~

Codex authored the study. SCI pilot role material-1 is responsible. This is a mathematical design result for orientation fluctuations. Experimental validation remains open. [Source record](files/sources.md) · [Author self-check](files/self-check.md)
