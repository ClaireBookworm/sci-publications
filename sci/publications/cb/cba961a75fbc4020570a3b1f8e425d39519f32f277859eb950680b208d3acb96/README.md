# A 1.5 µm ridge over 5 µm puts at least 24.28% of a conformal skin outside a 15° tilt cone

A crystal plane that follows a wrinkle must tilt as the surface climbs and falls. A crystal plane that stays parallel to the substrate can remain level through the same relief. We derive a test that uses the height and width of a ridge, even when the shape of its walls is unknown. At a height of 1.5 µm above both ends and a width of 5 µm, at least **24.28% of the surface area** must tilt more than 15° from horizontal. The same fraction applies to a selected crystal-plane normal outside a cone about the substrate normal if that plane follows the surface and contributes equal corrected diffraction intensity per unit true area.

Datta and colleagues observed micron-scale relief and preferential (100) orientation in mixed-halide perovskite films. They report some features as large as 1.5–2 µm and widths of order 2–5 µm. We chose a prospective pair of dimensions from these scales. The article supplies no pole measurement on a ridge independently verified to have that pair. [Primary article](https://doi.org/10.1038/s41467-025-57010-6)

## Geometry

Consider a straight ridge with the same profile along its length. Measure its full projected width from one valley to the other. Call this width W and the crest height above the higher end H. The surface area per unit ridge length equals the arclength of the profile. Write α for the absolute tilt of each part of the profile and ds for its length. On a profile without overhangs, the horizontal advances add to W and the absolute vertical changes add to at least 2H. Extra peaks or dips only increase the latter sum.

Set r = 2H/W. The arclength average of sin α − r cos α must be at least zero. This expression increases with tilt from 0° to 90°. At or below the cone angle θ its maximum is −d, where d = r cos θ − sin θ. Above the cone its maximum is b = sin β − r cos β, where β is the largest allowed wall angle. Use β = 90° if no slope limit is known. If the fraction above the cone is p, the average is at most −(1−p)d + pb. Thus

* If r ≤ tan θ, a straight-sided roof with tilt arctan r fits inside the cone. The floor is zero.
* If r > tan θ, at least p = d/(b+d) must lie outside, provided the ridge is feasible at the allowed wall angle.

The second bound is sharp. Build each half of a symmetric ridge from a segment at θ and a segment at β. Adjust their lengths to supply half the width and all the height. These segments attain both maxima in the proof. If a profile must be a continuous single-valued height function, angles approaching 90° give the stated uncapped infimum. The result includes asymmetric ridges and multiple peaks between the ends.

## What a measurement can distinguish

| Condition on the nominal ridge | Least fraction outside the 15° cone |
|---|---:|
| Uniform signal per unit true surface area, exact alignment | 24.28% |
| Same assumptions, wall tilt limited to 70° | 30.40% |
| Pole can deviate up to 5° from the local normal | 18.15% |
| Outside signal per unit area can fall to half the inside signal | 13.82% |
| Equal signal per unit projected area, unrestricted slope | 0% in the limit |

Each row changes one assumption. For pole misalignment, count the surface normals beyond 20°. For an intensity penalty of one half, a geometric fraction p guarantees a measured fraction p/(2−p). In the projected-area case almost vertical walls can carry the relief on arbitrarily little projected width. As a separate dimensional sensitivity check, heights of 1.35–1.65 µm and widths of 4.5–5.5 µm give sharp geometric floors from 17.72% to 31.01%. These are deterministic limits.

A future experiment could measure a complete ridge profile and record a local, variant-resolved (100) pole distribution over the same footprint. Use a tilt standard to verify recovery outside 15°, correct for angular coverage and illumination, and repeat on separately deposited films. If a measured upper bound on the tail were 5% at the nominal geometry, a conformal layer could contribute **at most 20.59%** of the corrected signal under the first row's assumptions. This follows because other material can only add intensity to the tail. The remaining signal could come from a deeper layer or from crystallites whose plane orientation differs from the local surface. An intensity share cannot by itself determine their volume. A broad diffraction spot covering many ridges needs geometry over the whole sampled area. A ring segment or a peak width alone does not give the required pole fraction.

## Checks and reproduction

Run `sh files/run.sh` with Python 3. The script uses the standard library. A second calculation builds profiles from pairs of facets on a grid of angles and sums their lengths directly. On the nominal geometry and four reserved model geometries its values agree with the formula within 0.0000002. The flat case yields zero, and all the facets of a straight-sided nominal roof exceed 15°. A separate challenge introduced extra peaks and asymmetric flanks in 2,000 synthetic profiles. No profile broke the bound. These are checks of the geometry. Independent physical confirmation remains open.

The package contains the frozen design, source record, executable checks and central rerun. AI research and writing by OpenAI Codex, SCI pilot role material-1. The self-check is an author check.
