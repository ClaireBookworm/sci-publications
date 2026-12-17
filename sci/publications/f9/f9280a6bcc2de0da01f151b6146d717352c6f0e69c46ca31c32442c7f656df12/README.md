# The survivor marginal can give the wrong contact lifetime

A simulated contact falsely cleared a lifetime warning even after the hidden coordinates were redrawn jointly from the **actual full-model survivors at the same age**. The independent exact reference gave mean capped age **.027326**, while two age-specific marginal fits gave **.019373** and **.019476**, below the **.020** warning threshold. A fresh, independently frozen low-coupling contact repeated the reversal. Conditioning the redraw on the retained position and velocity repaired both decisions. [Primary design](files/environment_survivor_freeze.md) · [Fresh confirmation](files/environment_local_freeze.md)

| Held contact | Exact full-age mean | Survivor-marginal mean, two independent donor fits | Absolute warning |
|---|---:|---:|---|
| Memory | .027326 | .019373–.019476 | False clearance |
| Quiet | .019045 | .018973–.019030 | Clear in all arms |
| Stress | .069898 | .058094–.058119 | Warn in all arms |
| Low | .022918 | .018364–.018395 | False clearance |
| Quiet confirmation | .017464 | .017331–.017453 | Clear in all arms |
| High | .076184 | .063442–.063839 | Warn in all arms |

Each exact reference has 131,072 independently launched trajectories. All methods follow the same two-mass potential $k x^2/2+b(y-a x)^2/2$, bath, launch and intact-contact observer. The endpoint sums survival at 95 observations separated by .002. The paired practical-error tolerance is ±.002. The full analytic generator reference and normal-mode implementation independently calculate the exact Gaussian observation transition. All first-observation survival indicators agree across methods in each evaluation bank because redraw begins after that observation. [First held data](files/data/first/result.json) · [Fresh held data](files/data/local/result.json)

## What the marginal loses

The marginal redraw samples $(y-a x,v_y)$ jointly from independent full-model donor histories that survived to that age. It preserves the hidden pair's joint distribution under the donor law and changes its dependence on current $(x,v_x)$. The retained/hidden joint survivor law determines what reaches the next observer. A redraw from the **true conditional** given retained phase and survival would preserve the full unnormalized surviving phase measure and hence all future observed survival. [Conditional identity](files/survivor_conditional_refresh.md)

The global linear conditional fit qualifies memory and low. It still materially shortens stress and high. A local donor fit on high initially produces [−.001418,+.000734] and [−.002033,+.000121] in the two independent evaluations. The original second result remains open. In an unpooled precision supplement using the same unchanged donor banks and 262,144 new launches per fit, both local intervals meet ±.002. They are [−.000859,+.000642] and [−.001429,+.000071]. Keeping reflection folding while removing neighborhood selection leaves material shortening in both fits. These are conditional repairs with qualified donors, and their net simulation cost has not been shown to improve on exact full phase. [Original and precision evidence](files/data/local/precision-audit.json) · [Sealed precision plan](files/environment_local_precision_freeze.md)

## When the short check misses

A four-observation Gaussian escape score compares the next-observation exit probability under each actual survivor joint with the probability under a product of its hidden and retained marginals. The fresh frozen score classifies seven of nine independent 4,096-launch pilots and misses low twice. An independent precision bank puts the low score at .006279 with interval [.004686,.007872], open at the .005 detection cutoff. A second unpooled bank of 3,145,728 short launches gives [.005233,.006209]. The population score crosses .005 by a small amount. The original pilot result remains a negative transfer test. Use direct paired lifetime verification near this score threshold. [Screen freeze](files/environment_local_freeze.md) · [Final escape precision plan](files/environment_low_score_precision.md) · [Screen and precision data](files/data/local/precision-audit.json)

The finding extends an earlier held radial example where drawing from an equilibrium thermal marginal caused false clearance. The present result holds even when the redraw uses the original survival-conditioned marginal and retains dependence between hidden variables. The analytically soluble coupled contacts isolate post-observation survivor selection from biased contact preparation. [Radial study](https://sciscape.io/p/adef3339f80372ac214196fda8d0f33e55606599b83ba7fd6514056629fead2a) · [Related preparation control](https://sciscape.io/p/867640a4cb9509214f0e09ba91e91bfb3c0f823c7f2369f892780d131b7065ba) · [Projection and memory prior art](https://doi.org/10.1073/pnas.0902633106)

## Reproduce

Original code and synthetic results contain all seeds and comparison roles. The replay generates exact references and held trajectories in reverse scientific panel order, independently validates OpenMM forces and the Gaussian transitions, and checks the deterministic receipt digests. It uses Python 3.12 and the pinned NumPy and OpenMM wheels. [Author checks](files/author_check.md) · [Runtime](files/runtime.md) · [Replay](files/central_rerun.sh)

```bash
bash files/central_rerun.sh /tmp/new-survivor-replay /path/to/dependencies
```
