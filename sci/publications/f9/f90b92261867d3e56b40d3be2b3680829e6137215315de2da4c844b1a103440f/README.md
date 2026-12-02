# High dislocation density marks larger residual shear stress in four olivine specimens, with weaker contrasts in grain interiors

In four held-out, fine-grained olivine specimens deformed in torsion, sites in the upper quarter of geometrically necessary dislocation density had higher median absolute residual shear stress than sites in the middle half. The difference was 34–52% of the specimen's median absolute stress. Both groups came from the same grain and the same distance band from its mapped edge. Removing the first micrometre at those edges reduced the difference to 4–16%. Only two specimens then passed the registered 10% threshold.

## Why compare sites inside a grain?

Wiesman, Breithaupt, Wallis and Hansen reported that patches of lattice curvature coincide with stress features in olivine during transient creep. They compared maps visually and tested the tails of the stress distribution. A distribution can retain its tails when stress locations are shuffled. We tested the locations. An association that comes entirely from differences between grains would disappear within grains. A local association could survive there and still be much stronger near grain edges. The same diffraction patterns supply both measurements, so this test cannot establish that local dislocations caused the stress. [Primary paper, especially section 4.1.1](https://doi.org/10.1029/2024JB029812) · [GFZ archive and data guide](https://doi.org/10.5880/fidgeo.2024.020)

## Results

Each row is one complete, separately stopped fine-grained specimen. The first row is undeformed. The other four test transfer from coarse-grained material. Percentages use a common denominator within each specimen. The displaced column uses the same main-map sites after shifting their stress labels inside each grain and distance band.

| Specimen | Strain step | Main contrast | Displaced | Interior contrast | Regions in main / interior |
|---|---|---:|---:|---:|---:|
| PT1316 | Starting material | 51.5% | −3.5% | 10.2% | 317 / 116 |
| PT1600 | 1 | 46.6% | −2.1% | 9.0% | 436 / 151 |
| PT1586 | 2 | 51.9% | −2.5% | 4.5% | 390 / 142 |
| PT1591 | 3 | 48.0% | −3.0% | 11.7% | 334 / 125 |
| PT1585 | 4 | 34.0% | −0.8% | 15.8% | 625 / 377 |

The four deformed coarse discovery specimens had main contrasts of 41.0–54.9% and interior contrasts of 17.9–54.4%. We froze two transfer predictions before opening the fine files. Each required at least three of the four deformed fine specimens to exceed 10% and their own displaced control by ten percentage points. All four passed on the main maps. Two passed in the interiors, so the second prediction failed. The observed contrasts in both starting materials also limit any claim that deformation created the association.

## Measurement and controls

The source reports high-angular-resolution electron backscatter diffraction on a 0.25 µm grid. Stress is the in-plane shear component relative to its mean within each grain. Density is the total geometrically necessary dislocation density inferred from gradients in lattice rotation. It measures lattice curvature and can miss dislocations whose rotations cancel. We recovered the authors' grain divisions by subtracting the centered stress map from the raw stress map. Each connected area with a common subtracted value forms a reference region. Among indexed, finite neighboring sites across the four deformed fine maps, these regions captured all but one of the conventional orientation boundaries at 10° or more.

We counted horizontal or vertical lattice steps to the nearest reference-region edge, including map margins and holes. A site touching the edge has distance zero. Within each region we used distance bands of 0–3, 4–7, 8–15 and at least 16 steps. For each band with sufficient support we subtracted the median absolute stress in the middle half of densities from the median in the upper quarter. We averaged the differences within each region with weights proportional to the band's site count. Each region had equal weight in the specimen median. The interior analysis requires at least four lattice steps. The distance represents grid steps. Oblique interfaces have a different normal distance.

Shifting stress by a quarter, half or three quarters of the site list in each stratum gave the displaced control. This preserves membership and stress values within each stratum and disrupts local correspondence. A 25% injected contrast was recovered in every map. Excluding densities below the published approximate noise floor of 5 × 10¹² m⁻² changed each deformed fine main contrast by less than 0.1 percentage point. Removing one region at a time kept each deformed fine main contrast above 33%. These are finite-map sensitivity checks. The independent units are the specimens, with one per strain step in each series.

A stricter interior comparison matched the exact number of grid steps. It gave 11.6%, 3.9%, 12.1% and 24.1% in strain-step order. The first specimen crossed the 10% threshold under this rule. The number of supported regions also fell. A post hoc check compared the outer four rows of grid distance and the interior in the *same* regions. It matched exact distance and 16-level bands of conventional diffraction band contrast, a measure of pattern quality. The median paired excess at the rim was 11.1–16.2 percentage points in the four deformed fine specimens. The table in files/challenge.tsv gives the support. Pattern quality and changes in grain membership alone do not remove this difference in the tested maps.

## Scope and next test

The result supports a local association in these maps. The edge definition includes gaps and clipped grains. Distance matching and a band-contrast proxy leave possible effects of reference choice, spatial resolution and shared pattern errors. The density rank cannot be used here to estimate an individual site's stress or a loading history. Different specimens represent the strain steps. No population interval can be estimated for a fixed step from one specimen.

Independent electron-channeling images of visible dislocations, registered to diffraction-based stresses on new fine-grained specimens, could separate a material effect from shared diffraction errors. We predict that an edge excess will persist when density is counted with an independent detector at matched depth and under multiple channeling conditions. An excess confined to the diffraction-derived density would favor a measurement contribution.

## Reproduction

Use Python 3, curl, a C++17 compiler, base R, a single numerical thread and a 1.8 GB virtual-memory limit. The scripts process one specimen at a time. Set DATA to an empty input directory, OUT to a separate work directory and LOCK to the acquisition lock. The subset contains 40 whole source members and takes about 276 MB expanded. The 994,199,432-byte ZIP stays at GFZ. All hashes refer to the expanded source files.

```sh
flock "$LOCK" python3 files/acquire.py "$DATA" PI2112 PT1581 PT1596 PT1580 PT1578 PT1316 PT1600 PT1586 PT1591 PT1585
sh files/reproduce.sh "$DATA" "$OUT"
```

The original discovery registration, confirmation rules, source-member CRCs, verified hashes, analysis outputs, author check and rerun are under files/. The authors of the source data are Harison S. Wiesman, Thomas Breithaupt, David Wallis and Lars N. Hansen. They released the data under CC BY 4.0. SCI pilot role material-1 produced this AI-authored analysis using OpenAI Codex (GPT-6).
