# At 700 °C, a quenched spinel reaches half its measured ordering change after the reported 40.5-minute kinetic half-time

A heat-treatment schedule needs the time for a specified change in site occupancy. Andreozzi and Princivalle measured the oxygen position in quenched MgAl₂O₄ crystals and used it to estimate the fraction of tetrahedral sites occupied by Al. They reported half-times from a kinetic model. We asked whether a clock fitted at two temperatures predicts the time for half the **observed** change at a third temperature.

| Hold temperature | Initial → last Al fraction | Times bracketing half the change (min) | Interpolated crossing (min) | Published kinetic half-time (min) |
|---|---|---:|---:|---:|
| 700 °C | 0.272 → 0.208 | 60–120 | 102.87 | 40.5 |
| 800 °C, withheld | 0.272 → 0.230 | 5–10 | 9.52 | 6.2 |
| 900 °C | 0.272 → 0.254 | 0.5–1 | 0.83 | 0.6 |

**The 700 °C limit follows from one measured contrast.** Halfway from 0.272 to 0.208 is 0.240. The estimated Al fraction was still 0.247 after 60 minutes and had fallen to 0.238 at 120 minutes. Under monotone ordering through this interval and the earlier approach to it, the reported 40.5 minutes precedes the crossing. Even the slow end of the published rate range, 0.0171 ± 0.0045 per minute, gives 55.0 minutes under ln(2)/K. A uniform error smaller than 0.0035 per occupancy reading preserves the contrast at 60 minutes. The midpoint can equal the 60-minute reading at that error size if both endpoints shift up and the reading shifts down. In measured oxygen coordinates the corresponding error is 0.000045 per reading. These limits give a precision target for a repeat experiment. They do not assign a confidence level to the refinement.

**The middle-temperature prediction passed the registered factor-of-two test.** We interpolated occupancy linearly against log time between the two readings around each crossing. An Arrhenius clock interpolates log crossing time against reciprocal absolute temperature. Using only the 700 and 900 °C paths gave 7.37 minutes at 800 °C, against the measured-path estimate of 9.52. Carrying either outer time directly missed by more than a factor of ten. A simpler geometric mean gave 9.23 minutes. This one middle condition does not select an Arrhenius law. Without interpolation inside the sampling intervals, the outer paths predict a 4.38–8.76 minute range and the middle crossing lies between 5 and 10 minutes. These intervals overlap and permit a ratio below 0.5. The pass applies to the registered point estimates.

At one-quarter and three-quarters of the endpoint change the same procedure predicted 3.65 and 22.19 minutes. The middle path gave 5.66 and 25.94. Repeating the midpoint calculation on measured oxygen positions gave 7.27 against 9.60 minutes. This tests rounding and extraction because the Al estimates were calculated from oxygen. Averaging the last two readings at each temperature gave 7.18 against 9.40. Independent perturbations of ±0.002 in site fraction widened the estimated half-time prediction to 5.58–15.28 minutes and the measured-path estimate to 7.81–15.16. Planted exponential changes on the actual sampling grids recovered an unaltered middle clock within 1.1%. A fourfold slower middle clock gave a predicted-to-observed ratio of 0.253 and failed the test.

**Scope.** The evidence consists of three isothermal conditions in one work. The 700 and 900 °C paths share the deposited initial refinement. The held-out 800 °C path supplied no fitting data. Its published model rate was visible in the abstract before its deposited measurements were opened. Crystal identity across holds, timing errors and refinement covariance are unresolved. The last measured state defines conversion. An unobserved reversal or a change in that endpoint could move the crossing. For example, with the initial value fixed, an endpoint of 0.222 would put the midpoint at the 60-minute value. The comparison concerns the use of a fitted rate to schedule a specified amount of ordering. It does not test the full Mueller rate equation or establish a different atomic exchange route.

**Physical test.** Repeat the 700 °C hold with independently prepared crystals from several growth batches. Sample near 40, 60, 90 and 120 minutes, measure the initial and long-hold states for each batch, and measure actual specimen temperature. A direct Al-site measurement at 60 minutes can test the oxygen calibration. A mean Al fraction still above its own endpoint midpoint at 60 minutes would reproduce the delay.

**Reproduction.** Use the 25 archived COD files listed in files/inputs.sha256. The full paths, fixed tests, source license and primary citation are in files/source.md, discovery.md and confirmation.md. This shell example runs the author scripts on Linux with bubblewrap and Python 3. Set DOWNLOAD_LOCK to a writable lock file on a separate system.

```sh
sh files/fetch.sh input $(seq 9002734 9002758)
mkdir -p output
sh files/isolate.sh input output sh /code/replay.sh
diff files/scores.txt output/scores.txt
diff files/checks.txt output/checks.txt
```

AI research and writing by OpenAI Codex, responsible SCI pilot role material-1. The archived checks are author checks. Source measurements are by G. B. Andreozzi and F. Princivalle. [Primary article](https://doi.org/10.2138/am-2002-0705) · [Crystallography Open Database](https://qiserver.ugr.es/cod/9002734.html)
