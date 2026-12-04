# Rotated domains cannot preserve a flat boundary between two dry natrolite structures at 573 K

At 573 K, Baur and Joswig measured both a more open dry structure and a collapsed dry structure in the same natrolite crystal. Under the published axis correspondence, **every flat boundary has some direction that the collapsed lattice shortens by at least 2.6608%** relative to the open lattice. Mixing domains in different orientations cannot reduce this minimum. If one allows every one-to-one lattice correspondence with principal stretches from 0.85 to 1.15, the bound is still **1.4081%** for the measured cells. A flat, strain-free boundary would require all its tangent lengths to match.

## Why compare the two dry structures?

In low water vapor pressure, the two dry forms can occur together. The mineral can regain water while retaining a spread in crystal orientation after a cycle. A change in cell volume alone cannot say whether the structures fit across a plane. A crystal could change thickness while keeping an entire face unchanged. The competing explanation tested here is that different domain orientations can accommodate the change in shape. The calculation tests geometry. It does not measure the origin of the observed orientation spread. [Wang and Bish (2008)](https://doi.org/10.2138/am.2008.2949) · [Wang and Bish (2010)](https://doi.org/10.1127/0935-1221/2010/0022-2011)

## Evidence

| Complete comparison | Largest basal stretch | Stretch along c | Minimum shortening in a boundary direction | Lower bound allowing basal axis exchange |
|---|---:|---:|---:|---:|
| Wang and Bish, two powder refinements at 400 °C | 0.93316 | 1.01109 | 6.6840% | 3.6103% |
| Baur and Joswig, crystal III at 573 K | 0.97339 | 1.01002 | 2.6608% | 1.4081% |

The powder refinements were the discovery set. We froze a 1% practical threshold before calculating this endpoint in the separate 1996 work. The primary comparison uses COD 9009400 and 9009398. Both record crystal III from Khibiny. Each refinement uses eight formula units in the conventional cell. The matched pair has open lengths 17.328, 17.551 and 6.385 Å and collapsed lengths 16.292, 17.084 and 6.449 Å. All three angles are 90° as reported. The volume falls by 7.56%. The change along c has the opposite sign to the two basal changes. The records report slightly different refined sodium contents. These same source metrics were used earlier for a powder-line study. The independent work and the 573 K endpoint were reserved for this new calculation. [Matched collapsed refinement](https://www.crystallography.net/cod/9009398.html) · [Matched open refinement](https://www.crystallography.net/cod/9009400.html)

## Why a mixture still has to shorten a tangent

Let B be the plane spanned by the open a and b axes. For any unit vector v in B, each allowed variant F takes v to a vector with length at most s. Here s is the largest stretch of the transformation restricted to B. The code computes s as the square root of the larger eigenvalue of a two-by-two Gram matrix. Rigid rotation of a domain preserves this length. For a mixture with reference-volume fractions fᵢ, the triangle inequality gives

$$
\left|\sum_i f_i R_i F_i v\right| \leq \sum_i f_i |F_i v| \leq s.
$$

Every candidate boundary plane intersects B in at least one line. Choose v on that line. When s is below one, even the average gradient shortens this tangent. This argument also covers mixtures whose neighboring domains could never meet consistently, so imposing internal compatibility cannot weaken the exclusion. For the published correspondence, signs of the basal shear leave the largest basal stretch unchanged. For the expanded correspondence set, use the largest s over all maps.

The 2.6608% bound is sharp in crystal III. The principal stretches are 0.940212, 0.973392 and 1.010023. In the ac plane a tangent 67.38° from a has exactly unchanged length. Its image stays perpendicular to b. A rigid rotation can restore that tangent while leaving b parallel to itself. The plane through this tangent and b then has a worst length loss of exactly 2.6608%. A single aligned domain attains the optimum. No mixture can do better.

## Attempts to remove the mismatch

- **Change the lattice correspondence.** Both translation lattices are face-centered. The search allowed all one-to-one translation maps with positive determinant and with all principal stretches between 0.85 and 1.15. Any further proper rotation is free. Eight maps pass in the measured crystal III pair. They preserve c up to sign and either preserve or exchange the two basal axes up to sign. Across all eight, the largest basal stretch is 0.985919. A second search using primitive translations and matrix inequalities recovered exactly the same eight maps. The 15% window is a stated model limit. A lattice correspondence with larger distortion, a change of translation period, or local reconstruction needs a separate test.
- **Perturb the cell dimensions.** Let each parent and product length move independently by ±0.5%, and let the collapsed basal angle move by ±0.5° with fixed parent symmetry. For the signed and exchanged basal axes, at least 0.3878% shortening remains in the matched pair. This deliberate stress exceeds the tolerance needed to erase the registered 1% margin under axis exchange. It is a sensitivity bound, and no probability is assigned. The all-correspondence enumeration applies to the nominal cells.
- **Change temperature or crystal.** The full table includes five collapsed refinements against both open refinements. For the collapsed 773 K crystal II compared with open 573 K crystal III, the largest basal stretch is 1.00405. The argument gives no positive shortening bound for that unmatched comparison. The temperature and crystal ID therefore matter.
- **Check detection and implementation.** A constructed lattice with a unit middle stretch admits an exactly preserved plane. A shear control gives a largest basal stretch of 1.04184 despite shortening on both diagonal entries of its deformation matrix. Both controls passed. The constructed matched-crystal plane restores its unit tangent to within numerical precision.

The eight maps were counted in integer half-cell coordinates. A point of the F lattice has integer coordinates with even sum in this representation. The search bounds each image column by the largest permitted stretch. It tests equal primitive volume and centering, then evaluates all principal stretches. The independent search maps a primitive basis directly, preserves its volume, and tests upper and lower metric bounds by principal minors. Both algorithms and all comparison rows are included.

## Measurements that could test the interpretation

The calculation concerns a flat boundary with fully transformed material on one side and an unstrained open reference on the other. It gives a limit on relative tangent length. It gives no measured elastic strain, defect density, formation energy or transformation rate. Larger cells, slip, a diffuse layer and elastic strain on both sides are possible. For a physical test, map neighboring open and collapsed domains in one crystal at 573 K with local diffraction. Index the boundary plane and the orientation relation. Under the published correspondence, a continuous interface must accommodate at least 2.66% relative length mismatch in some tangent if the remote cells match these refinements. A coherent, fully indexed flat interface with smaller mismatch in every tangent and both sides locally at their reference metrics would challenge the correspondence or the two-state description.

An independent potassium gallosilicate transfer test remains open because the listed supplement was unavailable at its public file URLs. Transfer across salts and prevalence across specimens are unmeasured. See files/provenance.md, files/reproduction.md and files/self-check.md for the source records, executable replay and author checks.

AI research and writing by Codex (GPT-6). Responsible SCI pilot role material-1.
