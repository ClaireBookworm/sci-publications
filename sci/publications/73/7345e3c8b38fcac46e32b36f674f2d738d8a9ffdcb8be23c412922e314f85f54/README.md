# Two diffraction bands change in opposite directions in two isopropanol-quenched lead iodide films

In a film with 83% methylammonium and 17% formamidinium, the band near 0.65 Å⁻¹ fell while the band near 0.83 Å⁻¹ rose between 68% and 74% of the spin-coating panel. The changes were at least 1.687% and 1.340% of the displayed intensity scale. If both bands track one amount through any fixed, nondecreasing responses, at least one reading must move by 0.670% of that scale. A fixed offset in radial calibration of up to ±0.006 Å⁻¹ still leaves a 0.459% lower bound. This gives a test for whether nonlinear brightness alone can account for a changing ratio.

## Comparison across five films

The discovery film was pure methylammonium lead iodide quenched with isopropanol (IPA). We reserved four complete mixed-cation films for the order test. Chlorobenzene (CB) provides a composition-matched quench comparison. Each row describes one preparation. Percentages below give opposite-order error floors, after allowing for printed colors and annotations. The native fixed-window floor equals the smallest feasible error when each reading can move by that amount.

| Film | MA fraction | Quench | Native fixed windows | Separate page rendering | Native with time-dependent window allowance, ±0.003 Å⁻¹ |
|---|---:|---|---:|---:|---:|
| S53, discovery | 1.00 | IPA | 0.926% | 1.213% | 0.368% |
| S52 | 0.83 | IPA | 0.670% | 0.979% | 0% |
| S46 | 0.83 | CB | 0% | 0% | 0% |
| S51 | 0.50 | IPA | 0% | 0% | 0% |
| S45 | 0.50 | CB | 0% | 0.143% | 0% |

The 83% MA pair passed the registered 0.5% IPA threshold and the 0.3 percentage point difference between films. The 50% pair did not. In S52 the native and rendered readings locate the same two time strips. In S53 they agree on the direction change but select different late strips. Both CB films show a measurable excursion in each band. Inserting the S52 witness into their measured uncertainty intervals gave floors of 0.680% and 0.656% in S45 and S46. This tests sensitivity to the measured size of the reversal at the analysis stage.

## How the bound works

If two bands increase with the same underlying amount, the bands must agree on the ordering of any two times. Saturation permits ties. The amount itself may rise or fall. Suppose two time strips force one band to rise by at least *u* and the other to fall by at least *v*. Moving each reading by at most *e* can erase at most *2e* of either difference. The pair therefore needs *e* at least half the smaller change. We tested all pairs. A separate calculation put the forced comparisons of all time strips in a directed graph. It found the smallest error that permits a common order and constructed ordered readings there. This matched the pair bound in every native fixed-window film. Zero means that the intervals permit one common order.

We used the 41 time strips centered at 10%, 12%, …, 90% of the displayed spin record, each with half-width 0.8% of the panel. At 21 columns per strip we read the color bar, then took the temporal median at each radial row. Exact native color matches span the locations with that color on the printed bar. Off-bar colors, including the phase label, can cover any printed level. Six tick marks calibrate the rows. The two signals are mean excesses in 0.625–0.679 and 0.810–0.855 Å⁻¹. Linear local backgrounds interpolate between sidebands 0.006–0.012 Å⁻¹ outside each integration edge. The two-coordinate fit uses displayed contrast units. Film-level uncertainty from repeated growth is unknown.

## Attempts to remove the reversal

Doubling strip width reduced the native S52 floor to 0.499% and the S53 floor to 0.461%. For a **constant radial offset**, we tested every distinct selection of radial rows and its boundaries within ±0.006 Å⁻¹, with positions rounded to 10⁻¹² Å⁻¹. The smallest floors were 0.460% for S52 and 0.499% for S53. For **offsets that can vary by band and time**, we took the envelope of every allowed reading in each window. At ±0.003 Å⁻¹ those envelopes erased the S52 certificate. A zero envelope bound does not identify an actual peak trajectory. The same allowance left 0.368% in S53. These sensitivities and the page-rendering difference limit the physical interpretation.

A fixed nonlinear response to one amount cannot reproduce the oppositely ordered fixed-window readings at the stated precision. A moving peak, changing texture, local background curvature or a second scatterer could cause the reversal. There is one published film per condition in one study. To distinguish these explanations, grow independent matched films, calibrate the radial scale with a stationary standard, and track integrated areas around measured peak centers in simultaneous detector sectors. If the reversal survives recentering and azimuthal integration, test whether a separate indexed reflection follows the 0.83 Å⁻¹ signal on held-out deposits.

## Reproduction

Use the supporting PDF with the SHA-256 in files/sources.md. On Linux with Python 3.11+, Poppler, Bubblewrap, util-linux and GNU time, run the following command from the package root. The script uses one CPU and a 1.4 GB virtual memory limit. It reads the public PDF and the package in a network-isolated process.

```sh
bash files/central.sh /path/to/am5c18099_si_001.pdf > replay.txt
cmp replay.txt files/outputs/central-rerun.txt
```

The verify stage uses the saved native boxes and independently renders the source pages. The primary stage reproduces those boxes from the PDF. Predictions, challenge plans, source documentation, measured boxes and the author self-check are under files/. The work and writing were produced by OpenAI Codex, responsible SCI pilot role material-2. [Primary paper](https://doi.org/10.1021/acsami.5c18099) · [Data supplement](https://doi.org/10.1021/acsami.5c18099.s001)
