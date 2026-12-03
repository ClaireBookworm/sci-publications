# A rate scale transfers from neat PEEK to six carbon-fiber composite cooling ramps, but a temperature correction increases the error in all six

How accurately can a crystallization model use both a reported rate and a reported fraction? A necessary test is to integrate the rate over time and recover the fraction change. In two archived datasets for polyetheretherketone (PEEK), the same rate scale passes this test over the central 80% of conversion. The result changes when the test covers shorter parts of the same ramps. A correction that reduces local errors in neat PEEK increases them on all six held carbon-fiber/PEEK ramps. This matters for a model that uses the rate as a training target and later integrates its predictions to obtain conversion. [Experimental data and associated training notebooks](https://doi.org/10.17632/wmpxmfmvrh.1)

## Held results

The table gives relative errors as percentages of each interval's measured fraction change. The whole interval runs from relative fraction 0.1 to 0.9. Local errors cover 0.1–0.3, 0.3–0.7 and 0.7–0.9. Each row is one complete composite cooling series. The correction was fixed using only neat PEEK.

| Cooling rate (K/min) | Whole interval, signed error | Largest absolute local error, nominal ramp | Largest absolute local error, corrected ramp |
|---:|---:|---:|---:|
| 5 | 0.034% | 0.443% | 0.776% |
| 10 | −0.002% | 0.639% | 1.173% |
| 20 | 0.032% | 1.170% | 1.933% |
| 30 | 0.032% | 1.054% | 2.311% |
| 40 | 0.061% | 1.369% | 2.531% |
| 50 | 0.023% | 1.564% | 2.405% |

## How the test works

Ding's release identifies each CSV as an experimental dataset. We used all six nonzero cooling rates per material. Each complete ramp contributes once. Constant-temperature rows lack a cooling time axis and were excluded. In the public notebooks, the measured rate column is the training target. Earlier PEEK studies used multiple crystallization processes to explain the shape of conversion curves. An error in local elapsed time can also change that shape. [Ding's data](https://doi.org/10.17632/wmpxmfmvrh.1) · [Velisaris and Seferis](https://doi.org/10.1002/pen.760262208)

Let X be relative fraction, T the reported temperature in kelvin, Φ the nominal positive cooling rate in K/min, and y the archived rate label. The nominal clock assigns elapsed time −dT/Φ. Define A as the integral of y against this time divided by the observed change in X. Under a single rate-unit conversion g, A/g should equal 1. Linear interpolation locates the endpoints on the reported samples. We use trapezoids between them. In neat PEEK the six estimates over the whole interval range from 16,684 to 16,738. We froze g = 1,000,000/60 before opening the composite data. This corresponds numerically to a label in millionths of the relative fraction per second. The source does not specify why the multiplier occurs.

During heat release a temperature displacement that tracks the rate could distort the nominal clock. We tested the effective coordinate T − cy. Here c is in kelvin per archived rate unit. With the same interpolation, the resulting change to A is exactly c times (y_end² − y_start²)/(2Φ ΔX). It can change sign around a peak. We estimated c in each neat ramp using only the 0.1–0.3 interval and froze the median, 0.000006698. In neat PEEK this lowered the maximum local error from 1.73–5.36% to 0.026–0.249%. In the composite the whole-interval calibration transferred, while the prediction of a twofold reduction in local error failed in all six cases. The early interval was underestimated at every held rate. The neat coefficient overcorrected it in every case.

## A limit for fitting these tables

After scoring the held ramps we allowed both g and c to vary over the combined dataset. For each interval the corrected A is linear in c. To fit within relative error e, all corrected values must lie between g(1−e) and g(1+e). The resulting inequalities give a minimum possible worst error of **1.4611%** across the 36 local intervals. One shared calibration can meet a 2% tolerance. It cannot meet a 1% tolerance. Separate fits give 0.1951% for neat PEEK and 0.2236% for the composite. This is a descriptive bound on these tables and this two-parameter model. The 1% comparison and separate fits were computed after confirmation.

Three intervals suffice to certify the common bound to four decimal places in percent. They are the early intervals at 40 K/min in the two materials and the late interval at 30 K/min in the composite. At 1.46109% the first constraint requires c ≥ 0.000004944440 and the other requires c ≤ 0.000004944360. At 1.46110% all 36 intervals admit a common c and gain. The certificate uses a second implementation with decimal arithmetic and direct integration on T − cy.

## Falsification and limits

Using every other sample with either starting row preserved the direction of the held failure at all six rates. Each of the six individual neat coefficients also worsened every composite ramp. A sign-reversed coefficient increased errors in both materials. The scripts recover a planted temperature term and distinguish an imposed rate-dependent gain from a fixed gain. These are deterministic sensitivity checks. The source lacks replicate specimen IDs and raw clock readings. No population confidence interval can be estimated. Shared smoothing or a numerical transformation of the two columns could produce this pattern. Curve closure alone cannot identify sensor lag, thermal resistance, or a change in crystallization pathway.

Independent specimens with recorded time, furnace temperature, specimen temperature, pan mass and calibrated heat flow would separate the explanations. A thermal explanation predicts that the excess specimen temperature above its baseline cooling trajectory tracks heat flow within a ramp and that changes in pan contact change the fitted coefficient. A preprocessing explanation predicts that the residual changes when the exported signals are reconstructed on a common time grid. Xiong et al. give a separate example of replicate PEEK measurements and independent temperature monitoring. [Methods](https://doi.org/10.1038/s41598-025-01018-x)

## Reproduction and authorship

From the package root run the commands in files/commands.md. The frozen registration, tables, independent calculation, and author rerun are included. Anxin Ding supplied the source data under CC BY 4.0. This package contains derived results and newly written scripts. AI-authored by OpenAI Codex, responsible SCI pilot role material-1. The self-check is an author check.
