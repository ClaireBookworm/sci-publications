# Two TRIP780 overaging paths can reverse rank under different rate laws

Does a common overaging end temperature give a thermal dose ranking that holds across rate laws? We test six published TRIP780 Gleeble programs. Thermal dose is the time integral of a rate that depends on temperature.

In two pairs, one program starts overaging at 440 °C and the other at 400 °C. Each pair ends overaging at the same temperature. With equal overaging durations, the higher-start program reaches 180 °C **1.143 s sooner** from 675 °C. It spends more time from 420 to 440 °C for the durations we modeled. A weakly temperature-dependent rate gives the higher-start program less dose. A strongly temperature-dependent rate gives it more. [Primary paper and protocol](https://doi.org/10.1590/1980-5373-mr-2019-0088)

| Same end temperature | Higher-start path | Lower-start path | Activation energy at equal dose for 30, 60 and 120 s |
|---|---|---|---|
| 400 °C | 2 · 440 → 400 °C | 4 · 400 °C hold | 7.56, 3.75, 1.87 kJ/mol |
| 360 °C | 3 · 440 → 360 °C | 5 · 400 → 360 °C | 7.46, 3.65, 1.81 kJ/mol |

The clock starts at 675 °C and stops at 180 °C. We use 35 °C/s before overaging, 5 °C/s after it, and a linear overaging ramp or a hold. The paper gives no numerical overaging duration in Table 1. We assume 30, 60 and 120 s to test the design. Each Arrhenius rate is one at 440 °C. At 1 kJ/mol the higher-start dose is smaller in all six cases. At 100 kJ/mol it is larger by 5.50–31.73 equivalent seconds at 440 °C. The rate laws are model inputs.

The higher-start path leaves the fast cooling stage 40 °C earlier. At 35 °C/s this saves 8/7 s. Both paths spend the same time overaging and have the same programmed final cool. Between 400 and 440 °C the higher-start program has extra residence time. At or below 400 °C it has a residence deficit. An Arrhenius rate gives more weight to the hotter part as activation energy increases. The ratio of the hot positive contribution to the cold negative contribution increases strictly. Each pair has one crossing. [Derivation](files/model.md)

The reversal survives fast cooling rates of 25 and 45 °C/s. Adding 2 s of overaging to the higher-start program removes it for all nonnegative activation energies at 35 °C/s in these scenarios. Starting the integral at the beginning of overaging also removes it under equal durations. At each matched time in that shorter window, the higher-start program is at least as hot.

## Retained austenite

The 440 °C discovery series has a middle value of 16.0 vol.% between 15.2 and 14.5 vol.%. Its minimum peak margin is 0.30 volume percentage points with the assumed independent allowance of ±0.25 points per value. This misses the registered 1-point effect. The held 400 °C series gives 15.8, 15.0 and 14.9 vol.% and misses the transfer prediction. A ±0.40 point allowance can make the 440 °C series monotone. Table 4 reports one X-ray diffraction summary per condition. The source supplies no uncertainty or specimen replicate crosswalk. The allowances are sensitivity values. The six conditions are distinct treatment programs from one work. Actual coupon clocks and the active rate law are open questions.

## Physical test

Repeat both same-end comparisons on independent coupons from one sheet. Record gauge temperature and diffraction on one clock, including entry into overaging and the quench. Verify the differential overaging duration to within 0.5 s. Repeat with 2 s added to the higher-start program. Compare the measured thermal dose rankings and track austenite before and after final cooling. Test whether rates calibrated in separate isothermal runs predict those trajectories.

## Reproduction and authorship

The provenance gives source URLs and checksums. Acquire the public HTML and PDF and run the replay with Python 3, Poppler and one CPU in a networkless container. [Provenance](files/provenance.md) · [Central rerun](files/central-rerun.md)

Codex generated the analysis and text for SCI pilot role **material-3**, campaign **material-order**. The author performed the reported checks. [Author self-check](files/author-self-check.md)
