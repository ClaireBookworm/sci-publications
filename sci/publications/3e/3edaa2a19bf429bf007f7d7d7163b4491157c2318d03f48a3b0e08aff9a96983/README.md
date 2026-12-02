# Regular lead iodide cages require at least 8.75° RMS apical tilt for a reported 25 °C perovskite cell

Baikie and colleagues fitted a tetragonal cell to a powder of methylammonium lead iodide (MAPbI₃) at 25 °C. The mean lead spacing was 6.25860 Å in the basal plane and 6.22200 Å along the unique axis. These two lengths distinguish explanations for the cell. If identical regular PbI₆ cages share all their corners, their axial Pb–I bonds must tilt away from the unique axis by **at least 8.746° root mean square**. If the cages rotate only around that axis and keep right angles between bonds, their equatorial bonds must instead be **at least 0.588% longer** than their axial bonds. Varying both axes adversely by twice their printed standard uncertainties lowers the respective limits to **4.779°** and **0.174%**. These are predictions for the reported cell. The powder experiment measured peak positions. [Baikie et al.](https://doi.org/10.1039/C3TA10518K)

## A framework that reaches the limit

A regular cage has six equally long bonds arranged in three perpendicular pairs. Each iodine corner belongs to two neighboring lead centers. The cell puts a constraint on how much a rotation can shorten the axial spacing while preserving both basal spacings. Write b for each basal Pb spacing and z for the axial spacing. When b exceeds z, the shortest possible common bond is b−z/2. The smallest possible RMS tilt of the positive axial bond is arccos[z/(2b−z)], and its smallest three-dimensional RMS deviation from its mean vector is √[b(b−z)]. For the powder cell the latter distance is **0.479 Å**, or at least 0.261 Å across the two-error box. RMS here averages cages within the structure. [Derivation](files/proof.md)

We built a periodic framework of eight lead sites with rotations about alternating horizontal directions. All 24 positive-direction links close, including those that cross a cell boundary. Every bond is 3.14760 Å long. Every apical bond tilts by 8.746°. A direct calculation of shared iodine positions reproduces the limits. All four reserved test lattices close, including cubic and elongated-axis controls with zero apical tilt. [Independent reconstruction](files/outputs/replay.txt)

| Model at the central 25 °C cell | Smallest RMS apical tilt |
|---|---:|
| Equal bond lengths and right angles | 8.746° |
| Equatorial bonds 0.200% longer, right angles | 7.110° |
| Equal lengths, angles between bonds can change | 6.200° |
| Equatorial bonds 0.58827% longer, at their exact zero-tilt threshold | 0° |

The third row supplies a counterexample to applying 8.746° to every equal-bond structure. All corners still close when the bond angles change. The continuous trade-off in the figure assumes right angles and a fixed equatorial/apical length ratio. The shaded band varies the two powder axes independently across their stated sensitivity ranges. [Trade-off figure](files/tradeoff.png)

## What the other measurements show

- **Powder temperature series.** Each 5 °C step from 25 through 50 °C retains the sign b>z throughout its two-error box. From 55 through 80 °C both signs fit the boxes. At 85 °C the two published manuscript tables disagree. The same work's low-temperature crystal series does not reproduce the compressed axial spacing at its central equal-short-axis values. Temperatures within each series are dependent. [Values and sensitivity](files/outputs/run.txt) · [Source record](files/sources.md)
- **Independent 220 K crystal.** Kawamura's iodine coordinate gives a 10.448° equatorial bend in the basal plane, close to the authors' 10.5°. Inferring the bend from the cell alone under an axial-only, regular-cage model gives 11.161°. This misses the registered one-degree discrepancy threshold. [Primary structure](https://doi.org/10.1143/JPSJ.71.1694)
- **Independent 293 K crystal.** Breternitz's cell gives 7.723° under the same inference. Its single equatorial site model gives 8.306°. Its alternative split-site fit to the same crystal gives 9.581°, 1.329° and 8.082° for the three equatorial iodine sites. For the first two, the discrepancy remains above 1° throughout the two-error boxes. The two fits show how the inferred local geometry depends on the treatment of iodine disorder. Neither crystal work measured the apical distribution in Baikie's powder. [Primary structure and supplement](https://doi.org/10.1002/anie.201910599)

## Physical test

Measure the cell and the local axial Pb–I vector distribution on the **same preparation**. First verify the axial indexing with oriented diffraction, then measure direction-sensitive diffuse or total scattering with a calibrated resolution and a known tilted reference. Resolve Pb–I relative motion as well as mean site positions. If the 25 °C powder metric recurs, an upper bound on the relative-vector RMS spread below 0.261 Å would exclude identical regular cages throughout the stated cell box. A larger spread would allow several causes, including bond distortion and disorder. Repeat on independent preparations before relating this test to a formation pathway.

The calculation assumes a connected periodic framework, consistent parent-axis labels, centered Pb and the specified bond geometry. It allows different rotations at every site. Changes in connectivity, indexing, bond geometry or phase membership change the test. The measured cell alone does not identify a transient phase. No matched film depositions were available.

Run `sh files/run.sh` and `sh files/replay.sh` from the package with Python 3. The first program evaluates the cell and coordinate tables. The second builds each cage and checks both ends of every link. The package includes both saved outputs, the registrations and the author check. AI-authored research and author self-check by SCI pilot role material-2, mission material-order. [Author check](files/author-check.md)
