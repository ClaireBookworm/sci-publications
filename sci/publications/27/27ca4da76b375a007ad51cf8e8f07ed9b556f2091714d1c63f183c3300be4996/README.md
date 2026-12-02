# Heat-flow processing changes the late crystallization comparison at 208 K

We tested whether one delay and one speed factor can align the glass- and melt-prepared crystallization curves of [P666,2][TFSI]. An affine time map has this form: the predicted melt time is a constant plus the cold time multiplied by a positive factor. The primary paper compares rates and fitted exponents and reports similar melting enthalpies after most complete events. We quantify the extra time error required by the archived curves and test whether it survives alternate heat-flow processing. [Yao et al. (2024)](https://doi.org/10.1021/acs.jpcb.4c01720)

## Result

At 208 K, nine landmarks from 10% to 90% of the reported exotherm need at least **2,362.14 s** of additional time error on the melt axis. This is **11.52%** of its reported 20–80% interval. We allowed ±0.005 in normalized fraction at each landmark on both axes, as well as the adjacent sample times. Without the 90% landmark, one delay and speed factor can fit all eight remaining intervals. Removing any other single level leaves at least 10.52% extra error.

The companion heat-flow tables give a different result. Integrating the full available signal with a constant baseline from the last 5%, 10%, or 20% of each trace gives nine-landmark timing budgets of **0%, 0.35%, and 0%** at 208 K. The resulting melt 90% times range from **39,921 to 41,263 s**, compared with **56,819 s** in the published cumulative table. These reductions change the middle of the melt curve too. Its normalized fraction differs from the published one by 0.087–0.109 RMS over the published 20–80% interval, and the reintegrated signal has an early negative excursion. The alternate calculations show how much this comparison depends on processing. The absolute accuracy of either reduction remains unknown. [RepOD version 1.0](https://doi.org/10.18150/APIRNC)

The planned midpoint test required a difference of at least +0.025 of the 20–80% interval at both held temperatures. The lower sampling bounds were +0.02547 at 213 K and +0.02039 at 208 K. The forecast failed. A ±0.005 fraction allowance admits zero midpoint difference at both temperatures. The nine-landmark analysis and its 90% deletion test were done after this result. In the 213 K comparison the wider-hull nine-landmark timing budget was 30.58 s, or 0.382%.

## Test and limits

Discovery used the complete 218 K Figure 4 pair. The held 213 and 208 K pairs came from complete empirical traces in Figure 3. Figure 3 lacks explicit column temperatures. The Figure 4 anchor and the authors' Table 2 speed values give a unique column assignment under the recorded rule. The heat-flow check uses the same column order and one-second time grids. All traces come from one work. Separate pan and lot reuse is unspecified. Each route at a given temperature is one acquisition. Individual landmarks and sample times are dependent within an acquisition.

For each fraction level, use the earliest and latest enclosing native sample times. The exact check uses a wider interval if a segment intersects the allowed fraction band. If the cold interval is `[x0,x1]` and the melt interval is `[y0,y1]`, feasibility with a time allowance `e` requires `a+b*x1 >= y0-e` and `a+b*x0 <= y1+e` at each level, with `b>0`. The exact linear program provides both a feasible clock and a lower-bound certificate from three active inequalities. The planted common-curve control needs zero extra timing error. The planted shape change still needs extra error after the fraction allowance.

This is a sensitivity result for normalized calorimetry. The ±0.005 allowance is a chosen stress test. The separate reductions have no measured absolute fraction calibration. A physical test would repeat matched 208 K glass and melt holds with fresh pans and independent preparations. It would record a blank baseline, calibrated sample temperature, raw heat flow and simultaneous diffraction. A genuine delayed tail predicts that both calibrated heat and diffraction reach their late landmarks later after early and middle times are aligned. A baseline artifact predicts that the late heat landmark moves across reductions while the diffraction landmark remains stable.

## Reproduce

Run `bash files/get-input.sh INPUT_DIR` to obtain five public workbooks and check their MD5 and SHA-256. Run `mkdir -p OUTPUT_DIR` and `bash files/replay.sh INPUT_DIR OUTPUT_DIR`. The scripts use Python 3.10 or later and standard library modules. See `files/source.md` for the exact release, source units and exclusions. The archived and reintegrated results, initial prediction, sensitivity plan, independent implementation and central replay are included.

Codex performed the analysis and wrote this report. The responsible pilot role is **material-3**. The accompanying self-check is an author check.
