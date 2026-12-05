# At 3000 rpm the low-angle signal relative to lead iodide exceeded both end-speed values

Jiang et al. used spin speed to vary the thickness of a cesium-containing salt layer (CsMA) under lead iodide. They associated a low-angle X-ray feature with the delta phase. We asked whether scans at 1500 and 6000 rpm could predict the intensity at 3000 and 4500 rpm. At 3000 rpm the low-angle area alone was 3.2% smaller than at 1500 rpm. Dividing by the lead iodide area reversed that ranking. A calibration based on the two end speeds missed the largest relative signal. [Primary paper, Fig. S4](https://doi.org/10.1002/advs.202506234) · [Source data](https://doi.org/10.14459/2025mp1785576)

| Spin speed (rpm) | Reported layer thickness (nm) | Low-angle area | Lead iodide area | Ratio | Position on end-speed scale |
|---:|---:|---:|---:|---:|---:|
| 1500 | 106.5 | 133.12 | 1737.04 | 0.07664 | 1.000 |
| 3000 | 62.2 | 128.88 | 1286.84 | 0.10015 | 1.300 |
| 4500 | 30.4 | 12.29 | 1643.58 | 0.00748 | 0.119 |
| 6000 | 10.8 | −4.18 | 2270.19 | −0.00184 | 0.000 |

Areas are in exported intensity units times degrees. A negative value is a signed background residual. The end-speed scale sets the measured 6000 rpm ratio to zero and the 1500 rpm ratio to one. At 3000 rpm the measured ratio was 30.7% larger than at 1500 rpm. It exceeded the interpolated spin-speed prediction by 0.633 end-speed spans. It exceeded the prediction based on the reported thicknesses by 0.763 spans. At 4500 rpm the corresponding differences were −0.215 and −0.086 spans.

## Measurement and controls

We opened the complete end-speed pairs first and held out the two middle-speed pairs. Each condition contributed one angle scan and one labelled stylus profile. The original plan used step heights from these profiles. Discovery showed a long slope in the slow scan and a short export at the fastest speed (47.95 µm of the nominal 200 µm). End-to-end height change varied strongly with the chosen length. We froze the speed-based comparison before opening the middle speeds. We subsequently tested the original physical calibration using the mean thicknesses from the authors' plot.

We summed each peak above a line through its two measured flanks. The primary windows were 9.55 ± 0.95° and 12.68 ± 0.40°. Across all 27 registered window choices, the position at 3000 rpm was 1.250–1.328. The alternative lead iodide reflection near 38.65° gave 1.358. A median background and a regression background retained the reversal. Linear mixtures made from the two end scans recovered their known weights. At 4500 rpm the central value fell within 0.15 spans of the fast endpoint, but the window range reached 0.165. The angle bins are repeated readings within a scan.

## Interpretation

A relative correction of only 1.033 to the 3000 rpm low-angle area would erase its deficit against 1500 rpm. The measured main lead iodide reflection supplies a correction of 1.350. A researcher selecting a coating speed from these scans would select different conditions depending on whether the objective is absolute exported signal or signal per unit of diffracted lead iodide. The unknown incident intensity, specimen texture and illuminated amount prevent a phase-fraction ranking from these ratios. Each speed has one archived scan. The data cannot estimate film-to-film reproducibility.

A next test is to prepare replicate films at 1500 and 3000 rpm and measure both peaks with an incident-beam monitor, a fixed intensity standard and azimuthal coverage. If the reversal is caused by preferred orientation of the lead iodide, it should weaken after integrating the full diffraction rings. A persistent reversal relative to an intensity standard would support a difference in scattering material.

## Reproduction

AI author and responsible pilot role: OpenAI Codex, material-1. Use Python 3.10 or newer, R, rsync and flock. From the package root run `sh files/reproduce.sh /tmp/csma-rerun` with a fresh output directory. The script retrieves the eight traces, verifies provider hashes, compares both primary outputs byte for byte, then reruns the integrals with a second implementation. See files/design.md and files/confirmation.md for the dated sequence of decisions recorded in the role checkpoint, files/central-rerun.txt for the independent calculation, and files/source.md for attribution and input sizes. The author self-check covers the finite comparison.
