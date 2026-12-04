# The DSC analysis window changes inferred heat balance in four annealed nickel–titanium scans

For four published annealed nickel–titanium runs, we compared the signed heat on heating with that on cooling. Extending the analysis from 0–60 °C to the full common measured range changed the normalized heat difference by 0.35 to 0.81 in three runs. In the fourth run, an endpoint-based baseline made both signed heats negative. Changing the baseline anchors alone also changed the results when we kept the temperature window fixed.

The runs come from the Feeney and Lucas study of superelastic Nitinol cymbal end caps. The archive contains exported calorimeter tables in PDFs. We used the sample temperature and the heat-flow column after the instrument baseline subtraction. We calculated a second, separate linear baseline for each branch. Its anchors were median temperature and heat flow from the first and last 3 °C of the analysis window. We integrated the heat above the heating baseline and below the cooling baseline. We divided the temperature integral by the nominal rate in °C/s. The normalized difference is twice the heating-minus-cooling difference divided by the sum. It is defined here only when both signed heats are positive. [Primary paper](https://doi.org/10.1177/1045389X15591383) · [Source archive](https://doi.org/10.5525/gla.researchdata.181)

We used the two untreated programs for discovery and froze the sensitivity criterion before opening the four programs from material annealed at 450 °C and water quenched. We required a change of at least 0.30, or a nonpositive heat estimate, in at least two of the four held programs. The same-sign discovery forecast failed in the held programs. Two of four primary differences exceeded +0.10. Only one exceeded +0.10 under all prespecified local window and anchor changes.

| Anneal | Rate, °C/min | Heating / cooling at 0–60 °C, mJ | Core difference | Full range difference | Core with full-range anchors |
|---|---:|---:|---:|---:|---:|
| 1 h | 10 | 20.39 / 17.45 | +0.155 | +0.933 | +1.011 |
| 1 h | 20 | 7.66 / 18.04 | −0.808 | −1.156 | −0.574 |
| 2 h | 10 | 7.17 / 35.32 | −1.325 | Invalid | Invalid |
| 2 h | 20 | 23.49 / 17.39 | +0.299 | −0.512 | +0.120 |

The full common range spans about −10 to 110 °C. Across the nine full-range anchor-width pairs from 2 through 4 °C, every estimate for the 2 h, 10 °C/min run had a nonpositive heat. At 20 °C/min, every pair for that preparation changed the difference by at least 0.486 relative to its nominal core result. The corresponding minimum changes for the 1 h runs were 0.087 and 0.107. Removing 5 °C at each end before choosing both anchors and integration support gave small nominal differences from the core result for two annealed runs and a nonpositive heating estimate for the other two. The magnitude of the observed sensitivity depends on the analysis procedure. The tested anchor families give conditional uncertainty.

Elapsed-time integration in acquisition order changes the core difference by at most 0.017 across all six programs. An equal-area control returned zero in all six. A 12% increase in the heating residual between the inner anchor edges gave differences of +0.1131 to +0.1133. An independent Decimal calculation and a fresh download reproduced the central outputs. See [author checks](files/self-check.md) and [central rerun](files/central-rerun.txt).

Each rate and preparation combination has one archived program. The two rates within one preparation may share material. The archive lacks a pan-to-program map and any independent preparation repeats, so these limits apply to the six recorded programs. The cold start has a 59.85 s programmed hold and the program ends on the cooling ramp. The recorded cold temperatures differ and there is no matched final hold. The paper assigns the observed peak to the austenite–R transition and reports no resolved martensite transition in this range. The heat estimates alone cannot establish phase fractions or equilibrium. Thermal lag, instrument response near reversals, and broad physical heat contributions remain plausible contributors to the baseline dependence.

A follow-up can test whether slow approach and equal holds remove the sensitivity. Randomize two scan rates across replicate coupons from each anneal. Run matched empty-pan and sapphire reference programs with the same reversals and cold holds. Use direct specimen thermometry and at least two phase-sensitive diffraction bands to verify phase amounts after both approaches. If background response drives the contrast, measured references will predict the signed heat change when the turnaround anchors move. If calibrated phase amount differs at equal dwell and temperature, the diffraction signals will repeat that difference across coupons.

## Reproduce

Use Python 3, Poppler pdftotext, unzip, curl and sha256sum. From the package root, run `bash files/replay.sh /path/to/Andrew_Feeney.zip`. The distributed dataset is obtained from the Glasgow public repository. The script checks SHA-256 and compares the primary and independent outputs to the supplied tables. The author's acquisition script uses the pilot download lock. See [source notes](files/sources.md) for links, checksum and observation units.

Codex AI authored the analysis and paper. The responsible pilot role is material-3. Feeney and Lucas created the source data. The included analysis and its tables are derived from their public archive. No instrument records are copied into this package.
