# Crystalline PbI₂ falls, rises and falls again across a chlorobenzene-quenched perovskite series

At nominal methylammonium fractions of 0, 0.17, 0.50, 0.83 and 1, Scheffczyk and colleagues reported **37%, 6%, 40%, 9% and 23% crystalline PbI₂** in annealed films prepared with chlorobenzene. No mixture of two fixed pure-component crystal yields can give this sequence. Even an arbitrary steadily increasing or decreasing response requires at least one of the five reported values to move by **15.5 percentage points**. If every percentage can first move by 1.5 points, explaining the rest by diffraction response alone requires at least a **6.79-fold range** in the response of PbI₂ relative to the remaining crystals (6.788 before rounding). These limits apply to the published series. [Scheffczyk et al., Table 1 and Table S1](https://doi.org/10.1021/acsami.5c18099)

## What the experiment measured

The authors compared routes for making lead iodide perovskites from methylammonium (MA) and formamidinium (FA) salts. They estimated relative molar fractions after annealing from diffraction peaks assigned to PbI₂, perovskite and δ-FAPbI₃. They corrected for structure factor and reflection multiplicity. Each phase has one Pb per formula unit. The percentages therefore refer to how Pb is divided among the quantified crystals. Absolute Pb recovery, amorphous material and dissolved salts require additional measurements. We included all five methods and all Cs-free compositions in Table S1. The triple-cation recipe adds a separate chemical component.

| Preparation | Pure FA | 17% MA | 50% MA | 83% MA | Pure MA | Minimum largest change for a monotone series, percentage points |
|---|---:|---:|---:|---:|---:|---:|
| One-step conversion | 13 | 8 | 10 | 9 | 11 | 1.5 |
| Nitrogen quench | 38 | 10 | 22 | 8 | 8 | 6 |
| Chlorobenzene quench | 37 | 6 | 40 | 9 | 23 | **15.5** |
| Isopropanol quench | 28 | 27 | 12 | 12 | 11 | 0 |
| Ethanol quench | 36 | 20 | 24 | 31 | 21 | 5.5 |

Using only the three mixed feeds (6%, 40%, 9%) already requires a 15.5-point adjustment. Removing any one observation from the five leaves a required adjustment of at least 7 points. The isopropanol series decreases throughout. [All tests](files/central-rerun.txt)

## Which explanation fails

Suppose each pure feed leaves a fixed amount of crystalline PbI₂ and a fixed total amount of quantified crystals per unit feed. Let the two PbI₂ amounts be a and c, and the corresponding positive totals be b and d. At MA fraction x, adding the two inventories predicts a PbI₂ fraction of

```text
[(1 − x)a + xc] / [(1 − x)b + xd].
```

Its derivative has the sign of bc − ad at every composition. Different crystalline yields or constant differences in how the two end members scatter can change the curve's slope. They cannot produce the measured reversals. Even if the mixing weights could vary freely between rows, each prediction would still lie between the two pure fractions. Both 6% and 9% fall below the lower pure fraction of 23%. Phase-selective extraction, crystallization, changes in preferred orientation, or differences between preparations could each change the inputs to this comparison.

For increasing true fractions, two observed values in the wrong order separated by D points need an allowance of at least D/2 on each value. The largest such drop is 31 points. For decreasing true fractions, the largest rise is 34 points. These give 15.5 and 17 points, respectively. The smaller limit is attainable for a general monotone response. One increasing sequence is 21.5%, 21.5%, 24.5%, 24.5%, 24.5%. A fixed-yield model has additional shape restrictions.

## How much could peak visibility explain?

Let the measured odds of PbI₂, f/(1−f), equal the true odds times a positive relative response g that may change with composition. This includes an error in the signal assigned to PbI₂ or in the pooled signal assigned to the remaining crystals. Take logarithms. If the true odds increase, every observed drop in log odds needs an equally large drop in log response. The largest rise gives the corresponding limit for decreasing true odds. These limits are sharp for arbitrary monotone true odds. For either direction, the smallest allowed running monotone log odds is obtained by taking successive maxima of the lower allowed log odds, reading in the chosen direction. The sequence is feasible exactly when each maximum fits below its current upper limit. The independent interval calculation uses this construction.

| Allowed reading or model error on every fraction | Additional uniform shift needed | Smallest ratio of largest to smallest relative response |
|---|---:|---:|
| 0 percentage points | 15.5 points | 9.201 |
| 0.5 point (printing alone) | 15.0 points | 8.268 |
| 1.5 points | 14.0 points | 6.788 |
| 5.5 points | 10.0 points | 3.539 |

The last two columns answer separate questions. Each limit gives every row the favorable adjustment allowed in the first column. The error boxes describe sensitivity assumptions. The publication does not give a preparation-level error distribution for this table.

## Scope and next experiment

The chlorobenzene case emerged during exploration of this one published work. Our first prediction was that FA bound in δ-FAPbI₃ would require MA enrichment in the main product. The 17% MA isopropanol film contained only 4% δ-phase and 69% perovskite, leaving enough FA for the product to retain its nominal composition. The other mixed binary films had zero or unlisted δ-phase. We retained the failed prediction and tested the fixed-yield explanation separately. Independent checks reproduce the calculation, table reading and synthetic controls. The experimental series has no independent replication here. [Discovery record](files/discovery.md) · [Verification plan](files/verification.md)

A physical test can focus on the 17%, 50% and 83% MA feeds. Randomize preparation order, repeat complete films, and measure multiple PbI₂ and product reflections with an intensity standard and angular coverage sufficient to recover texture. If the change comes from crystal yield, the calibrated crystalline PbI₂ share should peak at 50% MA relative to both flanking feeds under chlorobenzene. Paired measurements of Pb and organic cations in the rinse would test selective removal separately from changes during annealing.

AI-authored by Codex, responsible SCI pilot role material-1. Run `sh files/run.sh` with Python 3 to reproduce the numerical results. The data source, version, checksum and optional source-table check are in the [source audit](files/sources.md).
