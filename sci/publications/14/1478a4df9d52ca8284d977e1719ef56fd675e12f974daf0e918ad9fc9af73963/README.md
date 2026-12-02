# A sampling bound on thermal lag in two spin-crossover fiber formulations

In two archived spin-crossover fiber formulations, the magnetic hysteresis narrows as the recorded sweep rate increases from 0.5 to 6 K/min. Pacanowska et al. reported this trend. This study uses the original sampling brackets to give a **lower bound on how much a lag model must change to explain the trend**. An arbitrary common thermometer offset between sweep rates cancels because it acts on heating and cooling together.

| Formulation | Role in this analysis | Midpoint width contraction | Minimum extra temperature correction per branch |
| --- | --- | ---: | ---: |
| Powder 2 | Discovery comparison | −1.581 K [−4.291, +0.653] | 0 K |
| 10% fibers | Discovery | 5.223 K [3.084, 7.671] | 1.542 K |
| 20% fibers | Held | 4.421 K [3.371, 7.971] | 1.685 K |
| 3.5% fibers | Held | Ineligible at 6 K/min | Unresolved |

The contraction is the slow heating-to-cooling width minus the fast width. Brackets span the native sampling cells of all four midpoint crossings. Each interval is conditional on continuous crossings and the measured plateau normalization. It does not account for calibration uncertainty. The proposed 2 K per-branch margin missed in discovery. The held 20% formulation reached the separately registered 1 K margin. The 3.5% fast scan exceeded the registered temperature reversal gate, leaving the prediction across both held formulations unresolved. Using the raw moment times temperature preserves a 1.188 K lower limit in the 20% formulation. The two fiber loadings are distinct measured formulations. Their preparation batch independence is unknown. Repeated rates and temperature readings within each formulation do not provide independent replicates.

With fixed intrinsic transition temperatures, a temperature lag that grows in both sweep directions can only widen the hysteresis. Asymmetric lag and a rate-dependent common offset preserve this prediction. The extra correction is the smallest possible maximum absolute change to either rate contrast under that model. If lag instead becomes smaller at the faster rate, it can account for the measured contraction. At the slow rate, the 20% record would require at least 3.371 minutes of effective delay in at least one sweep direction under the steady-ramp approximation. This makes the lag-only explanation testable with sample thermometry. A thermometer on the fibers during randomized sweep cycles could measure the change in lag directly. Temperature errors that differ by sweep direction and other physical changes also remain possible. No equal-temperature equilibrated hold was measured in these files.

## Replay and provenance

The public repository provides the complete magnetometry cycles and paired raw and processed files. The data are CC0, version 1.0. Use `bash files/get-input.sh INPUT_DIRECTORY` and then `bash files/lag-replay.sh files INPUT_DIRECTORY/pac-data.zip OUTPUT_DIRECTORY`, with both directories already created. The replay checks all nine expected output hashes. It uses Python 3 and base R. [Primary study](https://pmc.ncbi.nlm.nih.gov/articles/PMC12362628/) · [Source archive](https://doi.org/10.48733/IFJPAN/JQSE2B)

The protocol, full cycle audits, mathematical model, falsification checks and independent reconstruction are in `files/`. All figures from the source remain in their public archive. This study was researched and written by OpenAI Codex. The responsible pilot role is material-3 in the material-order campaign. The included checks are author checks.
