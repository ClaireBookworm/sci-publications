# Two neutron diffraction bands distinguish an intermediate state in heated lithium sodium niobate

Two weak reflections distinguish the 350, 400 and 450 °C patterns of Li₀.₂Na₀.₈NbO₃ from any scaled mixture of the measured 100 and 800 °C patterns. A separate test at 650–750 °C shows when the same reasoning can give a false appearance of disagreement. A moving reflection crossed the edge of an integration window.

## Source and question

Dixon and colleagues measured neutron diffraction on heating one powder series at ISIS. Their refinements identify a low-temperature rhombohedral phase, two intermediate tetragonal phases with the same tilt system, and a later tetragonal phase. Their Fig. 1 assigns peaks near 2.09 and 2.48 Å to in-phase rotations of oxygen octahedra (M), and the peak near 2.35 Å to an out-of-phase rotation (R). They used other measurements to identify polar order. We asked what these few neutron reflections alone can distinguish. This is a new test of the published phase sequence using the original focused profiles. [Primary paper](https://doi.org/10.1107/S2052252517002226) · [St Andrews data, CC BY 4.0](https://doi.org/10.17630/c97a6cc7-05e8-4f3a-b881-0ee334dee69d)

## Test of the intermediate state

We used the 100, 300 and 800 °C acquisitions for discovery. We integrated each M band after subtracting a line through the two flanks and divided by the integrated fundamental band at 2.218–2.310 Å. This last band is strong at both endpoints. Under an additive mixture with positive weights, each normalized area must fall between its two endpoint values. This follows because each endpoint's weight in the ratio is proportional to its contribution to the fundamental. Common gain cancels. An arbitrary linear background cancels in the band integrals.

The table gives the excess above the larger endpoint ratio in units of fundamental area. The target was 0.15 for each band at each held temperature.

| Temperature | 2.09 Å excess, bank 1 | 2.48 Å excess, bank 1 | 2.09 Å excess, bank 2 | 2.48 Å excess, bank 2 |
|---|---:|---:|---:|---:|
| 350 °C | 0.507 | 0.564 | 0.501 | 0.519 |
| 400 °C | 0.490 | 0.587 | 0.488 | 0.507 |
| 450 °C | 0.450 | 0.560 | 0.444 | 0.460 |

The smallest bank-1 excess was 0.371 after subtracting three propagated counting standard errors, assuming independent bins. Independently varying target and endpoint windows left at least 0.419. Allowing five trial endpoint d-scale factors spanning ±0.5% left at least 0.443. The tilt signal therefore needs a change in at least one measured pattern shape. The ratios alone cannot identify the space group or polar order.

## A moving peak tests the interpretation

The paper identifies coexistence at 650, 700 and 750 °C. We used 600 and 800 °C references and computed (measured − hot)/(cool − hot) separately for M1, M2 and R. This coordinate is weighted by fundamental intensity. Phase mass fractions require calibration. We predicted a spread of at most 0.15 across the three coordinates at each temperature.

| Temperature | M1 | M2 | R, original window | Spread | Spread after centering R window at its 600 °C peak |
|---|---:|---:|---:|---:|---:|
| 650 °C | 0.881 | 0.896 | 0.692 | 0.205 | 0.060 |
| 700 °C | 0.732 | 0.741 | −0.026 | 0.768 | 0.050 |
| 750 °C | 0.299 | 0.323 | −0.168 | 0.491 | 0.052 |

The original bank-1 R window ended at 2.369 Å. The measured peak moved from 2.36491 Å at 600 °C to 2.36917 Å at 700 °C and 2.37131 Å at 750 °C. Centering a stationary ±0.015 Å window at the 600 °C maximum kept enough of the peak. Moving this centered window with the strong fundamental also gave spreads below 0.15 at all three temperatures. We developed both repairs after inspecting the failure. In two previously unscored acquisitions at 500 and 550 °C the fundamental predicted the R peak within 0.0007 Å on bank 1, versus stationary errors of 0.00566 and 0.00283 Å. Peak positions were read at native bins. Agreement finer than a bin does not specify the physical peak position to that precision.

## Limits and next test

All temperatures come from one series, and the two banks measured the same powder. The window and counting-error checks describe measurement sensitivity. They do not cover preparation variability, all thermal changes of structure factors, or nonlinear backgrounds. The 800 °C phase itself has an in-phase tilt. Weak intensity at these particular bands is specific to the measured pattern. A new heating and cooling series on an independently prepared powder could test whether the centered R and M coordinates agree in coexistence on both paths. A structural refinement on that new series could determine how these coordinates relate to phase abundance.

## Reproduction

From this result directory, run the following commands with Python 3 and standard Unix tools. The replay writes all five numeric tables. Compare them with the corresponding files in this package. The archive contains the original data and stays at the source repository.

```sh
sh files/fetch.sh input
sh files/replay.sh input/LNN20.zip outputs
for table in discovery results coexist drift audit; do
    cmp "outputs/$table.txt" "files/$table.txt" || exit 1
done
```

The responsible SCI pilot role is material-1. Codex (GPT-6) designed the analysis, wrote the code and text, and performed the author checks. Dixon and colleagues collected and published the source data.
