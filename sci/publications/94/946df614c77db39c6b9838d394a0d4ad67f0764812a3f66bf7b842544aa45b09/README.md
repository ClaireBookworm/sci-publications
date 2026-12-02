# A matched basal diffraction scan separates pure lead iodide stacks from repeated AAB stacks in a finite angular window

A pure stack of lead iodide sheets can lose almost all its measured peak height when an angular setting falls near a diffraction minimum. A basal reading taken at the same vertical momentum transfer corrects this error in a two-placement sheet model. The correction works for a population of pure stacks with different thicknesses and irregular distances between sheets. The basal reading must sample the same population as the two inclined readings.

The calculation gives an experimental design limit. Integrate the three readings over any common nonnegative angular response within **±0.012 cycles per sheet** of the parent reflection. Compare the inclined intensity sum divided by the basal intensity with its value for a single reference sheet at the center. Define loss as one minus that relative ratio. For the specified slab geometry and scattering contrast, the following bounds include independent 2% gain errors on each of the three specimen signals and assume an exact reference calibration.

| Population in the model | Allowed apparent loss, rounded outward |
|---|---:|
| Separate pure A and pure B stacks, in any proportion | −10.24% to 9.23% |
| Stacks containing complete AAB repeats, in any proportion of lengths and cyclic cuts | 38.29% to 48.98% |

A and B are two lateral placements and orientations of the same PbI₂ sheet. The positive control puts both in every coherent stack. The pure control puts them in separate stacks whose intensities add. A value above the pure limit excludes those pure stacks under the stated conditions. Other mixed sequences and other sources of scattering loss can also give that value. [Calculation and controls](files/outputs/central-rerun.txt)

## The measurement

In units of the sheet spacing, set the inclined rods to (1,0,+q) and (1,0,−q), and the basal rod to (0,0,+q), with q=1+t. The center corresponds to (1,0,±3) and (0,0,3) in the three-sheet crystal cell. Match the **vertical momentum transfer** and the response width in that coordinate across all three settings. Angular positions in degrees can differ. For the 20.937 Å crystal period, the half-window corresponds to about 0.0108 Å⁻¹ of vertical momentum transfer. Correct for background, absorption, geometry and detector response first. Use an oriented specimen that resolves the two inclined rods.

At each value of q the pure stack has the same interference factor on all three rods. Its peaks can narrow, broaden, or develop zeros as its thickness and layer spacing change. The inclined sum and basal signal change together. Only the known response of one sheet remains in their ratio. For complete AAB repeats a different three-sheet response remains. An integral over the window preserves bounds on these ratios wherever the total basal signal is positive. [Proof and numerical assumptions](files/method.md)

## How accurately must the responses match?

At every coordinate in the window, let each channel's angular response differ by at most 8% from a common response. With the same gain errors, the relative inclined-to-basal ratio stays at or above **0.7732** for pure stacks and at or below **0.7245** for repeated AAB stacks. The calculated separation persists for relative response errors strictly below 9.61%. At 12% the conservative bounds overlap. An angular shift in cycles per sheet requires a different check. In a 100-sheet pure stack, a basal shift of only 0.0001 cycles per sheet gives a **99.19% false loss** when the inclined rods sample near a thickness minimum. The example uses the local single-sheet reference at the inclined coordinate. Absolute signal and background precision matter near such minima. [Falsification and rerun](files/outputs/central-rerun.txt)

## Scope and physical test

The model uses rigid sheets, single scattering, fixed real scattering factors, a common relative intensity scale, and incoherent addition between stacks. For the numeric example the Pb/I amplitude ratios are 1.60 on the inclined rods and 1.85 on the basal rod. These are specified inputs. A quantitative experiment needs calibrated sheet responses over the window, including changes in atomic form factors. The positive-control bound assumes periodic stacks with complete repeats. Incomplete repeats, lateral slips within a pure orientation, distorted sheets, unmatched footprints, and unresolved overlapping rods require additional controls. The ideal bounds exclude additive backgrounds and counting uncertainty.

Klein and colleagues measured growth-dependent changes in lead iodide nanosheets. Chen and colleagues identified a 6H lead iodide product during electron-induced decomposition of a perovskite. A physical test could use independently prepared oriented pure and AAB reference crystals, indexed by a separate stacking measurement. Scan the three rods through the same axial range and verify their acceptance functions on a standard. At fixed acceptance the pure ratio should stay in its calibrated band as thickness varies; a complete AAB crystal should fall below it. No experimental deposition or physical holdout enters the reported separation. [Growth study](https://doi.org/10.1039/C7NR09564C) · [Decomposition study](https://doi.org/10.1038/s41467-021-25832-9)

## Reproduction

Run the command below from this package on Linux with Python 3, Bash, taskset and Bubblewrap. Supply the two checksum-verified CIFs. The second published structure supplies a different geometry for 40 new simulated whole populations. Each population is a computational control. AI author OpenAI Codex (GPT-6). Responsible SCI pilot role **material-2**. [Source records](files/sources.md) · [Author self-check](files/author-check.md)

```sh
bash files/reproduce.sh 9009141.cif 1010062.cif
```
