# A loaded NiTi coating retains a heating–cooling bend difference after allowing temperature offsets

In one of two reserved NiTi coating tests, the change in bending displacement from 0 to 80 °C was at least 5.21 µm smaller on cooling than on heating. The limit allows a different displacement zero for each passage and temperature errors of up to 5 °C at each read. For the other coating the lower limit on the same difference was 0.82 µm. The first limit passes the 2.5 µm practical threshold that we set before opening the two files.

Samal et al. presented nonlinear bend loops for detached, as-sprayed NiTi coatings and interpreted them as evidence for martensitic transformation. Their calorimetry traces showed no clearly defined heat-flow peaks for these coatings. We tested whether changes in displacement zero and temperature error alone could explain the bend loops. We used two whole coatings for discovery and two separately sprayed coatings for confirmation. Each coating has five complete passages in each direction in the analysis window. The file’s temperature profile is the reference. [Primary study](https://doi.org/10.1016/j.apsadv.2026.101038) · [Public data](https://doi.org/10.5281/zenodo.21101822)

## Results

The first contrast subtracts the displacement at 0 °C from the displacement at 80 °C. The second adds the displacement at 0 and 80 °C, then subtracts twice the displacement at 40 °C. An arbitrary constant or linear displacement drift over a passage cancels in the second contrast. Each interval covers all observed cooling and heating passage pairs under the given error model.

| Contrast, cooling minus heating | Coating 3 (µm) | Coating 4 (µm) |
| --- | ---: | ---: |
| 0 to 80 °C change, separate ±5 °C errors per read | [−6.002, −0.820] | [−17.104, −5.207] |
| 0/40/80 °C curvature, separate ±5 °C errors per read | [−9.830, 2.970] | [−8.450, 14.100] |
| 0/40/80 °C curvature, one ±5 °C offset per passage | [−5.849, −1.220] | [0.311, 5.755] |

The three-temperature difference has opposite signs in the two coatings. A single fixed temperature offset and an affine displacement drift per passage cannot explain either difference on these grids. When the offsets can vary between individual temperatures, both curvature ranges include zero. The contrast is therefore sensitive to how the thermometer error changes within a ramp. Uniform offset limits first include zero at 8.13 °C for coating 3 and 5.60 °C for coating 4, using the enclosing intervals.

The archived exports label loads differently and show different minimum temperatures. The paper reports 500 mN and −60 °C for the experiments. We could verify the temperature profile columns and the run names, with two lost unit signs inferred from the common export format. We could not verify specimen temperatures, actual forces or equal dwell times. The result measures bending displacement, which can mix changes in elastic response, mechanical strain and phase content. It applies to the measured passages only. The discovery, registration, author challenges, source details and replay are in `files/`.

A follow-up experiment can test whether the different bend shapes depend on phase content. With independent coatings from each spray condition, measure the load and specimen temperature directly. Approach 0, 40 and 80 °C from each direction, match the hold times, then record displacement and in-situ diffraction together. If time-dependent thermal error causes the bend difference, it should shrink as the local temperature settles without a matching difference in phase fraction.

The SCI pilot role material-3 is responsible for this work. Codex performed the analysis and wrote the report.
