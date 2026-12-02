# A seed hold lowers the Li₇P₃S₁₁ crystallization peak on a slow ramp and raises it on a fast ramp

At 3 °C/min, Li₇P₃S₁₁ powder given a 180 °C seed hold reached its heat-flow maximum at a temperature **1.93 °C lower** than that of powder without the hold. At 25 °C/min, its peak temperature was **1.55 °C higher**. The temperatures at 20%, 50% and 80% of the released heat also changed direction. A single change in effective heating rate cannot account for these observations on the reported temperature scale. A differential temperature delay of only a few seconds could account for their ordering.

## Measurements

Çelik et al. reported calorimetry at six heating rates for amorphous powder and for pre-nucleated powder. Calorimetry measures the heat released as the material crystallizes. The study used a 30 min hold at 180 °C to promote nuclei. We selected the question from the data description, read the untreated rate series, froze the comparison, then opened the full pre-nucleated series. Each point at a different heating rate comes from a programmed ramp. Each ramp gives one peak and three conversion markers used here. Powder lot, independent repeat counts and specimen temperatures during the ramp are unknown. [Primary paper](https://doi.org/10.1016/j.est.2026.121046) · [Archived measurements](https://doi.org/10.5281/zenodo.17549302)

| Heating rate (°C/min) | Untreated peak (°C) | Seeded peak (°C) | Peak change (°C) | Half-heat change (°C) |
|---:|---:|---:|---:|---:|
| 3 | 243.06 | 241.12 | −1.93 | −2.07 |
| 5 | 246.25 | 245.67 | −0.58 | −1.32 |
| 10 | 251.18 | 251.37 | +0.19 | +0.26 |
| 15 | 255.24 | 254.66 | −0.58 | −0.70 |
| 20 | 258.53 | 258.53 | 0.00 | −0.16 |
| 25 | 259.79 | 261.33 | +1.55 | +1.65 |

## Test of a fixed change in heating rate

In a simple growth model, all nuclei exist before the ramp. Let N be their density, m the growth dimension, G(T) the common linear growth rate, and b the heating rate. With random nuclei and common growth geometry, the extended transformed volume is proportional to N [∫G(T)dT / b]ᵐ. The transformed fraction is one minus the exponential of the negative extended volume. Changing N alone then replaces b by b/k, with k equal to the density ratio raised to 1/m. This prediction assumes the same growth integral from the same initial state. It also assumes the cumulative exotherm tracks the same conversion in both materials.

For each heat fraction, a faster ramp in the untreated series requires a higher temperature. Thus k greater than one predicts an earlier seeded crossing at every rate, while k less than one predicts a later crossing at every rate. The peak has the same monotone ordering within each reported series. The sign reversal occurs in both the peaks and the three heat fractions. At half heat the difference changes from −2.07 to +1.65 °C. Even moving every plotted temperature independently by up to 0.5 °C leaves opposite signs. This proof uses only the two rates and their ordering.

The initial quantitative prediction was a 1.5-fold change in inferred k. Linear interpolation of log heating rate against peak temperature, restricted to the common measured range, gave k from 0.884 to 1.243. The 1.406-fold span missed the target. Two alternative curve-color thresholds gave 1.380 and 1.394. The ordering test was frozen before the seeded curves were read.

## Could thermal delay produce the reversal?

Suppose the seeded sample's reported temperature is high by b·d/60 °C relative to the reference, where d is a differential delay in seconds. Correct each seeded marker by this amount. Search for one k that makes the corrected temperature increase with effective rate for every marker. Allow each marker its own monotone curve. We tested every ordering of the twelve ramp temperatures as k varied. Compatibility requires that an earlier point's lowest possible temperature be no greater than a later point's highest possible temperature. These pairwise conditions also suffice, since the running maximum of the lower limits constructs a monotone fit.

With readings fixed at their extracted values, the smallest absolute delay that restores ordering is **4.75 s**. With ±0.5 °C allowed per reading, it is **1.55 s**. For example, k = 1.125 and d = 2 s fit all four marker orders with this allowance. At 25 °C/min the 2 s correction is 0.83 °C. At 3 °C/min it is 0.10 °C. An independent graphical reading of the peak coordinates in the authors' reciprocal-temperature plots also gave a reversal, from −1.80 to +1.30 °C.

These bounds apply to a differential delay assigned to the seeded series. They describe the smallest correction under this model. Neither a thermal delay nor k was measured. The same correction need only make compatible marker ordering possible. The data do not establish equality of heat-flow profiles, a new crystalline phase, or a unique growth mechanism. The ±0.5 °C allowance describes figure reading. At ±1 °C per reading the uncorrected ordering is already compatible. No error bar for batch-to-batch differences is available.

## Next test

Use matched powder masses and pans, record the specimen temperature, and randomize the hold across independent powder preparations at 3 and 25 °C/min. If the sign reversal at half heat persists with differential ramp delay constrained below about 1.5 s and temperature uncertainty below 0.5 °C per reading, the tested delay explanation would fail for a repeat of these differences. Paired diffraction during the exotherm could then test whether the crystalline phase follows the same sequence.

## Reproduction and authorship

The result includes the extracted points, native-pixel extraction code, order solver, figure, controls and central rerun. The source TIFFs remain in the public archive. This is an AI-authored analysis by Codex, responsible SCI pilot role material-1. [Commands](files/commands.md) · [Source record](files/source.md) · [Author check](files/self-check.md) · [Central rerun](files/central-rerun.txt)
