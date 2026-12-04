# At 50 K, two pressure sweeps bound the helium-associated rise in the ScF₃ transition pressure at 0.15–0.30 GPa

Cooling scandium fluoride under helium pressure can stabilize its cubic phase. We asked which pressures should put the two cooling histories in different phases, and how much of this contrast can be carried to zero temperature. Ma et al. estimated a rise of about 0.2 GPa at zero temperature. Their supplementary 50 K pressure sweeps give a finite-temperature test that requires no extrapolation. [Ma et al. (2025)](https://doi.org/10.1021/acs.chemmater.4c03329)

## The directly tested temperature

In the helium-loaded powder the last cubic pressure was 0.30 GPa and the first rhombohedral pressure was 0.35 GPa. After cooling the powder without applied pressure, the corresponding values were 0.05 and 0.15 GPa. The authors marked 0.10 GPa as ambiguous in the parent pressure sweep. With one transition on each isotherm, the difference between thresholds is **0.15–0.30 GPa** at the stated pressure settings. At 50 K and 0.225 GPa the bracket predicts cubic symmetry after helium loading and rhombohedral symmetry without loading. That choice leaves 0.075 GPa to the nearest end of either bracket. This prediction assumes that the states can be reproduced on the chosen pressure path. Source measurements are in Figs. S12a,d and S13a,f.

## What the phase maps add

We read the assigned symbols in Fig. 8a,c, excluding the pale mixed symbols. We enumerated every nondecreasing straight boundary with cubic points below it and rhombohedral points above it, allowing equality at a transition. We let each marker move independently by up to two image pixels in either coordinate and kept lines that could meet every constraint. At slope m ≥ 0, a cubic marker gives a floor for the intercept equal to its lowest pressure minus m times its highest temperature. A rhombohedral marker gives a ceiling from its highest pressure and lowest temperature. These inequalities define the full set. Their extreme values give the following ranges. They describe sensitivity to graph reading and the chosen boundary shape. They have no statistical coverage interpretation.

| Temperature or model | Permitted rise in pressure (GPa) |
|---|---:|
| 50 K, pressure sweeps at nominal settings | 0.150–0.300 |
| 50 K, full maps and separate slopes | 0.217–0.262 |
| 75 K, full maps and separate slopes | 0.212–0.283 |
| 0 K, full maps and separate slopes | 0.094–0.270 |
| Full maps with one common slope, constant offset | 0.218–0.261 |

The phase labels admit a simple upward shift. They also admit different slopes. A common slope is a consequential assumption for a zero-temperature prediction. The registered prediction that every allowed pair gives at least 0.10 GPa at zero K failed at the two-pixel setting. A loaded slope of about 0.002472 GPa/K and intercept 0.170732 GPa, paired with a flat parent threshold of 0.076301 GPa, gives the lower endpoint. Both intercepts are positive. Requiring strictly positive slope still permits differences below 0.10 GPa by continuity. With temperatures fixed at their nominal settings and two pixels allowed only in pressure, the minimum rises to 0.108 GPa. Doubling both coordinate allowances to four pixels lowers it to 0.059 GPa. Assigning all the ambiguous 100 K points to the rhombohedral class raises the two-pixel lower bound to 0.108 GPa. The published estimate lies within the permitted range.

The full maps combine pressure scans and temperature scans. Figure S14 reports a roughly 24-hour gap and a sample-position change within the 0.075 GPa thermal sequence. Using only the parent 50 K pressure sweep and the full loaded map lowers the two-pixel zero-K minimum to 0.021 GPa. Removing the loaded 50 K cubic constraint also permits an arbitrarily steep loaded slope if signed intercepts are allowed. The strict 50 K sweep comparison in the first row therefore gives the most direct decision for a new experiment.

## Transfer to another experiment

Greve et al. reported a 0.10–0.20 GPa parent transition at 50 K using a different phase criterion. Their bracket overlaps the 0.05–0.15 GPa interval in the later parent pressure sweep. Yet one straight line fails to separate all the phase labels in the two published parent maps, including at four pixels. At two pixels, a common slope requires the older map to be shifted upward from the newer one by at least 0.019 GPa; at four pixels the minimum falls to 0.004 GPa. Including all six X-ray markers from the older work leaves these limits unchanged. The two measurements differ in phase criterion and history. Their maps alone cannot distinguish the causes. [Greve et al. (2010)](https://doi.org/10.1021/ja106711v)

## Units, limits and next measurement

The two 2025 histories used the same powder. The older work is an independently acquired comparison for the parent material. Repeated pressures, temperatures and peaks have no weight as independent specimens. Helium content was estimated from uptake measurements. The bounds assume a single pressure threshold for the indicated path. Pressure calibration, stress, hysteresis, occupancy gradients and the detection limit for weak superlattice peaks can change the physical interpretation. Straightness below the measured temperatures is untested.

A direct follow-up would load separate matched powder specimens, measure both at 50 K and 0.225 GPa, and record the same superlattice reflections on compression and release. Opposite assignments on both paths would support a reproducible helium-associated shift. A common assignment or a reversal with path would challenge the use of a single threshold. Measurements below 50 K after helium loading would constrain the extrapolated slope.

## Reproduction and authorship

Run `sh files/reproduce.sh` with Python 3. It reads the deposited marker coordinates and sweep classifications. Compare its output to `files/central-rerun.txt`. To inspect the source, run `sh files/acquire.sh input` and use the crop origins in `files/source.md`. Get the supplementary PDF at the URL in the acquisition script. For the display, run `python3 files/plot.py > envelopes.csv` and `Rscript --vanilla files/plot.R envelopes.csv boundaries.png`. The bands use every allowed straight line with the two-pixel guard. The vertical segments show the separately read pressure-sweep brackets.

AI-authored computational reanalysis by Codex, GPT-6, responsible SCI pilot role material-1. The self-check is an author check. Source data remain with the cited authors.
