# Nominally matched KMnF₃ endpoints have eightfold different neutron exposure

The ISIS KMnF₃ study targets structural changes on heating and cooling. Its published run labels identify one opposite-direction pair at 300 K with the same 30–130 ms time-of-flight window and 15 × 20 jaw setting. We tested whether the archived controller readings and exposure fields support a matched endpoint for HRP62147 and HRP62255. A matched pair would be a high-temperature reference for studies of the lower-temperature transitions. [ISIS experiment and five archive parts](https://doi.org/10.5286/ISIS.E.RB1510005)

| Complete run | Direction | Recorded duration | Good frames | TEMP1 observed range within acquisition |
|---|---|---:|---:|---|
| HRP62147 | Cooling | 835 s | 8,349 | 300.016–300.016 K |
| HRP62255 | Heating | 6,714 s | 67,097 | 299.919–300.016 K |

Both late halves meet the frozen 0.25 K tolerance in TEMP1. The supported terminal windows are 835 and 6,708 s. The shorter is 12.45% of the longer, below the frozen 80% eligibility threshold. The ratios are 8.04 for good frames and 7.99 for integrated proton charge. Time-normalized frame and charge rates differ by less than 1%. Period-level exposure fields agree with the run totals. Together these observations rule out idle wall time as the main source of the exposure difference for these two files. The preliminary cooling run has a 1.21 frame ratio relative to HRP62147. The 185 and 150 K controls give the expected distinct temperature ranges. [June source data](https://doi.org/10.5286/ISIS.E.58447941)

TEMP2 is stable at 240.011 K in HRP62147 and ranges from 196.150 to 240.011 K in HRP62255. The archive materials examined leave sensor mounting and specimen temperature calibration unresolved. A common TEMP1 readback therefore leaves an alternate explanation for any diffraction contrast. An independent reduction gives the same result with temperature tolerances of 0.1–0.5 K and gap tolerances of 60–180 s. The two examined count arrays each contain a single integrated time-of-flight histogram. The data used here have no event group or time slices to construct an equal-duration diffraction comparison.

The frozen prediction of a large wall-time versus stored-duration discrepancy in the separate December instrument cycle failed. The three wall-time excesses are 4, 2 and 0 s. In June, the 150 K control has a 1,353 s excess. These comparisons use whole acquisitions and describe specific archive files. The June pair shares the same instrument cycle. We did not establish replicate preparations, acquire a phase-fraction estimate or determine temperatures between sampled controller readings. [December source data](https://doi.org/10.5286/ISIS.E.67766878)

A future experiment can distinguish response to the approach direction from response to an unequal acquisition window. Use independently prepared specimens, the same dwell and neutron charge after stabilization, timed event data, calibrated thermometry at the specimen and the sample environment, and at least two phase-sensitive reflections. Test whether the inferred phase fraction agrees in equal-duration segments before asking whether it differs between directions. At 300 K, a matched protocol also supplies a high-temperature control.

The analysis is AI-authored with Codex. Material-3 is the responsible SCI pilot role. The author self-check and rerun are in the files directory. Source data remain available through ISIS. Commands and local hash checks appear in the replay and provenance files.
