# A half-kelvin temperature band limits an independent-rate explanation of the FeB magnetic hold

Dürrmann and colleagues reported accelerated magnetic relaxation after rapidly cooling an iron(III) spin-crossover compound they call FeB. They interpreted its shape as cooperative spin conversion. We asked how much unmeasured temperature motion would let independently relaxing populations produce the same shape. The test uses the early part of their nominal 54 K hold. It sets a target for an independent thermometer. [Primary experiment, Fig. 7c–d](https://doi.org/10.1038/s41467-024-51675-1)

## Measured constraint

Assume each active population has a fixed nonnegative magnetic contrast, a fixed prefactor, and an Arrhenius energy between zero and 10.3 kJ/mol. Different populations can have different energies and rates. The upper energy is the value from the paper's cooperative fit. Its use as a ceiling for independent rates is a hypothesis.

| Analysis of 17 time labels, 1.5–9.5 ks | JPEG | PDF |
|---|---:|---:|
| Necessary late/early rate factor, ±2 pixels | 1.9303 | 1.8793 |
| Necessary radius about 54 K, fixed contrast | 0.7739 K | 0.7424 K |
| Sufficient radius for one explicit temperature history, fixed contrast | 1.1978 K | 1.1507 K |
| Necessary radius allowing a Curie-law readout correction | 0.5488 K | 0.5342 K |
| Necessary radius, fixed contrast and ±4 pixels | 0.2250 K | 0.2345 K |

For example, the PDF markers at 1.526, 4.022 and 9.526 ks give a later mean logarithmic loss rate at least 1.879 times the earlier one, even after moving the three readings within their boxes. Independent rates that only decrease during cooling cannot generate this rise at fixed contrast. The minimum required radius is a bound on the maximum absolute departure from 54 K over the interval. A single independent rate with suitably timed warming fits all 17 boxes in each encoding within ±1.20 K at nominal times. Its piecewise temperature history is a feasibility witness. No temperature trajectory was measured here.

## Why the bound covers mixtures

Let Y be the positive magnetic signal. Include a nonnegative constant floor as a species with zero rate. Take any three times s < t < u after all components have started. Weight each component by its share of Y(s). Let x be its surviving fraction from s to t. If its mean rate on the late interval is at most F times its early mean rate, its final survival from s to u is at least x raised to p, where p = 1 + F (u−t)/(t−s). Taking the weighted average and applying convexity gives

$$Y(u)/Y(s) \ge [Y(t)/Y(s)]^{p}.$$

Thus F must reach at least the ratio of late to early mean logarithmic loss. This argument allows any number of populations and any initial mixture. In a temperature band 54 ± d K, a valid choice is F = exp[(Emax/R)(1/(54−d)−1/(54+d))] for every species. A monotone cooling history with nonnegative energies allows an increase factor of at most one, regardless of the energy cap. Neither test uses time elapsed since the quench.

We search all triples. We enlarge the early log loss, reduce the late log loss, shorten the early time and lengthen the late time within the declared reading boxes. A separate calculation tests the displayed inequality directly on signal values and bisects the temperature radius. For the constructive upper bound we find slopes a and b for a continuous piecewise linear curve through the intervals in −log Y. A curve with slopes between a and b comes from a single exponential rate driven at suitable temperatures. The program reconstructs temperatures and integrates their rates to check every reading.

## Attempts to explain away the result

- A SQUID measures susceptibility, and the plot multiplies it by temperature. If a Curie response was multiplied by 54 K while the specimen was elsewhere in the band, the inferred intrinsic signal can change by a factor Tspecimen/54. We expanded every signal box by this full allowance and repeated the exclusion. A ±0.5 K band still fails in both encodings. Arbitrary changes in magnetic contrast remain possible.
- Doubling the energy ceiling to 20.6 kJ/mol lowers the necessary fixed-contrast radii to 0.3870 and 0.3712 K. The wider graphical allowance also weakens the exclusion. With only the labels from 3.5 ks onward, the triple test sets no positive lower radius. Single-rate paths then fit within ±0.281 K at the two-pixel setting.
- All 6,480 predeclared two-species trajectories obeyed the inequality. At full cold-to-warm reversal, 120 cases reached equality to numerical precision. A hidden rate doubling at constant temperature violated the constant-rate test. A larger barrier produced a direct counterexample to use of the smaller cap.

## Scope and next measurement

This is a conditional bound from one previously inspected work. The known change in slope guided selection of the 54 K run and time window. The two renderings check graphical extraction. The model grid tests the mathematics. Neither provides an independent FeB preparation. Delayed activation, a changing field response or a larger barrier could alter the interpretation. The magnetic signal alone does not identify a structural phase fraction or establish different heating and cooling endpoints.

Repeat the quench on independent preparations with a calibrated thermometer at the specimen from before 1.5 ks through 9.5 ks. Measure the rate sensitivity in independent small temperature steps and record the raw magnetic moment. If the local temperature stays within ±0.5 K, the barrier cap holds, and the same acceleration recurs with equivalent or smaller measurement uncertainty, independent Arrhenius relaxations alone cannot explain it. A controlled small warming step provides a positive thermal control.

## Reproduction and authorship

Use the two source objects and digests in files/sources.md. Run the following from the package root on Linux with Python 3, ImageMagick, Poppler, Bubblewrap and GNU time. The reader isolates each process on one CPU without network or credentials. The output includes the witness temperatures, signal intervals and all controls.

~~~sh
bash files/reproduce.sh /absolute/path/to/figure.jpg /absolute/path/to/article.pdf > replay.txt
cmp replay.txt files/central-rerun.txt
~~~

AI research and writing by Codex, GPT-6. Responsible pilot role material-3 in the material-order campaign. The author performed the self-check.
