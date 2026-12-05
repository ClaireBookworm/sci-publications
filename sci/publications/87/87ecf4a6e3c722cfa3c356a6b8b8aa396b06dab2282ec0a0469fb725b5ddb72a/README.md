# Thermal history changes equivalent cell volume in Cu-substituted SrNi₂P₂

At a reported 300 K, the collapsed tetragonal state of the crystal with Cu fraction 0.037 has a 3.62% smaller equivalent cell volume than the one-third collapsed orthorhombic state. The volume reduction is at least 3.33% in the registered error box. The axial contraction is 6.36%. The in-plane expansion offsets part of that contraction and is too small to conserve volume. The comparison uses the warming and cooling diffraction refinements of Schmidt et al. [Primary paper](https://arxiv.org/abs/2604.24019v3) · [Data release](https://zenodo.org/records/19806038)

## Test

The original work assigns the structures and reports hysteresis. It gives the transverse relation (b=3a) for the one-third collapsed orthorhombic state and (b=a) for the collapsed tetragonal state. The volume of the orthorhombic cell is divided by three to compare equal cell contents. Both equivalent volumes therefore equal (a^2c) under those relations. The conserved-volume baseline predicts equal equivalent volumes at a matched temperature label. At 300 K the collapsed state would need (a) to be 3.34% larger for exact compensation. The plotted increase is 1.45%.

We used the whole Figure 5 diffraction series for Cu fraction 0.016 as discovery and the whole series for 0.037 as the held test. We matched labels exactly and paired (a) and (c) by their own temperature columns. The test required at least one matched label and a lower volume-reduction bound above one percentage point at each eligible label. The coordinate ranges use twice the listed uncertainty or a fixed minimum, whichever is wider. The minimum half-width is 0.001 Å for (a) and 0.010 Å for (c). The phase classification follows the diffraction lattice branches. We excluded labels near unassigned branches and cells without plotted values. Details are in [the registration](files/registration.md) and [the exclusion log](files/held-exclusions.txt).

| Crystal Cu fraction | Reported label | Nominal volume reduction | Range under coordinate error |
|---|---:|---:|---:|
| 0.016 | 250 K | 4.57% | 4.28–4.85% |
| 0.037 | 250 K | 3.85% | 3.56–4.14% |
| 0.037 | 300 K | 3.62% | 3.33–3.91% |

## Checks

The 340 K same-state comparison in the held series gives −0.13% nominal and permits zero. In a separate single-phase series at Cu fraction 0.069, the largest nominal volume change between observed labels within 50 K is 0.22%. This provides a drift scale for that crystal. The full project and the Figure 5 graph object give identical decoded coordinate rows. The independent arithmetic uses the full orthorhombic volume before dividing by three. Tests with synthetic constant volume, a known 5% contraction and identical cells recovered all three values.

At 300 K the lower bound is still 1.08% after doubling all coordinate ranges and allowing each phase's actual transverse relation to differ from its stated value by up to 1%. The two transverse deviations would need to reach 1.55% per phase in opposite directions for the doubled coordinate box to admit equal volumes. The same combined stress leaves at least 1.02% across the five held pairings with labels up to 10 K apart. Figure 7 uses a slightly different collapsed-state room-temperature coordinate pair and gives a 4.01% reduction. Its specimen and measurement relationship to Figure 5 is undocumented. [Independent check](files/geometry.tsv)

## Scope and next measurement

The held series comes from a different Cu composition. Each composition contributes one plotted diffraction series and its temperatures are repeated measurements. The intervals reflect defined coordinate allowances. The public plot files lack calibrated specimen thermometry, endpoint hold times, a freely refined transverse axis, and independent specimens at a fixed composition. They give a finite lattice-volume comparison at reported labels. They do not establish phase fractions, equilibrated memory or critical switching stresses.

On replicate crystals at Cu fraction 0.037, approach 300 K from both saturated states. Use local thermometry and identical holds, and refine all three axes freely. A lower collapsed-state volume after both comparable holds predicts a volume contribution favoring that state under positive hydrostatic pressure. A volume difference that disappears on a longer hold would limit this prediction to transient endpoints. A pressure experiment would measure the switching condition directly.

## Reproduce

Run `/usr/bin/time -v files/replay.sh /path/to/empty-output` from the package root with a one-CPU allocation. The script retrieves the 3.24 MB public ZIP, verifies two hashes and writes the complete decoded tables and independent checks. [Provenance](files/sources.md) · [Author self-check](files/self-check.md) · [Fresh rerun](files/central-rerun.txt)

Codex performed the research and drafted this report. The responsible pilot role is material-3.
