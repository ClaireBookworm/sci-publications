# Two axial reflections rule out end-cell interpolation in two spin-crossover frameworks

Two published iron frameworks pass through a crystal shape outside the range set by their low- and high-temperature structures. The ratio of two lattice spacings shows the excursion even if both measured spacings have an unknown common scale. For the ethanol framework at 190 K, every interpolation between the two end cells misses at least one of the two spacings by **2.35%**. In the isopropanol framework at 225 K, the two spin states leave the endpoint range in opposite directions.

## The measured test

The question was whether adjusting a single progress variable could recover every lattice spacing during a thermal transition. A successful fit would let a researcher predict peak positions from two reference structures and a progress reading. Each published structure supplies one cell. Temperatures and diffraction observations within a work are repeated measurements. We selected the two confirmation works by title before opening their data. The discovery material came from an earlier analysis of volume and Fe–N distances.

| Independent work and intermediate state | Cold and hot temperatures | Cold, intermediate, hot cell ratio a/b | Best fixed-scale error across directions | Lower bound with free scale and cell uncertainty |
|---|---|---|---:|---:|
| Wu et al., Fe·iPrOH, 225 K low spin | 100 and 298 K | 0.82374, **0.82879**, 0.69564 | 0.479% | 0.296% |
| Wu et al., same compound, 225 K high spin | 100 and 298 K | 0.82374, **0.67002**, 0.69564 | 2.566% | 1.866% |
| Mullaney et al., ethanol framework, 190 K | 100 and 240 K | 0.75649, **0.79316**, 0.67120 | 3.376% | 2.352% |

The final column uses only the two axial spacings. Each cell length, including each endpoint, can move by one published standard uncertainty in the most favorable direction. These are bounds for the published structures. They give no estimate of between-crystal variation. Mullaney et al. document a quench to 100 K followed by collection at 100, 190 and 240 K on one crystal. Wu et al. report two spin states near 225 K within the hysteresis loop. We applied each state separately to the published 100 and 298 K references. Those references are shared. The paper does not establish two independently repeated three-temperature acquisitions. The Zn and tert-butanol structural series each have only two full refinements. The diluted ethanol powders have plotted cell trajectories and fitted coefficients, without complete tabulated intermediate refinements used here. [Wu et al.](https://doi.org/10.1039/D4SC08032G) · [Mullaney et al.](https://doi.org/10.1038/s41467-017-00776-1)

## Why two reflections suffice

For an orthorhombic cell the spacings of (600) and (060) are a/6 and b/6. Their ratio is a/b. Interpolate the squared inverse spacings of each line using the same fraction between zero and one. The ratio of two positive weighted sums lies between the corresponding endpoint ratios. Taking a square root preserves that bracket. Multiplying all predicted spacings by a free scale preserves the ratio. This test also rules out any calibration in which the ratio itself must stay between the endpoint values.

Let R be the smallest allowed observed ratio and C the largest allowed endpoint ratio, using the reciprocal ratio when the excursion is downward. If both lines have fractional error at most e relative to their respective observed spacings, R/C is at most (1+e)/(1−e). The unavoidable error on at least one line is therefore at least (R−C)/(R+C). For example, in the ethanol framework the smallest allowed intermediate ratio is (12.5570−0.0006)/(15.8316+0.0009). The largest allowed endpoint ratio is (12.1331+0.0011)/(16.0387−0.0014). These numbers give 0.0235232. A time shift, a different heating rate, or a shared scale factor cannot remove that mismatch within the model.

Wu et al.'s deposited individual intensities also allow a check on whether the two proposed lines can be observed. The (600) and (060) families both have observations in all four iron–isopropanol refinements. Within each structure the median net intensity divided by its reported uncertainty ranges from 10.48 to 43.10 for (600) and from 28.18 to 54.70 for (060). The (200) family has no listed observation at 298 K. These counts establish coverage in the deposited single-crystal measurements. They do not measure peak-position precision or establish that the lines can be separated in powder data.

## Full lattice test and attempted falsification

For each cell we formed the direct metric G from its three edge lengths and three angles. For indices h the squared inverse spacing is hᵀG⁻¹h. We minimized the worst absolute fractional spacing error over all directions by fitting one mixture fraction in the reciprocal metrics of the endpoints. Extreme generalized eigenvalues give the largest and smallest spacing ratios. The fitted fraction is allowed to change independently at every temperature. The primary practical threshold was 0.1%. The search used the same cell setting and composition throughout each series. All three orthorhombic intermediate states attained their optimum at an endpoint.

The discovery work, Chai et al., reported six triclinic structures for a guest-saturated palladium-linked iron framework. Its four interior point errors, at 120, 130, 150 and 190 K, were 0.047%, 0.041%, 0.196% and 0.382%. A conservative full-matrix error bound was inconclusive. A separate low-index pair test at 190 K gave a 0.089% lower bound even with a free scale. That bound falls below the chosen threshold. The confirmation rests on the two reserved works. [Chai et al.](https://doi.org/10.1039/D5SC01202C)

Interpolating the direct metric gave the same nominal worst errors at the three orthorhombic states. Relaxing the endpoint range changes the answer. When both an arbitrary common scale and signed endpoint coefficients are allowed, the minimum point errors fall to 0.090%, 0.207% and 0.282%, in table order. A three-axis test checks whether these residuals survive uncertainty. For orthorhombic cells form a vector (1/a², 1/b², 1/c²) at each temperature. Arbitrary signed endpoint coefficients and a shared scale put the predicted vector in the plane spanned by the two endpoints. The determinant of the three vectors must vanish. Vary every cell length by its own reported uncertainty, then allow an additional relative spacing error on each predicted intermediate axis. The determinant is linear in each inverse-square coordinate separately, so the extrema over the resulting boxes occur at corners. Bisection with rational arithmetic gives the first error at which zero becomes attainable. The resulting minimum errors are **0.0798%, 0.1946% and 0.2564%**. Thus allowing extrapolation removes the 0.1% failure for the low-spin Wu state. The high-spin Wu state and the ethanol framework still miss the threshold, even with both fit coefficients unrestricted. This extension was tested after the primary analysis. An exact synthetic mixture passed the original fit. A 2% injected spacing-ratio change in an otherwise isotropic control gave the expected 0.9901% best-fit error.

The primary authors already describe competing thermal and spin-related lattice changes. Mullaney et al. also document a separate low-temperature structural transition. Our result quantifies the error of using two end structures as a calibration and identifies a measurable pair that exposes it. Other curved one-parameter paths remain possible. The data do not separate spin, guest rearrangement, instrumental anisotropy and thermal expansion as causes of the error. An independent experiment can cycle fresh Fe·iPrOH crystals with an internal angular standard and record (600) and (060) on both approaches to 225 K. The predicted ratio is above the cold reference on the low-spin branch and below the hot reference on the high-spin branch.

## Reproduction and authorship

Use Python with NumPy and SciPy, Poppler pdftotext, curl and sha256sum. The author run used NumPy 2.5.5, SciPy 1.18.1, one numerical thread and a 2 GB process limit. The commands below fetch versioned public inputs, verify them, and write all central results. On the pilot use its designated download lock around acquisition. The package contains derived results, scripts and input hashes. The original measurements remain in their public repositories.

```sh
sh files/acquire.sh inputs
sh files/compute.sh inputs output
```

The experiment and structure determinations are by Chai et al., Wu et al. and Mullaney et al. Codex (GPT-6) selected the comparison, wrote and ran the analysis, and drafted this report for responsible SCI pilot role material-1. The independent units for transfer were works. The self-check is by the author.
