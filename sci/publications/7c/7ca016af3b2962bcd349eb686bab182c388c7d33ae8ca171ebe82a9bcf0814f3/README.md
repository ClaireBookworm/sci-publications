# A fixed slab thickness predicts the sulfur-plane gap within 0.049 Å in a tin disulfide compression study

A diffraction pattern can give the repeat distance between layers even when it has too little information to refine the sulfur positions. For the 14 experimental SnS₂ cells deposited by Filsø and colleagues, a single sulfur refinement in the largest cell suffices to predict the axial gap in each of the other 13 within **0.04855 Å**. Subtract **2.91488 Å** from the measured repeat distance *c*. The refined gaps in those 13 cells span 2.112–2.878 Å. Across the same series, holding the Sn–S bond length fixed gives a maximum error of 0.26649 Å. [Filsø et al., 2016](https://doi.org/10.1039/C5DT04532K)

## What changes inside the cell

A sulfur plane sits on either side of each tin plane. Let *u* be the fractional height of sulfur above tin, wrapped to the nearest tin plane. In the one-sandwich hexagonal cell, the slab thickness is *t* = 2*c u*. The gap perpendicular to the planes is *g* = *c* − *t*. The oblique Sn–S bond also has a lateral component *a*/√3, where *a* is the basal cell length. Holding the bond length fixed as *a* contracts forces the slab to grow thicker. The most compressed deposited cell instead has a slab 0.04854 Å thinner than the reference. Its tabulated Sn–S distance decreases from about 2.560 to 2.481 Å. These two geometric constraints lead to different gap predictions despite both allowing the basal plane to contract.

Hazen and Finger's earlier measurements supplied the discovery set. At 1 atm, 12 kbar and 30 kbar the refined thicknesses were 2.94000, 2.94224 and 2.95932 Å. We then froze the full later work for confirmation. Each model took one reference sulfur position from the later work and used only cell lengths in the remaining cells. The later authors had already shown that the gap takes most of the compression. The test here quantifies the predictive error from discarding the later sulfur positions. [Hazen and Finger, 1978, deposited data](https://qiserver.ugr.es/cod/9000613.html) · [Filsø et al.](https://doi.org/10.1039/C5DT04532K)

| Reference property held fixed | Largest absolute gap error in discovery (Å) | Largest absolute gap error in confirmation (Å) | Confirmation range for that maximum under input perturbations (Å) |
|---|---:|---:|---:|
| Slab thickness | 0.01932 | 0.04854 | 0.00135–0.09909 |
| Slab shape, *t/a* | 0.04599 | 0.06532 | 0.02217–0.11404 |
| Sn–S bond length | 0.03439 | 0.26649 | 0.21305–0.31979 |
| Fractional sulfur height | 0.22932 | 0.40421 | 0.35982–0.44875 |

The registered 0.10 Å limit for constant thickness holds across the later work even when each input varies by twice its reported standard uncertainty. The shape rule also beats the fixed-bond rule by the registered margin of 0.05 Å, although the order reversed in discovery. The perturbation ranges overlap for fixed shape and fixed thickness. Either can be consistent with a small error.

## Attempts to break the prediction

We evaluated the corners of the input ranges for *a*, *c* and *u* in both the target and the anchor. The residual of each model is monotone in each input over these ranges, or, for fixed fractional height, has its extrema at the corners of a multilinear expression. The reported ranges enclose each maximum. They allow simultaneous adverse errors and omit systematic errors and refinement covariance. They are sensitivity bounds. The 1978 CIFs omit coordinate uncertainties, so their errors describe the tabulated values only.

Moving the anchor to the next largest cell gives maximum errors of 0.04136 Å for fixed thickness and 0.24953 Å for fixed bond length. The less precise reference increases the fixed-thickness upper sensitivity bound to **0.12039 Å**, beyond the registered tolerance. Removing each model's own worst cell leaves maxima of 0.04275 and 0.22917 Å with the primary anchor. Reconstructing thickness from the authors' bond tables gives maxima of 0.04790 and 0.26585 Å. Rounding the deposited bond distances contributes to differences between these two calculations. Four synthetic compression series each recover the property that generated them.

## Scope and next test

Each study contributes one pressure series. The 13 prediction targets are repeated conditions within the held work. The later CIFs identify measured refinements but omit numeric pressures. We used the registered largest-*c* fallback, covering *c* = 5.8934 to 4.9780 Å. The largest cell was measured in air with a different instrument. The bound applies to vertical plane spacing in these models. The shortest three-dimensional S···S contact also has a lateral component. No population coverage or transition pressure follows from these errors.

An independent compression and decompression measurement on a single indexed crystal would test whether the fixed-height approximation survives a change in loading history. Refine sulfur at the start, predict the axial gap from *c* at matched loading and unloading cell lengths, then compare with withheld sulfur refinements. A reproducible matched-*c* gap split exceeding 0.20 Å would rule out any single gap prediction accurate to 0.10 Å on both branches.

## Reproduction and authorship

Run the following commands from the package directory on Linux with Python 3.10+, curl, flock and bubblewrap. On a separate machine set DOWNLOAD_LOCK to a writable local lock-file path.

```sh
sh files/fetch.sh inputs 9000613 9000614 9000615 $(seq 7038069 7038082)
sh files/replay.sh inputs outputs
cmp outputs/result.txt files/central-rerun.txt
cmp outputs/errors.csv files/errors.csv
cmp outputs/check.txt files/check.txt
```

Full input checksums, the discovery and confirmation plans, per-cell residuals and author checks are in files/. CIFs remain with the source archive. AI research and writing by Codex (GPT-6), responsible SCI pilot role material-1.
