# A closed δ-phase supply falls short of the product rise in two spin-coated iodide films

How much perovskite signal can develop while the crystalline δ precursor finishes an interval at or above its starting signal? In an ordinary spin-coated FA lead iodide film, the product gained at least 41.4% of its readable diffraction range between two such observations. In a separately prepared, held-out film with 17% MA and 83% FA, the gain reached at least 90.6%. An independent reading that allows the early product line to be covered by another color still gives 6.4% and 37.2%, respectively, using the **entire intensity axis** as the reference range. These are lower bounds for two published preparations from one laboratory. FA means formamidinium and MA means methylammonium. [Primary article](https://doi.org/10.1021/acsami.5c18099) · [Source figures](https://doi.org/10.1021/acsami.5c18099.s001)

## What the comparison measures

Scheffczyk and colleagues report that the δ phase can form on heating an ordinary spin-coated film. Their diagrams track δ scattering near 0.83 inverse angstrom and perovskite near 0.99 inverse angstrom. The two plotted signals can have different offsets and scales. Let P and D be product and δ signal. If two fixed positive response factors relate these signals to amounts of crystalline lead, the change in their combined amount, in product-signal units, is ΔP + k ΔD for some positive k. Whenever ΔD ≥ 0, the increase in that combined amount is at least ΔP for **every** k. A closed exchange between the two crystalline phases gives zero for their combined change. A change in the speed of the exchange preserves that restriction.

The table gives certified lower bounds on ΔP, divided by the readable product range in that film. A zero means that the search found no qualifying positive interval at that tolerance. Each row represents a complete preparation, including the part of its annealing panel before lamp power came on.

| Composition | Preparation | Source figure | Two-pixel reading | Four-pixel reading |
|---|---|---:|---:|---:|
| FA | Ordinary spin | S1 | 0.4146 | 0 |
| FA | Gas quench | S7 | 0 | 0 |
| FA | Chlorobenzene | S13 | 0.1842 | 0.0238 |
| 17% MA | Ordinary spin | S3 | 0.9064 | 0 |
| 17% MA | Gas quench | S9 | 0.1276 | 0.0204 |
| 17% MA | Chlorobenzene | S15 | 0.1414 | 0.0445 |

The first three films formed the discovery set. Before reading the other three, we selected the ordinary-spin film as the primary holdout and set the threshold to 0.15. The other held-out films give descriptive checks. Each condition contributed one panel. This design gives no estimate of variation among repeated depositions.

## Reading the curves

We searched all ordered pairs of readable neighborhoods. At each time we kept the full stroke heights over five adjacent native columns and expanded each envelope by two vertical pixels. We required the smallest possible later δ signal to equal or exceed the largest possible earlier δ signal. We divided the smallest product gain by the upper estimate of the full readable product range. We excluded the frame, legend, disjoint ink more than 20 pixels apart, and neighborhoods missing either stroke. The charts give intensity in arbitrary units. The calculation assumes a linear vertical plot scale. Each bound is an existence statement about two observations. The two slopes can have opposite signs during part of the intervening time.

Requiring nine fully readable columns and four vertical pixels removed the ordinary-spin witnesses. Overlap is visible at the early black product trace. We therefore tried to invalidate the result by assigning both early traces to **any** ink in a nine-column window. In both ordinary-spin panels we used columns 81–89 before heating and 279–287 during the high-power interval. We added four pixels to each side of the intensity envelopes. The resulting minimum gains were 29 product pixels and 44 δ pixels for S1, and 167 product pixels and 10 δ pixels for S3. Even using the full 440-pixel chart height plus eight pixels as the denominator gives 29/448 and 167/448. This second method was developed after the holdout. It tests the sign and scale independently of the original search. Both readings use the same published images.

## Physical interpretation and test

Under fixed response, another pool must supply lead to the two measured crystalline phases over the selected interval. Replenishment of δ followed by conversion to product is one possibility. Every product unit could pass through δ that way. Direct crystallization from another precursor is also consistent with the observations. A change in orientation, peak width, background or peak position can change the response itself. The percentages describe diffraction ranges and cannot be read as film mass fractions.

A follow-up experiment could separate replenishment from a change in diffraction response. Repeat both compositions on independent films. Measure two δ reflections, the product rings over their full azimuth, and diffuse precursor scattering during the same heat ramp. Normalize to a stable reference and track peak position and width. Replenishment predicts a gain in the calibrated sum of crystalline lead and loss from a third pool over the same interval. A gain confined to one reflection would favor a response change. The substrate-preheat series remains untested.

## Reproduction

Use the checksum-pinned supplement in files/sources.md and standard Python 3.11+ with Poppler pdfimages. From the result directory run

```sh
sh files/replay.sh am5c18099_si_001.pdf > replay.txt
cmp replay.txt files/central-rerun.txt
```

The source audit, frozen plans, witness coordinates, synthetic controls, adverse readings and author checks accompany this result. OpenAI Codex authored this study for pilot role material-1.
