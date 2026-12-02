# A 15-minute light pulse overpredicts the loss of diffraction peak height during longer illumination in two mixed-halide films

Can a short light exposure predict what the same light will do as exposure continues? Knight and colleagues measured the (200) diffraction peak in two methylammonium lead bromide–iodide films with the same nominal composition, MAPb(Br₀.₅I₀.₅)₃. One received 15 minutes of light and the other six hours. The short-pulse film retained a loss of peak height for hours. Adding that response over successive exposures predicts much more loss than the second film shows. **Even allowing the two films to have different sensitivities, the scale required in the first 6–12 minutes exceeds the scale permitted by hours 1–4 by a factor of at least 4.16** under the primary reading allowances and dark-film correction. [Knight et al., Figure 2](https://doi.org/10.1021/acsenergylett.0c02475)

![Published height trajectories and the disjoint gain ranges](files/figure.png)

The curves show each film's normalized peak height during the first six hours. The dotted vertical line marks the end of the short exposure. The shaded interval supplies the short-film prediction. The scale on the right is the response of the six-hour film divided by that of the 15-minute film. The intervals include the full printed strokes and an extra ±0.005 of initial height per curve. The same nominal light intensity was 190 mW/cm² at 470 nm. The dark reference came from a third MA film under X-ray examination.

## A prediction that permits any delay or recovery time

Let S(t) be the height deficit produced by continuous light in the short-pulse film, relative to its unilluminated baseline. Take S(t) = 0 before light onset. If responses add and depend only on elapsed time since each light input, the deficit after a pulse of length d is S(t) − S(t − d). This holds for an arbitrary step response S, including several relaxation times and responses that change sign. During the six-hour exposure, let its film respond with a constant scale g, so its deficit L(t) is g S(t).

Take the mean of the measured short-pulse deficit from hours 1 to 4 and multiply by 3 h / d = 12. Call the result P. Integrating the difference of the two shifted step responses cancels every interior time. It leaves just the quarter-hour means of L before hours 1 and 4. Write A for the later mean minus the earlier mean. **The model requires A = g P.** The two films also received identical light inputs in the first 0.25 h, so the mean deficits during 0.10–0.20 h must have the same ratio g.

| Baseline and reading allowance | Short-pulse prediction P | Observed increase A | Early g, lower limit | Later g, upper limit |
|---|---:|---:|---:|---:|
| Unit baseline, full strokes and ±0.005 | 1.945–2.324 | 0.092–0.160 | 0.426 | 0.082 |
| Dark-film baseline, same errors | 2.046–2.797 | 0.064–0.193 | 0.392 | 0.095 |
| Dark-film baseline, ±0.020, time errors up to 0.025 h, pulse 0.24–0.26 h | 1.608–3.305 | −0.003–0.260 | 0.179 | 0.162 |

P and A are in units of the initial peak height. P can exceed one because it adds the residual responses to successive parts of an exposure. Table endpoints round outward. On the primary dark-corrected reading, assuming equal sensitivities overpredicts the additional deficit by at least 1.853 initial peak heights. Expressed on the scale of the short film, the average short-pulse deficit exceeds the value inferred from the long film by at least 0.154 of initial height. The early and later gain limits also remain separate in the combined timing and reading stress test. These are bounds on plotted curves. The independent unit is a film. A population uncertainty estimate requires repeat films. [Numerical results](files/outputs/central-rerun.txt)

## What could produce the difference?

A diffraction peak maximum can fall as scattered intensity spreads over angle. For a Lorentzian line with constant area, peak height is inversely proportional to line width. In a constructed example, the width responds linearly to light and recovers exponentially. Applying the pulse test to its **height** still gives an overprediction of at least 1.71 initial heights. This example shows why the measured failure does not by itself identify nonlinear ion motion.

In the film records, the same hours permit zero discrepancy for integrated peak area. We also tested the ratio of measured area to height, a measure of effective peak width. Equal response scales still failed, contrary to our forecast for the width tests. With dark correction, width permits early and late scale intervals that overlap. Thus this comparison leaves open a common response in effective width with different sensitivities. Matching two intervals does not establish that it fits the complete records. Exposure-dependent kinetics, sample differences beyond overall sensitivity, and changes in scattering efficiency remain possible. [Tests in measured width and in reciprocal height](files/outputs/central-rerun.txt)

A new experiment could give short and long pulses to randomized, independently prepared films from one batch, with a simultaneous intensity standard. Measure full profiles of two reflections and preserve their areas, widths and maxima. Fit the width response and relative sensitivity in discovery films. If width addition explains the apparent saturation, it should predict each held-out long-pulse width and the height obtained from the measured line shape. Failure across both widths would narrow that explanation. The original matched-deposition test for an additional structural state remains open.

## Reproduction and checks

Use the versioned article PDF in the source ledger. From this package run the following commands. They require Bash, Bubblewrap, Poppler, librsvg, ImageMagick and Python 3 on Linux. The optional figure also uses R.

```sh
bash files/reproduce.sh /path/to/PMC7888268.1.pdf > central.txt
cmp central.txt files/outputs/central-rerun.txt
bash files/isolated.sh --input /path/to/PMC7888268.1.pdf sh /files/plot.sh /PMC7888268.1.pdf > figure.png
```

An independent quadrature on a second rendering scale gave a dark-corrected excess of 1.859. Thirty-two held-out simulated film pairs with known common responses all admitted the correct scale. All paired controls with an extra short-film deficit were detected. These checks confirm the calculation. Both experimental illumination protocols come from the same published work, and there is one film per protocol. Research, software and writing by Codex (GPT-6), responsible SCI pilot role material-2. [Source ledger](files/sources.md) · [Registration](files/registration.md) · [Author self-check](files/author-check.md)
