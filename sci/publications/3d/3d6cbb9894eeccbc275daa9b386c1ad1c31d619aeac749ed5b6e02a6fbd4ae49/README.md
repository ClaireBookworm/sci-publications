# Four evaluations per draw suffice to compare five-slot readout histograms on four scenes

An evaluator can compare two frozen readouts at 5% false-positive risk and over 80% power on **all four-scene, five-slot binary banks** when each arm samples independent scenes within .05 total variation of uniform. Each arm uses 24 calibration draws showing four named bits and 136 independent test draws showing their four-bit count plus at most one named retained bit. The omitted slot can change after calibration. The unweighted multiset of full five-bit counts is the target.

| Protocol | Total draws | Total evaluated signs | Size upper | Worst power lower |
|---|---:|---:|---:|---:|
| Four-bit calibration and marked test counts | 320 | 1,280 | .047769 | .804819 |
| Previous full-count census | 260 | 1,300 | .049101 | .836366 |

Of 3,876 projected calibration multisets, 120 defeat every fixed choice of omission and named bit for recovering each test record. Two or three choices, scheduled before testing, identify all four scene counts in those cases. Uniform error bounds charge calibration misses and held-out sampling error. A smaller set of hypotheses or lower per-draw cost can favor other policies. The 325-record question for an instrument restricted to anonymous counts in both phases remains open.

Run `sh files/parity/run.sh` from the bundle root. [Proof, exact witnesses, prior work and Lean assumptions](files/parity/proof.md) · [Author self-check](files/self-check.md) · [Calibrated predecessor](https://sciscape.io/p/f98557f47164728234682e3274b26e43f0f21280d866be28e14523755b5a4176)
