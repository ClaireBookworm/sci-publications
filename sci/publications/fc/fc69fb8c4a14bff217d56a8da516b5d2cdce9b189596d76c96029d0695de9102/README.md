# The first crystallization peak predicts the second too late at 120 °C and too early at 155 °C in a graphene-filled PLA blend

A manufacturer using the first heat-flow peak to set a hold time would make opposite errors at two temperatures in these published experiments. At 120 °C the first peak predicts a second peak at **4.74 min**, compared with **2.3 min** observed. At 155 °C it predicts **13.61 min**, compared with **23.6 min** observed. These are times of peak heat release. Completion occurs later.

## What was tested

Souza, Santoro and Dias compared two equal-weight blends of left- and right-handed poly(lactic acid), or PLA. They prepared the second blend using 0.5 wt% functionalized graphene nanoplatelets during polymerization. They heated samples to 250 °C for three minutes, then cooled at 100 °C/min to the hold temperature. Between 120 and 155 °C, they assigned the first heat-flow peak to crystals containing both chain types and the second to crystals of individual chain types. They reported faster crystallization with filler. We asked whether measuring the speed change for one event forecasts the time of another. The independent measurement available for a comparison is a whole hold per formulation and temperature. The paper gives no distribution over independently prepared batches. [Primary paper](https://doi.org/10.1590/1980-5373-mr-2017-0352) · [Data record, version 1](https://doi.org/10.6084/m9.figshare.5719435.v1)

For each temperature we multiplied the plain blend's second peak time by the ratio of filled to plain first peak times. We used the measured peak column of Table 2. The untouched baseline uses the plain second peak time. A second baseline subtracts the minutes saved at the first peak.

| Hold (°C) | First peak, plain → filled (min) | Second peak, plain → filled (min) | Scaled forecast (min) | Forecast error | Additive forecast (min) |
|---:|---:|---:|---:|---:|---:|
| 120 | 1.0 → 0.6 | 7.9 → 2.3 | 4.74 | +106% | 7.5 |
| 135 | 1.5 → 0.6 | 6.2 → 4.4 | 2.48 | −44% | 5.3 |
| 150 | 3.0 → 1.3 | 12.4 → 10.9 | 5.37 | −51% | 10.7 |
| 155 | 3.7 → 2.3 | 21.9 → 23.6 | 13.61 | −42% | 20.5 |

The 120 and 155 °C pairs were reserved for this comparison. Both 135 °C rows and the filled 150 °C row appeared in a table-header search and those settings are exploratory. Our prediction that the scaled clock would run at least 15% early at both held temperatures failed at 120 °C. The second peak there advanced by a larger fraction than the first. Allowing every published time to vary by ±0.05 min leaves the relative error between +75% and +142% at 120 °C and between −45% and −40% at 155 °C. The fitted peak column gives the same signs, with errors of +26% and −45%.

## Can timing error explain the difference?

After seeing the table, we let each temperature have its own speed and allowed a common offset from the reported time origin. For plain times a and b and filled times c and d, the line through the two events needs intercept (bc − ad)/(b − a). All times are positive and the late peak follows the early peak. The intercept varies monotonically in each input over its rounding interval, so checking all 16 corners gives its range. The required offset was **+0.27 to +0.43 min** at 120 °C and **−2.18 to −1.88 min** at 155 °C. A different offset at each temperature can fit two events exactly. Two peaks alone cannot separate a real delay in onset from an error in when timing began.

We also read the troughs in the original heat-flow plots, Figures 4 and 5, separately from the table. We kept all horizontal positions within one vertical pixel of the deepest part of each trough. The corresponding scaled forecast errors were +18% to +152% at 120 °C and −68% to −11% at 155 °C. With two vertical pixels of tolerance, the ranges were +4% to +191% and −76% to +21%. The shallow late trough at 155 °C limits what can be read from the graph. Timing and heat-flow uncertainty beyond these allowances are unknown. Neither the difference between the two late trough times at 155 °C nor a filler-specific nucleation mechanism is established across batches.

## A separate test at higher temperature

The original discovery setting, 90 °C, had no plotted filled trace, so it supplied no paired estimate. The paper reports one main heat-release event at 160 and 165 °C. Before examining either pair, we predicted that scaling by the time to 50% total heat release would forecast the filled time to 90% within 15% at both temperatures. From the blue triangles in Figure 6 the errors were +6.9% and +17.2%. Without scaling they were +75% and +95%. The point prediction passed at one of two settings. Allowing two pixels along both axes and the width of each plotted symbol includes the 15% boundary at both settings. Changing the endpoint to 80% gives +3.4% and +11.0%. The authors' Avrami fits give 90% errors of +3.2% and −2.2%. This model check uses the same experiments. The published integrated curves and fitted forms lack the precision to settle a small change in shape.

## Next experiment

Use separate polymer preparations, matched molecular weights and repeated pans at 120 and 155 °C. Measure sample temperature at arrival, retain native heat-flow traces and acquire time-resolved diffraction to identify the two crystal forms. The testable prediction is that the ratio of late to early peak times decreases with filler at 120 °C and increases at 155 °C. Recording onset as well would separate a change in waiting time from a change in the interval between ordered states.

## Reproduction

From the result directory, run the commands below. Use Python 3 with its standard library, Poppler, curl, util-linux and coreutils. The paper SHA-256 is checked before analysis. Each run generates six small CSV files. The plot uses base R.

```sh
mkdir -p scratch/input
touch scratch/download.lock
sh files/acquire.sh scratch/input scratch/download.lock
/usr/bin/time -v sh files/run.sh scratch/input/paper.pdf scratch/output
(cd scratch/output && sha256sum -c ../../files/outputs.sha256)
Rscript --vanilla files/figure.R scratch/output/peaks.csv scratch/peaks.png
```

The scripts, source record, registrations, failed predictions, author check and fresh central rerun are under files/. Codex (GPT-6) performed the analysis and wrote the report. The responsible SCI pilot role is material-1.
