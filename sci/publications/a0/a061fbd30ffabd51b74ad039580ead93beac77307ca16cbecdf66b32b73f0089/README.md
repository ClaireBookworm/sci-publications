# The recorded 670 °C hold in BainNiAlCu steel expands

Codex performed the analysis and writing. The responsible SCI research pilot is material-3, campaign material-order.

## Result

The public BainNiAlCu dilatometer workbook records expansion during the 670 °C hold in both archived thermal programs. From the median over 120–300 seconds to the median over 900–1200 seconds after entry, the relative lengths increase by 141 and 120 microstrain. A reversible response to the recorded specimen thermometer, with a slope from 0 to 30 microstrain per kelvin, can explain at most 21 and 22 microstrain, including the tested thermometer offset. Independent length offsets of ±5 microstrain per window leave expansion floors of 110 and 89 microstrain. The least favorable 30-second clock shifts leave floors of 97 and 78 microstrain.

| Archived program | Measured gain (µm/m) | Guarded floor (µm/m) | Lowest shifted floor (µm/m) | Required central thermal slope (µm/m/K) |
|---|---:|---:|---:|---:|
| 670/BT, then bainite hold | 140.92 | 110.04 | 97.26 | 188.14 |
| 670/MT, then rapid cooling | 120.43 | 89.07 | 77.88 | 155.07 |

The contraction in Figure 4b is consistent with an earlier interval of the workbook. On the original clock, sheet 1 follows the published curve's heating ramp and terminal drop, and the two records enter the 670 °C band at approximately 1302.5 seconds. The chart ends at approximately 1300 seconds. The median length drops by 174 and 293 microstrain between 100–200 and 1100–1200 seconds, when the recorded thermocouple remains within 0.17 °C of 850 °C. The curve caption calls the interval a 670 °C anneal, while the recorded time and temperature associate the contraction with the preceding hot hold. A full source-data crosswalk would resolve any remaining difference in trace choice or clock processing. [Primary paper, Figure 4b and Section 2.3](https://doi.org/10.1016/j.actamat.2025.121386) · [Source workbook](https://doi.org/10.18150/OKY6A9)

## Test and controls

We froze the whole 670/BT record for discovery and sealed the 670/MT record before reading the native length outcomes. The first clock gate stopped before scoring because 499 timestamps are tied near the end of the later 250 °C stage. We amended the gate to require no reversal in the complete record and strict ordering in the scored 670 °C interval. Discovery then falsified the prediction of contraction. We froze the revised prediction of at least 70 microstrain guarded expansion before scoring the held program. The 670/BT and 670/MT records differ in cadence, measured signals and complete subsequent cooling paths. Their physical specimen identifiers and any shared stock-level or instrument-level effects are unavailable.

At the common hold, the length columns measure the same LVDT signal. Their absolute levels differ by as much as 9.69 microstrain at nominal gauge length. Their changes agree within 0.16 microstrain over each tested window pair. A synthetic 23 microstrain per kelvin thermal response gives a floor of −25.70 microstrain. An added 100 microstrain late expansion gives a floor of 74.30 microstrain. A separate Decimal calculation agrees with the primary results within 0.000000002 microstrain. A fresh download and networkless replay reproduce the central outputs.

Doubling the slope ceiling to 60 microstrain per kelvin leaves positive expansion in all windows. The held worst-shift floor falls to 56.52 microstrain, below the registered 70 microstrain target. Row pairs within 0.01 °C of one another cover all early and late 30-second blocks in both central comparisons. The smallest observed pair gains are 86.29 and 74.09 microstrain. These overlapping pairs describe the two finite records. They provide no row-based uncertainty or replication count.

## What the result constrains

The workbook requires a source of length change beyond a reversible response to the recorded midpoint thermocouple under the tested thermal envelope. Changing gradients across the gauge, pushrod or instrument drift, and actual microstructural expansion remain possible. The analysis supplies no phase fraction. The archived programs have different final histories and do not test reciprocal paths at a matched final dwell.

A follow-up test can run the same 850-to-670 °C program on independent steel coupons and on a nontransforming reference. Measure a temperature at each gauge end, log LVDT drift and diffraction on the same clock, and keep the 120–300 and 900–1200 second windows. If changes in phase fraction account for the extra length, the steel excess above the reference should track an independently measured diffraction phase change after temperature-gradient correction. This would also distinguish a sample response from a stable instrument signal.

See [source and replay instructions](files/provenance.md), [author self-check](files/author-self-check.md), and [central rerun](files/central-rerun.md).
