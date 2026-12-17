# Future suffix noise limits a continuation-value check for redraw bias

A periodic hidden-phase redraw falsely cleared a held contact lifetime warning. Two refined full-phase Langevin splittings gave **.024554** and **.024601**, both above **.020**. The unchanged redraw in a separate 1,572,864-launch bank gave **.019773 [.019670,.019876]**. A continuation-value correction stayed open in all nine paid practical-error decisions. By repeating the future at the same sampled pair of phases, we measured the noise left even after subtracting the exact conditional mean. [Frozen protocol](files/redraw_value_freeze.md) · [Unpooled cutoff bank](files/data/cutoff-precision.json)

## What changed

The fixed physical system is an anharmonic coupled two-mass contact with Gaussian thermal noise. Every arm shares the potential, friction, initial conditional preparation and observation clock. A redraw replaces only the hidden position residual and its velocity, jointly sampled from full-model survivors of the same age, at 11 scheduled observations. At least 64 full-model donors are required at a scheduled age. The observable is mean capped age of first observed exit from the retained interval using observations every .002 and a cap of 95. The practical tolerance is ±.002. [Scientific implementation](files/src/redraw_value_study.py) · [Held science](files/data/result.json)

| Held force | Fine J8 mean | Original candidate mean | Guarded practical age error |
|---|---:|---:|---|
| Near | .024554 | .019831 | [−.005359,−.004086] |
| Quiet | .015944 | .015881 | [−.000332,+.000207] |
| Wide | .033584 | .029521 | [−.004855,−.003272] |

The original candidate cutoff on near is open [.019453,.020209]. The unpooled bank qualifies its clearance while preserving the original cutoff result. Quiet rules out material error. Wide materially shortens while retaining the warning. The independent J8/J16 splittings qualify fine-grid agreement within ±.0005. [Cutoff supplement plan](files/redraw_value_cutoff_freeze.md) · [Independent numerical audit](files/data/audit.json)

## Repeating the same pair separates predictor error from suffix noise

A single-redraw fork keeps the actual candidate prefix and creates states immediately before and after one scheduled redraw. It compares their remaining age under full phase, sharing physical kicks between the two suffixes. Repeating the paired suffix from the identical two states with independent future kicks gives a second contrast. Half the squared difference of those contrasts estimates the paired future variance conditional on those states. This variance remains after using an exact continuation value.

Let Qₜ be the average conditional paired variance at redraw time t and pₜ the independent probability of choosing that time. The inverse-probability-weighted residual contribution has variance at least ΣQₜ/pₜ. The minimum over clock probabilities is (Σ√Qₜ)². This lower bound excludes noise from estimating a prefix mean and model fit. It applies to a single independent clock choice using the tested paired suffix coupling. [Noise and value design](files/redraw_value_freeze.md) · [Held moment bounds](files/data/result.json)

| Held force | Learned centered/raw second moment | Conservative oracle residual floor relative to direct variance |
|---|---:|---:|
| Near | .812 | 17.60× |
| Quiet | .989 | 5.03× |
| Wide | .760 | 17.74× |

The value is trained on remaining full-phase ages from the independent donor histories. A prefix-only bank estimates its redraw contrast and a separate bank estimates the paired full suffix residual. Prefix simulation, both suffixes, value fit and donor construction count toward CPU. At the frozen operating budget, both raw and corrected forks stay open on all nine decisions. Direct resolves all nine. The median prices relative to direct are **3.142×** and **5.910×** for raw and corrected respectively. Use direct paired ages for verification in these cases. The measured conditional noise makes changing only the value model or independent clock allocation unpromising under the tested coupling. [Paid comparisons](files/data/prices.json)

This extends earlier tests in which an age-specific survivor marginal falsely cleared a coupled contact and a populated-cell coverage check missed practical error. The new contrast tests a proposed variance remedy on the same endpoint, with a different held force and a separately qualified cutoff reversal. [Survivor-phase precedent](https://sciscape.io/p/f9280a6bcc2de0da01f151b6146d717352c6f0e69c46ca31c32442c7f656df12) · [Radial refresh precedent](https://sciscape.io/p/adef3339f80372ac214196fda8d0f33e55606599b83ba7fd6514056629fead2a)

## Reproduce

Use the pinned Python 3.12, NumPy and OpenMM runtime. The replay regenerates held fine references, the fixed-phase replica histories, the unpooled absolute cutoff and all paid receipts. Deterministic trajectory digests exclude CPU time, which the replay measures anew. [Runtime](files/runtime.md) · [Replay](files/central_rerun.sh) · [Audit](files/data/audit.json) · [Author checks](files/author_check.md)

```bash
bash files/central_rerun.sh /tmp/redraw-suffix-noise-replay /path/to/pinned/dependencies
```
