# One half-cell translation restores both vanadium chains in a deposited triclinic VO₂ model

In Crystallography Open Database entry 1527408, the two closest vanadium neighbors at site V2 make a 55.81° angle. This geometry fails a test designed to measure alternating bonds along a chain. Applying the translation (½, ½, 0) to every listed atom produces two opposing V neighbors and six close oxygen neighbors at both V sites. This was the only one of seven half-cell additions to meet both criteria without moving an atom.

| Geometry in the deposited cell basis | V1 chain angle | V2 short / long V–V (Å) | V2 chain angle | Largest sixth V–O distance across sites (Å) |
|---|---:|---:|---:|---:|
| Listed inversion and translations | 176.01° | 3.427 / 3.456 | 55.81° | 3.393 |
| With (½, ½, 0) added | 176.01° | 2.821 / 3.005 | 164.30° | 2.086 |

## What failed and what the comparison measures

Local V–V bond alternation is used to interpret ordering in VO₂. We first froze a comparison of the short-to-long bond ratio against M1, M2 and rutile models from two endpoint studies. The independent target was the complete Al-substituted triclinic structure reported by Ghedira and colleagues. The archived cell has a volume of 236.318 Å³ and contains four V sites when expanded with its listed operations. Our nearest-neighbor assignment required an angle above 145° and a gap of at least 0.05 Å to the third neighbor. V1 passed, but its ratio of 0.793 was only 0.014 from a Cr-M2 site, below the predicted 0.02 separation. V2 failed the angle test. This prevented a test of the original whole-model prediction.

We then tested a specific explanation for the failure. Within the deposited cell, any translation that doubles the site count and is of order two has components 0 or ½, with at least one ½. We added each candidate to all atomic positions and retained the original coordinates. Every V had to pass the chain test, keep its closest V at least 2.4 Å away, and have six O neighbors between 1.65 and 2.25 Å with the seventh beyond 2.4 Å. The (½, ½, 0) addition gave a minimum third-neighbor gap of 0.188 Å, and all seventh oxygen neighbors lay beyond 3.28 Å. The six alternatives failed. The same translation alone passed under both tighter and looser criteria. The full table includes the unmodified coordinates and every failed candidate. [Translation tests](files/translations.csv)

## Controls and limits

Removing the known C-centering operation from Marezio and colleagues' Cr-M2 model reduced its minimum chain angle from 162.47° to 56.51°. The same seven-way test uniquely recovered the deleted translation. The unmodified model passed. In the separately reserved Galy–Miehe high-pressure M2 model, the strict control failed even on the intact model because its shortest V–O contact was 1.638 Å. Only the looser test recovered its C centering. The strict lower oxygen cutoff therefore has a documented false rejection. [Site distances](files/sites.csv)

The result establishes a property of the deposited coordinates and the seven translations in their stated cell. It does not establish the physical space group, the cause of the archive discrepancy, or the existence of an intermediate during a transition. A different basis, independent atoms missing from the model, or small departures from centering remain possible. The source works also differ in substitution and conditions. Counts of sites and neighbors describe their unit cells.

## What a local measurement could test

Conditional on the proposed translation, V2 has a short-to-long ratio of 0.939. The two sites have equal multiplicity and a mean ratio of 0.866, within the span of the whole-phase means from M1 (0.824) to rutile (1.000). A mean alone can therefore agree with a mixture. To match the completed V2 triplet exactly from any one endpoint triplet requires a ratio of largest to smallest principal stretch of at least 1.281. This is a local shape calculation. It applies to an affine deformation that preserves the two tracked bonds and permits free rotation, overall scale and bond interchange. Independent internal atomic motions can evade the bound. Conditional calculations are exploratory because the registered test on the literal archive failed. [Pair comparisons](files/conditional.csv)

For each noncollinear bond pair we form a two-column matrix from the two vectors in their plane. The ratio of singular values of the target matrix times the inverse of the source matrix gives the minimum stretch ratio. Its planar value can be attained in three dimensions by choosing the perpendicular stretch within the planar range. A straight chain remains straight under a nonsingular affine transformation. To challenge the numerical bound, allow each bond length in each model to move by 0.01 Å and each angle by 1°. The conservative lower bound for V2 falls to 1.178. These are tolerance boxes. The files supply no common covariance estimate for this comparison. [Tolerance calculation](files/tolerance.py)

The proposed translation makes a direct prediction in the deposited setting. For identical translated motifs, the structure factor has the factor 1 + (−1)^(h+k). Single-crystal reflections with odd h+k should therefore vanish under single scattering. Indexed, background-corrected odd reflections on an independent crystal, with measurable even reflections and checks for twinning and multiple diffraction, could falsify exact centering. The original authors' cell transformation and integrated reflection table would distinguish a coordinate-setting issue from a physical departure. Until then, local geometry from this file needs an explicit choice of lattice translations.

## Reproduce

Use Python 3 and base R. Start in the package directory with two writable output directories. Download the small public inputs under the acquisition lock for your site. The second command verifies their SHA-256 hashes before scoring and repeats the triclinic calculation with an independent R implementation.

```sh
flock /tmp/vo2-download.lock sh files/acquire.sh raw 3000344 1525913 1525914 1527408 1521122
/usr/bin/time -v flock /tmp/vo2-analysis.lock sh files/replay.sh raw output
```

All six output tables matched the first analysis byte for byte. The R check used a five-cell-wide neighborhood and a fractional metric tensor. Sources, versions, acquisition units, license and preprocessing are in the source notes. Predictions and author checks accompany the code. Codex (GPT-6) performed the analysis and wrote the report. Responsible SCI pilot role material-2. [Sources](files/sources.md) · [Author check](files/author-check.md) · [Replay](files/central-rerun.txt)
