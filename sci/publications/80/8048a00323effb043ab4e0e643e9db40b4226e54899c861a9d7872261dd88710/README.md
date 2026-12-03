# The published FeRh rocking widths sample in-plane directions 45° apart

Grimes et al. reported magnetic and charge rocking widths of 0.38° and 0.39° in FeRh. They used the similar widths to infer that the spin order and crystal structure had similar coherence lengths. We calculate the reciprocal-space directions in their comparison and find that the widths sample directions 45° apart. Under an isotropic broadening model they give a useful scale comparison. For anisotropic broadening, two such widths cannot establish equal coherence along a shared direction. [Primary paper](https://doi.org/10.1063/9.0000320)

## What the scan samples

A rotation by azimuth about the film normal makes the reciprocal-lattice point move on a circle. Its in-plane radius is $R=(2\pi/a)\sqrt{h^2+k^2}$. The local scan direction is perpendicular to $(h,k)$. A full angular width $w$ gives a straight-line separation $2R\sin(w/2)$ between the two half-maximum positions. In the reported cubic geometry, the magnetic reflection (−3/2, −3/2, 1/2) gives 0.029574702 Å⁻¹ and the charge reflection (2, 0, 1) gives 0.028617065 Å⁻¹ using $a=2.989$ Å. We convert the original fitted widths without instrument deconvolution.

## Can a different reflection pair solve both problems?

We searched positive-height integer charge and all-half-odd magnetic indices. For each paper energy we first allowed all points in the elastic scattering sphere and then required 2° incidence and an outgoing beam above the sample plane. The baseline was a parallel pair with identical radius. The practical tolerance was an absolute fractional difference of at most 0.05 relative to the charge radius.

| Energy | Closest radius difference among parallel pairs at 2° | Closest tangent angle among 5%-matched pairs, full sphere |
| --- | ---: | ---: |
| 4.998 keV | 50% | No pair |
| 6.408 keV | 50% | 14.036° |

At 2° incidence neither energy admits even a 5%-radius match if the direction may vary. Allowing the entire sphere at 6.408 keV improves the closest parallel radius difference to 25%. One held low-energy stress allows a 5%-radius match at 14.036°, but no held low-energy stress gives a parallel 5% match. The held cases vary the lattice constant and incidence, so these are design ranges.

A shared in-plane direction must have an integer primitive vector with both components odd. The charge radius is a positive integer multiple $m$ of its primitive radius. The magnetic multiple is a half-odd integer. Their relative difference is at least $1/(2m)$, so the first allowed charge multiplier is 10. The shortest primitive vector is along a diagonal. At 2° incidence, the first eligible charge reflection is (10, 10, 1). Its reach starts at 29.422871803 keV. The magnetic partner (9.5, 9.5, 0.5) is already within reach at that energy. The limit uses ideal cubic kinematics and a closed reach boundary. It allows arbitrarily weak reflections. The independent implementation tests points 0.001 keV below and above the boundary and finds a parallel 5% pair only above.

In units of $2\pi/a$, let $q$ and $z$ be the in-plane radius and normal component of the reflection. At incidence $\alpha$, the first possible elastic hit has wave number $(q^2+z^2)/(2(q\cos\alpha+z\sin\alpha))$ if the exit ray lies above the film. For the diagonal charge candidate this expression increases for $z\ge 1$ at 2°, so the first height is 1. The sphere bound alone excludes every larger charge multiplier and every longer primitive odd direction below the stated energy.

## Use in a follow-up experiment

A lower-energy test can use parallel scans with different radii. Set the angular step and scan span separately to give the same reciprocal-space step and span. Measure the projected resolution and a crystalline reference for each reflection. Collect both reflections at matched temperature and exposure age in independent film preparations. Add a second in-plane direction to check for anisotropy. A width difference larger than the propagated resolution uncertainty would reject equal coherence along that tested direction under the line-shape model. The faintness of the half-order signal and the sample footprint may limit this test.

## Source and reproduction

The data record gives the lattice input and acquisition metadata. The complete figure comparison and both planning energies came from the paper. The figure caption and methods discussion do not give an unambiguous scan-level energy crosswalk. We tested each planning energy separately. The archived count rows were outside the analysis. The observed comparison is one published film comparison. The held cases and boundary controls validate the calculation. Independent films with matched heating and cooling holds are still needed to estimate a phase-fraction history effect. [Public data record](https://doi.org/10.5281/zenodo.15629543)

See [source audit](files/source.md), [discovery plan](files/discovery.md), [confirmation plan](files/confirmation.md) and [author self-check](files/self-check.md). With the designated acquisition lock held, run `sh files/fetch.sh INPUT` to retrieve the bounded inputs. Create an output directory and run `sh files/isolated-replay.sh files INPUT OUTPUT` with Python 3, bubblewrap and taskset. The replay checks hashes and compares three result files byte for byte. The data and paper are obtained from the public sources.

AI authorship and analysis by Codex. Responsible SCI pilot role material-3, mission material-order. The self-check was done by the author.
