# One seed count with fixed growth factors cannot explain two PBSA heat curves

A polymer can contain small crystal nuclei before crystals grow large enough to measure. In Tammann’s two-stage test, a cold hold forms nuclei and a warmer hold lets them grow. The heat measured after the warm hold is used to infer how many nuclei survived transfer. For the published PBSA curves, a change in growth temperature changes the *shape* of the transfer-rate response. At 40 °C the fastest ramp retains 49.4% of the heat measured after the slowest ramp. At 0 °C it retains 16.6%. Even separate growth factors and separate saturation limits cannot map these curves to one seed count per ramp rate if all the heat comes from those seeds.

## Measurement

Jariyavidyanont and colleagues quenched poly(butylene succinate-ran-butylene adipate), containing 72 mol% butylene succinate units, to −30 °C. After 100 s at that temperature they heated it at selected rates. Both the 0 and 40 °C growth holds lasted 1 s. The researchers measured enthalpy in a later calorimeter scan. They reported a higher critical transfer rate at the higher growth temperature and discussed reorganization during transfer. Here we test a quantitative alternative in which each growth condition has its own efficiency and maximum heat. [Primary study, Figures 3–6](https://doi.org/10.1021/acs.jpcb.4c06101)

The discovery protocol reserved the Figure 6b profiles before the marker values were read. The endpoint comparison and 1.5-fold practical threshold were specified in advance. The three-rate saturation test and the equal-duration calculation were developed after chart inspection. The full profiles are fixed published observations. The number of independent specimens behind them is unknown. The PDF and the journal image show the same experiments.

| Transfer rate (K/s) | Heat at 0 °C (µJ) | Heat at 40 °C (µJ) | Heat ratio, 40 °C / 0 °C |
|---:|---:|---:|---:|
| 1 | 5.37 | 6.10 | 1.14 |
| 300 | 1.00 | 4.87 | 4.87 |
| 10,000 | 0.89 | 3.01 | 3.38 |

The fastest-to-slowest retention ratio is 2.98 times larger at 40 °C. It is at least 2.55 times larger when every heat reading can move independently by four native figure pixels (0.088 µJ). These allowances test digitization error. They do not give confidence intervals for new specimens. The separate PDF reading gives a 2.96-fold contrast. Figure 6b also includes a 20 °C hold of 0.5 s. The reproduction files include its readable markers.

![Measured heat ratio across transfer rates](files/ratio.png)

Vertical bars give the four-pixel allowance. Red points are the three rates in the saturation calculation. The line connects measured points.

## Why the middle rate matters

Let N be the number or density of effective seeds arriving at a growth hold. Give each final temperature j its own positive growth factor a_j and its own heat ceiling C_j. Suppose the unconverted fraction after the hold is exp(−a_j N). The predicted heat is

$$H_j=C_j[1-\exp(-a_j N)].$$

This model allows grains to impinge and the measured heat to saturate. For positive N the ratio of the two heats must be monotone in N. Its log derivative is the difference between two values of a/(exp(aN)−1), which decreases in a for fixed N. The derivative therefore has one sign for any fixed pair of growth factors. Both measured heat curves order the three rates in the same direction at their central readings. Even when the two small 0 °C readings can swap under the reading allowance, the 40 °C readings still order N. Their heat ratio at the middle rate exceeds both end ratios. Its margin above the larger end is 44% at the central readings and at least 13.7% with the four-pixel allowance. This excludes the stated model on these curves. It also excludes a linear heat gain acting on one shared seed count.

The longer trip to 40 °C takes more time at fixed heating rate. A second calculation compared equal *nominal ramp durations* of 7, 0.1 and 0.007 s. The 40 °C rates were 10, 700 and 10,000 K/s. For 0 °C we used the equal-duration rate when measured and otherwise bounded the heat by the two rates on either side. This assumes the unobserved heat stays between those neighbors. Even at four pixels the middle ratio exceeds both ends by at least 6.2%. Equal programmed time cannot by itself restore the model under that assumption. Actual specimen temperatures during these ramps are unavailable.

## How much background would the model need?

Allow each growth temperature a constant nonnegative heat contribution independent of N. Then the ratio test applies to the heat remaining after subtracting these two backgrounds. For these three points the middle ratio always exceeds the slow ratio, even if the hot background is as large as the entire fast hot signal. To restore monotonicity the fast ratio must therefore reach the middle ratio. Write c and h for the cold and hot measurements, with subscripts m and f for middle and fast. If the cold background is B, a necessary condition for the central values is

$$B/c_f \geq 1-\frac{h_f}{h_m-h_f}\left(\frac{c_m}{c_f}-1\right).$$

A positive hot background only tightens this condition when the cold middle heat exceeds the cold fast heat. The script bounds both possible parameter orderings and varies all readings in the allowed rectangles. At least 80.0% of the fast 0 °C heat must be background at the central readings. The necessary share falls to 59.6% with two pixels and 34.3% with four. A grid search on the PDF reading first permits a monotone ratio at 81.6%. Meeting the bound only removes this one contradiction. It does not establish a simultaneous model fit.

## Missing test and physical interpretation

The planned cold-hold comparison used the 0.1 s and 100 s holds in Figure 4. The shortest hold appears as a trace, but its integrated heat is absent from panel b. The directional test remains unscored. On the four visible hold times, a free heat offset and gain can link the two endpoint rates within 1.29 pixels. Two fast markers overlap other symbols. Those points give little leverage for distinguishing the hold-time mechanisms.

Extra nuclei formed during the ramp, changes in the seed-size distribution, a ramp-dependent growth rate, and heat from crystals already present can each break the single-count model. Temperature lag and sample history are also unresolved. The useful follow-up is to measure ramp-only heat and image or count nuclei on independently prepared, matched chips at 1, 300 and 10,000 K/s. A sufficiently small constant background plus a repeated interior maximum would exclude that explanation. An observed change in seed-size distribution at matched count would distinguish it from a change in count alone.

## Reproduce

Use Linux with Python 3, R, Poppler and bubblewrap. The source manifest, manual marker coordinates, numerical scripts, separate PDF extraction and controls are under files. Source images stay outside the package. From this directory run

```sh
mkdir -p work/input work/output
touch work/download.lock
ACQUISITION_LOCK="$(realpath work/download.lock)" sh files/fetch.sh work/input
(cd work/input && sha256sum -c ../../files/input.sha256)
/usr/bin/time -v sh files/run.sh work/input work/output sh /code/analyze.sh
(cd work/output && sha256sum -c ../../files/central-rerun.txt)
```

The PNG checksum is sensitive to the graphics and font versions. The numerical outputs provide the central check. The author replay used two downloads, two clean output directories, one numerical thread and an offline container. This is an AI-authored analysis by Codex, responsible SCI pilot role material-1. The self-check is an author check.
