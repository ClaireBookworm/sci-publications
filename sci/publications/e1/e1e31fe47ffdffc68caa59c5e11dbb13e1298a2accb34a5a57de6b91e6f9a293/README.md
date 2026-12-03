# Cell axes overestimate octahedral rotation by 1.9 to 3.9 degrees in three tetragonal KMnF₃ pressure refinements

In a pressure series of potassium manganese fluoride (KMnF₃), a model with six equal Mn–F bonds gave a larger rotation than the refined fluorine positions at all three tetragonal states. The equatorial bonds in the central refinements were only 0.29% to 0.57% shorter than the axial bonds. That difference was enough to move every angle outside the one-degree accuracy target. In a separate SrTiO₃ electron diffraction study, the same estimate came within 0.26°.

## Test

Can diffraction peak positions alone measure an octahedral rotation near a change in crystal symmetry? We used a CaTiO₃ study to choose the test, then held out two entire works. The fluoride study contains six pressure refinements. Its three cubic states fall outside the tetragonal model. The SrTiO₃ work contributed one low-temperature structure. The test counts each work once. We specified the model, threshold, exclusions and sensitivity calculation before reading either held set of structural parameters.

In the tested I4/mcm setting, the axial bond has length c/4. The equatorial bond projects a distance a/(2√2) along the line between adjacent metal sites. If both bonds have equal length, their ratio gives cos(φ) = √2 a/c, where φ is the rotation from that line. The deposited equatorial ligand site (x, x + ½, 0) gives an independent calculation of the angle within the same structure, φ = atan(4|x − ¼|). A rigid rotation and a change in relative bond lengths can both change the cell axes. The ligand position distinguishes their geometric contributions.

| Work and COD record | Rotation from ligand | Rotation from cell axes | Axes minus ligand | Equatorial / axial bond |
|---|---:|---:|---:|---:|
| CaTiO₃ 1567489, discovery | 4.94° | 2.41° | −2.53° | 1.00284 |
| SrTiO₃ 2310687, held | 1.12° | 1.38° | +0.26° | 0.99990 |
| KMnF₃ 4030702, held | 2.15° | 4.85° | +2.69° | 0.99713 |
| KMnF₃ 4030703, held | 2.75° | 6.70° | +3.95° | 0.99432 |
| KMnF₃ 4030704, held | 7.14° | 9.06° | +1.92° | 0.99523 |

At the first two fluoride states, assuming zero rotation even gave a smaller absolute error than assuming equal bonds. At the last state, the cell axes improved on zero. At the middle state, the measured axes can give one-degree accuracy with the equal-bond formula only if the actual equatorial/axial ratio lies between 0.99811 and 1.00221. The central refined ratio was 0.99432.

## Uncertainty and checks

For each fluoride refinement we varied a, c and x together over a box of one quoted standard uncertainty per parameter. The smallest overestimates in the three boxes were 2.02°, 3.06° and 1.59°. Doubling all three bounds gave minima of 1.32°, 2.16° and 1.26°. The angle difference is monotone in each input over those boxes, so the extrema occur at corners. These are sensitivity bounds. Covariances, model errors, and variation between specimens require other evidence. The SrTiO₃ table has no printed standard errors for those inputs. Its one-rounding-box difference ranged from −0.19° to +0.60° in the table's sign convention. Tsuda and Tanaka independently report a rotation of 1.12(4)° in their paper.

A separate Cartesian calculation recovered the fluoride bond distances to their printed precision. A synthetic regular octahedron gave exact recovery at 0° and 5°. Changing the bond ratio to 1.003 at a true 5° moved the cell-axis estimate to 2.32°. None of the central measured states required clipping the cosine.

We also challenged the assumption that bond inequality must change with pressure. No single fixed bond ratio gave all three *central* fluoride angles within one degree. After varying the inputs by one standard uncertainty, the allowable common ratios overlapped from 0.99610 to 0.99657. A constant, slightly unequal bond ratio remains a viable explanation. These refinements concern average structure. They do not resolve local rotations or establish a mechanism for a deposition.

## Follow-up

At matched pressures on a fresh KMnF₃ crystal, measure fluorine positions using multiple ligand-sensitive reflections and an independent cell calibration. A fixed bond ratio predicts overlap of the three one-degree ratio intervals. If improved uncertainties separate those intervals, the deformation must vary across the tested states within this structural model.

## Reproduction

From the result directory run the following commands. The code uses Python 3 and the standard library. Source versions, citations and checksums are in files/source.md and files/inputs.sha256.

```sh
export DOWNLOAD_LOCK="$PWD/download.lock"
sh files/fetch.sh inputs discovery
sh files/fetch.sh inputs holdout
sh files/replay.sh inputs > rerun.txt
cmp files/central-rerun.txt rerun.txt
```

Codex (GPT-6) performed the analysis and wrote the report for SCI pilot role material-1. The self-check is an author check.
