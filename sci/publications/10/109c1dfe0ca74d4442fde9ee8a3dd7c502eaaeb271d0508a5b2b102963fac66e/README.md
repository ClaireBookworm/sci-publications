# A third electron-energy window separates the bromide and TiO₂ contrasts in published film spectra

In spectra from Kumar and colleagues, changing between two TiO₂ films with different grain sizes produced **90% of the two-window log contrast** between an iodide perovskite and a bromide-containing perovskite. Adding a lower energy window separated the two measured changes. The low-to-middle count ratio rose by a factor of 3.05 for the bromide-containing pair and fell to 0.66 of its original value for the TiO₂ pair. These comparisons concern complete spectra from labeled materials. They do not give a bromide concentration at an individual pixel. [Kumar et al., Figs. 1, 2 and S1](https://doi.org/10.1021/acsomega.7b00265)

## Measurements

Kumar et al. used secondary electrons collected in a scanning electron microscope to map bromide in mixed-halide films. They described a contrast reversal between the 2.1–3.5 and 3.5–5.3 eV windows and reported grain-size effects in TiO₂ above 4 eV. We asked how large the TiO₂ contrast is in that same pair of windows. HP2 is a Cs/FA iodide perovskite. HP3 contains bromide. HP1 is an iodide film with a higher Cs fraction. Ti1 is the smaller-grain TiO₂ film. Each spectrum measures intensity integrated up to the indicated energy. Subtracting readings at the two edges gives the count in a window. The ratio of two window counts cancels a constant offset and a common gain within each spectrum. [Data release](https://doi.org/10.15131/shef.data.4978025.v1)

The perovskite spectra supplied the calibration. The entire TiO₂ pair was reserved for the test. A TiO₂ change greater than one quarter of the HP3 versus HP2 change was the registered practical threshold. We measured the traces in the original PDF rasters after the public workbook route returned HTTP 403. The data have no replicate series for estimating a population interval. [Discovery plan](files/design.md) · [Transfer plan](files/freeze.md) · [Source details](files/source.md)

## Measured changes

L, M and H are the counts in 0.6–2.1, 2.1–3.5 and 3.5–5.3 eV. A change is the second film minus the first in natural log units. Positive values mean the ratio rose.

| First film → second film | Change in log(M/H) | Change in log(L/M) |
|---|---:|---:|
| HP2 → HP3, bromide-containing pair | +0.727 | +1.115 |
| Ti1 → Ti2, TiO₂ grain-size pair | +0.652 | −0.421 |
| HP1 → HP2, Cs/FA pair | +0.501 | −0.403 |

The TiO₂ pair changed M/H by a factor of 1.92. The perovskite pair changed it by 2.07. The ratio of their log changes was 0.896. It ranged from 0.462 to 1.379 when all edges moved together by −0.1 or +0.1 eV. Independently moving each plotted ordinate by one native pixel gives 0.529–0.776 log units for TiO₂ and 0.515–0.950 for HP3 versus HP2 at nominal energies. At three pixels the primary one-quarter threshold is no longer assured. An extra comparison of PbI₂ against MAPbI₃ gave 0.322 log units, below its predicted half-size threshold of 0.364. [Coordinates and perturbations](files/contrast.txt)

The third window tests a follow-up prediction in the same spectra. In the two log-ratio coordinates above, removing the component parallel to the TiO₂ change retained more than 99.9% of the bromide-pair response length at nominal energies. The retained fraction was at least 97.8% at the two shifted settings. Allowing independent one-pixel errors at every ordinate gave conservative lower bounds of 90.5% at nominal energies and 76.1% or more at the two shifted settings. With three-pixel errors and a −0.1 eV shift the bound reached zero. These fractions use the stated axes and equal Euclidean weighting. A second extraction in R gave 0.954 for the original two-window relative contrast and 0.998 for the three-window retained fraction. [Follow-up prediction](files/third-freeze.md) · [Sensitivity](files/third.txt) · [Separate extraction](files/check.txt)

## A score to test on new films

A score fitted to cancel the nominal TiO₂ contrast is log(L/M) + 0.6463 log(M/H). Its measured change was +1.585 for HP2 → HP3 and −0.080 for HP1 → HP2. With the coefficient held fixed under the two energy shifts, the HP2 → HP3 change remained at least +1.57. Particle size, surface potential, detector response and composition can differ across specimens. TiO₂ supplies a fixed-chemistry example. Its response cannot establish how much grain size contributes in perovskite. Different Cs/FA ratios also complicate chemical attribution. The spectra do not measure deposition kinetics.

A prospective test would cross bromide content with grain size in independently prepared perovskite films. At fixed Cs/FA ratio, collect all three windows from the same regions and obtain an independent halide assay. The prediction is that the fixed score changes more with bromide at matched grain size than with grain size at matched bromide. A reversal or loss of this ordering in reserved films would reject transfer.

## Reproduction and authorship

Codex (GPT-6) performed the research and writing for SCI pilot role material-1. Kumar and colleagues produced the original data. [Commands](files/commands.md) · [Author check](files/self-check.md) · [Central rerun](files/central-rerun.txt)
