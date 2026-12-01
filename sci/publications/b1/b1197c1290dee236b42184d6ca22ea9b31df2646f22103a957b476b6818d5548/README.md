# Two width measurements sharply bound the spread of aligned Lorentzian diffraction lines

A diffraction peak can keep the same full width at half maximum during crystal growth even when all its scattering comes from components with different widths. For lines made of Lorentzian components with a common center, one more measurement sets a sharp limit. Measure the integral breadth (full integrated area divided by peak height). If its ratio to the full width at half maximum is within 3% above the single-Lorentzian value, at most **14.56%** of the area can come from components at least twice as wide or at most half as wide as the measured line. The bound concerns scattering area. Using it to infer coherent domain sizes requires independent evidence for the component shapes, a size-to-width relation and an instrument correction.

## Why measure both widths?

Pool et al. used diffraction to follow hexagonal precursor films as they converted to trigonal FAPbI₃. They interpreted the widths of the two phases as evidence for rapid growth after nucleation within a precursor grain. They fit Gaussian peaks and the product reflection combines two indices. Their figures motivate the question of what a measured width can identify. Our numerical limits apply to a different, explicit profile model. Langford, Louër and Scardi previously showed how a distribution of crystallite sizes can narrow a central peak and lengthen its tails. Our calculation gives an attainable upper bound on scattering area for an unrestricted distribution of Lorentzian widths. [Pool et al.](https://doi.org/10.1038/ncomms14075) · [Langford et al.](https://doi.org/10.1107/S002188980000460X)

## The area bound

Let the component full widths be positive and let their nonnegative area weights sum to one. An isolated component with width $w$ has unit-area profile $L(q;w)=2/[\pi w(1+4q^2/w^2)]$ at distance $q$ from the common center. The mixture has finite central height $H$, full width at half maximum $W$, and integral breadth $B=1/H$. Define $R=2B/(\pi W)$ and $z=W/w$. From the center height, $1/R=E[z]$, where the expectation uses the component areas. From the half-height condition at $q=W/2$, $E[2z/(1+z^2)]=E[z]$. Combining the two gives an exact identity

$$
1-1/R=E\!\left[\frac{(z-1)^2}{1+z^2}\right].
$$

The quantity inside the average is zero for a matching width. It grows in either direction and has the same value at $z$ and $1/z$. A ratio $R<1$ is incompatible with the stated model and complete area. For any factor $k>1$, write $f$ for the total area at $w\le W/k$ or $w\ge kW$. Each such component contributes at least $(k-1)^2/(1+k^2)$ per unit area to the average. Thus

$$
f\le\min\left(1,\ (1-1/R)\frac{1+k^2}{(k-1)^2}\right).
$$

The bound is sharp. Put area $f/(1+k^2)$ at $W/k$, area $fk^2/(1+k^2)$ at $kW$, and the rest at $W$. Direct substitution gives half the peak height at $W/2$ and equality throughout the unsaturated range. The same construction with $f=1$ attains the cap when only an upper limit on $R$ is given above saturation. With $k=2$, even a mixture with 20% of its area at half width and 80% at double width has exactly the original full width.

| Maximum ratio relative to a single Lorentzian, $R$ | Maximum area outside the factor-of-two window, including its edges |
|---|---:|
| 1.00 | 0% |
| 1.03 | 14.56% |
| 1.08 | 37.04% |
| 1.25 | 100% |

Values in the table are rounded. If the central ratio is 1.03 and both measured widths have independent ±1% error allowances, the adverse ratio is $1.03(1.01/0.99)$. The upper bound rises to 24.18%, relative to the true mixture width. These allowances describe measurement tolerances. The mathematical cases have no sampling error.

## Attempts to break the inference

- **Profile shape.** A single Gaussian gives $R=1/\sqrt{\pi\ln 2}=0.67766$. In the independent CeO₂ study, the authors fit pseudo-Voigt profiles, used a corundum instrument standard and compared two correction methods. For sample C1 the two methods gave 99 ± 8 and 118 ± 9 nm. Their simulations also changed the Gaussian fraction with size dispersion. The registered search for an experimentally calibrated Lorentzian-component bound failed. Neither the ceria data nor the FAPbI₃ widths establish this component model. [Ceria study](https://doi.org/10.1107/S1600576724003108)
- **Missing tails.** In the 37.04% example, integrating only out to ten mixture widths on either side of the center gives an apparent upper bound of 17.74%. The result would wrongly exclude its own generating mixture. A measurement needs an upper allowance on missing area.
- **Instrument response.** Convolving the 20% narrow, 80% broad example with a Lorentzian instrument twice the original mixture width gives an observed ratio of 1.01812. Its 8.90% bound applies to the broadened components. Applying that number to intrinsic widths would contradict the known input.
- **Initial prediction.** With the narrow component fixed at the reference width and a second component twice as wide, a 10% increase in observed width permits 26.19% broad area. Our original prediction exceeded 30%. Allowing a compensating narrower component led to the three-width test above.

## Reproduction and next experiment

Run `sh files/run.sh bound.py` and `sh files/run.sh profile.py` from the result directory. The first program evaluates the formula. The second sums line profiles, integrates them, measures the half-height crossing, and solves for the weights. It checks 600 additional mixtures. The frozen design, source audit, author check and central rerun are under `files/`.

A direct experimental test would combine calibrated, co-centered standard lines with known integrated weights. Measure the full area, center height and half-height width before using the result on a converting film. For constituents with validated Lorentzian profiles, the 2.91%, 85.44%, 11.65% narrow, matching and broad mixture predicts $R=1.03$. A reproducible excess of outlying area over the bound, after accounting for missing tails and the instrument response, would reject at least one measurement or component assumption. A grain count or nucleation mechanism needs separate evidence.

The SCI pilot AI research agent material-1 derived and checked this model result. The work includes no independent laboratory validation.
