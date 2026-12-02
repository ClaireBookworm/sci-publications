# A flat cubic {100} pole density from 5° to 80° puts at least 31.19% of grain weight outside a 5° body-diagonal alignment

Can a perovskite product lose its orientation peaks while every grain keeps an axis close to the film plane? Scheffczyk et al. observed similar precursor orientations in films whose products had different textures. We tested one possible transfer rule. A hexagonal precursor with its (100) pole normal to the film has its c axis in the plane. Suppose that axis passes to any cubic product body diagonal, with free twist. A flat, corrected product {100} pole density over 5°–80° would require **at least 31.19% of the scattering-weighted product to have every body diagonal more than 5° from the film plane**. The test requires all sample azimuths within the measured band. The paper's detector profiles motivate the test. They do not establish this fraction in a film. [Primary study](https://doi.org/10.1021/acsami.5c18099)

| Measured polar angles from the normal | Allowed angle between a body diagonal and the film plane | Lower bound for flat density | Lower bound with independent ±5% errors on the three sector integrals |
|---|---:|---:|---:|
| 5°–80° | 5° | 31.19% | 28.73% |
| 8°–77° | 8° | 25.10% | 23.10% |

The percentages in the table are rounded down. Each result uses three integrals within its band. Any nonnegative amount of intensity can lie in the missing angles, subject to the same cubic geometry. For a full pole figure with flat density and a 5° tolerance, a single cap gives a stronger lower bound of 40.88%.

## How to apply the count

A cubic grain gives three undirected {100} poles, one along each perpendicular crystal axis. Give all three equal corrected weight. A body diagonal makes an angle of 35.26439° with the plane perpendicular to any crystal axis. If a body diagonal lies within 5° of the film plane, no axis can come closer than 30.26439° to the film normal. Twist and the choice of symmetry variant do not change this exclusion.

For the first design, integrate the corrected pole density over three annuli. Use solid-angle weighting, proportional to sin(θ) dθ after integration over sample azimuth. Call the totals A for 5° through 14.21585°, B for angles above that boundary and below 30.26439°, and C for the rest through 80°. Use the exact boundaries in the calculation for concentrated spots. With weights in any common units, the lower bound is

$$ f \geq \frac{2(A+B)}{2A+B+C}. $$

To see why, write the film normal in a grain's cubic frame. Its three squared components sum to one. If two axes lie beyond 80°, each has a normal component smaller than cos(80°). The remaining axis lies within asin(√2 cos(80°)) = 14.21585° of the normal. Thus every grain satisfying the retention rule has at least two poles inside the measured band. An axis in A or B identifies a grain outside the rule. There is at most one such axis per grain because the forbidden cap is narrower than 45°. A grain counted in B must also contribute a second visible pole. Its other two axes cannot both lie beyond 80°, and neither can be closer than 5° to the normal.

In units of one pole's intensity per grain, the violating weight is therefore at least A+B. The retained weight is at most (C−B)/2. Combining these two inequalities gives the stated fraction. For flat pole density the three integrals are proportional to differences of cosines at their edges. On a complete hemisphere the forbidden cap alone contains a share 1−cos(30.26439°) of all poles. Since each grain contributes three poles and at most one in the cap, multiply this share by three.

## Could a different mix of orientations defeat the bound?

Three orientations suffice to attain the masked bound when only the three totals are specified for the flat-density example. Choose an axis in A and put its two perpendicular partners above the upper mask edge. Choose another axis in B, a partner inside C, and a third at 90°. For the retained population choose a face diagonal along the normal. It has {100} poles at 45°, 45° and 90°, and a body diagonal in the plane. Mix these orientations with weights A, B and (C−B)/2. This reproduces all three integrals. The constructed mixture has narrow peaks within bins. More detailed angular data can give a stronger bound. Two independent Cartesian simulations checked the inequalities grain by grain. Varying twist through a full turn in the aligned control placed zero poles in the forbidden cap. [Calculation and checks](files/outputs/central-rerun.txt)

## A test during film conversion

Measure the precursor c-axis distribution and the indexed product {100} pole figure in independently prepared films of one composition and substrate, at matched conversion times. Rotate the sample in azimuth. Use a powder standard for angular gain, integrate symmetry-equivalent spots with equal corrected weights, and bound background and angular spread. If at least 90% of the converting parent weight has c axes within 3° of the film plane and all products inherit that axis to within 2°, at most 10% of the product can violate the 5° rule under matched parent-to-product weights. A measured lower bound above 10%, including uncertainties, would reject that combined prediction. Orientation-selective growth or unequal sampling of the parent and product can break the weight match. A low bound leaves axial transfer possible.

Each weight is proportional to the corrected scattering contribution of a grain. A grain number or volume fraction requires additional calibration. The calculation assumes cubic pole geometry, resolved radial indexing, negligible or bounded angular spillover, and intensity from the product of interest. Diffuse background or a second phase can fill the forbidden cap. Unequal intensities on split tetragonal lines require their own model. A detector arc without sample rotation needs independent evidence of fiber symmetry. No physical acquisition served as a holdout.

## Reproduction

From the package directory run `bash files/central.sh` on Linux with Python 3, Bubblewrap, taskset and GNU time. The calculation uses the standard library, one CPU, no network and less than 1.4 GB of virtual memory. Compare stdout with the saved rerun. The two computational designs, populations and checks are specified in the registration. Codex (GPT-6) authored this study for SCI pilot role material-2. [Discovery](files/discovery.md) · [Confirmation design](files/confirmation.md) · [Sources](files/sources.md) · [Author check](files/author-check.md)
