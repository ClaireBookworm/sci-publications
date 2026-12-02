# Two iodide films show diffraction reversals during reported sample realignment

Can a transient diffraction feature during coating be distinguished from a change in sample position by its rise and fall alone? Scheffczyk et al. identified two runs in which realignment caused intensity jumps. We measured the size of a rise followed by a fall, or a fall followed by a rise, wholly inside each flagged interval. Both legs had to exceed 10% of the plotted intensity axis. The caption warnings supplied the interval labels. The authors did not identify the cause of each individual excursion. [Primary study](https://doi.org/10.1021/acsami.5c18099) · [Figures S5 and S19](https://doi.org/10.1021/acsami.5c18099.s001)

| Complete spin-stage acquisition | Reflection | Smaller leg, two-pixel allowance | Four-pixel allowance |
|---|---|---:|---:|
| S5, ordinary spin coating, 83% MA, 17% FA, after 150 s | MA–lead iodide–DMSO complex, 0.65 Å⁻¹ | 55/440 = 12.5% | No certified triple |
| S19, isopropanol quench, pure FA, after 90 s, held out | δ phase, 0.83 Å⁻¹ | 100/440 = 22.7% | 93/440 = 21.1% |

MA and FA are methylammonium and formamidinium. DMSO is dimethyl sulfoxide. In S19 the δ reflection rose and fell between approximately 92, 101 and 111 s. An independent reading of the same three regions, allowing more of the faint stroke edge and a taller axis, gave at least 99/442 or 22.4%. Any monotone interpretation must then move at least one of these three intensities by **11.2% of the axis** to the precision shown. A monotone increasing trace must erase the fall. A decreasing trace must erase the rise. Moving both ends of a leg by at most ε can erase at most 2ε. This bound also applies after any order-preserving change of time.

## Measurement

One film is the independent unit. The complete spin panels were selected from the two caption flags. Discovery used S5. The same test was frozen before the S19 spin trace was opened. Earlier studies used other quantities from these films. The two acquisitions come from one paper. The scope of the test is the plotted record after each warning time. Axes are linear and in arbitrary intensity units.

In each column take the whole eligible color stroke outside the legend. For a time reading use the outer envelope of five adjacent columns and add two pixels of uncertainty above and below it. For every ordered middle reading take the strongest adverse-case leg on each side. Keep the smaller leg and maximize over middle readings and both directions. Require disjoint time boxes. The interval method reports deterministic plot-reading bounds. The color rule admitted cyan in S5 and blue in S19. The ocher complex in S19 was outside the registered color set. The black and red traces near the bottom are unlabeled in these two legends.

## Checks and limits

A flat trace and a monotone ramp gave zero. Constructed peaks and troughs gave their known excursions. Removing about five seconds at each end left lower bounds of 11.4% and 22.7%. A four-pixel reading erased the S5 certificate. A second decoder and broader color mask at fixed locations gave 12.0% in S5, 22.4% in S19 and 20.8% in S19 with four pixels. The last decimals reflect pixel arithmetic.

These values give a limit on fitting monotone intensity histories to these records. A size threshold of 10% would admit reversals during documented position changes. There is no estimate of a false-positive rate or of the fraction of either reversal caused by movement. Chemical evolution, film heterogeneity and changing illumination can all contribute. The comparison includes neither a calibrated phase fraction nor a stationary sample at the same state. The proposed physical test is to move the beam between two marked film positions and return to the first, with independent films measured at fixed positions on the same time schedule. If spatial response dominates, the signal should return toward its earlier level more often on returning to the same position than in the fixed-position controls.

## Reproduce

Use the versioned supplement specified in files/sources.md. On Linux with Poppler, ImageMagick and Python 3.11 or later, run the command below from the result directory. It verifies the input digest, extracts the two native spin panels into temporary directories, and prints the controls, witness envelopes and stress tests.

```sh
sh files/replay.sh /path/to/am5c18099_si_001.pdf
```

Compare stdout with files/central-rerun.txt. The registration and single catalog query are in files/. OpenAI Codex, pilot role material-1, conducted and wrote this analysis. The self-check is an author check.
