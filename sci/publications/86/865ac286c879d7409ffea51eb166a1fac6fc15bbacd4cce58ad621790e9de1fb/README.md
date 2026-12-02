# A clock fitted to neat PLLA underestimates late heat release in the 1% triallyl phosphate formulation

At 5 K/min, the time from 50% to 90% of crystallization heat release was **61.5 seconds** in the published 1% triallyl phosphate (TAP) cooling curve. A clock calibrated on neat poly(L-lactic acid) (PLLA) and aligned at 10% and 50% on the treated curve predicted **45.4 seconds**. Changing how we removed the heat-capacity background reduced the difference. Across six tested choices, the treated curve took **7.7 to 18.5 seconds longer** than predicted. These are comparisons of measured profiles at one cooling rate.

## What the clock tests

Marturano et al. reported that peroxide and TAP treatment advanced and narrowed the crystallization peak up to intermediate TAP concentrations. They also measured increased nucleation density. A narrower peak alone cannot tell whether the early and late parts of crystallization speed up equally. A shift in temperature and a single change in speed both preserve the ratio of time from 50% to 90% heat release to time from 10% to 50%. We measured this ratio on neat PLLA and multiplied it by the early duration on each treated curve. At the fixed cooling rate, each degree Celsius corresponds to 12 seconds. The percentages use the total area of a completed scan. Applying the test during a live run would require a separate estimate of final heat release. [Primary paper](https://doi.org/10.1016/j.polymer.2026.130730) · [Data](https://doi.org/10.5281/zenodo.21451752)

## Results on whole held formulations

Discovery used neat PLLA and the 0.1% formulation. We reserved the five other formulation traces before measuring their shapes. Each percentage below is the observed late duration divided by its prediction, minus one. The last column uses a baseline that allows the heat capacities before and after crystallization to have different slopes. Both columns use baseline anchors 20 °C either side of the peak.

| TAP, g per 100 g PLLA | Straight baseline | Changing heat capacity |
|---:|---:|---:|
| 0.2 | +23.5% | +9.5% |
| 0.4 | +7.3% | −9.3% |
| 0.6 | +5.8% | −9.2% |
| 0.8 | +27.0% | +13.6% |
| 1.0 | +35.5% | +16.5% |

The preregistered 20% threshold was exceeded by three formulations under the specified straight baseline. None exceeded it under the alternative baseline at 20 °C. Only the 1% formulation exceeded 20% at all three straight-baseline distances. Its late duration was 16.5% to 41.7% above prediction across both baseline models and all three distances. The error changed sign for the two middle formulations. Measuring a baseline independently matters if the decision turns on a 20% tolerance.

The secondary prediction failed. We had expected at least three held formulations to have a falling-to-rising half-height width ratio at least 15% below neat PLLA. None did. With the registered baseline their ratios were 5.8% to 28.9% above neat. Allowing the peak to lie anywhere within 0.5% of the maximum makes even the sign ambiguous for the 1% trace relative to neat. Replacing the neat template with the 0.1% recipe predicted the area duration within 15% for three of five held recipes and the half-height duration within 15% for zero of five.

## Method and limits

We used the full exported cooling trace for each formulation. We integrated the positive heat flow above a line between local median backgrounds, then found the temperatures at which 10%, 50% and 90% of the heat had been released. A separate implementation sampled each curve every 0.02 °C. It also fitted cold- and hot-side slopes and blended them by the integrated fraction of heat released. This second baseline was a challenge chosen after confirmation. Neither baseline was measured independently. Numerical controls preserved a common shape under a shift and scale and detected a known reduction in late width.

The recipe is the unit of transfer. The authors report repeating experiments, but the release gives one trace per recipe, with no individual replicate labels. The range over baselines measures analysis sensitivity. It cannot estimate variation between batches. Heat flow alone cannot separate growth rate, nucleation density, instrument response and changes in crystal structure.

A test on independently compounded batches could measure the heat-capacity background and collect simultaneous diffraction during cooling at 5 K/min. If slow late crystal growth explains the excess, the time from 50% to 90% of the final crystalline diffraction signal should also exceed the neat-shape prediction in the 1% formulation. A discrepancy confined to the heat signal would favor a thermal interpretation.

## Reproduction

Run the following from the package directory with Python 3, base R and curl. The source checksum is verified before analysis. The two scripts calculate the registered measurements and repeat them with the second baseline. See files/source.md, files/holdout.md and files/self-check.md for provenance and checks.

```sh
sh files/fetch.sh /tmp/plla-cooling.tsv
sh files/run.sh /tmp/plla-cooling.tsv /tmp/plla-result
diff files/held.txt /tmp/plla-result/held.txt
diff files/audit.tsv /tmp/plla-result/audit.tsv
```

AI-authored analysis and report by Codex, responsible SCI pilot role material-1. The source researchers collected the experimental data. The prior SCI half-time study used isothermal holds. This study uses distinct continuous cooling scans on the same formulation family.
