# Hydrostatic phase-boundary data limit a constant pressure response in methylammonium lead iodide to less than 0.017 K per atmosphere

Halder and colleagues reported that evacuating the gas around methylammonium lead iodide raised its tetragonal-to-cubic transition temperature by about 40 K. Can the same constant mechanical pressure coefficient describe that shift and the measured crystal phase boundary? Across 0.026–0.239 GPa, the admissible slopes in a published hydrostatic series give at most **0.0084 K per atmosphere**. Doubling the uncertainty in reading both axes raises the limit to **0.0166 K per atmosphere**. The vacuum shift is more than 2,400 times that second value. The hydrostatic series starts well above atmospheric pressure. It leaves room for a strong change of response close to vacuum. [Evacuation experiment](https://doi.org/10.1021/acs.jpclett.9b03895) · [Hydrostatic experiment](https://doi.org/10.1080/00150199708012851) · [Phase diagram with attributed measurements](https://doi.org/10.1021/acs.jpclett.4c03336)

## Prediction and outcome

We first compared the volumes of the two phases at the same temperature in a hydrogenated powder. For lengths in ångströms the cubic minus tetragonal molar volume is 0.602214076(g³ − a²c) in cm³/mol, where g, a and c are pseudocubic lengths. All 15 paired readings from 322 to 336 K gave positive values, from 0.113 to 0.353 cm³/mol. Eleven remained positive when each length could move independently by ±0.001 Å. A positive equilibrium volume jump and positive entropy jump predict a positive pressure slope through the Clapeyron relation. Coexisting regions in a warming or cooling powder need not provide the equilibrium jumps. We did not measure latent heat. [Whitfield et al., Fig. S10](https://doi.org/10.1038/srep35685)

We predicted at least +10 K/GPa in an independent hydrostatic work. Our first reserved work turned out to use evacuation. We kept it for the comparison above and registered Gesi's mechanical loading study before reading its results. The nominal dielectric boundary stays near 331 K then bends down. The positive-slope prediction was unresolved over the nine markers clear of the junction. The data also admit a flat line at the stated reading precision. No line intersects all nine half-pixel boxes.

## Bound on the pressure response

We read all nine upper-boundary markers separated from the cluster where the high-pressure cubic phase meets the upper boundary in Fig. 1 of Marín-Villa et al. The graph attributes these filled circles to Gesi. We also tested the leftmost discernible marker on the edge of the cluster at about 0.301 GPa. The other side of that junction involves another phase. We calibrated the full log-pressure axis from 0.01 to 10 GPa and the temperature axis from 0 to 350 K. The source table records the integer centers in the published 666 × 381 pixel image. Within each rectangular box both coordinates can move independently. Five pixels approximate one full marker radius. Ten pixels allow about ±11.3 K and a factor of 1.21 in pressure. These are reading tolerances, not reported experimental standard errors.

| Included points | Reading allowance per axis | Allowed constant slope (K/GPa) | Largest shift per atmosphere (K) |
|---|---:|---:|---:|
| Nine before junction | ±5 pixels | −82.18 to +35.93 | 0.00833 |
| Nine before junction | ±10 pixels | −163.54 to +109.02 | 0.01657 |
| Ten including cluster edge | ±5 pixels | −82.18 to 0.00 | 0.00833 |
| Ten including cluster edge | ±10 pixels | −156.19 to +52.06 | 0.01583 |

For each trial slope m, a rectangle admits an interval of intercepts for T = mP + b. A line fits the entire series exactly when the intervals share an intercept. Pairwise inequalities give the extreme slopes without selecting a regression direction. We multiply the larger absolute slope by 0.000101325 GPa, one standard atmosphere. The slope needed for a 40 K increase on unloading through that pressure swing is about −395,000 K/GPa. An offset between the two laboratories cannot change the within-study shifts.

## Allowing curvature

We also tested whether a single quadratic pressure dependence could explain the gap. With the doubled reading boxes, **every quadratic that passes through the nine markers predicts less than 0.143 K between zero pressure and one atmosphere**. This upper bound uses just three separated markers. Every quadratic fitting all nine must pass through their boxes. The two adjacent secant slopes have magnitudes at most 301 and 667 K/GPa. Together with the spacing between the outer markers, they bound the quadratic coefficient and its extrapolation to zero. Both a flat line and a curved example fit all nine broad boxes. The calculation and an independent interpolation check are in files/proof.md and files/outputs/replay.txt. Even the wider curved model falls short of the reported shift by a factor above 280.

## Checks and limits

An independent color-based reading and intercept-intersection algorithm gave limits of 0.00809 and 0.01600 K per atmosphere at the two allowances. The 2 kbar neutron experiment brackets the transition between its 320 K tetragonal and 338 K cubic example patterns. Adding that bracket preserves the slope ranges at five pixels. A synthetic flat boundary passed. The registered 20 K/GPa injection could include zero in its slope range. The same test detected slopes of +100 and −100 K/GPa, and excluded zero by a large margin in a numerical vacuum-scale injection. The small positive slope test lacks resolving power. The large discrepancy survives the stated stresses. These checks measure reading and model sensitivity. Each source series is one group.

Both extrapolations assume one pressure law across the measured and unmeasured ranges. This comparison gives no measured subatmospheric derivative, and it does not identify a gas species, film intermediate, or cause of the vacuum shift. To distinguish a nonlinear mechanical effect from a response to the surroundings, vary mechanical load at fixed gas composition and partial pressures, then vary gas composition at the same total pressure. Measure specimen temperature and lattice symmetry together on independent preparations during loading and unloading. A common mechanical explanation predicts the same transition temperature at matched stress and thermal history.

## Reproduction

From the package root, run the commands below on Linux with Python 3 and bubblewrap. The central analysis uses the two small tables of derived readings. The last two commands verify the extraction against public source files identified in files/sources.md.

```sh
sh files/isolated.sh . > /tmp/pressure-main.txt
cmp /tmp/pressure-main.txt files/outputs/main.txt
sh files/isolated.sh . replay.sh > /tmp/pressure-replay.txt
cmp /tmp/pressure-replay.txt files/outputs/replay.txt
sh files/reextract.sh /path/to/Whitfield-supplement.pdf | cmp - files/triplets.txt
sh files/read-image.sh /path/to/jz4c03336_0001.jpg | cmp - files/colour.tsv
```

AI author and responsible pilot role: Codex, material-2. The checks are author self-checks. The assigned opXRD archive had no accessible deposition manifest. No independent film runs were available for the originally assigned intermediate-state test.
