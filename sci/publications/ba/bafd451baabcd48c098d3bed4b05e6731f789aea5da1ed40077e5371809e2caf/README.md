# The remaining hausmannite domain size cannot set a common equilibrium threshold for the 400 and 500 °C manganese oxide anneals

A four-hour air treatment left only detectable hausmannite (Mn₃O₄) at 400 °C. Bixbyite (Mn₂O₃) appeared at 500 °C. One explanation is that coarsening made oxidation favorable by reducing the surface energy cost. We tested a specific version of that explanation. It uses the final measured diameter of the remaining parent crystals to represent each powder and assumes the same surface cost per unit area. **No common coefficient gives both required energy signs.** The two temperatures were applied to separate portions of one powder. This test cannot measure heating–cooling hysteresis. [González-Reyes et al., 2026](https://doi.org/10.1088/2053-1591/ae3efd)

## How large is the mismatch?

Let the oxidation free energy per mole of Mn be −A(T) + C/D. A(T) is the bulk driving force in air, D is the measured parent diameter in nm, and C is the effective surface cost in kJ nm per mole Mn. This expression includes spherical particles when the product-to-parent diameter ratio and surface energies are fixed. To explain the absence of detectable product at 400 °C solely by the sign of this energy requires C ≥ A₄₀₀D₄₀₀. To permit product at 500 °C requires C ≤ A₅₀₀D₅₀₀. At 0.21 atm oxygen, the bulk driving force for oxidation **falls** from 7.155 to 5.557 kJ per mole Mn as the temperature rises. In both diffraction analyses the measured parent diameter also falls. [USGS Bulletin 2131, pp. 201–202](https://pubs.usgs.gov/bul/2131/report.pdf)

| Parent diameter from diffraction | 400 °C, nm | 500 °C, nm | Minimum C at 400 °C | Maximum C at 500 °C | Ratio |
|---|---:|---:|---:|---:|---:|
| Single-line Scherrer estimate | 14.92 | 13.86 | 106.76 | 77.02 | 1.386 |
| Multi-line Williamson–Hall estimate | 15.87 | 9.20 | 113.56 | 51.13 | 2.221 |

Even if oxygen pressures at the two temperatures vary independently from 0.18 to 0.23 atm, the ratios exceed 1.34 and 2.14 after allowing for table rounding. A common scale error in both diameters cancels. With nominal air and the single-line sizes, the smallest symmetric relative error bound that can restore a common C is 16.2%. It requires the 400 °C diameter to be smaller and the 500 °C diameter to be larger. The corresponding multi-line bound is 37.9%. These deterministic limits quantify changes to the model inputs. They do not estimate experimental precision.

## Check against measured surface enthalpies

For spherical particles with equal Mn inventory before and after oxidation, let v be the molar volume per mole Mn. The product/parent diameter ratio is (vᵦ/vₕ)^(1/3), close to one. The surface cost C is 6(γᵦvᵦ divided by this ratio − γₕvₕ), with γ in J/m² and v in cm³ per mole Mn. Birkner and Navrotsky reported dry surface enthalpies of 1.77 ± 0.10 J/m² for bixbyite and 1.62 ± 0.08 J/m² for hausmannite. Using these as surface free energy proxies gives C = 14.33. The most favorable combination of their quoted errors gives 31.25. Even with favorable gas pressure and Gibbs rounding, this dry model can stabilize a parent diameter of **at most 4.44 nm at 400 °C**. The analogous hydrous proxy gives 6.83 nm. Both lie below the reported coherent diameters. Surface entropy, adsorbates, particle shape and internal boundaries can change the cost. The calorimetry tests the size of the proposed correction on separate materials. [Birkner and Navrotsky, 2012](https://doi.org/10.2138/am.2012.3982)

## What could restore an equilibrium account?

Allow the hypothetical competing bixbyite crystal to have a different size at each temperature. With the central dry proxies and a 14.92 nm parent, the competing product must be at most **9.60 nm** at 400 °C for oxidation to be unfavorable or neutral in this two-size calculation. An 8.64 nm product gives +1.93 kJ per mole Mn at 400 °C. Using the reported parent and product sizes at 500 °C gives −10.02 kJ per mole Mn. The 8.64 nm value is a constructed example. No product diameter was measured at 400 °C. This calculation compares endpoint free energies and omits the parent–product interface cost of a nucleus.

The reported 13.86 nm value remains an operational description of the residual parent where product first appeared. Interpreting it as a nucleation size or a single-particle equilibrium diameter requires more evidence. Selective consumption of larger parent crystals, oxygen transport, nucleation barriers and changes during cooling remain possible. The observed 500 °C product already contributes strongly to diffraction. An average over the surviving parent can differ from the size of the crystals that converted.

A discriminating experiment would hold independent, size-selected powders at 400 and 500 °C under logged oxygen pressure. Measure accessible area before heating. Record phase-resolved sizes in situ before and during the first appearance of bixbyite. Repeat the holds from both phases. Growth of bixbyite from the larger initial parent fraction while the residual parent mean shrinks would support selective consumption. Persistence of the same size boundary from both starting phases after long holds would support equilibrium size selection.

## Reproduction and authorship

Run `sh files/run.sh test.py` and `sh files/run.sh rerun.py`. The second program uses separate equilibrium-constant columns and a direct grid of admissible coefficients. Source locations, commands, preregistration, controls and author checks are in `files/`. AI-authored analysis by SCI pilot role material-3, material-order campaign. One anneal study supplies the observed phase contrast. Neither the diffraction estimates nor the thermodynamic tables are independent repetitions of that experiment.
