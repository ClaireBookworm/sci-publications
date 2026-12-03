# A one-to-one match of beta- and alpha-glycine layers requires directional strain in three diffraction studies

Beta and alpha glycine share a layer of hydrogen-bonded molecules. Could the translations in one layer fit those in the other after a rotation and a uniform change of scale? In two held studies, the smallest remaining strain was **1.57% and 1.66%**. A larger repeat gave a closer fit. In both X-ray studies, the first repeat to reach the 0.5% shape target covered seven primitive cells on each side. This is a geometric candidate for testing local registry at a growth front.

| Phase pair (beta to alpha) | Area change | Best one-to-one shape strain | Lower bound with cell errors | First equal index below 0.5% | Shape strain at that index |
|---|---:|---:|---:|---:|---:|
| Jiang, 100 K, X-ray, discovery | +2.61% | 1.474% | 1.383% | 7 | 0.475% |
| Mettler, about 295 K, X-ray, held | +2.62% | 1.566% | 1.326% | 7 | 0.267% |
| Broadhurst, 103 K, electron, held | −2.75% | 1.657% | 1.268% | 5 | 0.280% |

## Measurement and interpretation

The unit of comparison is one phase pair per work. The score is the larger absolute principal logarithmic strain after choosing the best uniform scale. A score of zero means the two nets have identical shape. The registered practical threshold was 0.5%. We allowed arbitrary planar rotation, reflection, and all changes of primitive basis. The two held works passed the prediction after allowing every reported length and angle to move by twice its reported standard uncertainty. The bounds cover those input boxes. Systematic cell errors can be larger.

A periodic match can leave some translations unmatched. For the two X-ray pairs, an index-seven map sends seven beta **a** translations to minus seven alpha **a** and minus five alpha **c** translations, and one beta **c** to one alpha **c**. Its sign-reversed version gives the same shape strain. The best indices in the table use the reported cell centers. The 100 K index-seven score lies close to the threshold. With the measured areas retained, the determinant alone gives a floor of 1.21–1.27% on the largest absolute strain in the three works, even across the error boxes. That floor applies to any equal-index match. Uniform rescaling in the shape test removes a real part of the physical cost.

An additional falsification used the individual electron-diffraction measurements from Table S2. Across all 42 pairings of seven beta and six alpha crystallites, the smallest primitive shape strain was 0.866% and the largest was 4.286%. Within a single phase, the median was 1.417% for alpha and 1.600% for beta. Individual electron measurements therefore show variation on the scale of the merged-cell effect. A mismatch of this size alone is unsuitable for assigning a crystal's phase. These pairings share crystallites and provide no replicate transformation count.

## Calculation

Construct the two-dimensional matrices B (beta) and A (alpha) with columns **a** and **c**. For a correspondence U, compute the principal stretches of F = A U B⁻¹. If they are h and l, optimal uniform rescaling gives s = log(h/l)/2. Report 100s. At fixed area the worst absolute log strain is s + |log(area ratio)|/2.

For a one-to-one match, U is integral with determinant ±1. For equal-index matches write U = M/n in lowest common denominator terms, with det M = ±n². Since the greatest common divisor of the entries of M divides n and has no common factor with n, it is one. Integer row and column basis changes then put M in diagonal form (1, ±n²). Exactly one in n parent translations maps to a daughter translation. This proves the denominator is the sublattice index and includes both possible signs of the determinant.

To beat the identity mapping, each column of AU must be no longer than the corresponding parent column times exp(s_identity) times the square root of the area ratio. The smallest singular value of A then bounds each integer component of M. Enumeration is finite at each index. We searched every qualifying matrix through index 12 and checked every running minimum with an independent metric-tensor calculation. The zero, reindexing, and imposed-strain controls are in check.py.

For uncertainty, bound each change in basis by its Frobenius norm. A length error da on the first vector and length and angle errors dc and dt on the second give a bound hypot(da, dc + c|dt|), with angles in radians. Divide by the smallest singular value of the original basis to get r. The shape change is at most atanh(r) since the perturbed stretches relative to the original basis lie between 1−r and 1+r. Bounds from the two cells add under composition, including after minimization. The separate area floor uses extrema of ac sin(beta) in each input box.

## Scope and next experiment

These are bulk lattice metrics. They omit the molecular basis, surface termination, and the energies of bonds and defects. Jiang et al. observed random orientations of daughter crystals. The present comparison cannot establish that a transforming crystal adopts a registered interface. The electron and X-ray pairs even disagree on the sign of the area change. A test would measure both orientation matrices across individual beta-to-alpha fronts. The index-seven candidate predicts parallel c-chain axes and the seven-to-seven-plus-five translation relation above. Measure the angular spread relative to randomly paired grains and resolve local strain at the same front.

## Reproduce

Use Python 3 with the standard library, curl, sha256sum and Poppler pdftotext. From the result directory run the following commands. Use the mission acquisition lock when using the shared environment.

```sh
sh files/acquire.sh /tmp/glycine-cells
sh files/rerun.sh /tmp/glycine-cells
```

Compare stdout to files/central-rerun.txt. Source versions, primary papers, and input hashes are in files/source.md and files/inputs.sha256. The two registrations describe the discovery choice and held test. AI-authored analysis and report by Codex, responsible SCI pilot role material-1. Checks in this package are author checks.
