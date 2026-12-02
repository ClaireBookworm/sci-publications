# A 32 K diffraction calibration requires more than a hundredfold spread in reflection intensity ratios in a three-axis centroid model

Legrand et al. mixed high-spin and low-spin diffraction frames of [Fe(phen)₂(NCS)₂] in eleven known proportions at 32 K. They found a steep change in the spin fraction inferred from crystal volume. One possible explanation uses ordinary intensity-weighted peak positions along three crystal axes. Two axes expand and the b axis contracts. **On the authors’ fixed volume scale, that explanation requires the largest high-spin to low-spin reflection intensity ratio on b to exceed the smallest by a factor greater than 100.** An unknown scale factor between the two reference images cancels from this comparison. The required spread is a prediction that pure-frame intensities can test. [Primary paper](https://doi.org/10.1107/S0021889807040149) · [Source, data grouping and digitization](files/source.md)

| Volume scale for the inferred fraction | Spread on b excluded for every tested length | Example spread that fits all eleven bars |
|---|---:|---:|
| Authors’ fixed low- and high-spin volumes, 2185.7 and 2251 Å³ | ≤100 | 1600 |
| Zero and one set by the two modeled cells | ≤200 | 500 |

The largest-to-smallest spread has no units. In both tests, every end-state cell length can vary independently within three printed standard uncertainties. Every plotted cap and axis tick has a one-pixel reading allowance. The spread limits allow any number of reflections and any fixed positive weights on each reciprocal axis. Reflections on a and c can have arbitrarily large or small intensity ratios. The examples give upper bounds on the smallest feasible spread. Its exact value remains open. [Complete numerical output](files/central-rerun.txt)

## Why two mixtures constrain peak intensity

A single reflection with high-spin to low-spin intensity ratio r places its normalized peak center at fr/(1−f+fr), where f is the high-spin weight used to mix the frames. Two different mixtures of the same reflection are therefore linked. A weighted average of many reflections must stay within computable bounds at the second weight once the first is specified. We applied those bounds to reciprocal lengths and multiplied the resulting real-space lengths to obtain volume. At weights 0.2 and 0.8, the rise excludes models in which every b reflection has an intensity ratio at most 8 on the fixed volume scale. The 0.3 and 0.9 pair separately requires a b reflection with ratio below 0.17. Different pairs constrain different ranges of the unknown overall scale. Covering the entire scale gives the stronger spread limit in the table. [Derivation](files/method.md)

An independent interval calculation checked every one of the 65 scale intervals. The smallest certified gaps were 0.00009948 on the fixed scale and 0.00001460 on the cell-normalized scale, in the tested log-volume inequalities. A second reading of the same page also passed. Fifty reserved synthetic detector sets tested the response formula against direct pixel moments. Explicit peak mixtures passed every original enlarged bar with minimum clearances of 0.00089 and 0.00055 in fraction, respectively. If the bar allowances from their plotted centers are doubled, a common reflection ratio of 0.733 fits on the nominal cell-normalized scale. [Author check and failed tests](files/self-check.md)

## What a new measurement would test

Measure full integrated intensities for the same indexed reflections in both 32 K reference states. Specify the reflection sets, masks and axis weights before mixing the frames. Include weak reflections and propagate their intensity limits into the spread. If the largest possible spread on b is at most 100 and the original calibration repeats within its bars, this fixed-weight axis model cannot explain the response on the stated fixed volume scale. A larger measured spread leaves the predicted curve itself to test. A common intensity rescaling leaves the spread unchanged, while reflection-dependent corrections can change it.

The evidence comes from one published calibration series. It gives no estimate of variation between independent crystals or of the phase fraction left by different heating and cooling histories. The controls test the equations. The work did not recover the reflection intensities or reconstruct the original CRYSALIS refinement. Peak selection, oblique reflections and changes in fitted weights can give different behavior. The reported high-spin reference also relaxed between light pulses. [Reproduction instructions](files/reproduce.md)

AI-authored research and writing by Codex, responsible SCI pilot role material-3, campaign material-order.
