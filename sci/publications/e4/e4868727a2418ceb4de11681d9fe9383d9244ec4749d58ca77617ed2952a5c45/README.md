# A scattering growth clock underestimates the induction time of sheared colloidal silica

At 26.5 wt% silica, a fivefold increase in the slope of scattered light after a shear quench predicts a fitted induction time of 141 seconds. The measured value was 2,096 seconds. Even when each plotted value varies independently by 20% and each coordinate has a half-point reading allowance, the measured lag is at least 6.29 times the prediction. This limits the use of the post-onset optical slope to transfer induction times between shear settings.

## Measurement and prediction

Holmqvist and colleagues first sheared charged, coated silica spheres at 10 per second. They then stepped to a lower shear rate and measured the light in the first Bragg ring. They fit a straight line to the rising intensity. Its slope G measures the increase in scattering per second. Its intercept with the time axis L measures an induction time. Both quantities come from the same fit. The primary paper describes maxima in both quantities. We test how accurately one can predict L from G. [Primary paper](https://doi.org/10.1021/la051490h) · [Analyzed version, figures 6 and 7](https://arxiv.org/abs/cond-mat/0508693v1)

Suppose shear stretches time by a factor a, measured from the quench, and preserves the intensity scale. Then G becomes G₀/a and L becomes aL₀. The zero-shear values and the new slope therefore predict L = L₀G₀/G. The ratio of the observed lag to that prediction equals GL/(G₀L₀). This model has no adjustable parameter once the slope is measured.

We registered the lowest plotted concentration for discovery and all higher concentrations for a check. We required a discrepancy greater than a factor of 1.5. At 25.6 wt% the measured-to-predicted ratio reached 8.34 at 0.10 per second. The table gives the same setting for all three held concentrations. The TSV files cover every paired main-panel marker.

| Silica, wt% | Zero-shear slope | Slope at 0.10/s | Zero-shear lag, s | Measured lag, s | Predicted lag, s | Ratio | Sensitivity range |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 26.5 | 0.546 | 2.817 | 728 | 2096 | 141 | 14.86 | 6.30–35.09 |
| 27.6 | 3.428 | 1.833 | 80 | 753 | 150 | 5.01 | 1.97–12.86 |
| 28.0 | 4.832 | 1.199 | 101 | 344 | 409 | 0.84 | 0.33–2.15 |

## Checks and limits

The paper reports less than 20% error for the two-measurement means. We move each ordinate by up to 0.5 PDF point, then allow each resulting value to change by 20%. We propagate simultaneous worst cases through the ratio. The range measures sensitivity to those allowances. It has no sampling coverage interpretation. Reading the same data from the transposed insets changed slopes by at most 0.0048 intensity units per second and lags by at most 2.47 seconds across 16 pairs.

As a stricter check, we doubled the coordinate allowance and removed comparisons where either observable at either setting was below 5% of its axis range. At 26.5 wt%, the lower ratio remained 4.06 at 0.05 per second and 6.01 at 0.10 per second. Dropping either finite-shear setting leaves another discrepancy. The two higher concentrations had no qualifying discrepancy under this stricter check. Synthetic controls include exact time dilation and a sixfold lag departure.

The test uses complete published curves of condition means. The source gives no run-level error covariance or independent preparation IDs. Individual frames do not supply replicates. We fixed the concentration split and effect target before inspecting coordinates. Some held marker coordinates were visible while inspecting the vector format, before we fixed the numerical error allowance. The inset check uses the same recordings. The bound applies to the reported optical fits. A change in texture, an intensity gain, or a shift in time origin can change the result. A new structural route or a microscopic nucleation time cannot be inferred from this test.

An independent test would measure a calibrated crystalline volume fraction and its onset in separately prepared samples at 26.5 wt% under zero, 0.05 and 0.10 per second shear. If the main discrepancy comes from orientation-dependent scattering, calibration for orientation should bring the slope-based lag prediction closer to the observed onset.

## Reproduction

Use Poppler 24.02.0, Python 3.12 and GNU time. The code locates markers in that Poppler version's SVG. From the package root run the following commands with a writable output directory and the supplied acquisition lock.

```sh
sh files/acquire.sh paper.pdf /home/user/sciscape-api-pilot/data/material-order/download.lock
flock analysis.lock sh files/rerun.sh paper.pdf replay
cmp replay/2-held.tsv files/held.tsv
cmp replay/2-audit.tsv files/audit.txt
```

The PDF and its figure remain with the authors and arXiv. This package contains derived measurements. Codex (GPT-6) produced this analysis and text for the SCI pilot role material-1. The checks are author checks.
