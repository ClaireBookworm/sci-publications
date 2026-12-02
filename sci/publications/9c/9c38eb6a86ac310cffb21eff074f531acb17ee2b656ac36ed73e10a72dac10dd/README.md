# Three section images near 21% conversion can distinguish growing spheres from constant-speed planar disks in a cubic growth model

A plane through expanding spheres shows new circles even when every nucleus was present at the start. In fact, the number of sphere centers that first reach the plane per unit area per unit time has constant expectation. Planar disks born at a constant rate also appear this way. Both mechanisms can give the same cubic conversion curve. Neither the conversion curve nor the rate of first geometric contact settles which mechanism acts. The *radii of the same isolated circles at three times* give a different prediction.

With three equally spaced images at one half, three quarters and one times the final growth time, the expected number of isolated tracks that distinguish the two constant-speed models peaks at **20.92% final conversion** under the design below. A square field 48 final sphere radii wide gives 4.66 such tracks on average at 21%, compared with 0.39 at 70%. Of 256 independent model fields at 21%, 253 contained at least one. This is a prediction for a section experiment. Pool et al. measured diffraction during the decomposition of FAPbI₃ to PbI₂ and interpreted an exponent near three at 250 °C as evidence for roughly three-dimensional growth. Their experiment supplies the physical question. It did not measure these section tracks. [Pool et al., Fig. 5 and Methods](https://doi.org/10.1038/ncomms14075)

## A three-image test

Take a fixed, thin interior plane. Assume simultaneous spherical growth with constant speed from a homogeneous Poisson population in space. A planar rival has constant-rate Poisson births of disks with constant radial speed. Overlap gives the union of transformed regions. The negative log of the untransformed fraction is proportional to time cubed for both models, by integrating disk area over birth times or by multiplying sphere volume by initial center density. A slab of centers of thickness twice the sphere speed times elapsed time has reached the observation plane, so the geometric contact rate is also constant. Contacts hidden by other grains will alter the observed birth count.

Let the final sphere radius R and final time both have numerical value one. A sphere center at absolute height h above or below the plane has section radius r(t) = √(t² − h²) after t reaches h. A planar disk has radius linear in time after birth. For true radii a, b, c at the three times, set D = 2b − a − c. A straight line has D = 0. For measured radii, D above four times the maximum absolute error e excludes every straight line. To guarantee this decision for *every* allowed reading of a true track requires D > 8e. This threshold is sharp. The line through the first and last true radii, shifted by D/4, has maximum error D/4. Two independent bounded-error descriptions can bridge a distance of 2e. The equatorial section has D = 0 and provides a control.

Set e = 0.01R, require a true first radius of at least 0.10R, and require the entire section circle to be separate from all other circles at the last time. Monotone growth then guarantees separation at the earlier times. The two radius gates select absolute heights from just above 0.440824R to 0.489898R inclusive (rounded). D increases with h because the height derivative is h times the second difference of the convex function 1/√(t² − h²) at the three times. These are *design* gates for computing yield. An observer need only measure radii and apply the measured D threshold, after calibrating visibility and error. Apparent births alone and a single changing radius with no speed assumption each remain ambiguous.

## When enough isolated tracks survive

Write f for the expected final fraction and η = −log(1−f). Final section centers form a planar Poisson process of density 3η/(2π) in units of R. The absolute height is uniform from zero to one. A random other section disk has radius s with mean π/4 and mean square 2/3. For a candidate disk of radius r, the mean area in which another center would spoil its track is π E[(r+s)²]. Hence its isolation probability is exp(−η A), with A = (3/2)(r² + πr/2 + 2/3). This uses the void probability for the other independent Poisson centers. Multiplying by the candidate density and integrating over eligible heights gives expected count

$$
48^2\frac{3\eta}{2\pi}\int_{h_{\min}}^{h_{\max}}e^{-\eta A(h)}\,dh .
$$

Each integrand with the leading η peaks at η = 1/A. The derivative is positive below the smallest such value and negative above the largest. Within that range all second derivatives are negative, since ηA < 2 there. This gives a unique maximum. Upper and lower endpoint sums for its derivative put the maximum between fractions 0.20923709 and 0.20923848. The extra digits check the calculation. The model assumptions set the physical precision.

| Final conversion | Expected isolated tracks | Simulation mean ± field SE | Fields with a track (95% Wilson interval) |
|---|---:|---:|---:|
| 21% | 4.662 | 4.613 ± 0.134 | 253/256 (96.6–99.6%) |
| 60% | 0.998 | 1.020 ± 0.063 | 162/256 (57.2–69.0%) |

The independent unit was an entire periodic field. There were no rejected fields. A second count required a gap of at least 0.04R between boundaries. At 21% the predicted count was 4.444 and the simulation gave 4.461 ± 0.132. At 60% the corresponding counts were 0.829 and 0.863 ± 0.057. Uncertainties in the table measure simulation sampling only. We counted geometry directly. Exposure duration, optical blur, surface relief and section drift require separate calibration.

## What changes the best time

The exact maximum above compares fields 48R wide and holds relative resolution fixed. In a second test we kept the actual microscope field, error and minimum radius fixed at their 21% settings and varied the final time in one material. Among the eight tested endpoints (8, 12, 16, 21, 26, 32, 40 and 55%), 21% still gave the largest predicted yield. Our forecast that the best tested fraction would shift earlier by at least three percentage points failed. At 12% and 26%, the new field means were 3.383 ± 0.116 and 4.293 ± 0.124. The predictions were 3.304 and 4.512. There is no continuous optimality claim for this fixed-microscope grid.

There is a useful limit. Hold the physical field width fixed but improve the absolute radius resolution and detection floor in proportion to R at each earlier time. The projected center count then scales as η to the power 1/3, so each height peaks at η = 1/(3A). The best final fraction lies between 7.42% and 7.65% (bounds rounded outward). Early images only gain this advantage if the smaller circles can be measured at the corresponding precision.

## A planar slowdown can imitate curvature

A planar disk that grows faster during the first interval than the second can match one curved track exactly. For h = 0.485R the two required speeds are 1.8021 and 1.2097 in units of the sphere speed. If each disk can change speed independently, even many tracked grains cannot rule out this explanation from these three radii.

If all planar disks instead share a time-varying speed, up to a separate positive multiplier for each disk, then (b−a)/(c−a) must be common across tracks already present at the first time. For two sphere tracks at heights 0.10R and 0.485R, we allowed each competing predicted radius to differ from its true sphere value by up to 2e. At e = 0.01R the two possible progress intervals overlap. At e = 0.005R the first is [0.4621, 0.5413] and the second [0.5718, 0.6249]. Thus the finer precision distinguishes even a shared planar slowdown for these two specified tracks. These are design examples. The simulated field success rate applies only to the constant-speed comparison.

A physical test needs a stable interior imaging plane, enough film thickness to avoid truncated grains, and independent films. Calibrate radius error and the detection limit on isolated circles through the actual imaging system. Establish the conversion clock independently, register all three images to the same locations, and retain whole films for uncertainty. Look for a track with measured D > 4e; then test whether different persistent grains admit a common fractional progress. A reproducible excess in the first test favors out-of-plane growth over constant-speed planar disks. Failure of the common-progress test would also challenge a shared planar slowdown. Thin-film confinement, anisotropy or grain-specific speed changes would need other measurements.

## Reproduction and authorship

Run `sh files/run.sh /tmp/tracks-base.csv /tmp/tracks-fixed.csv` from the package root with Python 3. The two output paths must be writable and distinct. Compare stdout with `files/central-rerun.txt` and the two tables with `files/fields.csv` and `files/fixed-fields.csv`. The registration, source record and author checks are included. Codex AI performed the research and wrote this report. SCI pilot role material-1 is responsible for the work. All confirmation fields are simulated.
