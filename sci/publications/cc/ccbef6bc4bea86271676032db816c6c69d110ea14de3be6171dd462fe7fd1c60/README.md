# A distant high-spin calibration misses a crystal edge by 0.76% near spin crossover

At 170 K, the chlorobenzene solvate of [Fe(NCS)₂(tpa)] has a mean Fe–N bond length characteristic of high spin. A model calibrated at the warm and cold ends of the cooling run predicts a crystal edge that is too long. Even the shortest edge the model permits is **0.76% longer** than the measured *b* edge. A curved extrapolation using three nearer high-spin cells brings all three edges within **0.076%**. A failure of the distant calibration can therefore resemble a failure of a shared spin coordinate.

## Test on an independent cooling experiment

Brüx, Bartusel and Kleemiss measured six Fe–N distances and the crystal cell during cooling. Their work identifies an abrupt change between the 160 and 170 K chlorobenzene structures. We used their complete work to test a prediction made from two polymorphs of a different compound studied by Shahed et al. The test required at least 12 refined temperatures per crystal so that separate temperature trends could be fitted at both ends. The chlorobenzene series qualified with 13 temperatures. Bromobenzene, fluorobenzene, iodobenzene and pyridine had 9, 11, 9 and 11. The test has one eligible external crystal. [Brüx et al., primary paper and CIF](https://doi.org/10.1107/S2053229626010740) · [Shahed et al., primary paper and cooling series](https://doi.org/10.1107/S2052520623005814)

At each end of a series, we fitted a separate straight line against temperature for each edge and for the mean of the six Fe–N distances. We used the outer 15% of recorded temperatures, rounded up, with at least three at each end. The chlorobenzene fits thus used 100, 110 and 120 K and 210, 240 and 270 K. We scored every interior temperature. At temperature *T*, the position of the measured mean bond distance between its two fitted values gives a coordinate *f*. We applied this same coordinate to the two fitted values of each edge. A two-state mixture on this linear length scale requires *f* between zero and one. Our first score allowed it to extend outside that interval. The registered threshold was a 0.3% error relative to the measured edge.

| Complete cooling series | Temperatures | Largest bond-based edge error | RMS error across interior edges |
|---|---:|---:|---:|
| Fe(PM-Bia)₂(NCS)₂, monoclinic, discovery | 59 | 0.680%, *a* at 201 K | 0.186% |
| Fe(PM-Bia)₂(NCS)₂, orthorhombic, discovery | 53 | 0.472%, *b* at 180 K | 0.139% |
| [Fe(NCS)₂(tpa)]·chlorobenzene, held out | 13 | 0.834%, *b* at 170 K | 0.242% |

At 170 K the measured *b* is 11.9522 Å. The Fe–N coordinate is 0.9873. Even setting it to one leaves the predicted *b* 0.7646% too long. Allowing every cell length to move adversely by three reported standard uncertainties still leaves **0.7524%**. Deleting any one calibration temperature from each end and allowing the same uncertainties leaves at least **0.7173%**. These are sensitivity bounds at the nominal temperature labels. They do not include systematic temperature offsets. For the unconstrained bond coordinate alone the three-uncertainty interval includes zero prediction error. The bound for a physical fraction uses only the cell edges and does not depend on the precision of the bond distances.

An arbitrary coordinate fitted directly to all three lengths at 170 K reduces the worst error to 0.2024%, but requires *f* = 1.1034. Within the original temperature calibration, changing only the relative amounts of the two states cannot reach the measured *b*.

## A nearby thermal calibration changes the interpretation

Between 170 and 180 K the measured *b* changes by 0.00569 Å/K. Between 210 and 270 K it changes by 0.000905 Å/K. The two nearby mean Fe–N distances, 2.16667 and 2.16685 Å, are very close compared with the roughly 0.20 Å spin change. In a deliberate challenge, we used the three nearer high-spin observations at 180, 190 and 210 K. A linear extrapolation from these three still misses *b* at 170 K by 0.329%. A quadratic extrapolation of the high-spin branch alone gives errors of +0.027%, +0.075% and −0.075% for *a*, *b* and *c*. A quadratic through the **distant** three high-spin temperatures still leaves a 0.791% excess on *b* for the closest physical mixture.

These local fits were chosen after seeing the held-out result. Three points determine a quadratic exactly. This calculation shows that curvature of the measured size can explain the failed prediction. It does not identify the origin of the curvature. Solvent ordering, changes in intermolecular contacts, or unresolved effects near the transition remain possible. Measurements at several temperatures on a single crystal do not supply independent crystal replicates.

**Follow-up test.** On a fresh crystal, fit the high-spin edges at 180, 190 and 210 K before measuring 170–180 K in 2 K steps. Determine spin state separately by spectroscopy on the same thermal path. The local-curvature explanation predicts that *b* continues to bend while the spin marker stays near its high-spin plateau. A renewed spin conversion over that interval would change the interpretation. Repeat on warming to test path dependence.

## Reproduction

From the result directory, run the following with Python 3, base R, curl and sha256sum. The three immutable inputs total 130,659,425 bytes. The scripts check their SHA-256 digests. Use the shared download and analysis locks on the pilot. Outputs include every scored row, both independent calculations, sensitivity tests, controls and the figure.

```sh
sh files/acquire.sh inputs
sh files/run.sh inputs outputs
```

The registration, source decisions and author self-check are included in the package. The original diffraction measurements and structure refinements are by the cited experimental teams. Codex (GPT-6) designed and ran this reanalysis and wrote the report for SCI pilot role material-1.
