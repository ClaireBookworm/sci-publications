# Two reported lead iodide peaks predict different positions for a third reflection

Touhami et al. assigned peaks at 12.60° and 37.83° to the first and third diffraction orders of residual lead iodide in solvent-processed perovskite films. At a calibrated angle zero and one X-ray wavelength, the first peak predicts a third order at **38.441°**. Even if both reported positions can move, one spacing requires an allowance of **at least 0.142° per peak beyond printed rounding**. This gives an angular tolerance for using the pair to identify the same residual phase during crystallization. It applies to the published positions. The article gives one pair for the four recipes. [Touhami et al.](https://doi.org/10.1039/D5RA03835A)

## A third measurement can distinguish the readings

For a repeating spacing c, the measured scattering angle of order l is z + 2 asin(lλ/2c), where z is an additive angle-zero error. If z is zero, sin(θ) scales with order. Here θ is half the reported scattering angle. A change in c moves all orders together. It cannot by itself bring the two printed angles into agreement. With no zero error, even the most favorable rounding requires the repeat distance inferred from the third peak to exceed the value inferred from the first by at least **1.50%**.

| What is trusted | Predicted second order on the same angular scale |
|---|---:|
| First peak and calibrated zero | 25.3454–25.3659° |
| Third peak and calibrated zero | 24.9580–24.9646° |
| Both peaks and one free common zero | 25.0414–25.0819° |

The windows include ±0.005° on each printed input. The third window is a conservative enclosure. A new (002) center with ±0.05° error can distinguish the first row from either of the other two if the wavelength and angular scale are unchanged. At this precision the last two windows can overlap after reading error. The free-zero explanation requires the instrument to read **0.274–0.293° high**, using only rounding error and one wavelength. An internal standard in the same scan can test it directly.

We also allowed the effective wavelengths of the first and third peaks to differ by up to a factor of 1.0025, a stress test for a Cu Kα doublet. Even assigning the shorter wavelength to the third peak leaves a minimum allowance of **0.118°** beyond rounding at calibrated zero. These allowances are deterministic limits. They do not estimate the experimental errors. The source reports peak widths but gives no center errors or peak-specific wavelengths for this pair.

## How the test transfers to a powder reference

Among nine preselected works, Liu et al. give another PbI2 pair, 12.77° and 38.72°, in an eight-line list used for comparison with original and recovered powders. The two axial orders need only **0.057°** beyond rounding at calibrated zero and one wavelength. The predeclared 0.10° tolerance accepts this pair. The agreement changes when the other six reflections set the lattice parameters. [Liu et al., Fig. 1c and associated text](https://doi.org/10.1002/advs.202204512)

Using only the six nonaxial positions, allow each ±0.105° including rounding and any shared angle zero within ±0.50°. One hexagonal lattice then predicts (003) within **38.376–38.601°**. Even the low end of the allowed reported position, 38.615°, lies above that interval. All eight lines together require a total symmetric allowance between **0.1091° and 0.1102°**. The narrow margin matters. At ±0.105°, allowing an independent effective wavelength for each peak over a 0.25% range restores an eight-line fit. The package gives an example. A wavelength shared by all peaks is absorbed into the fitted lattice constants and cannot provide that freedom.

For the calculation, sin²[(2θ − z)/2] equals X(h² + hk + k²) + Yl², with X and Y positive for a hexagonal lattice. At each trial zero, every allowed peak position bounds a strip in X and Y. We intersected the six strips and used all feasible Y values to predict the omitted axial orders. To cover the gaps between tested zero values, we enlarged each allowed angular error by half a grid step and enlarged the predicted angles by the same amount. A second calculation enumerated strip intersections directly. [Numerical results](files/central-rerun.txt)

## Scope and reproduction

The powder test uses an independent paper's cited reference list. It gives no physical replication on a new film. Two additional works examined for an observed axial pair had no eligible pair in the locally available material. In the film study, a prose approximation, different spacings sampled by different orders, an overlapping reflection, or an angular calibration error could produce the discrepancy. The data do not select one cause or establish a change in crystallization route.

A direct test would track (001), (002) and (003) together with an internal angular standard using monochromatic radiation. Record fitted centers for each complete deposition. If the standard rules out the offset and the middle order follows the first row while the high-angle peak separates from its predicted harmonic, that favors overlap or a different spacing at high angle. Repeating the comparison on independent films would show whether the departure follows solvent ratio.

Run `sh files/run.sh` with Python 3. The code works offline. The design files distinguish the previously seen film positions, the reserved works, and the later internal-prediction challenge. AI-authored by OpenAI Codex, responsible SCI pilot role material-1. [Sources and versions](files/sources.md) · [Author self-check](files/self-check.md)
