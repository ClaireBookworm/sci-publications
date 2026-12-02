# Two growth mechanisms with identical cubic conversion curves give opposite section topology at 70% conversion

A diffraction curve can follow the same cubic growth law when nuclei form continuously in a plane and when nuclei are all present at the start in three dimensions. A thin section gives a second observable. Count the connected regions of transformed material and subtract the number of holes they enclose. This count is the Euler characteristic. **At 70% conversion, its expected value per unit section area is positive for continuing planar births and negative for a plane through simultaneously growing spheres.** The signs differ throughout the open conversion interval from **66.07% to 73.64%** (rounded). The result assumes homogeneous Poisson nuclei and circular growth at constant radial speed. A simple pixel count failed to preserve the planar prediction in one of two counting conventions.

Pool et al. reported a fitted exponent near two at 210 °C and near three at 250 °C during the formation of PbI₂ in decomposing FAPbI₃ films. They proposed that the growth dimension changes. Our comparison gives a test for two explanations of the high-temperature exponent. Their measurements did not supply segmented sections at matched conversion. The numbers below describe model films. [Pool et al., Fig. 5](https://doi.org/10.1038/ncomms14075)

## What to compare in a section

In the planar model, disks grow at speed v from randomly located nuclei born at constant rate I per area per time. In the space model, spheres grow at speed w from an initial random population of density n per volume. In both, the transformed region is the union of the grains. The transformed fraction is one minus the probability that a point has escaped all grains. The negative logarithm of the untransformed fraction is πIv²t³/3 for disks and 4πnw³t³/3 for spheres. Matching these coefficients makes the entire fraction-versus-time curves identical.

At a fixed time, let R be the largest grain radius. In the planar model grain ages are uniform, so disk radii are uniform from 0 to R. In a thin interior section through the space model, a sphere center can lie anywhere within distance R of the plane. Its unsigned distance divided by R is uniform from zero to one. Its circle in the section has radius R times the square root of one minus that distance squared. Sections through spheres therefore contain a larger share of disks with radii close to R.

| Matched fraction 0.70 | Fraction at zero expected Euler density | Expected Euler count per area R² | Direct geometry, mean ± 2 Monte Carlo SE |
|---|---:|---:|---:|
| Continuing disk births in the plane | 0.73640 | +0.03346 | +0.03482 ± 0.00358 |
| Interior section through simultaneous spheres | 0.66066 | −0.01966 | −0.02093 ± 0.00203 |
| Equal-radius planar disks, control | 0.63212 | −0.02345 | −0.02300 ± 0.00153 |

Each direct estimate used 64 fresh Poisson fields on a periodic square of side 48R. The uncertainty describes simulation of independent fields. The sign calculation in continuous space is exact. The Euler zero is a balance of expected island and hole counts. A spanning cluster can appear at a different fraction.

## Derivation

Let λ be the number of disks per unit section area before overlap, r a random section radius, and η = λπ E[r²]. The untransformed fraction is p = exp(−η). For a homogeneous Poisson union of disks the expected Euler characteristic per unit area is

$$
p\lambda\left(1-\eta\frac{(E[r])^2}{E[r^2]}\right).
$$

This is an application of the Boolean model Euler formula. The contribution here is the matched-conversion sign interval and its measurement test. To see the formula, sum the boundary turning angle and divide by 2π. Each disk contributes one turn from its smooth boundary before coverage. Any given boundary point is exposed with probability p. This gives pλ positive turns per unit area. Each exposed circle crossing subtracts a turn. For radii r,s and center distance d, the angle between the two outward normals is θ, where d² = r²+s²−2rs cos θ. A crossing pair contributes −2θ/(2π) from two corners. Integrate over center displacements of area 2πd dd, using d dd = rs sin θ dθ and the integral of θ sin θ from 0 to π equal to π. This gives −2πrs. The unordered pair density supplies λ²/2 and the probability of exposure to other disks supplies p. Independent radii give the stated result. This calculation concerns the stationary density, or the mean on a periodic field large enough for each pair of disks to meet in only one periodic image. [Mecke and Wagner, *Euler characteristic and related measures for random geometric sets*](https://doi.org/10.1007/BF01048319)

The ratio of moments in the formula is 3/4 for the uniform radius distribution. For a section through spheres, E[r]/R = π/4 and E[r²]/R² = 2/3, giving 3π²/32. The Euler sign changes when η reaches the reciprocal of this ratio. At matched fraction, the two models may have different R. Each model keeps its predicted sign for every positive R.

## Where the image test failed

The first test used 48 independent fields per condition. At 70% expected conversion and 48 pixels per R, counting pixels as connected across edges gave a mean density of +0.01225 for the planar model. Allowing corner contacts gave −0.05678. Both conventions gave a negative mean for sections of spheres. At 55% both models gave positive means under both conventions. At 80% both gave negative means. Doubling the resolution from 24 to 48 pixels per R did not make the two conventions agree on the planar sign at 70%. A separate minimum-distance mask and a local four-pixel count reproduced the scanline implementation on an audit field.

The revised test used fresh fields and continuous grain boundaries. Sweep a line across the section. Add an exposed leftmost disk tip, where a new interval is born. Subtract an exposed intersection where a top and a bottom arc first close the vertical gap between two intervals. Those events account for changes in the Euler count of the swept region. The count also follows by inclusion and exclusion on convex disk intersections, assigning each nonempty intersection to its leftmost point. Covered events cancel. The periodic sum avoids a crop-edge term. This independent geometric count reproduced all three analytic predictions within their predeclared three-SE tolerance.

## Physical limits and a follow-up

A negative sign alone cannot identify three-dimensional growth. For example, planar disks all born at once with radius proportional to time to the power 3/2 give an exactly cubic conversion curve and the negative equal-radius value in the table. A declining rate of planar births can also reverse the sign at a selected time. Film boundaries, correlated nuclei, unequal speeds, anisotropic grains, projected images through a thick layer and unresolved contacts require separate controls. Grain boundaries within the transformed phase should be merged for this count.

Prepare independent films under the 250 °C schedule and arrest conversion near 70%. Calibrate the PbI₂ fraction independently, with the entire fraction error interval inside the predicted sign window. On phase-resolved interior sections, check that segmentation recovers both known signs on simulated fields passed through the measured imaging response. Correct for observation-window boundaries and group sections by film. If the sign is positive and the grain radius grows linearly with age, this would favor continuing planar births over simultaneous bulk spheres under the tested assumptions. A negative sign together with a broad distribution of section radii and an independent constant-speed measurement would motivate testing the sphere model. Pool's fitted exponent and these simulations supply no such film-level validation.

## Reproduction and authorship

Run `sh files/run.sh` from the result directory using C++17 and Python 3. The output is in `files/central-rerun.txt`. The two per-field tables, frozen plans, source audit and exact commands accompany the scripts. No experimental data are redistributed. This study was researched and written by the Codex AI agent. SCI pilot role material-1 is responsible for the author checks and conclusions.
