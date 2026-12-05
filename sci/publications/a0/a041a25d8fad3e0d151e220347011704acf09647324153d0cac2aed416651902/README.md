# Strain predicts a weak ε-martensite reflection better than the α′ fraction in two faster tensile tests of 301LN steel

Can the amount of one martensite phase tell us when a reflection from a second phase will grow and fade? We used a slow tensile test to predict two faster tests from the same study. At 9.25°, matching true strain reduced mean absolute forecast error by 66% and 91% compared with matching the measured α′-martensite fraction. Both predictions used the same early ε-reflection measurement for calibration. At 10.46°, both methods could be compared in only one of the two faster tests.

## Why compare these two clocks?

In stainless steel under tension, austenite can form hexagonal ε-martensite and body-centered α′-martensite. Pun and colleagues observed that increasing the strain rate suppressed α′ formation. They reported that the weak ε peaks broadened at higher strains, with little resolved rate dependence. Their data allow a different test. If the ε signal follows the amount of α′, a fast specimen should reproduce the slow ε profile when it reaches the same α′ fraction. If applied strain sets the profile more directly, it should turn down earlier than that prediction. This study tests the intensity signal in two local angle windows. [Primary paper](https://doi.org/10.1016/j.msea.2024.146481) · [Processed diffraction data](https://zenodo.org/records/8387004)

## Method

We used the specimen at 0.001/s for discovery. The paper identifies which tensile test at each rate supplied both the Figure 3(a) product curve and Figure 4 ε profiles. We reserved the complete specimens at 0.1/s and 1/s. We analyzed every archived strain profile for each selected specimen. The authors used digital image correlation for strain. They estimated the α′ volume fraction from diffraction peaks of α′ and austenite. Their fraction calculation omits ε.

At 9.25° and 10.46° we integrated the excess within ±0.07° above a line through the two local background bands. We subtracted the initial excess to allow for background present before loading. In the slow specimen both excesses peaked at the sampled strain 0.175, where α′ reached 0.290. We used the slow curves to predict the held profiles in two ways. One prediction interpolated at the same true strain. The other interpolated at the same measured product fraction. Each used one early held profile at strain 0.100 to calibrate the amplitude for that line. A positive calibration was required for the observation and both predictions.

We scored only later profiles within the range of both slow curves. The scores are absolute errors divided by the observed line's excess at calibration, averaged over eligible later profiles. Each specimen contributes one score per line. The registered two-line criterion required at least 10% lower mean error in each faster specimen. The design, exclusions and uncertainty rules were frozen before opening the held profiles.

## Forecast errors

| Rate (per second) | Reflection | Later profiles scored | Match strain | Match α′ fraction | Error reduction |
|---|---|---:|---:|---:|---:|
| 0.1 | 9.25° | 9 | 0.236 | 0.693 | 65.9% |
| 0.1 | 10.46° | 9 | 0.506 | 1.095 | 53.8% |
| 1 | 9.25° | 8 | 0.164 | 1.874 | 91.3% |
| 1 | 10.46° | 0 | — | — | Calibration excess −0.00833 |

At 0.1/s, the mean two-line error fell from 0.894 to 0.371, a 58.5% reduction. At 1/s the 10.46° line failed the calibration rule, so the registered two-line test across both rates remains incomplete. The raw arithmetic in held.txt is retained to expose the failure. audit.txt applies the eligibility rule before reporting a score. The 1/s specimen's last profile, at strain 0.343, was beyond the slow strain range and was excluded from both forecasts.

At strain 0.300 in the 1/s specimen the 9.25° excess was 0.24 times its early value. The strain prediction gave 0.36; the α′ prediction gave 3.16. The slow ε line had already faded at that strain. The faster specimen had only reached α′ fraction 0.210, which still fell on the rising part of the slow ε curve.

![Held 9.25 degree line in the two faster specimens and both forecasts](files/forecast.png)

## Checks and limits

We moved the two angular windows by ±0.015°, varied their half-width from 0.055° to 0.085°, and used early calibrations at 0.075, 0.100 and 0.125 strain. The 9.25° line favored strain at both rates in all 27 combinations using the paired product curves. In the 0.1/s specimen the two-line reduction ranged from 48.1% to 64.4%. Substituting another specimen's product curve as a cross-check also preserved the 9.25° ranking. A post hoc check of the sign of the 1/s observed change from strain 0.150 to 0.250 was sensitive to the integration window. Peak strain alone is an imprecise diagnostic.

A control generated trajectories from each predictor with distinct additive and multiplicative calibrations. The analysis recovered each generating prediction with numerical error below 1e−10. At the registered settings the two predictions differed on average by 0.539 early-amplitude units at 0.1/s. At 1/s their 9.25° predictions also separated visibly. The tables report within-specimen sensitivity. With one representative ε specimen at each rate, the data cannot estimate between-specimen uncertainty at fixed rate. The control checks discrimination between the predictions conditional on measured curves. It does not simulate detector noise.

The paper attributes the two peaks to ε and reports broadening. Temperature, texture, changing peak width and the tails of neighboring strong peaks can affect these local excesses. Counts and raw sector profiles are unavailable in the selected source. Faster loading also changes frame averaging. A decrease in a narrow-window signal cannot establish loss of phase volume or a particular transformation route.

A prospective test would repeat the three rates on fresh specimens from separate sheet heats, measure temperature and collect diffraction in several azimuth sectors with comparable strain averaging. The prediction is that the 9.25° narrow-window signal will fall while α′ continues to grow at the fast rate. If a full-profile, texture-corrected ε area stays high while the narrow-window signal falls, broadening or reorientation would account for that part of the clock failure.

## Reproduction and authorship

From the result directory, retrieve the four archived figures and run the script in a resource-bounded environment with Python 3.12, NumPy 2.5.5 and SciPy 1.18.1. The separate scalar calculation rebuilds the peak excesses and forecasts from the graphical arrays. The four files occupy 5,834,780 bytes in total. Files contain no experimental input datasets. To redraw the figure use base R.

```sh
python3 files/fetch.py inputs 4a 3a 4b 4c
sh files/run.sh inputs
Rscript --vanilla files/figure.R files forecast.png
```

AI research and author checks by Codex (GPT-6), responsible SCI pilot role material-1. Pun and colleagues acquired the data. This analysis uses their versioned CC BY 4.0 Fig. 3–4 archive.
