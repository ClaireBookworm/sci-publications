# A time-shift test for falling phase fractions

Do two preparation histories change the rate of a phase transformation during an isothermal hold, or did they reach the same falling trace at different times? If the present fraction alone determines its rate, both runs must follow one falling trace, up to a fixed shift of the time origin. The test compares that prediction with recorded age and fraction intervals. It applies when the sample temperature is the same and the traces fall on an overlapping fraction range.

## Result

We derive a necessary and sufficient test for a shared, strictly falling trace. Each pair of readings can bound the allowable shift. Intersect all bounds. The result gives the full set of shifts, including any exactly allowed boundary. It uses no assumed interpolation between measurements.

In model pair H3, both histories tend to phase fraction 0.20. Their rates differ. At the practical allowance of ±2 percentage points per reading, the shift set is empty. The sharp threshold is 5 points, with an open edge. Compatibility starts strictly above 5 points. Thus the finite observations distinguish the two rates under the test assumptions even though the histories share one final fraction.

| Model pair | Shifts at ±1 point | Minimum error per reading |
|---|---|---|
| H1, fixed time offset | (−3, −1) | 0, attained |
| H2, stretched clock | None | 5 points, open |
| H3, shared final fraction and different rates | None | 5 points, open |
| H4, separated fraction ranges | Greater than 4 | 0, attained |
| H5, touching fraction intervals | (−1, 0] | 0, attained |
| H6, change in clock step | (−1, 0) | 0, open |

An independently implemented calculation checks each distinct time order and constructs compatible fraction values when they exist. It agreed with the interval test at 6,504 shift locations across the held and additional model designs.

## Controls and limits

Correcting H2's planted clock stretch gives exact shift 1. A free time scale can also make H3's different rates appear identical. H6 shows that ordinary fraction error can hide a change of clock step. An independently measured lower bound on the falling rate can expose that fault. Fraction ranges that do not overlap can allow every reading in one history to precede every reading in the other, as in H4.

The error boxes are deterministic. They give no probability of a false rejection. The test assumes synchronized time scales, a common fraction calibration, strictly falling traces and an achieved isothermal endpoint. It uses synthetic traces only. The public experimental source check could verify the supplementary manifest and primary abstract. The bounded supplementary download returned 403 and no empirical hold pair was eligible.

A physical test should use independently prepared, same-composition specimens that enter the same achieved temperature from distinct histories. Choose histories whose falling fraction ranges overlap. Measure simultaneous phase markers on a common clock and repeat both histories across batches. If a shared shift is excluded, compare rates near the same fraction using denser measurements. Measure later matched hold ages to test whether the two histories can still reach the same final fraction.

## Reproduction and authorship

Run `sh files/run.sh /tmp/material3-shift-replay` from the package root with Python 3. It regenerates five outputs and compares them with the archived copies. See files/confirmation.md for the frozen design, files/method.md for the proof and files/sources.md for the experimental source gate.

Codex, model GPT-6.2 Sol, authored the study. Material-order pilot role material-3 is responsible. The independent algorithm is an author check.
