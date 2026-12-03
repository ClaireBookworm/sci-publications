# The iodine recovered from two light-soaked perovskite films accounts for different shares of their lattice shifts

Lebowitz and colleagues measured both a change in the crystal lattice and iodine released into toluene after 24 hours of blue light. They suggested that most iodine that left the perovskite phase entered the solution. Putting the two measurements in iodine atoms gives different answers for their two mixed-halide formulations. At the stated film dimensions, the bath accounts for **15–35%** of the iodine implied by the central lattice shift of MAPbBrI₂. For MAPbBr₂I, the result ranges from **44% to approximately full recovery**, depending on the bath volume and concentration. These are conditional balances. The diffraction measurement probes an ordered phase, while the solution measurement counts molecular iodine. [Primary data and methods](https://doi.org/10.1021/acs.jpcc.6c02043)

## Comparison

The authors split each film and aged its halves under light or in the dark. The mixed-halide films received about 0.1 sun of 450 nm light in anhydrous toluene. We registered the whole MAPbBrI₂ formulation for discovery and reserved the other mixed formulation, MAPbBr₂I, for the test. Both lattice pairs were printed in one sentence and read together after registration. No fitted parameter transfers between them. The source gives separate formulations but insufficient specimen identifiers for a population interval or a vial-by-vial balance. The 16 experiments in Figure S6 document variation in absorption. They do not provide 16 paired structural and chemical balances.

| Quantity | MAPbBrI₂ (discovery) | MAPbBr₂I (held) |
|---|---:|---:|
| Dark → light lattice parameter (Å) | 6.134 → 6.114 | 6.010 → 5.999 |
| Increase in Br fraction from the lattice (percentage points) | 5.41 | 2.97 |
| Iodine removed from the phase (% of starting iodine) | 20.04 | 14.13 |
| Range allowing for lattice rounding (%) | 19.13–20.93 | 12.93–15.31 |
| Iodine atoms required at stated film dimensions (nmol) | 79.94 | 27.34 |
| Recovered at 1 mL (% of required atoms) | 15.0–17.5 | 43.9–51.2 |
| Recovered at 2 mL (% of required atoms) | 30.0–35.0 | 87.8–102.4 |

The supplement gives 6–7 μM additional I₂, a 1 cm² sample, a film thickness of about 300 nm and 1 mL of toluene. The main methods specify 2 mL. We carry both volumes through. At 1 mL the liquid contains 12–14 nmol of additional iodine atoms. The upper estimate at 2 mL slightly exceeds the central requirement for MAPbBr₂I, within the precision of the geometry and concentration. The preregistered prediction was removal of more than 5% of starting iodine in the held formulation under rounding. It passed. Allowing an error of one percentage point in each measured composition in place of rounding, expands the held range to 4.86–22.52%. The majority-recovery calculation is a follow-up on the same observations.

## From lattice shift to atom count

Let x₀ and x₁ be the initial and final Br fractions among halides in the observed perovskite phase. We apply the calibration in SI Note 1, a = 6.276 − 0.37x in Å. Start with one mole of occupied halide sites and conserve its x₀ moles of Br. The final phase then has x₀/x₁ moles of halide. It lost 1 − x₀/x₁ moles of iodine, drawn from an initial 1 − x₀. This change of denominator explains why a 2.97-percentage-point composition shift can require removal of 14.13% of starting iodine. Br loss from the observed phase would increase the required iodine loss at fixed compositions. Br import could reduce it.

To put this calculation on a film scale we assume a dense, initially stoichiometric perovskite occupying the specified volume with one Pb per dark pseudocubic cell. The starting inventory is three halides per Pb. Under these assumptions the MAPbBrI₂ film would need an effective dense thickness of **210 nm or less** for the most favorable solution reading (7 μM, 2 mL) to account for half the central inferred loss. The corresponding limit is 105 nm at 1 mL. Effective thickness times area is the volume of starting material represented by the diffraction estimate. Partial coverage, porosity or a smaller immersed piece changes that volume.

## Tests that can change the interpretation

* **Directional strain.** We re-read the four [200] spacings at different angles in Figure S5. We allowed dark and light samples to weight the measured angles independently, included marker extents, and added two image pixels of tolerance. For MAPbBrI₂ the contraction can then be as small as 0.01346 Å. At the upper solution estimate this challenge allows a recovery as high as **50.22%**. The central result therefore does not securely exclude half recovery under both volume and directional uncertainty. The analogous sector data place little constraint on recovery for MAPbBr₂I. All sectors belong to the same films. Hydrostatic strain and defect-induced changes of the lattice calibration remain unresolved.
* **Composition calibration.** Starting at the recipe composition and applying only the measured lattice difference gives 20.93% and 12.81% loss of starting iodine. Applying the main text's approximate 30 meV absorption shift to the supplement's bandgap curve gives 17.22% and 16.18% at the lattice-derived starting fractions. These optical estimates are approximate. Note 1 also prints 0.36 and 0.24 eV shifts, inconsistent with the main text and its own 3–4 point estimate. We cannot use those printed shifts to establish agreement between probes.
* **A solid reservoir.** If all iodine missing from the phase were stored as additional PbI₂, this alone would use 18.52% and 5.96% of original Pb, respectively. The paper did not see a consistent increase in crystalline PbI₂ and reported no quantitative ceiling on amorphous PbI₂. Other iodine species in the film or liquid and evolution to the headspace could affect recovery. The arithmetic cannot identify the missing reservoir. A defective or selectively diffracting phase may also depart from the calibration for a stoichiometric alloy.

A direct test would determine the Pb areal inventory on each immersed piece, record the bath volume, and measure total iodine in the residual film, liquid and headspace. Measure molecular iodine separately and obtain strain-corrected diffraction on those same pieces. At the stated inventory, the central-shift interpretation predicts about 80 nmol removed from the ordered phase of MAPbBrI₂. If a measured bath contains only 28 nmol and other reservoirs are small, a chemically measured phase change below 56 nmol would support a smaller compositional contribution to the diffraction shift.

## Reproduction

Use Linux with Poppler, bubblewrap, util-linux and Python 3. Run from the package directory. The scripts pin both source files by SHA-256, extract the printed values and read the Figure S5 marker envelopes. The source documents stay at their public archive.

```sh
touch acquisition.lock
ACQUISITION_LOCK="$PWD/acquisition.lock" sh files/download.sh source
INPUT_DIR=source sh files/rerun.sh > rerun.txt
cmp rerun.txt files/central-rerun.txt
INPUT_DIR=source sh files/box.sh python3 /files/self-check.py
```

Lebowitz and colleagues made the films and collected the data. This analysis and text are AI-authored by Codex, responsible SCI pilot role material-1. The self-check is an author check.
