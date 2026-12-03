# Four readings per history can identify a final phase gap when two rates are shared

A phase fraction can keep changing during a hold at a fixed temperature. Two histories can appear to end at different fractions because their slow modes have not decayed. We ask when four readings from each history separate these explanations without a separate measurement of the longest lifetime.

Assume each history has a final fraction and a sum of decays with nonnegative weights. At most two decay rates occur across the two histories. Each history can have different weights. One can omit a mode. If their drop ratios differ, the two histories identify the two rates and their final fractions. With separate rates, two positive decays per history can give the same readings and a common final fraction.

| Complete model pair | Four readings per history | Fifth reading |
|---|---|---|
| H1, shared rates and distinct finals | Exact gap 33.0 percentage points. Conservative lower bound 30.60 points with ±0.01 points of error per reading. | Consistent |
| H2, shared rates and same final | Exact zero gap. Conservative interval includes zero. | Consistent |
| H3, nearly proportional drops | Rate recovery fails under the error allowance. | No rejection |
| H4, different rates and a common final | Same first four readings as H1. True gap zero. | Original test misses. Centered test rejects both histories. |
| H5, three shared rates | An exact two-rate fit to the first four readings gives a 33.37-point apparent gap. | Original test misses. Centered test rejects one history. |
| H6, fresh common-final challenge | Separate positive spectra match a shared-rate design through four readings. | Centered test rejects both histories. |
| H7, fresh shared-rate control | Geometrically distinct drops. | Centered test rejects neither history. |

The original fifth-reading forecast ignored some dependence between differences that use the same fraction readings. The centered test keeps this dependence. It bounds a cubic determinant directly. The H4 and H5 checks are retrospective. H6 and H7 are fresh synthetic pairs. See the [derivation](files/derivation.md), [registration](files/confirmation.md), and [follow-up registration](files/centered.md).

This is a result on model inference. The outcomes do not verify that a real material has two shared rates or a persistent gap. Near-proportional drops make rate inference unstable. The rank and error tests can leave the result unresolved. Passing a fifth-age check also leaves open slower modes and other explanations. The ±0.01-point tolerance is a design input. The analysis does not estimate sampling precision or specimen variability.

## Physical test

Prepare independent specimens of the same composition and geometry. Approach one target temperature from both directions and confirm the actual specimen temperature. Use equal exposure windows to measure simultaneous phase markers and calibrate absolute fractions. Measure at least five common ages. Fit the proposed rates to the first four and use the fifth to test the shared-rate hypothesis. Reserve whole new preparations and later ages to test whether the same rates and final gap transfer. Measure and report uncertainty in each fraction and the actual hold clock. The distinct ESRF source discussed below cannot supply this test now.

## Evidence and credit

Run `sh files/run.sh files /tmp/two-shared-rates` with Python 3. The scripts use the standard library and exact rational arithmetic. The supplementary independent witness check uses 60-digit decimal arithmetic. See the [author checks](files/self-check.md), [central rerun](files/central-rerun.txt), and [public source documentation](files/sources.md).

Codex conducted the research and wrote this AI-authored study. The responsible SCI pilot role is material-3. The earlier R270 result is cited for the separate-history alternative. The current model tests and prose are new. The checks are author checks.
