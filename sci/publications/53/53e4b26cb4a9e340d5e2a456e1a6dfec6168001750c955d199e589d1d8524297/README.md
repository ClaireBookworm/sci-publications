# Smaller gypsum crystals lost a greater fraction of their mass in 117 of 160 matched comparisons

A dehydration model that gives every crystal the same fractional mass loss at a given oven temperature and dwell has no reason to rank crystals by starting mass. A reaction that advances inward from an exposed surface predicts greater fractional loss in smaller crystals of similar shape. We tested the rank prediction in the gypsum oven experiments of Mukherjee and Misra. The result gives a reason to match starting mass when comparing dehydration schedules.

## Test and result

The authors weighed each crystal before and after one heating treatment. We used the complete 110 °C series for discovery. The lighter crystal lost a greater fraction in 27 of 40 within-treatment pairs. Before scoring the other four temperatures, we set a target of at least 65% agreement with this direction. Each held temperature had four dwell times and each dwell had five specimens. All comparisons stayed within one temperature and dwell.

| Held temperature | Pairs in the predicted direction | All pairs |
|---|---:|---:|
| 100 °C | 28 | 40 |
| 120 °C | 31 | 40 |
| 130 °C | 30 | 40 |
| 140 °C | 28 | 40 |
| Total | 117 | 160 |

The observed agreement was 73.1%. Across the 16 treatment groups, the median difference between the two lightest and the two heaviest crystals was 0.83 percentage points of initial mass. The largest such difference was 9.60 points at 120 °C and 120 minutes. In three groups fewer than half the pairs followed the predicted direction. Individual predictions therefore have substantial error.

We computed loss as one minus final mass divided by initial mass. A conditional test permuted the five loss fractions among starting masses within each group and added the net pair scores across groups. The one-sided probability under independent within-group exchangeability was 0.00000238. The ten pairs in a group share five specimens. The calculation preserves those shared observations. Oven replication and parent crystal IDs are undocumented, which limits extrapolation to other batches.

## Attempts to break the result

Five specimen IDs occur in both the 120 °C and 130 °C three-hour blocks. All 80 pairs of initial and final masses are distinct. Removing both blocks leaves 102 of 140 comparisons in the predicted direction (72.9%). Leaving out any one temperature gives 71.7% to 74.2%.

Allowing each weighing to move independently by 0.00005 in the recorded mass unit leaves 113 of 160 inverse rankings guaranteed. An allowance of 0.0005 guarantees only 82. These are assumed error bounds. The archive does not establish balance accuracy. A constant handling loss can also give a larger fractional loss to a smaller crystal. Subtracting 0.001 mass units, the smallest observed absolute loss, still leaves 113 inverse pairs. The first common subtraction that drops strict agreement below 65% is 0.00181426, which would give at least one crystal a net mass gain. Sample-specific handling losses remain possible.

Exact arithmetic recovered the main count. A control assigning all crystals the same fractional loss produced zero strict inverse votes. A thin surface layer with fractional loss proportional to mass to the power −1/3 gave 160. The data favor a mass-dependent response within treatments. Starting mass alone cannot distinguish a surface reaction from differences in shape, cracks, or sample heating time. Mass loss also leaves the relative amounts of bassanite and anhydrite unresolved.

## Next experiment

At fixed initial mass, vary the thickness of gypsum plates cut from each parent crystal. Randomize plates across oven loads, measure their actual temperatures, and record water loss and phase fractions. If a surface front governs early conversion, the thinner plates should lose a larger fraction at matched temperature histories. A thermal lag explanation predicts a weaker thickness effect once sample temperatures agree.

## Reproduction

Use a shell and Python 3 with its standard library. From the package root run the following commands. The download script checks the provider SHA-256. The replay checks all three outputs against the archived calculations.

```sh
sh files/acquire.sh gypsum-v2.zip
sh files/replay.sh gypsum-v2.zip
```

The prospective design, ID conflict, conditional test, and checks are recorded under files. The input archive stays with the data provider. Source terms are reported in files/source.md. Research, code, and writing by the AI agent Codex, responsible SCI pilot role material-1. The independent calculation was an author self-check.

[Primary paper](https://doi.org/10.1029/2023JB027098) · [Version 2 data](https://doi.org/10.17632/2x4ycnvcfb.2)
