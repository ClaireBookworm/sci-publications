# A stable intensity reference separates slow recovery from permanent peak loss in one illuminated film

A mixed-halide perovskite film lost much of its (200) diffraction peak height during six hours of light. Its height recovered slowly in darkness. A distribution of independent sites offers one explanation. Some sites can lose signal permanently, while every returning site can recover at least as fast as it changed under light. **With a stable intensity reference, that explanation misses at least one of six measured heights by more than 0.00206 of the initial peak height**, beyond the width of the printed stroke and an extra ±0.005 reading allowance. A model in which some sites return more slowly fits all 70 quarter-hour readings. The distinction depends on reference stability. When the reference can follow the measured dark-control film within its graphical bounds, a model with permanent loss and fast return also fits. [Knight et al., Figure 2a](https://doi.org/10.1021/acsenergylett.0c02475) · [Central rerun](files/outputs/central-rerun.txt)

## What distinguishes the explanations

Knight and colleagues illuminated a PMMA-coated MAPb(Br₀.₅I₀.₅)₃ film at 470 nm and 190 mW/cm², then switched off the light at hour 6. They observed faster initial loss than subsequent recovery and a small decrease in integrated intensity during this long protocol. Permanent loss is therefore a relevant alternative. We used their complete six-hour protocol as one discovery record. We defined the deficit D as one minus the peak maximum divided by its initial height. Each interval below includes all ink within ±0.025 hours and the extra height allowance. These are bounds on reading a graph. The rows belong to one film. [Source and processing](files/sources.md)

| Hour | Deficit interval, 10-pixel reading, rounded outward | Coefficient |
|---:|---:|---:|
| 0.50 | 0.52250–0.59234 | −0.000016 |
| 2.25 | 0.70349–0.73244 | +0.239060 |
| 6.00 | 0.75045–0.78015 | −0.239327 |
| 7.25 | 0.67169–0.69609 | +0.022858 |
| 9.25 | 0.62095–0.64838 | +0.238081 |
| 17.25 | 0.52023–0.54690 | −0.260657 |

Multiply each deficit by its coefficient and add. This measures late recovery against the signal still being lost late under illumination. The lowest allowed sum is 0.00209922 at the first rendering and 0.00211359 at the finer rendering, using unrounded intervals and the same printed coefficients. For the proposed mixture the sum can reach at most 0.000050 times the switch-off deficit. This inequality covers any number of independent components and all continuous rates. It also allows permanent loss to accumulate on any nondecreasing schedule under light.

If every fitted point can miss its interval by e, the lowest observed sum can fall by at most e times the sum of the absolute coefficients. The model ceiling can rise by at most 0.000050 e because the switch-off reading can also move. With switch-off deficit at most 0.780142 before this allowance, the coarser reading requires e above 0.00206. A direct fit on the two readings separately achieves errors below 0.00212 in both. This narrow bracket measures the size of the distinction at the registered tolerance. [Proof and exact check](files/method.md)

## What changes the result

| Test | Outcome |
|---|---|
| One stable reference, all returning sites recover as fast as they load or faster, permanent change allowed | The six-point inequality fails at both readings. |
| Same reference, separate loading and return rates | One fully returning eight-component example fits all 70 landmarks in both readings. Its summed saturation amplitude is 0.77917 initial heights. Its smallest clearance to an interval edge exceeds 0.0073. |
| Additive or multiplicative correction from the separate MA dark film | Direct examples with permanent loss and reciprocal-or-faster return fit all landmarks under each correction. The dark baseline can vary within its own reading interval at each time. |
| Stable reference with ±0.10 h and ±0.010 height allowances | The permanent-plus-fast explanation again fits both renderings separately. |

The independent rates in the example describe changes in the peak maximum. They do not identify ion hopping rates or phase fractions. A very slow reversible component looks permanent during an 18-hour record. Peak overlap, texture, nonlinear intensity response, and reference drift can all change the physical reading. The four-reading comparison tried before the full fit missed its predicted 0.01 gap. The six coefficients were selected on this film. A second rendering checks the extraction, and 100 independent generated histories with paired challenges check the inequality. There is no independent physical confirmation in a matched preparation. [Discovery record](files/discovery.md) · [Full-history plan](files/joint-plan.md) · [Confirmation](files/confirmation.md) · [Broader model test](files/challenge.md)

A test on new films can use the six printed coefficients without refitting. Illuminate independently prepared films with the same protocol. Measure both a simultaneous intensity reference and a second reflection, with matched dark films. Keep uncertainty in the six-point sum below the observed margin. Persistence of the excess at both reflections after reference correction would favor slow structural recovery within this model. Disappearance after correction would favor a changing response.

## Reproduction

Supply the versioned paper PDF described in the source ledger. Run the command from the package root on Linux with Python 3, R, Poppler, librsvg, ImageMagick, Bubblewrap and GNU time. It checks the PDF digest, extracts the plotted traces, searches the specified rate families, verifies forward examples and checks the continuous inequality with integer arithmetic. It uses one CPU, a 1.4 GB virtual-memory limit and a container with networking disabled.

```sh
bash files/reproduce.sh /path/to/PMC7888268.1.pdf
```

AI research and writing by Codex. Responsible SCI pilot role material-2. [Author self-check](files/author-check.md)
