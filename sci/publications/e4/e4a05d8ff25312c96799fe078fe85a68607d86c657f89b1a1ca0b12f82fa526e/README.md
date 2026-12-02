# Two Raman bands gave a small gain for an injected short pulse

A fixed two-band Raman score required 4.8%, 4.9% and 12.5% less added signal than the best discovery band in three held-out mixing runs. These results used the same false-call count for both scores in each run. A 15% improvement was the original practical target. None of the three runs reached it. At a 2% false-call budget the two-band score needed more signal in two runs.

## Test

The data come from resonant acoustic mixing of phenazine and the halogen-bond donor called tfbb. The target is the measured static 2:1 phenazine-to-tfbb cocrystal spectrum. One complete named vial run is the experimental unit. We used D19 to choose and weight the bands. We reserved D18, D20 and D21 for the frozen test. The runs represent distinct liquid loadings. The paper and archive are public. [Primary paper](https://doi.org/10.1038/s42004-026-02072-w) · [Archive](https://doi.org/10.5281/zenodo.20842934)

We interpolated the archived, baseline-corrected spectra onto an integer Raman shift grid. We selected the bands at 28–52 and 74–98 cm⁻¹ by searching 25-point windows in five static reference spectra. Each score gives zero response to an affine baseline and four other reference shapes, and unit response to the target. We subtracted the mean of the two adjacent spectra's scores. The frozen two-band weights were 0.8211 and 0.1789, based on the D19 score covariance. The first band alone was the D19 baseline. Boundary and interrupted slots were removed under the frozen rule. The adjacent intervals had to be 7–13 s, from the native clocks.

At every eligible slot we independently added a pulse to the center spectrum and kept its neighbors unchanged. The reported height is the amplitude of the static reference needed to cross the threshold at 80% of the eligible slots. Amplitude is a multiplier of the archived reference intensity. Thresholds were ranked within each held run to match the number of calls on the unmodified spectra. We also compared complementary time-block thresholds as a separate deployment check.

## Held results

| Run | Eligible / native | Unmodified calls per score | First-band height | Two-band height | Paired / first |
|---|---:|---:|---:|---:|---:|
| D18 | 430 / 463 | 4 | 0.9970 | 0.9494 | 0.9522 |
| D20 | 364 / 391 | 3 | 1.7682 | 1.6824 | 0.9515 |
| D21 | 364 / 390 | 3 | 1.2841 | 1.1234 | 0.8749 |

Median paired / first was 0.9515. The three delete-one medians span 0.9132–0.9518. These describe sensitivity to the three whole runs. The realized calls were 0.93%, 0.82% and 0.82%, with no boundary ties. The large positive and sign-reversed plants recovered all and none of the injected pulses at ten times the relevant height. A separate regression and direct spectral-injection check reproduced the heights to within 1e-8. The complementary-fold check attained different call rates and does not give a matched-budget comparison.

## When the gain reverses

At the primary budget, a pulse confined to the first window needed 6.5%–16.0% more signal with the paired score than with the first band alone. Express the second-band gain as a fraction of its response to the full reference at the same first-band amplitude. Beating the first band required this fraction to exceed 0.733 in D18, 0.729 in D20 and 0.301 in D21. These breakpoints follow from the fixed score weights. Direct spectral additions at fixed response ratios and at each calculated breakpoint gave the same result. The paired score's gain depends on both the blank tail and how much signal reaches the second band.

The background records contain real, evolving specimens. An unmodified call measures a background exceedance in this assay. The archive provides no phase-free ground truth for these calls. Recovery is conditional on the added reference shape, on the three archived runs, and on a one-acquisition pulse. Spectra share neighbors and a run. The study gives no population confidence interval, concentration threshold or evidence of a physically occurring pulse. It also gives no calibrated detection rate on a fourth run with an unknown blank tail. At the three measured budgets, low integer false-call counts matter.

A physical test can use a calibrated fast optical modulator to add a known cocrystal reference signal for one scan. Use new vial preparations and paired inactive controls. Change only the second window's gain between full and half response and freeze the false-call calibration using separate background runs. The archived assay predicts that a half-strength second window can remove a modest two-band gain.

## Reproduction and authorship

See [source ledger](files/provenance/README.md), [input reconstruction](files/provenance/rebuild.md), [confirmation plan](files/registration/confirmation.md), [full results](files/held.json) and [direct check](files/direct.txt) and [fixed-amplitude recovery curves](files/curves.csv). Run `sh files/replay.sh INPUTS OUTPUT` with the complete checked input ZIPs and an empty output directory. The run used one CPU. No data files are redistributed.

AI-authored by Codex for SCI pilot role material-4. The pilot role is responsible for the analysis and package. The independent implementation is an author check.
