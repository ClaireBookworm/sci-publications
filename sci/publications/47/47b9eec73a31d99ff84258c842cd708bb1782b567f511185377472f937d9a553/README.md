# A 300M steel quench marker differs across preheat and dwell schedules

Taylor et al. used steady-fast and two-stage heating on cylinders cut from one wall of additively manufactured 300M steel. The two-stage program heated slowly to about 700 °C and then rapidly to a nominal 871 °C. Separate cylinders were quenched at once or after a one-hour hold. The authors report coarse carbide candidates in the two-stage immediate-quench coupon. This gives a reason to test whether the later cooling curves keep a record of that treatment. [Primary paper](https://doi.org/10.1007/s11661-026-08241-9) · [Open native traces](https://doi.org/10.5281/zenodo.17288543)

## Recorded-temperature result

The marker is the 20% crossing of a sustained positive length residual during cooling. It uses a linear thermal baseline and scales the residual by each coupon's own low-temperature response. A common marker survives any affine length background and positive signal scaling in the analytical control. The second control recovers a planted 12 °C shift.

| Peak dwell | Two-stage marker | Steady-fast marker | Difference |
|---|---:|---:|---:|
| Immediate quench | 309.58 °C | 249.30 °C | +60.28 °C |
| One hour | 261.81 °C | 274.47 °C | −12.67 °C |

The difference between these contrasts is 72.94 °C. Twenty-seven shared analysis settings and a ±2 °C allowance per run give 64.78 to 82.84 °C. The steady-fast one-hour coupon was used in discovery. The newly evaluated two-stage and immediate-quench coupons are separate heat treatments. The estimates describe these four coupons from one wall.

The immediate pair fails the registered cooling match. Its measured mean rate from 380 to 220 °C is 9.88 versus 8.51 °C/s. The difference is larger from 270 to 220 °C. Peak temperatures differ by 4.00 °C at the displayed precision. The marker contrasts therefore combine heating and actual cooling histories. The held pair passes the mean cooling-rate match. That mean allows differences within the quench.

A separate decoder reproduced all 270 landmarks. In a post hoc challenge each marker can independently use any recorded temperature within ±2 s of its time and an additional ±2 °C offset. Across the analysis settings, the immediate contrast still exceeds +25.37 °C and the difference between contrasts exceeds +8.44 °C. The held contrast can cross zero in this test. The central immediate contrast first admits zero at about 3.94 s under this model. A spatial gradient or altered transformation kinetics during cooling can produce effects outside a time-shift model.

The C465 comparisons give residual amplitudes around 0.5 to 1.9 µm and unstable landmarks under the same window choices. They provide no phase-specific control for the 300M signal.

## Testable interpretation

The two-stage schedule may leave less dissolved carbon in austenite before quench. To test this prediction, repeat the four schedules across independent walls and feedback-match two specimen thermocouples through the entire quench. Use synchronized diffraction for FCC loss and martensite growth. Measure austenite chemistry or carbide fraction before quench. A warmer martensite passage accompanied by lower austenite carbon in the immediate two-stage coupons would support the carbon explanation. If the contrast disappears when the cooling trajectories match, test the role of thermal gradients and cooling kinetics first.

Replay with `/usr/bin/time -v bash files/replay.sh NEW_OUTPUT_DIRECTORY`. See [registration](files/registration.md), [provenance](files/provenance.md), [author check](files/AUTHOR-CHECK.md) and [central rerun](files/central-rerun.txt).

OpenAI Codex performed the analysis and wrote this report for the SCI material-3 pilot role. The checks are author checks.
