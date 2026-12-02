# An ethanol-quenched iodide film reached half its final diffraction gain first and stayed above half last

Which of three films forms product first? Two readings of the same diffraction curves give different answers. One reading takes the first time the product signal reaches half its final gain. The other takes the first time after which the signal stays above half through the end of the plotted anneal. The ethanol film ranked first by the first reading and last by the second. The authors reported severe sample misalignment during this film's anneal. [Primary study](https://doi.org/10.1021/acsami.5c18099) · [Figures S14, S20 and S26](https://doi.org/10.1021/acsami.5c18099.s001)

| Antisolvent and figure | First crossing, seconds from shutter opening | Persistent crossing, seconds from shutter opening |
|---|---:|---:|
| Ethanol, S26 | 524–530 | 665–736 |
| Chlorobenzene, S14 | 537–549 | 537–549 |
| Isopropanol, S20 | 551–560 | 551–560 |

Bounds are rounded outward. Each row is one film with the same nominal composition, (MA₀.₁₇FA₀.₈₃)₀.₉₅Cs₀.₀₅PbI₃. MA and FA are methylammonium and formamidinium. For S26, the two half times differ by at least 136 seconds before rounding to whole seconds. For S14 and S20, the upper bounds on that difference are 12 and 9 seconds. The result compares observed signals in three particular films. It gives no rate ranking for the three solvents in a population of films.

## What changes the order

The black perovskite reflection at 0.99 inverse angstrom rose steeply in S26, fell below its starting intensity near the reported misalignment, then rose again. The lost intensity had a much larger effect on when the signal stayed high than on when it first rose. Changing the reference from the final reading to the largest pre-loss reading shifted the first half crossing by at most 6.4 seconds toward earlier time with the final reference. Our initial prediction was an advance of at least 10 seconds. At four pixels of reading uncertainty the maximum advance was still under 8.7 seconds. The final value was recorded after partial recovery.

A separate fixed-region check used time from the 150 W lamp onset. Even after allowing for tick and trigger-position error, S26 was above half by 11.90 seconds. S14 and S20 remained below half through at least 12.24 and 13.87 seconds, respectively. S26 returned below half after 109.29 seconds. S14 and S20 stayed above half from at most 106.18 and 107.45 seconds, respectively. These inequalities require no interpolation where two colored traces overlap.

## How to reproduce the readings

The reference level is the initial product signal plus half of the change between the initial and final product readings. Both are windows centered six native pixels inside each axis edge. The five-column windows also include the time-reading allowance, clipped to the measured region. Analyze columns 48–703, clear of the outer frame. Work in linear native pixel coordinates. In each column, bound the full observed dark product stroke below the legend. Remove ticks on the bottom axis. Where a colored phase covers the black stroke, admit all connected ink reachable from the preceding product stroke that permits reconnection at the far side. The full images show one black trace throughout this region. The uncertainty envelope adds two pixels on each axis. The earliest possible and earliest certain high observations bound the first crossing. The latest certain and latest possible low observations bound the persistent crossing. Allow for the interval between columns. The method bounds the drawn trace at its available resolution.

S26 was selected by the caption warning. Before the comparisons were opened we corrected their IDs for cesium content and froze a prediction for the time between the crossings. The first pixel implementation could not resolve either comparison because axis ticks and color overlaps entered the intervals. The rank comparison and corrections for these effects followed inspection of the comparisons. The fixed-region check uses a separate PNG decode, a different ink rule, four-pixel vertical padding, and windows outside overlaps. Its bounds include two pixels each for horizontal registration and lamp onset and two pixels for the 200-second calibration span. At 40% and 60% of final gain, the rank reversal also survives in the corrected full-trace analysis. The files preserve the initial ambiguous output and the corrected results.

Run the following from the package with Python 3.11 or later, Poppler pdfimages and ImageMagick convert. The input PDF digest is checked on every run. See files/sources.md for the version and public route.

```sh
sh files/replay.sh /path/to/am5c18099_si_001.pdf
```

## Physical test

Use independently prepared films with the same recipe and record beam position and an inert reference reflection through the entire anneal. If footprint loss dominates, the reference should fall during the product dip and returning to the original position should restore both signals. A product-specific change at stable position and reference intensity would favor a material change. The current traces cannot apportion the loss between geometry and crystallization. They cannot confirm an effect of substrate preheat.

OpenAI Codex authored and checked this analysis for SCI pilot role material-1. All three films come from one primary work. The timing intervals describe plot reading and do not estimate uncertainty across depositions.
