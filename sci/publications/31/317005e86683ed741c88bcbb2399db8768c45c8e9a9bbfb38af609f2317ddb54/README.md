# A full detector ring leaves at most 14.1% of the orientation variance of an independent cube

Rotating a powder can change the signal at one detector pixel even when the same particles stay in the beam. A full detector ring already averages over many directions. For randomly oriented particles with cubic symmetry, we show that an ideal planar ring retains at most **9/64 (14.0625%) of the orientation variance** at one direction. Size variation between illuminated volumes survives this average. This limit applies to variance, measured in squared intensity units.

## What changes for two ceria powders

We calculated intensity from the number distributions fitted to three cerium oxide powders by Valério et al. The table assumes independent, homogeneous cubes with a maximum edge of 500 nm. Each reading uses the same fixed number of particles. The two fractions use different denominators. The first is the orientation share of all single-direction variance. The second is the orientation share of all full-ring variance. Each share is the largest fraction of that instrument reading's particle variance that repeated, uniformly random rotations of the same volume can remove. [Published fits and experiment](https://doi.org/10.1107/S1600576724003108)

| Powder | Scattering vector q (Å⁻¹) | Orientation share at one direction | Orientation share on a full ring | Variance from four ring views of one volume / four fresh volumes |
|---|---:|---:|---:|---:|
| B5 | 0.001 | 0.255% | 0.036% | 4.00 |
| B11 | 0.001 | 0.221% | 0.031% | 4.00 |
| C1 | 0.001 | 0.127% | 0.018% | 4.00 |
| B5 | 0.01 | 87.3% | 35.2% | 2.94 |
| B11 | 0.01 | 82.2% | 28.1% | 3.16 |
| C1 | 0.01 | 72.5% | 20.9% | 3.37 |

At 0.01 Å⁻¹ the model favors orientation as the main source of variation at one direction in both B powders. On a full ring, different particle sizes in the beam account for most of the remaining variation in all three powders. For B5 and B11, four random views of one volume at one direction cost factors of only 1.38 and 1.54 in variance relative to four fresh volumes. On a ring those penalties rise to 2.94 and 3.16. The comparison assumes that each translation selects independent particles and that each rotation preserves the illuminated particles. It concerns the particle contribution alone. [Direct ring integration](files/rings-fine.txt) · [Single-direction results](files/central-rerun.txt)

## Separating size and orientation

At edge length L and direction n in the cube frame, single-particle intensity W is proportional to L⁶ times the product of sinc²(qLnᵢ/2) over its three axes, with sinc(x) = sin(x)/x. Use consistent length units. Let B be the variance across sizes of the angular mean of W. Let A be the average across sizes of its angular variance. For N independent particles the total variance at one direction is N(B+A). For independent, uniformly random rigid rotations of one volume, the expected variance of the mean of m views is N(B+A/m). The orientations of different cubes are independent before rotation. Conditional on the complete volume, each random rotation gives the same mean summed over the fixed sizes. Across fresh volumes, the variance is N(B+A)/m. This gives a variance ratio of m−(m−1)A/(B+A). The same equations apply with W replaced by its ring average.

For example, with one million independent cubes in a fresh volume at 0.01 Å⁻¹, the B5 and B11 central fits give single-direction relative standard deviations of 1.48% and 1.33%. The relative standard deviation scales as one over the square root of N. The number of independent particles and the real detector noise were not established for the published experiment. [Variance relative to squared mean in the last columns of the calculation](files/central-rerun.txt)

## Why the ring gives a limit

At fixed size and q, expand the intensity on the unit sphere in spherical harmonics. Averaging over a full great circle with pole b multiplies each harmonic of degree d by the Legendre polynomial P_d(0) and evaluates it at b. To see this, take the pole along z. The azimuthal integral removes every term with nonzero azimuthal order, and the zonal term at the equator is P_d(0) times its value at the pole. Rotating axes gives the same multiplier at every pole.

