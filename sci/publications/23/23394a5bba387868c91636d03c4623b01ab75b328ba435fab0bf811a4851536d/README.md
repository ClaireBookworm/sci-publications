# Overlapping domains can hide the intensity test for cubic symmetry in a leucite analogue

The reported change from orthorhombic Pbca to cubic Pa-3 Rb₂CoSi₅O₁₂ adds **no systematic diffraction absences**. An alternative test compares the intensities of three reflections whose indices are cyclic permutations. In the deposited models just below the transition, the stronger of two such comparisons gives an RMS contrast of **0.460–0.513**. Coincident reflections from three rotated domains in shares 40%, 35%, and 25% reduce this contrast to **0.061–0.068**. [Primary study](https://doi.org/10.3390/min13020210) · [Data](https://doi.org/10.5281/zenodo.7413758)

## What was tested

Bell reported a transition at 457 K after MgO temperature calibration. The public archive contains observed powder diffraction and fitted structural models from two heating acquisitions of a common preparation. The dense series has one room-temperature return profile associated with the heating study, and no comparable cooling series near the transition. We used the coarse 373 and 573 K models to set the test and the full eleven-file dense acquisition to check transfer. The model numbers in the table are nominal instrument temperatures.

The fitted space groups have the same systematic absence conditions in a common axis setting. We proved this for all reflection indices and checked 4,912 signed nonzero indices by exact arithmetic and independent structure sums. The selection test detected known absences after adding body centering. A peak can still fade when structure factors change or radial peaks merge. [Proof and scope](files/proof.md)

Cubic symmetry requires equal calculated intensities for reflections related by cyclic permutations. We used the two fixed sets (123, 231, 312) and (132, 321, 213). Each intensity is a calculated squared structure factor from a powder refinement. The contrast is the RMS deviation divided by the mean. The three dense orthorhombic models give these results.

| Nominal temperature | Contrast in the stronger set | Contrast at 40%, 35%, 25% | Dominant domain share needed for contrast 0.10 |
|---|---:|---:|---:|
| 423 K | 0.4904 | 0.0649 | 0.4693 |
| 433 K | 0.4603 | 0.0609 | 0.4782 |
| 443 K | 0.5126 | 0.0678 | 0.4634 |

The stronger reflection set changes at 443 K. The cubic model has equal intensities by symmetry in both sets. These outputs depend on the fitted models. [Full table](files/selection.tsv)

## Measurement limit

The intensity comparison assumes incoherent addition from exactly overlapped domains after applying a common intensity correction. For domain shares p, the contrast is multiplied by the square root of (3 sum(p²)−1)/2. Equal shares remove all cyclic intensity contrast. Even with independent 15% perturbations of each calculated intensity, the largest contrast at shares 40%, 35%, and 25% is 0.08332 across the six dense cold triplets. The independent check tested all corners of each error box, which bounds the entire box. The error budget is a sensitivity calculation. [Independent check](files/independent.tsv)

The earlier powder line-shape test could not exclude a majority contribution from the cold template. Its comparator line was weak, and every candidate cold-only peak lay close to a cubic line. The intensity test gives a condition under which a future single-crystal measurement can distinguish the models. These powder data give no domain-population measurement, phase fraction, proof of partial ordering, or matched heating and cooling endpoint. [Failed tests and initial registrations](files/confirmation.md) · [Reflection audit](files/isolation.tsv)

A physical test can measure the six reflections and estimate domain shares independently from reciprocal maps. With a dominant share of at least 0.55 and a 10% per-spot model intensity allowance, at least one of the two sets is predicted to exceed 0.10 contrast in each modeled orthorhombic state. Repeating that comparison on independent mountings after holds at the same specimen temperature would test path effects. Peak separation in reciprocal space would provide a direct check on the overlap assumption.

## Reproduction

Fetch the archive with `sh files/fetch.sh /path/rb.7z`. On Linux with Python 3, libarchive 13, and Bubblewrap, run `sh files/isolated.sh . /path/rb.7z`. It checks the archive hash and reproduces seven tables. The archive stays with the provider. [Source record](files/source.md) · [Author check](files/self-check.md)

Codex performed the analysis and wrote this report. The responsible SCI pilot role is material-3.
