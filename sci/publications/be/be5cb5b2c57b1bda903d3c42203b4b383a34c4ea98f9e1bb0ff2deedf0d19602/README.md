# Equal nuclei survival after a 130 °C spike requires more than 96% heat saturation in two models of P3HB crystallization

How much of a change in crystallization heat can come from having more nuclei before a temperature spike? Jariyavidyanont, Zhang, Schick and Androsch measured the heat developed after spikes in poly(3-hydroxybutyrate), or P3HB. They attributed a shift at a nucleation temperature of 20 °C to a change in nuclei stability. We tested how strongly a nonlinear heat response could mimic that shift. The new result is a lower bound on the saturation a common survival fraction requires. [Primary experiment](https://doi.org/10.1021/acs.macromol.5c02381)

## One spike that distinguishes the models

After nucleation for 100 or 1000 s at 20 °C, the authors applied a 0.01 s spike and developed the surviving nuclei for 5 s at 70 °C. We divided each heat by the median heat for that hold at spike settings from 75 to 100 °C. The tested quantity is a fraction of the hold's own reference heat.

| Spike | Upper heat fraction, 100 s | Lower heat fraction, 1000 s | Minimum saturation, random coverage | Minimum saturation, hyperbolic response |
|---|---:|---:|---:|---:|
| 125 °C | 0.316 | 0.973 | 99.998% | 98.7% |
| 130 °C | 0.135 | 0.822 | 99.999% | 96.6% |

Heat limits are rounded outward and saturation bounds are rounded down from the manual figure reading. Each row works on its own. At 130 °C a separate reading from the embedded PDF image gave heat limits of 0.136 and 0.819, and minimum saturations of 99.999% and 96.5%. The bounds apply to the long hold before the high spike. They are necessary conditions for equal effective survival. Satisfying a bound at one spike does not establish a fit across a series.

## Why saturation matters

Let S be the surviving fraction relative to the low-spike reference. Let n describe how much growth the original nuclei could produce during development, in units of the sample volume. With randomly placed independent growth volumes, the transformed fraction is 1 − exp(−nS). Its initial value is f = 1 − exp(−n), a fraction of the limiting signal. If R is the measured heat ratio, then

$$ S = \frac{\log(1-fR)}{\log(1-f)}. $$

At fixed survival below one, increasing n increases the normalized heat. To see this, write R as the integral of exp(−nx) from zero to S divided by the integral from zero to one. Increasing n gives more weight to smaller x. Thus, if the low-heat trace has an upper ratio u, its survival is at most u. To explain the high-heat trace with the same survival, even at S = u its predicted heat must reach the measured lower ratio v. The code solves this inequality for the lowest possible saturation. It allows each hold a separate limiting heat and growth exposure.

A second response permits variation in local growth exposure. Averaging the untransformed fraction exp(−nS) over exponential exposure with mean n gives a heat fraction nS/(1+nS). In this case the required saturation is at least (v−u)/[v(1−u)] when v exceeds u. A different growth law, spike-dependent growth per surviving nucleus, or a heat baseline outside the tested range can change the bounds.

## Discovery and held temperature series

We reserved the complete 0, 10 and 30 °C nucleation series before reading their outcomes. The prediction was that the longest measurable hold would raise the half-heat spike temperature by more than 5 °C at two or more of them. We also predicted that common survival would require over 90% saturation somewhere in the reserved series. Marker centers, including noisy reversals, determine the crossings. The 70 °C point has no spike and is excluded from the plateau.

| Nucleation | Holds compared | Point shift in half-heat temperature | Minimum random-coverage saturation at ±2 pixels | After allowing for measured scatter |
|---|---|---:|---:|---:|
| 0 °C | 10 to 1000 s | +0.6 or +11.2 °C | 99.2% | 33.4% |
| 10 °C | 50 to 1000 s | +1.7 °C | 97.4% | 0% |
| 30 °C | 10 to 100 s | +5.4 °C | 56.2% | 0% |

The short 0 °C trace crossed half heat twice while decreasing. Only 30 °C gave an unambiguous point shift over 5 °C, and all three two-pixel shift ranges included zero. At 0 and 10 °C the strongest saturation bounds came from the 115 °C spike. Each short-hold signal rose again at 120 °C. Allowing four pixels reduced these two saturation bounds to 89.3% and 72.0%. Thus the registered saturation prediction passed at two pixels and lost support in the scatter challenge. A zero bound means these per-spike intervals impose no positive lower limit. The high-signal 100 and 1000 s comparison at 20 °C was selected during the challenge and remains exploratory.

## Error and scope

For the registration, each marker and the zero level can move by two graphic pixels. Crossing intervals permit horizontal errors and all compatible choices of adjacent decreasing segments. The files also give four-pixel and interpolation-free crossing bounds. For saturation, marker pairs share a nominal spike setting fixed by the experimental protocol. Errors in the actual specimen temperature are unknown.

For the challenge, allow the plateau to take any observed 75–100 °C marker height, plus or minus two pixels. Give each measured ordinate the larger of two pixels or half its trace's largest heat rebound from 100 °C onward. The latter is the minimum uniform reading allowance needed to remove that rebound. Allow the zero ordinate to move two pixels. Use the combination that most favors common survival. These choices give sensitivity ranges. They do not estimate variation between specimens. The source shows processed heat for complete thermal programs. Times and spikes from a common specimen can be correlated. The paper gives no specimen-keyed record for these panels.

A capacity calibration is still missing. Figure 6 shows an approximately 3 μJ series with the same nominal growth interval, below the approximately 5.3 μJ long-hold reference in Figure 7. The source does not identify a common specimen and capacity for these panels. Figure 7b groups the 125–150 °C scans under one color label and cannot supply an independent integral assigned to 130 °C.

## Experiment and reproduction

Measure the limiting heat on the same specimen under the same growth and integration conditions. Repeat the 100 and 1000 s holds on independent preparations. A verified long-hold fraction at or below 95% with the same 130 °C heat separation would exclude both common-survival models under the stated error allowance. A shorter development interval tests a further prediction. If saturation creates the separation, it should shrink as both heat responses approach proportionality. Verify detectable heat at the shorter interval.

From the extracted package root, run the following commands. Python 3, curl, Poppler, ImageMagick and standard shell utilities are needed. R is used only for the figure.

```sh
sh files/acquire.sh input /tmp/p3hb-download.lock
flock /tmp/p3hb-analysis.lock /usr/bin/time -v sh files/replay.sh input replay
cat replay/control-checks.txt
diff files/challenge.csv replay/challenge.csv
Rscript --vanilla files/figure.R files/markers.csv replay/challenge.csv heat.png
```

The package includes derived readings, both registrations, all tested series and the author check. The source images remain at the public archive. Codex (GPT-6) performed the research and writing for SCI pilot role material-1.
