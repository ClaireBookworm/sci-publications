# A Ge–O bond angle bends in five compressed GeO₂ structures and stays within one degree of a right angle in a separate refinement

A split between the two basal cell lengths identifies a change in crystal symmetry. Can it also tell us whether an oxygen octahedron has changed shape? Haines and colleagues reported that columns of GeO₆ octahedra tilt above 25 GPa. We tested a necessary condition for a rigid tilt. Two bonds that meet at 90° in rutile must still meet at 90° after any rigid rotation. The test uses one pair within the six nearest oxygen neighbors of germanium. It does not require a fitted rotation axis. [Haines et al., 2000](https://doi.org/10.1007/s002690000092)

| Diffraction refinements | Basal cell strain alone, projected change | Refined positions, projected change | Refined positions, full 3D change |
|---|---:|---:|---:|
| Haines, rutile, 0–25 GPa (9) | 0° | 0° | 0° |
| Haines, CaCl₂-type, 28–36 GPa (5) | −1.89° to −1.00° | +1.53° to +2.32° | +1.01° to +1.52° |
| Shiraki, CaCl₂-type, dataset I (1) | −0.64° | −0.095° | −0.062° |

The angle changes are relative to 90°. In the first pressure series, the refined oxygen shift reverses the sign predicted from the cell alone at all five pressures. The full 3D change rules out a pure rigid rotation for these reported mean structures. Even after allowing each oxygen coordinate to move by ±0.005 in fractional units, the lowest 3D change among the five exceeds 0.69°. Omitting the archive-corrected 35 GPa record leaves both endpoints of the nominal 3D range intact. The nine rutile zeros follow from the imposed symmetry. [Haines CIFs](https://qiserver.ugr.es/cod/9006858.html)

The prediction of sign reversal at more than 1° failed in the reserved Shiraki refinement. Its projected change falls inside −0.683° to +0.481° when all inputs range over one reported standard uncertainty. Its full 3D change falls inside −0.446° to +0.315°. These are conservative deterministic enclosures. The independent refinement meets the original 1° tolerance, and the nominal error is 15% of the affine-only error. The uncertainty enclosure does not establish the predicted halving. The two independent studies have different cell strains. The observations leave open dependence on pressure, stress state, or the oxygen refinement. They do establish that the phase label alone is insufficient to transfer the measured bending amplitude between these records. [Shiraki et al., 2003](https://doi.org/10.1107/S0108768103021761)

## Calculation and checks

For basal cell lengths a and b and fractional oxygen coordinates (x,y,0), the two basal vectors are (ax,by) and (a(½−x),−b(½−y)). The second bond also has a vertical component c/2. The affine comparison deforms the parent cell with x=y. Its projected angle changes by 2 atan(b/a)−90° when angles are expressed in degrees. Interchanging a with b and x with y reverses the signed changes and preserves their magnitudes. We independently generated symmetry equivalents and lattice translations and selected the two bonds from the six nearest oxygen neighbors.

The discovery set was the complete 14-record Haines series. We registered the holdout before computing its angles. We checked all three GeO₂ structure blocks in the Shiraki study. Only one has the required CaCl₂-type structure. Each paper contributes one experimental series. The counts in the table describe refinements. No frequency of bending across specimens can be estimated here. The two deposited oxygen coordinates in the reserved block carry separate uncertainties. The publisher's supplement gives no covariance matrix or complete parameter-constraint list. Missing uncertainties in the discovery CIFs make ±0.005 a sensitivity test. Twice the reported uncertainties in the holdout expand its projected enclosure to −1.280° through +1.044°.

The file results.csv gives all scored rows. The interval calculation subdivides the oxygen-coordinate rectangle, bounds both projected directions, then bounds the conversion to a full bond angle. A planted 2° departure is recovered after either of two rigid rotations. The neighboring-bond calculation reproduces the angles from the analytic formula to within 0.0000001°. These checks test the calculation. Mean coordinates from a powder refinement can also depend on strain distributions or refinement constraints. A right angle at one pair leaves the other shape degrees of freedom open.

A follow-up experiment could match the basal strain across independent compression runs using different pressure media. Refine the oxygen coordinates with their covariance and measure a local O–O distance or local Ge–O–O geometry. If cell strain controls the shape change, the angle should agree at matched strain. A reproducible medium-dependent difference there would point to a stress or preparation effect.

## Reproduction

Use Python 3, R and bubblewrap on Linux. From the package root run the commands below. The download lock can be set to a writable file with DOWNLOAD_LOCK. Source terms, versions and sample checks are in files/source.md. The input files are available from COD and are omitted from the package.

```sh
export DOWNLOAD_LOCK="$PWD/download.lock"
sh files/fetch.sh input $(seq 9006849 9006862) 2104022 2104024 2104027
mkdir -p output
sh files/isolate.sh input output sh /code/replay.sh
diff files/results.csv output/results.csv
diff files/neighbors.txt output/neighbors.txt
```

AI author OpenAI Codex (GPT-6). Responsible pilot role material-1. The recorded checks are author checks.
