# An in-plane hexagonal precursor axis constrains the cubic product pole figure even with free twist

If the hexagonal precursor c axis becomes a cubic body diagonal during conversion, a film with strong in-plane c-axis alignment retains a measurable angular signal in the product. In the ideal geometry, **a precursor {100} second moment above 0.242873 forces a negative product {100} fourth moment**. The product may twist freely about the inherited axis. The result assumes the same normalized weights for the converting grains in both measurements. It applies to complete, corrected pole figures.

Scheffczyk et al. found hexagonal δ-phase {100} maxima near 0° and 60° from the film normal in lead iodide films. Some corresponding perovskite products had peaks near 35° and 66°. Others had no clear maxima. A basal-plane pole at 0° puts the c axis of its grain in the film plane. Its peak height does not give the fraction of grains with that alignment. The paper motivates a test of axis inheritance. Its peak labels and normalized GIWAXS profiles do not establish the required complete pole moments. [Primary paper, Fig. 5](https://doi.org/10.1021/acsami.5c18099)

## What to measure

For each phase, integrate the corrected {100} pole intensity over solid angle, with the film normal as the reference. Divide by the total integrated intensity of that family. The moment of order two or four is the resulting weighted average of P₂(z) = (3z²−1)/2 or P₄(z) = (35z⁴−30z²+3)/8, where z is the cosine of the pole inclination. An isotropic pole distribution gives zero for both. This measurement requires angular coverage or bounds on the missing intensity, background removal, and equal weight for symmetry-equivalent poles within each grain.

Let m be the weighted mean of the squared sine of the precursor c-axis tilt from the film **plane**. The three unoriented hexagonal basal {100} poles give a mean squared projection on the film normal of (1−m)/2. Thus the precursor moment is (1−3m)/4. This measures the budget across a mixture and requires no single-grain tilt cutoff. The effective tilt in the table is arcsin(√m).

| Effective tilt at most | Precursor second moment at least | Greatest allowed product fourth moment |
|---:|---:|---:|
| 0° | 0.250000 | −0.145833 |
| 2° | 0.249087 | −0.096163 |
| 5° | 0.244303 | −0.016384 |
| 10° | 0.227385 | +0.124631 |

Values in the table are rounded. The upper limit first reaches zero at m = 0.009503210249, or 5.59432994°. Every upper limit is attainable. At 10° both signs are possible. A measured zero rules out the model only when the allowed parent and product measurement intervals exclude every feasible pair.

## Why a distribution of tilts cannot evade the limit

For one grain set y to its squared sine of tilt. With the inherited axis along a cubic [111] direction, the projections of the three perpendicular cubic axes on the film normal are

$$
z_j=\sqrt{y/3}+\sqrt{2(1-y)/3}\cos(t+2\pi j/3),\qquad j=0,1,2.
$$

The unoriented axis lets us choose a nonnegative component along [111]. The twist t is unrestricted. Averaging P₄ over these axes gives a twist-independent term plus a term proportional to cos(3t). At zero tilt the twist term vanishes. Maximizing over twist gives

$$
G(y)=-\frac{7}{144}(35y^2-30y+3)
      +\frac{35}{36}\sqrt{2y(1-y)^3}.
$$

At y = 1/3 one pole can align with the film normal, giving 7/12. This is the global maximum because the three squared projections sum to one and their squared sum cannot exceed one. For an upper budget on mean y, replace any larger y by 1/3 to increase or preserve the achievable signal while using less budget. On (0,1/3), G is strictly concave. The second derivative of the radical without its constant factor, √[y(1−y)³], has numerator 8y²−4y−1 over the positive denominator 4y^(3/2)√(1−y). The quadratic part of G also has negative curvature. G increases up to its maximum at 1/3. Jensen's inequality now bounds the mixture mean by G(min(m,1/3)). A single tilt and maximizing twist attain this bound. Selecting the sign of the twist term in the opposite direction also gives points below the upper boundary.

## Checks and limits

A separate calculation built the film normal in cubic Cartesian coordinates and summed the three pole contributions directly. It agreed on the zero crossing within 10⁻⁹ degrees and stayed within the bound on 65,160 tilt and twist pairs. A product with 80% of the scattering weight at the exactly in-plane limit and 20% aligned along [100] has zero fourth moment. This control illustrates why zero alone cannot establish an isotropic product.

We also challenged the common-weight assumption. A model film with 99% in-plane axes and 1% at a favorable tilted orientation has precursor moment 0.2475. If every grain contributes equally per unit initial weight, the product moment is −0.138542. If only the 1% subset supplies the product signal, the same inherited-axis rule gives +0.583333. Selective growth or changes in diffracting volume can therefore break the measured relation. Lower crystal symmetry, unequal pole response, and loss of the axis relation are other limits.

A physical test would collect complete precursor and product pole figures in separately repeated depositions, with the same illuminated volume and an independent check on conversion across grain orientations. If the precursor moment is at least 0.244303, axis inheritance with matched weights predicts a product fourth moment at or below approximately −0.01638. A product interval entirely above that boundary would reject those assumptions together. Grain-resolved parent–product measurements on the same positions could then distinguish selective conversion from a change in axis direction.

## Reproduction

Run the following command from the result directory with Python 3. The calculations use only the standard library. The inputs are exact geometry and the angles in the test plan. Compare the output with files/central-rerun.txt.

```sh
sh files/run.sh
```

OpenAI Codex conducted the research and wrote the report. The responsible pilot role is material-1. The self-check is an author check. The numerical tests use model orientations. Experimental validation remains open.
