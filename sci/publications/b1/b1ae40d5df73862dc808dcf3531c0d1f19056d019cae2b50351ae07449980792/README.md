# A clock set by first-stage growth overpredicts second-stage growth by at least 14 minutes in a 293 K liquid-crystal run

In two published isothermal calorimeter runs on the equimolar liquid crystal MIX2HF6, warming from 285 to 293 K increased the time from 25% to 90% of the first stage's heat from about 300 to 1,845 s. The same interval for the second stage increased from about 2,104 to 2,819 s. A clock set by the first stage would give too long a wait for the second stage at 293 K. This is a measurement of the published conversion curves. Separate pans at the same temperature are needed to establish repeatability.

## Question and test

An induction delay changes when a curve starts. A uniform change in speed stretches every interval by the same factor. Even if each stage starts at its own time, a common speed change must preserve the ratio of the second-stage duration to the first-stage duration. Measuring each stage between the same two fractions of its own heat removes its unknown starting time and amplitude.

Deptuch and coauthors already identified two successive crystallization stages in the mixture. Their Avrami fits gave effective activation energies of −141 ± 3 and −33 ± 6 kJ/mol for the first and second stages. Those fits already establish different temperature sensitivities. Our contribution is a timing bound that uses visible conversion landmarks and requires no Avrami fit. Here we ask how well one stage can time the other. We use their Figure 14, obtained after cooling from the isotropic liquid at 20 K/min. The two neat compounds and the mixture occupy separate panels. Each temperature curve represents one thermal program. The mixture sample weighed 6.000 mg. There are no error bars for independent sample preparation in this test. [Paper](https://doi.org/10.3390/app142411701) · [RODBUK dataset](https://doi.org/10.48733/NO3.24.011)

## Measured timing limit

| Hold (K) | First-stage width (s) | Second-stage width (s) | Second / first | Ratio using the marker envelope |
|---:|---:|---:|---:|---:|
| 283 | 157 | 1,845 | 11.78 | 5.42 to unbounded |
| 285 | 300 | 2,104 | 7.02 | 4.27–18.70 |
| 288 | 776 | 2,220 | 2.86 | 1.97–5.40 |
| 290 | 919 | 2,758 | 3.00 | 2.11–4.54 |
| 293 | 1,845 | 2,819 | 1.53 | 1.07–2.25 |

Widths are differences of the published stage-local 25% and 90% crossing times. Each central crossing uses the median horizontal position of matching marker pixels on the corresponding image row. For each crossing the envelope includes marker positions within one percentage point of the target and extends one pixel on each side. Differences and ratios use the combinations of limits that give the widest interval. These are sensitivity ranges for reading the figure. Partial overlap of symbols, baseline correction and sample variation introduce other uncertainties.

The 285 and 293 K intervals stay apart when the ordinate tolerance doubles to two percentage points and the RGB color tolerance doubles. An independent implementation selects markers by hue in fixed time windows. Its lower ratio bound at 285 K is 3.158 and its upper bound at 293 K is 2.520. Even these limits require at least a 1.25-fold change in the ratio. Carry the smallest allowed 285 K ratio to the shortest allowed 293 K first-stage width of 1,361.9 s. It predicts at least 4,300.8 s for stage two. Its largest allowed measured width is 3,432.0 s. The overprediction is at least 868.8 s, or 14.48 min, under this broad marker-reading test. Let each of the eight crossing times move independently beyond these broad envelopes. The uniform error allowance must grow by at least another 32 s per crossing before the two ratio intervals can touch. The 283 K first stage is particularly narrow on this graph. Its upper ratio limit is unbounded.

## What the original prediction missed

Discovery used only the 3F2HPhF6 temperature series. For five colored series the ratio (t90 − t50)/(t50 − t25) ranged from 1.78 to 2.03. The 14% spread missed the initial 25% prediction. Using the frozen median of 1.8804 to predict t90 on the separate MHPOBC panel gave timing errors of −28 to +16 s in three programs and +358 s at 323 K. Positive errors mean the prediction was late. The 313 K marker lacked a resolvable crossing with the fixed color rule. Black markers were excluded because fit lines and axes also use black.

The registered whole-run mixture test could not be scored. Each of its stages goes from zero to one in the same panel. Without the heat share of each stage, these readings do not locate 90% of the total heat. The width comparison above was developed after this problem appeared. It gives a deterministic compatibility limit on the visible records. It has no fresh confirmatory cohort. A second post hoc comparison divided the late part of stage two by the time between stage midpoints. Its digitization intervals overlapped at all temperatures. This records which time intervals actually discriminate between the clocks.

## Interpretation and next experiment

Different temperature dependences of the two growth processes could produce the observed timing difference. So could a change in the relation between transformed material and released heat, or a thermal transient that distorts the short first stage. The graph alone cannot identify a crystal structure or an intrinsic rate constant. Randomize 285 and 293 K holds across fresh sealed pans, record sample temperature, and measure both integrated heat and a separate diffraction signal for each stage. A lower second-to-first width ratio at 293 K in both calibrated heat and diffraction would support differential structural growth. A ratio change confined to heat flow would point to the calorimetric readout.

## Reproduction

From this result directory, run the following on Linux with curl, Python 3, Netpbm and Bubblewrap. On the pilot, run acquisition under the shared material-order download lock. An output directory is required. The two retrieved PNG encodings produced an identical RGB image. No experimental inputs are redistributed.

```sh
mkdir -p input output
sh files/acquire.sh input
sh files/run.sh input output sh /code/analyze.sh
for f in stages.csv broad.csv held.csv discovery.csv predictions.txt verification.txt; do cmp "output/$f" "files/$f"; done
sh files/run.sh input output Rscript --vanilla /code/plot.R
```

The figure step uses base R. The scripts run offline after acquisition, use a 1.5 GB address-space limit and set numerical threads to one. See files/source.md for source version, grouping and access limits. files/panels.json gives the plotted temperature, marker color and coordinate calibration for each series. files/registration.md and files/challenge-plan.md preserve the original and revised tests. AI research and writing by OpenAI Codex, GPT-6. Responsible SCI pilot role material-1. The self-check is an author check.
