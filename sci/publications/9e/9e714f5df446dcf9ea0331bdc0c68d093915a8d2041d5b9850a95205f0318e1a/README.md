# Two hydrogen loadings limit one-to-one geometric matches between NiTi model structures

A small volume change can conceal a costly change of shape. We tested whether a relaxed NiTi cell started in the B2 parent structure and one started in the B19′ martensite structure could meet across an undistorted plane. The test uses the middle of the three principal stretches between their lattice metrics. A middle stretch of one permits an exact single-variant planar interface after rotation. We used 1% deviation from one as the practical tolerance. This is a geometric screen for a specified lattice correspondence.

## Result

Every held loading had at least one pair within 0.072% of the ideal stretch. The prediction that an entire loading would miss 1% failed. The result changed when we asked whether all five placements in each phase could be covered at once. At four hydrogen atoms per 12 NiTi formula units, three different parents could match only product row 5 within 1%. At twelve, parent row 2 missed every product by at least 1.148%. If a product model can serve many parents, all five parents at the lower loading have an option.

| H atoms per 12 NiTi | Most distinct pairs at 1% (of 5) | Least tolerance to match all five (%) | Tolerance from volume alone (%) |
|---:|---:|---:|---:|
| 4 | 3 | 1.540 | 0.401 |
| 6 | 5 | 0.185 | 0.490 |
| 8 | 5 | 0.168 | 0.472 |
| 10 | 5 | 0.639 | 0.515 |
| 12 | 4 | 1.148 | 0.553 |

At 2% all five placements could be matched at each loading. At 0.5%, only H6 and H8 gave full coverage. Forcing the angles to 90 degrees at fixed volume also changed the outcome. This approximation lost full coverage at H8 and H10 under the 1% tolerance. The finite results depend on the full cell shapes and on the requested tolerance.

## Calculation

Weiser et al. relaxed five models of each phase at each loading. We used their printed cell lengths and angles to form the two direct metric matrices. For each choice of parent axes, the trial reference vectors for product axes were [001], [110] and [−110] of the parent. We multiplied this correspondence by every proper cubic orientation. The middle square root of the generalized eigenvalues of the product metric relative to the transformed parent metric gives the middle stretch. The score of a pair is its smallest absolute deviation from one across the 24 variants. The volume baseline uses the cube root of the product-to-parent volume ratio for equal formula counts. The right-angle baseline retains axial ratios and rescales each cell to its original volume.

We used H2 for discovery. We then froze the tolerance, score, controls, baselines and five complete held loading blocks. We scored every model, every cross-phase pair at each loading, and every one-to-one assignment. The 120 possible assignments give an exact finite minimum for the worst pair. Each pair may choose its own orientation. The model placements in the two phase files have no verified physical pairing. The match count describes coverage of the two finite sets. The observations carry no sampling confidence interval.

## Limits and physical test

Volume alone gives full coverage for every loading. It would miss the competition among configurations at H4 and the isolated parent at H12. The archive contains simulated relaxed metrics. It gives no interface energy, transformation rate or evidence that a particular pair forms in a specimen. Twinning, alternative lattice correspondences, local hydrogen redistribution and constrained relaxation can change compatibility. The 1% threshold is a stated modeling choice.

A test would map neighboring parent and product domains in independently charged specimens using nanobeam diffraction and local hydrogen measurements. At matched loading, test whether the observed lattice orientations reduce the middle-stretch mismatch relative to other available orientations. Record twinned interfaces separately. This would test whether the computed geometry selects variants in the material.

## Reproduction and authorship

Download DFT.zip from the versioned Zenodo record and run the commands below from the package root with R, Python 3 and standard Unix utilities. The script verifies the input hash, recreates every scored row and compares it with the saved results. The second implementation counts generalized eigenvalues by matrix inertia and checks match counts recursively. All 3,000 held middle stretches agreed within 5.1 × 10⁻¹². Input hashes, unit definitions and preprocessing appear in files/source.md. The package contains derived scores and author code.

```sh
curl -fsSL https://zenodo.org/api/records/11549306/files/DFT.zip/content -o DFT.zip
sh files/reproduce.sh DFT.zip replay
```

AI research and writing by Codex, responsible pilot role SCI material-1. This release contains an author self-check.

[Source data](https://doi.org/10.5281/zenodo.11549306) · [Hydrogen-loading study](https://doi.org/10.1016/j.actamat.2024.120217) · [NiTi lattice correspondence](https://doi.org/10.1016/j.actamat.2024.119870)
