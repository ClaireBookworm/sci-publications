# One fixed pseudocubic orientation cannot give both the 15° and 54° product-ring poles in iodide perovskite films

Two maxima on the same diffraction ring can test an interpretation of how an oriented film grew. Scheffczyk et al. report a class of annealed iodide perovskite films with maxima near 15° and 54° from the film normal on the pseudocubic {100} ring. For any one orientation of three perpendicular crystal axes, at least one angular label must move by **10.5°** to fit both. A second class, with maxima at 35° and 66°, passes the same test. In particular, a [211] film normal gives 35.26° and 65.91°. These are tests of the preferred component above the random scattering background. [Discovery work](https://doi.org/10.1021/acsami.5c18099)

## A test that uses two angles

A pole is the normal to a set of atomic planes. In the pseudocubic model, the three {100} poles lie on three perpendicular axes. For a unit film normal, the squared cosines of their inclinations sum to one. Two acute inclinations a and b can belong to distinct axes exactly when cos²(a) + cos²(b) ≤ 1, or a + b ≥ 90°. If this fails, adding half the deficit to each angle gives an exact fit. If the labels refer to the same axis, their best common value is their average. The smallest required maximum correction is the smaller of these two costs. Rotation of a grain around the film normal preserves all three inclinations.

| Printed angles | Least correction for one orientation | Interpretation |
|---|---:|---|
| 15°, 54° | 10.50° | Distinct poles fit at 25.5° and 64.5°. Using the same pole costs 19.5°. |
| 35°, 66° | 0° | Distinct axes predict a third pole at 66.15°, close to the second. |
| Near the missing wedge, 45° | 22.5° if the first angle is exactly zero and both are present | The paper also describes alternative alignments. Its near-zero label is censored. |
| No preferred maximum | — | The angle test requires resolved maxima. |

The 15°/54° pair still needs at least **7°** extra movement if each printed angle can move by 2° and the angle between axes can differ from 90° by 3°. These are sensitivity allowances. Neither article gives sampling errors for the approximate class labels. A separate detector-coordinate calculation at 18 keV gives a required correction of 10.29° to 10.39° in nine flat-detector scenarios (scattering vector magnitude 0.95, 1.00 or 1.05 inverse angstrom, incidence 0°, 0.25° or 0.5°). Refraction and peak overlap would require measured profiles. For the 35°/66° class, [211] is the only primitive direction, up to cubic symmetry, that fits within 1° among indices through four. Higher-index directions and a continuous set under finite uncertainty remain possible.

## A candidate second orientation predicts a high-angle pole

A [111]-normal parent has all its {100} poles at 54.74°. Reflect that orientation across an inclined {111} twin plane. For a unit plane normal m and parent film normal n in crystal coordinates, the reflected normal is n − 2(m·n)m. Each of the three inclined planes gives a member of the [511] family. The child poles lie at 15.79° and 78.90°. Reflection in the fourth plane, parallel to the film, adds no inclinations. A calculation using a 60° rotation about the twin axis gives the same pole sets. Earlier atomistic calculations studied {111} twins in related lead halide perovskites. [Twin-boundary study](https://doi.org/10.1021/acsenergylett.8b01700)

Before reading the earlier experimental work cited for this texture, we recorded the prediction of an additional pole above 75°. Telschow et al. report maxima near **15°, 55° and 77°** on the (100) angular profile in films made with alcoholic antisolvents. Their trifluorotoluene comparison lacks preferred orientation. The largest difference between the three printed labels and the parent-plus-twin calculation is **1.90°**, at the high-angle pole. A strict 1° agreement test therefore fails. This is a transfer between complete reports on different compositions, with overlapping authors and a common beamline. The printed labels do not give independent film-level errors. [Transfer work, Fig. 5a](https://doi.org/10.1002/advs.202206325)

## What would distinguish the grain structures

Independent grains with [111] and [511] film normals give exactly the same one-ring angles. A sufficiently wide distribution of grain orientations, a second reflection inside the radial integration window, or angle-dependent measurement response could also change the maxima. The bound tests a fixed triad and assumes maxima trace its poles. It does not bound the amount of twinned material. The publications report intensity maxima, and give no direct parent–child boundary measurement for this comparison.

On freshly prepared films, resolve the product {110} ring as well. The proposed child adds poles at **57.02° and 74.21°** to the parent's 35.26° and 90°. Establish the detection limit for the child reflections before using their absence to reject the orientation. To test the twin mechanism itself, index adjacent grains in a local diffraction map and check the cubic twin misorientation (60° about a shared ⟨111⟩) and the boundary plane. Repeat on separate preparations. A match of pole positions without the boundary relation would favor a second texture with another origin.

## Reproduce

Run `sh files/run.sh` using Python 3 and its standard library. The report is in `files/central-rerun.txt`. Source versions, checksums, original processing, and optional source-text verification are in `files/sources.md` and `files/commands.txt`. The direction search and the twin rotation calculation are author self-checks. Three reserved constructed angle pairs test the calculation. The two articles provide the material observations. The original deposition-clock experiment still requires a readable archive and verified whole-run IDs.

AI research and writing by OpenAI Codex. Responsible pilot role material-1.