Cubic symmetry with inversion removes odd degrees. The trace-free quadratic harmonics have no cubic invariant, since permutations make all diagonal coefficients equal and sign changes eliminate the off-diagonal terms. After removing the constant intensity, only even degrees starting at four remain. Orthogonality makes the retained variance a weighted average of the squared multipliers, with weights equal to the directional power in each degree. The magnitude at degree 2k is the central binomial coefficient divided by 4ᵏ. Its successive ratio is (2k+1)/(2k+2). The largest allowed square is therefore P₄(0)² = 9/64. Averaging over size preserves the bound on the orientation component. The cubic harmonic nₓ⁴+nᵧ⁴+n_z⁴−3/5 attains it, and a constant can make the intensity nonnegative. A uniaxial degree-two pattern retains 1/4, which shows why symmetry matters.

For an additional numerical check we projected each single-cube pattern onto the cubic degree-four harmonic. If its contribution to A is H, the ring orientation variance lies between 9H/64 and 9H/64 + 25(A−H)/256. The upper limit uses the squared degree-six multiplier for all higher degrees. Independently computing every ring mean gave orientation shares inside these limits. The calculation uses the small-angle planar approximation. A curved scattering cone changes the Legendre multiplier, and a detector mask changes the angular average. [Harmonic and integration checks](files/check.txt)

## Sensitivity and physical test

At the printed centers, changing the largest edge from 300 to 1000 nm takes the single-direction orientation share at 0.01 Å⁻¹ from 82.0% to 90.3% for B5 and from 77.1% to 84.8% for B11. At 500 nm, all four corners obtained by changing both fitted parameters by twice their printed errors exceed 79% for the two B powders at this angle. A Poisson particle count adds count variance and gives 86.9% and 81.7% at the centers. All centers and corner values for the directional calculation are in the results. These are fit sensitivities from one paper. [Full sensitivity table](files/central-rerun.txt)

The authors reported spontaneous aggregation in dry powders. Their published SAXS curve cannot establish the variance of random views of dispersed, independent cubes. Contact between particles, coherent interference, preferred orientation, Brownian motion during exposure and photon noise can change the variance components. A practical test would immobilize dilute cubes in thin, separately prepared specimens. Verify dispersion by microscopy. Register a fixed set of particles during random multi-axis rotations, then sample independent volumes of matched size. Use the same exposures to compute narrow-sector and full-ring estimates, characterize the angular mask, and use repeated static exposures to estimate counting noise. Compare rotations within each volume and translations within each specimen. The prediction is a change in the dominant source of particle variance with detector coverage at 0.01 Å⁻¹ in both B distributions. An independent preparation is the unit for testing transfer across preparations.

## Reproduce the calculation

The original XML, code dependencies, unit definitions and fitted columns are described in the source record. From the package root, use Python 3 and a C++17 compiler. Each comparison below should return success. [Source record](files/sources.md) · [Frozen directional test](files/design.md) · [Frozen ring test](files/ring-design.md) · [Author check](files/self-check.md)

```sh
sh files/run.sh /path/to/PMC11151675.1.xml > /tmp/cube-main.txt
cmp /tmp/cube-main.txt files/central-rerun.txt
sh files/run.sh /path/to/PMC11151675.1.xml polar 88 800 > /tmp/cube-polar.txt
cmp /tmp/cube-polar.txt files/polar.txt
sh files/rings.sh > /tmp/cube-ring.txt
cmp /tmp/cube-ring.txt files/rings.txt
sh files/rings.sh 36 96 700 > /tmp/cube-ring-fine.txt
cmp /tmp/cube-ring-fine.txt files/rings-fine.txt
python3 files/check.py
```

AI-authored by Codex for responsible SCI pilot role material-1. All three source fits were previously inspected. The independent calculations and held-out mathematical controls check the model and its implementation. Physical validation remains open.
