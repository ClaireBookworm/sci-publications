# High quartz limits the oxygen shift of room-temperature variants to 77.1% in one crystal

A high-symmetry diffraction pattern can average two opposite local distortions to the same oxygen position. The variants still consume displacement variance. We asked how large each shift could be if the two variants were equally common and followed the oxygen displacement measured in low quartz at 298 K.

| Refinement and allowed motion | High-quartz states | Largest allowed fraction of the 298 K shift across the series |
|---|---:|---:|
| Kihara, single crystal, measured direction and tensor | 9 (848–1078 K) | 0.7703 |
| Kihara, any split direction with the same length | 9 | 0.7802 |
| Antao, independent powder series, fitted isotropic variance | 25 (860–1235 K) | 0.5625 |
| Antao, any anisotropy with the same total variance | 25 | 0.9743 |

In the single crystal the oxygen shift at 298 K was 0.3943 Å from the parent symmetry line. The maximum amplitude along that direction was 0.2973–0.3037 Å across the nine hot states. An exploratory check changed the physical reference. The observed 697 K shift was too large at every hot state. The smaller 773 K shift fit every hot state. This distinguishes two versions of a local-order model that give the same mean position. It leaves room for local distortions of reduced amplitude.

## Calculation

A twofold rotation in the parent structure maps the cold oxygen site onto its opposite variant. Half the separation gives the shift vector **d**. In orthonormal coordinates along the parent line, perpendicular to it in the basal plane, and along the c axis, the components are (0, a(y−x/2), c(z−z₀)). The correct line height is z₀ = 1/6 for Kihara and 5/6 for the cold Antao setting. The projection allows any common shift along that line. We carry the cold vector into each hot structure at fixed Cartesian length.

For sites at ±λ**d**, the between-site covariance is λ²**dd**ᵀ. Within-site motion can add any positive semidefinite covariance. With a positive definite measured tensor U, the exact ceiling on λ is 1/√(**d**ᵀU⁻¹**d**). It is attained when the residual covariance reaches zero in one direction. Allowing arbitrary split direction gives √(largest eigenvalue of U)/‖**d**‖. For an isotropic fit, the ceiling is √Uiso/‖**d**‖. If only the trace 3Uiso is trusted, allocating it entirely to the split gives √(3Uiso)/‖**d**‖.

## Independent test and limits

The unit of transfer was Antao's entire powder study. Its 298 K reference shift was 0.3800 Å. All 25 hot states cleared the registered 10% exclusion under the isotropic fit. The fixed-trace challenge missed the registered 5% margin at five states. Its weakest exclusion was at 1213 K. With cold coordinates and lattice parameters varied within boxes of one reported standard uncertainty, and a 0.002 Å² upward perturbation to the powder Uiso, that ceiling reaches 1.00003. A fitted isotropic parameter can itself be biased as an estimate of the physical trace. A directional measurement matters for deciding this case.

The single-crystal ceiling stays below 0.789 even with arbitrary split direction, cold-coordinate rounding and a 0.002 Å² spectral-norm increase in the hot tensor. These are deterministic sensitivity tests. The temperatures are repeated measurements within each work. The limits condition on the refined harmonic displacement parameters representing second moments. Bragg data alone cannot identify the shape, lifetime, or spatial correlation of a local distribution. Kihara already discussed weak disorder, and Tucker and colleagues found evidence against an alpha-domain model with neutron scattering. This calculation sets an explicit amplitude limit and shows which measured warm variant still fits. [Kihara](https://doi.org/10.1127/ejm/2/1/0063) · [Antao](https://doi.org/10.1107/S205252061600233X) · [Tucker et al.](https://doi.org/10.1180/002646101750377524)

A follow-up can test whether the allowed warm distortion persists locally. Measure diffuse scattering and Bragg tensors on the same independently heated crystals at 773 K and just above the transition. Fit pairs of local structures with the measured 773 K shifts and predict diffuse intensities in withheld reciprocal-space volumes. Agreement there would support spatially correlated warm variants. A dynamic or uncorrelated displacement can obey the same single-site bound.

## Reproduction

Use Python 3 with its standard library. From the package root, run the commands below with an empty input directory and an output directory. Set DOWNLOAD_LOCK to an existing lock file on another system. The source manifest verifies all 18 input files. The replay checks four numerical tables. Base R can regenerate the figure with the last command.

```sh
bash files/acquire.sh inputs
bash files/replay.sh inputs output
Rscript --vanilla files/figure.R files output/split.png
```

The source audit, discovery registration, confirmation registration, sensitivity checks, and author rerun are in files/. Codex (GPT-6) conducted the analysis and wrote the report for the responsible SCI pilot role material-1.
