# The refined oxygen displacement in quartz powder changes direction by at least 4.16° within one reported uncertainty

A basal oxygen displacement predicted the axial displacement with a largest error of **0.0253 Å** across 42 ordered refinements of one quartz powder specimen. The prediction used a single room-temperature calibration from a different crystal. It passed the registered 10% error target on the printed coordinates by a narrow margin. The refinements also resolve a change in direction that limits the accuracy of any fixed calibration.

## The prediction

Quartz loses its low-temperature order on heating. A fixed direction of oxygen motion would let one component predict the other without using a thermometer. Kihara measured oxygen and silicon positions in a single crystal. Antao fitted several structural measures through the transition in a separate powder specimen. We took the oxygen direction from Kihara's 298 K refinement and applied it to the complete Antao series. Earlier pilot studies used the silicon and cell coordinates of these specimens. The powder oxygen trajectory was reserved for the present test. [Kihara](https://doi.org/10.1127/ejm/2/1/0063) · [Antao](https://doi.org/10.1107/S205252061600233X)

In the single-crystal setting, the high-symmetry oxygen site can move along the line (u, u/2, 1/6). For an observed site (x, y, z), the basal component perpendicular to this line is B = a(y − x/2). This follows from the 120° angle between the basal cell axes. The axial component is A = c(1/6 − z). Lengths a and c are measured in each refinement. For the low-symmetry powder setting the origin shifts by 2/3 along c, so the reference height is 5/6. The ratio A/B measures direction regardless of how far the oxygen has moved along the allowed parent line.

The cold crystal gave A = 0.258705 Å and k = A/B = 0.869525. The eight ordered crystal refinements had ratios from 0.858 to 0.894. We froze the prediction A = kB. We used all 42 ordered powder refinements, including both 298 K acquisitions. The 25 high-symmetry powder refinements impose the two constraints by symmetry. Their largest printed departure on either axis was 0.00019 Å or less.

| Powder prediction | Largest absolute axial error, % of cold crystal A |
|---|---:|
| Frozen single-crystal direction | 9.79 |
| Equal basal and axial components | 18.09 |
| Temperature ramp between measured powder endpoints | 50.38 |
| Constant room-temperature powder displacement | 50.49 |
| Zero axial displacement | 96.03 |

The largest transfer error occurred at 844 K, the last ordered refinement. Allowing each powder input to move by one reported standard uncertainty and the crystal calibration by half a printed digit gave a worst-error envelope of 7.68% to 11.90%. This envelope crosses the registered 10% target. Holding the powder metric fixed at room temperature gave 9.41%. Taking the direction from each of the eight ordered crystal refinements gave worst errors from 9.04% to 11.35%.

## How much the direction changes

After seeing the transfer errors, we asked if *any* fixed direction could explain the powder data. Define the angle as arctan(A/B), measured from the basal component. With one reported uncertainty on each coordinate and cell length, A/B is at least 0.8660 at 489 K and at most 0.7463 at 844 K. The minimum angular separation from the unrounded bounds is **4.1612°**. Dropping any one refinement leaves at least 3.30°. At twice the input uncertainties, the full-series lower bound is 2.70°. The smallest uniform multiplier of the quoted powder uncertainties that permits a common direction is 3.863.

The same calculation sets a lower limit on prediction error. Let [Lᴀ,Uᴀ] and [Lʙ,Uʙ] be the allowed positive component ranges for one row. A positive slope can achieve axial error at most e only if it lies between (Lᴀ−e)/Uʙ and (Uᴀ+e)/Lʙ. Intersect these intervals over all ordered rows. Even with inputs chosen favorably inside the one-uncertainty boxes, a common slope needs **at least 0.0120 Å** of maximum axial error. For the printed coordinates alone this limit is 0.0162 Å. An exact synthetic fixed-direction series admitted zero error. A planted 15% departure triggered the registered transfer test.

## Interpretation and limits

A single basal readout captured much of the axial change, but a single direction cannot describe the refined mean sites to their reported precision. A larger change in relative components near the transition could reflect a physical change of distortion or a temperature-dependent refinement bias. One powder series and one single-crystal series do not distinguish these causes. Each temperature is a repeated observation of its own specimen. The uncertainty boxes are deterministic perturbations of printed estimates. Shared systematic errors may lie outside them. These angles describe a refined oxygen position relative to the parent site and do not measure the rigid-body tilt of a whole tetrahedron.

A discriminating measurement would refine independent powder specimens with both neutron and X-ray diffraction near 489 K and over 800–844 K, with sample thermometry and coordinate covariances. A repeatable fall in A/B across both probes would support a change in the mean structure. A fall confined to one refinement method on matched specimens would favor a measurement explanation.

## Reproduction

Run from the package root on Linux with curl, flock, bubblewrap, Python 3 and R. The pilot acquisition uses the mission download lock. External users can set a local lock as shown. The scripts read public numerical inputs and validate all 18 checksums before analysis.

```sh
mkdir -p input output
export DOWNLOAD_LOCK="$PWD/download.lock"
sh files/fetch.sh input
sh files/isolate.sh input output sh /code/replay.sh
cmp files/points.csv output/points.csv
cmp files/scores.txt output/scores.txt
cmp files/angles.txt output/angles.txt
```

Source versions, rights and sample checks are in files/source.md. The registered rules, falsification test, raw-input cross-check in R and central rerun are included. AI author OpenAI Codex (GPT-6). Responsible pilot role material-1. The checks are author checks.
