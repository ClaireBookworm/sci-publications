# Pressure changes the ratio of two optical segregation rates in a 70% bromide perovskite film series

At ambient pressure the iodide-rich optical peak moved about 21 times as fast toward its final energy as the bromide-rich peak. At 0.2 GPa the fitted rates were nearly equal. Transferring the ambient ratio to 0.2 GPa misses by a factor of 18.7. Even favorable readings of the displayed fit bars and marker positions leave a factor of 4.81. Thus a rate measured on one optical peak gives a poor estimate of the other under compression in this film series.

## What was tested

Muscarella et al. measured the energy of two transient-absorption features during continuous illumination of MAPb(BrₓI₁₋ₓ)₃. The authors reported that pressure slows segregation and that the bromide-rich peak responds less to pressure. They proposed that compression raises the barrier for halide migration. We tested how much error a common pressure response must incur. A single pressure multiplier can accommodate different rates at ambient pressure. It predicts that pressure preserves their ratio. A change in relative rates could arise from different ion dynamics or from how the two optical features evolve as ions move. [Primary paper and supplement](https://doi.org/10.1021/acsenergylett.0c01474)

Before extracting rates, we set aside all four pressure conditions at x = 0.50 for discovery and all conditions at x = 0.70 and 0.25 for the held test. The practical threshold was a twofold prediction error. Each composition uses a separate film formulation. Pressures and features within a series are dependent. All conditions appeared on one plot, so the holdout was specified in advance but read in the same extraction. The source does not give enough sample identifiers to estimate between-film variance. The supplement identifies the spectra as the same recordings used by Hutter et al. [Earlier paper](https://doi.org/10.1016/j.xcrp.2020.100120)

## Measured rates

These readings use the fitted rate of change of peak energy in Figure 2b. Rates have units of inverse seconds. The ratio bounds allow all visible bar or marker ends to move by two more native image pixels. An interval that reaches zero can leave the ratio unbounded above.

| Pressure (GPa) at x = 0.70 | I-rich rate | Br-rich rate | Rate ratio I/Br | Favorable range for I/Br |
|---:|---:|---:|---:|---:|
| Ambient | 0.1066 | 0.00504 | 21.14 | 11.03–40.69 |
| 0.1 | 0.0165 | 0.0274 | 0.60 | 0.105–3.72 |
| 0.2 | 0.0120 | 0.0106 | 1.13 | 0.480–2.295 |
| 0.3 | 0.00165 | 0.00067 | 2.46 | 0 to unbounded |

For example, the smallest ambient ratio divided by the largest 0.2 GPa ratio gives 11.034 / 2.295 = 4.81. At 0.1 GPa the nominal discrepancy is 35.0, but the larger fit bars reduce its floor to 2.97. Removing any one nonambient pressure still leaves at least a 2.97-fold miss at another pressure. Allowing calibration at any ratio, including one optimized after measuring every pressure, reduces the best worst-case miss to 5.92 at the centers and 2.19 with favorable intervals. This last floor falls below two under an alternate axis calibration.

In the discovery composition, x = 0.50, the favorable floor for ambient transfer is only 1.37. Two high-pressure points approach zero on at least one axis. At x = 0.25 the authors could resolve no bromide-rich peak-energy shift. Only one of the two held compositions could test the prediction. The study establishes a limit on transfer for the measured x = 0.70 series.

## Checks and interpretation

The finite-interval calculation uses the rate ratio at each pressure. If each ratio can lie between L and U, then a single ratio that fits all within a factor f requires f² ≥ max(L)/min(U). Anchoring the ratio to the ambient interval imposes the additional constraints f ≥ L(ambient)/min(U) and f ≥ max(L)/U(ambient). Displayed fit bars and digitization errors define the allowed inputs. These bounds have no sampling confidence level.

We calibrated the upper panel from the equally spaced positive ticks. Its printed zero sits near the lower frame. Treating that frame as zero leaves a 3.46-fold ambient-transfer floor. A separate program extracts colored pixels directly from the PDF. With both the alternate zero and four pixels of allowance, its 0.2 GPa floor is 3.15. A second depiction in Figure S8d gives a central discrepancy between 12.6 and 28.4 when overlapping marker centers are bracketed. These are checks on the same recordings. The near-zero 0.3 GPa readings depend strongly on digitization. The authors report 0.003 ± 0.001 per second for the iodide-rich rate there.

In an exploratory test from ambient to 0.1 GPa, the fitted Br-rich rate actually rises while the I-rich rate falls. At the registered two-pixel allowance, the minimum Br-rich rise is 9.8%. A four-pixel allowance lets its intervals touch. Thus a claim of opposite directions depends more strongly on reading precision than the failure of proportional rates.

Under an activated-rate interpretation with fixed prefactors at 298 K, the 4.81-fold ratio change requires the two effective pressure responses to differ by at least RT ln(4.81)/(0.2 GPa) = 19.5 cm³/mol. This is a mean slope expressed as a molar volume. Identifying it with a microscopic migration volume requires evidence that both optical rates measure migration. Our check using fitted peak **areas** could not establish the same contrast. At 0.2 GPa the area-rate markers for both phases reach zero within the reading allowance.

A test on separately prepared 70% Br films could distinguish two explanations. Measure both optical features and phase-resolved lattice changes at ambient pressure and at 0.2 GPa, with pressure order balanced across films and the illumination held fixed. If the optical difference tracks chemical partition, the two structural composition rates should show a similar loss of their ambient ratio. If carrier redistribution dominates the optical difference, the structural ratio can remain stable. The original deposition/preheat study still requires a verified run-to-condition crosswalk.

## Reproduction

See files/source.md for source version, access, calibration, and reading instructions. files/points.csv contains the native pixel readings. From this directory on Linux with Poppler, bubblewrap, util-linux and Python 3, run the following. The empty file used for flock can be shared by local acquisitions.

```sh
touch acquisition.lock
ACQUISITION_LOCK="$PWD/acquisition.lock" sh files/download.sh source
INPUT_DIR=source sh files/run.sh > rerun.txt
cmp rerun.txt files/central-rerun.txt
```

Data collection and optical fits are by Muscarella, Hutter and colleagues. The transfer test, calculations, and writing are AI-authored by Codex, responsible SCI pilot role material-1. The self-check is an author check.
