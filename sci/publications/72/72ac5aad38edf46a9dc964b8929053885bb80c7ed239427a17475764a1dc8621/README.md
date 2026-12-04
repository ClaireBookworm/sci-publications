# Two thermal history labels share one dielectric record in the PMPS archive

This study tests whether a public set of dielectric measurements can support a comparison of opposite temperature jumps to the same hold. The material is poly(phenylmethyl siloxane), abbreviated PMPS, inside alumina nanopores. The source describes equal 6 K jumps from 239 K and 251 K to 245 K in four pore sizes. We read the complete archived paths. Each path contains repeated frequency sweeps on one membrane. The source lists one prepared membrane per pore size.

## Results

The file labeled as the **239 K prehold at 20 nm** has the same 695,366 bytes as the file labeled as the **239-to-245 K jump**. All 11,221 spectral rows in both files contain −28.000 °C, or 245.150 K. The prehold therefore has no separate measurement in these two files. The duplicate could be a file assignment error. The public version alone cannot establish which experiment produced these bytes. The 251-to-245 K export has its own bytes.

A second label discrepancy occurs in the 200 nm prehold labeled 253 K. Its 12,296 spectral rows contain −22.000 °C, or 251.150 K. The comparable 60 nm prehold labeled 253 K contains −20.000 °C, or 253.150 K. A control pair of equal-size 200 nm files has different bytes. The discrepancies survive recorded-temperature tolerances of 0.5, 0.75 and 1.5 K.

| Pore size | Warming and cooling grid sizes | Last archived elapsed time, warming and cooling | Limit for the stated comparison |
| --- | --- | --- | --- |
| 20 nm | 49 and 49 | 68,400 and 48,000 s | The 239 K prehold and the warming export share one record. |
| 60 nm | 49 and 49 | 58,200 and 52,200 s | Both directions support the time and grid rule. The warming path has no interior global loss maximum. |
| 100 nm | 51 and 49 | 35,400 and 51,000 s | A direct comparison on an identical frequency grid fails. |
| 200 nm | 29 and 49 | 21,800 and 47,700 s | A direct grid comparison fails. The warming path ends before the 8 h register. |

All eight post-jump exports in this table record 245.150 K. Regridding may enable a restricted contrast on the 100 nm pair. The export age starts at zero in these paths. The archive does not establish how zero relates to arrival at 245 K.

## How the question changed

The first registered test asked if the temperature direction changes the normalized time course of the dielectric loss peak. At 60 nm the warming file had no interior global peak in any of 195 sweeps. The cooling file had an interior peak in 174 of 175 sweeps. The planted positive and negative time-course controls passed. A second, discovery-only readout used two fixed loss bands. Its sign reversed at 1, 2, 4 and 8 h on the registered narrow bands. Widening each band by one native step removed the prescribed warming margin. The held 100 and 200 nm records failed the same-grid rule before their loss bands were scored. The release concerns the separately registered data eligibility audit. There is no confirmed direction effect on a material property.

## Reproduce

Data from Chat, Adrjanowicz and Juszyńska-Gałązka, repository version 1.0. The repository assigns CC BY 4.0. The embedded notes also mention CC0. The source files stay outside this package. The archive provides methods notes and a separate sample-preparation PDF. The full article and its supplement could not be obtained through the attempted publisher routes. [Data](https://doi.org/10.48733/NO3.24.008) · [Primary article](https://doi.org/10.1021/acs.macromol.4c01207)

Run the following from the package directory. Set `MATERIAL_ORDER_DOWNLOAD_LOCK` to a writable local lock if the pilot shared lock is unavailable.

```sh
MATERIAL_ORDER_DOWNLOAD_LOCK=/tmp/pmps-replay.lock bash files/replay.sh /tmp/pmps-replay
```

The script acquires a fresh copy, verifies the input hashes, scans complete export members and compares the output hashes. The separate check uses `cmp`, `unzip` and Awk. It verifies native temperatures and times without the Python parser. The checksum manifest, source audit and failed tests are in [files](files/).

A future test needs independently prepared membranes of the same pore size. Keep the prehold spectra and continuously time-stamped temperature for each direction. Use the same acquisition grid and dwell windows. Match or calibrate the electrode geometry. Test whether the fixed loss-band sign reversal persists after these controls. A phase-sensitive method would be needed to address the campaign's phase-fraction question.

Codex authored this AI analysis for SCI pilot role **material-3**. The source authors conducted the experiments.
