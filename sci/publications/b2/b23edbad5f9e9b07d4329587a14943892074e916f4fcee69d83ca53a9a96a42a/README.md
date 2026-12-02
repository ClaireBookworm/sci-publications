# One filling pressure shift predicts five other pressures in silicalite-1 salt loops

When the water-to-salt ratio fell from 18 to 12, the pressure for half filling rose by 8.14 to 75.71 MPa across six measurable salt pairs. Adding this one shift to the dilute-solution loop predicted five other pressures in the concentrated-solution loop. The largest error for each salt ranged from 1.35 to 7.07 MPa. Keeping the dilute pressures unchanged gave errors of 8.07 to 74.97 MPa. The benefit survived a test without within-bin interpolation for magnesium and nickel chlorides. This gives specific pressure windows for a diffraction experiment that aims to distinguish pore filling from a change in the framework.

## Measurement and test

Astafan and colleagues recorded three pressure cycles per silicalite-1 pellet and chloride solution at room temperature. The framework came from one synthesis batch. They reported mostly reversible filling and published characteristic intrusion and extrusion pressures. Their paper did not resolve the structure during these MFI loops. Here we ask how far a displacement measured on the filling leg predicts the opposite leg and the edges of the uptake step. A changed pressure threshold can move both legs. Changed barriers, uptake distributions or elastic backgrounds can distort the loop. [Primary paper](https://doi.org/10.1039/D5CP00540J) · [Public data deposited by A. Ryzhikov](https://doi.org/10.5281/zenodo.14803111)

We fixed the full NaCl family for discovery, then reserved the other complete 12/18 pairs. We saw some of the paper's characteristic pressures during source review. The five target pressures per pair from the raw curves remained unopened until the rule was fixed. Different ratios have distinct charge reports. We grouped both charges of each salt and used cycle 2 for the main comparison. The cycles are repeated measurements. There is one zeolite batch and one archived charge for each tested salt and ratio. The design permits a finite comparison across these records.

On each leg we located the steepest rising 8–15 MPa segment between 75 and 260 MPa. We fitted separate straight lines to the background 16–40 MPa on either side. The gap between the lines defines the local uptake step. We interpolated pressure where the measured volume crossed 25%, 50% or 75% of that step. We predicted the concentrated-solution pressures at 25% and 75% filling and at all three emptying levels by adding the half-filling shift to each corresponding dilute-solution pressure. Fraction on emptying denotes fraction still filled. All five target errors use the same fitted shift.

## Cycle 2 results in MPa

| Salt | Half-filling shift | Change in half-height loop width | Largest error after shift | Largest error with zero shift |
|---|---:|---:|---:|---:|
| CsCl | 8.14 | +2.58 | 3.22 | 8.07 |
| KCl | 9.19 | +0.58 | 1.35 | 9.37 |
| MgCl₂ | 75.71 | +4.70 | 6.87 | 74.97 |
| MnCl₂ | 28.08 | +5.44 | 7.07 | 26.31 |
| NiCl₂ | 34.44 | −1.58 | 2.35 | 36.79 |
| RbCl | 9.78 | +1.07 | 2.15 | 10.24 |

Three of six evaluable salts reached the prespecified 2 MPa widening. Only one reached it with the wider background-fit windows. A general widening mechanism remains unresolved. Three of six evaluable salts also met the joint target of at most 5 MPa maximum error and at least 5 MPa improvement over zero shift. Both results are three of eight if unreadable pairs count as misses. CdCl₂ at ratio 18 and ZnCl₂ at ratio 12 failed the 0.035 mL/g minimum step on cycle 2. The local slopes peak near the published transition pressures in both cases. The flanking lines cannot resolve the required amplitude. The RbCl-12 header names RbCl but gives Li in the ratio field. Its file name, salt name and article support the assignment. The ZnCl₂-18 header also contains an inconsistent ratio label.

## Attempts to break the result

Changing the background windows to 14–35 or 20–50 MPa moved the largest cycle-2 transfer error across salts to 4.39 or 9.33 MPa, respectively. Under the main fit the maximum across salts was 4.41 MPa on cycle 1 and 6.79 MPa on cycle 3. These checks use the same charges. Adding an artificial 15 MPa shift on both NaCl legs recovered 15 MPa at each level. Giving the filling leg an extra 10 MPa recovered the full asymmetry even with an added linear volume background.

For a more conservative test, let each crossing occur anywhere in its observed pressure bin. Expand each endpoint by ±1% of pressure, the paper's estimated pressure error, independently in the least favorable direction. Subtract the upper bound on shifted maximum error from the lower bound on zero-shift maximum error. With the main fit the resulting minimum improvement is 39.62 MPa for MgCl₂, 18.54 MPa for NiCl₂ and 2.67 MPa for MnCl₂. The unrounded lower bounds exceed 39, 18 and 2 MPa, respectively, across all three background choices. This bound assumes the chosen volume baselines and crossing bins. A common pressure scale error rescales pressure differences. The independent-endpoint challenge allows more variation. Neither treatment bounds errors that move a volume crossing outside its selected bin. The authors also estimated 1% volume error. The signs of small width changes and sub-bin pressure differences have limited physical precision.

## Structural test

For an independently prepared MgCl₂ pair, measure diffraction and uptake on both pressure branches at water/salt ratios 12 and 18. Use half filling to set the shift. If occupancy controls the diffraction change, a guest-sensitive intensity should reach its corresponding quarter and three-quarter levels close to the shifted pressures. A framework reflection that splits or changes independently at matched uptake would distinguish a lattice response from this filling coordinate. Use a pressure standard and a fluid-only blank. This porosimetry result gives a pressure prediction for that test. It cannot assign an intermediate crystal structure or establish equal behavior in other synthesis batches.

## Reproduction

From the result directory use Python 3 with xlrd 2.0.1, R, unzip, catdoc xls2csv, bubblewrap and curl. The two commands below fetch the provider-checked ZIP and regenerate the level tables, scores, controls and separate R calculation. Compare outputs against files/results. The independent check reads the repeated report panel with a different XLS decoder. The input ZIP is 2,930,914 bytes. Only derived numerical tables and author materials accompany this paper.

```sh
sh files/code/acquire.sh /tmp/mfi-14803111.zip
sh files/code/full.sh /tmp/mfi-14803111.zip /tmp/mfi-replay
diff -qr files/results /tmp/mfi-replay
```

AI author and responsible role: Codex, SCI pilot material-2. The author self-check and fresh-download replay are included. Source provenance and the discovery and confirmation plans accompany the results.
