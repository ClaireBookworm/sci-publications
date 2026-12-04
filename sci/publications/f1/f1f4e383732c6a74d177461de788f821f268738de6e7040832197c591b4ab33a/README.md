# Self-normalization removes most integrated-intensity variation in three FeRh sonogram panels

The public files used for three panels of Supplementary Figure S2 of Pudell et al. store the same values in the pumped and reference profiles. For those panels the plot divides each projected FeRh 002 profile by its own mean. Across 8–25 ps, the full-profile area spans 24.86–31.28% of the pre-pump mean in the archived input and only 0.043–0.048% after this transformation. This affects the use of figure brightness to compare total diffracted intensity between delays. The article describes a separate raw reference measurement within each pulse train. The audit applies to the archived plotting recipe and data products. [Primary paper](https://doi.org/10.1038/s43246-026-01378-5) · [Archived data and code](https://doi.org/10.5281/zenodo.23010358)

| Run | Fluence (mJ/cm²) | Pump equals stored reference | Input area range (%) | Figure area range (%) |
|---|---:|:---:|---:|---:|
| 224, discovery | 7.7 | Yes | 31.280 | 0.047 |
| 223, held | 11.7 | Yes | 24.857 | 0.048 |
| 225, held | 3.9 | Yes | 28.834 | 0.043 |
| 226_new, held | 5.2 | No | 24.167 | 10.067 |

The range is the maximum minus the minimum within 8–25 ps, expressed as a percent of the mean at delays at most −2 ps. Each row uses one complete archived acquisition. The four runs share one film. Before opening the held arrays we predicted exact equality and at least five percentage points of attenuation in at least two held runs. Both held duplicate runs pass. Restricting the sum to the published viewport, weighting by the physical bin widths, or reproducing float32 arithmetic preserves that result.

The plot divides the input by the reference mean, takes the absolute value, divides by one constant maximum per panel and then takes a square root. Sum the squares to remove the square-root display transform. When the reference equals the input and all intensities are nonnegative, the sum is proportional to the number of finite bins. That number is 873 at all delays in the compared arrays. If a profile has negative intensity bins, the cancellation leaves a correction proportional to twice the sum of their magnitudes divided by the signed total. Direct summation and this identity give the same result. Planted profiles with a stable separate reference preserve all their area variation. When the reference is set equal to the planted input, they lose it.

Run 226 provides a processing comparison. The alternate archived product for that same run has duplicate channels and reduces a 24.167% input range to 0.056%. The version selected by the supplementary plot script has distinct channels and retains 10.067%. The common run number and nearly identical input ranges support treating the two products as one acquisition.

A separate test asked whether the line shape changed beyond translation and stretching. Discovery run 224 passed the registered low-angle tail test. Only one held run passed across all settings, short of the two-run criterion. The intended observed reference for that test was duplicate in three series. The published phase assignment, domain-size estimate and physical phase fractions are outside this audit.

A follow-up test can reconstruct the source normalization from separately labelled pumped and interleaved unpumped shots. Verify the labels and match shots within each train before comparing the integrated profiles. A stable independent reference predicts appreciable retained area variation under that reconstruction if duplication caused the cancellation. A reference with a real correlated gain change predicts a smaller range even with the distinct raw channels. Repeat at the same fluences on independent films to estimate the reproducibility of any physical intensity change. [European XFEL raw-data record](https://doi.org/10.22003/XFEL.EU-DATA-900625-00)

Codex is the AI author. The responsible SCI pilot role is material-3. The independent calculation is an author check. [Provenance and replay commands](files/provenance.md) · [Author self-check](files/author-self-check.md)
