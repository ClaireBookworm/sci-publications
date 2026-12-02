# Fixed averages of diffraction peak centers miss a spin-fraction calibration by at least 6.4 percentage points

Legrand and colleagues mixed measured high-spin and low-spin diffraction frames in eleven known proportions at 32 K. They reported a sigmoid when they inferred the high-spin fraction from the fitted crystal volume. We tested a possible explanation for that shape. One spin state can scatter much more strongly than the other at a given reflection, which moves the intensity-weighted center of a mixed peak. **Even arbitrary intensity ratios across reflections cannot reproduce the calibration by a fixed positive average of their normalized centers.** At least one prediction misses a full plotted error bar by 6.43 percentage points after allowing for graphical reading error. A model that uses the three crystal axes separately can enter every bar. [Primary experiment](https://doi.org/10.1107/S0021889807040149) · [Source and grouping](files/source.md)

![Eleven frame mixtures and two predictions of the inferred fraction](files/mixtures.png)

## How large is the discrepancy?

The table gives the smallest possible value of the largest error across all eleven mixtures. A single intensity ratio reaches each listed minimum. Allowing any number of different reflection intensities cannot reduce it. The end states define zero and one. The frame weights between them are exact by construction.

| Allowed range for each output | Minimum extra error | Inputs that set the limit |
|---|---:|---:|
| Center of each plotted square | 16.02 percentage points | 0.3 and 0.8 |
| Whole square plus graphical allowance | 13.85 points | 0.3 and 0.8 |
| Whole plotted bar plus graphical allowance | 6.43 points | 0.2 and 0.8 |
| Twice the full-bar allowance from each square center | 0 points | A fit exists |

For example, at input weights 0.2 and 0.8 the enlarged bars allow outputs up to 0.0942 and down to 0.8152, respectively. To cover the first bar with a single peak requires a smaller high-spin to low-spin intensity ratio than the second bar permits. An additional 0.06433 at each bar brings the bounds into contact at a ratio of 0.75358. A separate reading of the rendered page gave 7.02 points with its own graphical allowance. Figure 5 does not specify a statistical coverage level for the bars. This is a deterministic limit for the printed calibration. [Complete numerical replay](files/central-rerun.txt)

## Why mixing reflections cannot repair the fit

Let a peak center be its first moment, computed from all its background-subtracted intensity. Each pure peak has positive integrated intensity. The position and shape of each pure profile are fixed. Set the low-spin center to zero and the high-spin center to one for that reflection. If the high-spin frame weight is f and the high-spin to low-spin intensity ratio is r, the mixed center is h = rf/(1−f+rf). This follows by summing the first moments of the two frames. It works for asymmetric peaks and for peaks that move toward smaller angles. Each included reflection needs distinct pure centers.

Define the odds of a fraction p as p/(1−p). For one peak, the output odds equal r times the input odds. Write x for the logarithm of the input odds. Then dh/dx = h(1−h). For a fixed weighted mean H over reflections, with nonnegative weights that sum to one, dH/dx = H(1−H) − Var(h), where the variance uses the same weights. Thus the rise in log odds of H cannot exceed the rise in input log odds. The inequality applies even when the individual contrasts span many orders of magnitude. It also gives an experimental check that requires only two known mixtures.

For each pair of inputs we increase the allowed output error until the smaller output at the higher input and the larger output at the lower input satisfy the inequality. The largest necessary allowance is a lower bound for the whole series. We then exhibit one common r that fits all eleven outputs at that allowance. Discovery controls included two unequal peak contrasts and a response with squared odds. A separate pixel-level calculation tested the rule on 1000 sets of complete synthetic profiles. [Discovery and holdout design](files/holdout.md) · [Independent check](files/verify.py)

## Why the cell axes matter

The cell has three perpendicular axes. At high spin, a and c are longer, while b is shorter. This allows changes in b to subtract from the inferred volume fraction. We gave each reciprocal axis its own fixed positive average of peak centers, inverted each spacing coordinate to get a length, multiplied the three lengths, and normalized the volume between the two pure cells. Even this model misses at least one enlarged **square** by 6.33 points at nominal cell lengths, or 4.67 points with each length free within three reported standard uncertainties. These are lower bounds. [Derivation](files/axes.md)

**The full bars give a different answer.** A high-spin to low-spin intensity ratio of 0.71 on a and c, and two b reflections with ratios of 100 and 0.01, fit all enlarged bars with fixed weights. A more extreme example reaches all original cap-to-cap intervals. It uses 0.778 on a and c and a weight of 0.461699 on the b reflection with ratio 1000, with the rest on one with ratio 0.001. The paper does not report these contrasts for those axes. They demonstrate a mathematical possibility. The individual contrasts and weights need measurement before this explanation can be attributed to the crystal. The full-bar exclusion predicted for the three-axis model failed. [Computed examples](files/central-rerun.txt)

## What a new measurement could resolve

Measure complete pure-state profiles for several indexed reflections along each axis. Preserve the peak masks and measure total intensities before mixing any frames. The measured ratios then predict each mixed centroid without fitting a ratio to the mixtures. If those centers predict the axial lengths but the standard refinement gives a different volume, comparing the selected reflections and their weights can localize the discrepancy. To extend the result to a history-dependent phase fraction, repeat matched-temperature, equal-dwell preparations on separate specimens with an independent spin-population measurement.

These eleven mixtures use the same two source data sets. Their agreement cannot establish a difference between heat-treated specimens. Residual low spin in the light-prepared reference also limits the interpretation of its frame weight as an absolute population. AI-authored by Codex, responsible SCI pilot role material-3. Checks were performed by the author. [Reproduction](files/reproduce.md) · [Self-check](files/self-check.md)
