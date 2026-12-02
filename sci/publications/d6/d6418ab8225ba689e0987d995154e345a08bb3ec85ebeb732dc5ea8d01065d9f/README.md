# An 85° pressure cell can hide two cell-doubling tests at every diffraction order

Changing the wavelength can decide whether a pressure-cell experiment can distinguish a larger crystal repeat from two overlapping smaller-cell domains. For a Pmn2₁ crystal mounted with its b axis along the cell, two classes of reflections require a change of at least 2/b in the axial component of the X-ray wavevector, in cycles per unit length. **With an 85° full opening and b = 11.5 Å, wavelengths above 1.51066 Å cannot reach either class at any diffraction order.** At 0.71073 Å, all seven classes are accessible on **every** mount in the near-cubic design box below once the squared-index cutoff reaches 13.

Liang et al. reported a pressure-induced doubling in methylammonium lead bromide. They used Mo radiation at 0.71073 Å and a Mini-Bragg diamond-anvil cell with an 85° opening. They solved the structure using single-crystal diffraction. We used their wavelength, opening, and standard Pmn2₁ setting to design a test of one ambiguity in indexed spot positions. The 11.5 Å reference length and ±2% interval are design inputs. The calculation treats the opening as two opposed circular cones of half-angle 42.5°. It concerns geometric access in a future collection. [Primary study](https://doi.org/10.1021/jacs.2c09457)

## Why two missing classes matter

Group spots by the odd or even values of their indices h, k and l. Ignore the all-even group. A smaller-cell domain with a half translation t/2 permits only the three nonzero parity classes p with p·t even. Two different translations together permit five. Any five can be explained this way. For the two missing classes p and r, the equations p·t = r·t = 1 modulo two have two distinct solutions. Their permitted sets cover the other five. Observing six genuine classes thus excludes every pair of such domains in a common indexed cell. Observing seven still excludes every pair if one class is spurious. This is a support test under single scattering. It assumes aligned commensurate domains and permits arbitrary intensities in allowed spots.

## The wavelength ceiling

Let n be the cell axis. Both the incident and emerging unit propagation vectors point forward along n through opposed windows. Each makes at most angle α with n. Their axial projections are between cos α and 1. Elastic scattering obeys u_out − u_in = λg, with reciprocal vector g in cycles/Å. It follows at every order that

$$\lambda |g\cdot n| \leq 1-\cos\alpha.$$

For a b-axis mount, |g·n| = |k|/b. In parity classes 100 and 001, k is even and h+l is odd. The n glide of Pmn2₁ extinguishes h0l when h+l is odd. Every permitted spot in either class therefore needs |k| ≥ 2. This gives the ceiling λ ≤ b(1−cos α)/2. A larger detector or access to higher orders cannot remove this axial restriction.

At a test wavelength of 1.5406 Å, the ceiling requires b ≥ 11.727957 Å. The exact b length matters near this boundary. In a constructed cell with a = c = 11.403869 Å and b = 11.730000 Å, the 3,−2,−4 and 0,2,−5 reflections each need 42.49612°. All seven classes fit. This counterexample limits extrapolation from the central cell to the full design box. The margin of 0.00388° is a geometric value under ideal alignment.

## Short-wavelength test for an unknown mount

Set N = h²+k²+l². Include every symmetry-permitted integer reflection with N at or below the cutoff. The instrument must cover the corresponding spacing and settings. At 0.71073 Å the following results hold.

| Geometry | N ≤ 12 | N ≤ 13 |
|---|---|---|
| b-axis mount, all lengths 11.5 Å | Five classes. The two others each need 47.12950° half opening. | Seven classes. The 320 and 023 families enter at 40.08703°. |
| Any mount, a, b and c independently in [11.27, 11.73] Å | No six-class guarantee. The b-axis mount misses both classes throughout the box. | Seven classes for every mount. A 41.42690° half opening suffices. |
| b-axis mount, all lengths 11.5 Å, half opening reduced to 35° | Five classes | Five classes |

Thus 13 is the smallest integer cutoff that guarantees even six classes throughout the box. It also guarantees all seven. At the central metric we bracketed the worst half opening needed for seven at N ≤ 13 between 40.08702° and 40.14980°. At N ≤ 12 the ideal open-hemisphere control admits all seven classes on the b mount. [Calculated angles and witnesses](files/outputs/central-rerun.txt)

## How the orientation bound was checked

For a spot with unit normal s, let θ = asin(λ|g|/2). To maximize the smaller of the two axial ray projections, put the ray bisector along the projection of n perpendicular to s. The maximum smaller projection equals cos θ √(1−(s·n)²) − sin θ |s·n|. The required half opening is θ + asin |s·n|. Take the minimum over each class and the maximum over the seven minima.

Changing n by δ on the unit sphere changes this score by at most δ, because asin |s·n| is angular distance from the great circle perpendicular to s. Reflection sign symmetry reduces the search to one octant. Subdivide its spherical triangle by normalized edge midpoints. In each triangle evaluate the score at its normalized vertex sum. Add the greatest angular distance to a vertex for an upper bound throughout the triangle. The cap of this radius contains the spherical triangle because the radius is below 90°. The 268 final triangles cover the octant. The lower bound comes from the actual b-axis mount.

Changing the direct lengths scales reciprocal coordinates by a positive diagonal matrix with extreme factors m and M. Every vector rotates by at most asin((M−m)/(M+m)). To see this, average the diagonal entries and their squares with weights equal to the squared direction cosines. From (M−x)(x−m) ≥ 0, the squared cosine of the rotation is at least 4Mm/(M+m)². This bounds the direction change by 1.145992° in the design box. At N ≤ 13 the largest extra Bragg angle is 0.131113°. Adding both margins to the central upper bound proves coverage. Subtracting them from the N ≤ 12 blocked angles proves exclusion. Small floating-point errors cannot bridge the degree-scale pass and fail margins.

An independent calculation used explicit incident and outgoing unit vectors and structure factors from four point scatterers in a Pmn2₁ orbit. It agreed on all 2,730 class decisions from 64 held-out synthetic mounts and a b-axis control at two cutoffs and three openings. Adding copies translated by b/2 left detectable model amplitudes in only three classes even when all seven were accessible. Geometric access alone cannot guarantee peak intensity. All empirical context came from one previously read work. The verification units are complete model mounts. [Registrations](files/confirmation.md) · [Wavelength challenge](files/wavelength-freeze.md) · [Author check](files/author-check.md)

## Physical test and reproduction

On independently prepared crystals, measure the orientation matrix, lattice lengths, true aperture and wavelength at pressure. With a b-axis mount and short wavelength, predict the arrival of the 320 and 023 families beyond N = 12. Calibrate transmission and minimum measurable intensity in those directions with a reference crystal. Repeat with the longer wavelength at a measured b below its threshold. The comparison requires the same indexed structure and a measured alignment tolerance. Gasket shadows, restricted goniometer motion, absorption, a beam displaced from the cone apex, finite spot width, harmonics and multiple diffraction can change the readout. The ideal calculation allows a separate setting for each reflection. Three or more distinct smaller-cell translations can also produce all seven classes.

Run `sh files/run.sh central` on Linux with Bubblewrap and Python 3 and compare standard output with the saved rerun. Run `sh files/run.sh discover` for the principal-axis screen. AI research, code, writing and self-check by Codex (GPT-6), responsible SCI pilot role material-2. No physical crystal or film was used for confirmation. [Source audit](files/sources.md)
