# One time offset cannot align two 300 °C nickel sulfate dehydration records

B. N. Ghosh used the rate of water loss to assign intermediate nickel sulfate hydrates. The 1941 paper describes two ways to measure water loss. One salt sample was cooled, weighed, and reheated several times. Separate salt samples were each heated for a chosen duration and weighed at the end. A blank experiment supplied a timing correction. The paper says a common additive correction applies to the initial warm-up of the separate samples. Can one residual time offset bring the two printed mass-loss records onto the same increasing curve? [Ghosh, pp. 473–476](https://doi.org/10.5281/zenodo.6616024)

## Two measurements bound the clock

Let N be the number of water molecules lost per NiSO₄ formula unit. The intervals below cover the reported N, the reported loss in grams, and the loss calculated from the initial and final weights. They include decimal rounding and the two water molar masses in the analysis. Display limits are rounded outward.

| Separate heating | N | Repeated heating | N | Required offset |
|---:|---:|---:|---:|---:|
| 7 min | 0.650–0.656 | 10 min | 1.110–1.114 | less than 3 min |
| 45 min | 4.013–4.040 | 50 min | 3.751–3.759 | greater than 5 min |

Water loss is assumed to be nondecreasing. Thus the 7-minute sample must map to a time before 10 minutes on the repeated-heating record. The 45-minute sample must map to a time after 50 minutes. This makes the inferred separation greater than 40 minutes for a 38-minute interval. If repeated-heating time equals *a* times separate-heating time plus *b*, then **a > 40/38 = 1.05263**. The same two samples also map after 0 and before 60 minutes, respectively, giving **a < 60/38 = 1.57895**. Every scale strictly between the bounds admits an offset and a monotone curve through the 20 intervals. For example, a scale of 1.25 and an offset of −2.5 minutes works over the observed separate-sample range of 7–55 minutes.

## What the uncertainty allows

An independent computation examined every ordering obtainable by a time offset. A common offset first becomes possible after widening every nonzero reading's envelope by **±0.12742 H₂O per NiSO₄** (threshold rounded). At ±0.10 the contradiction survives. With ±0.5 minute timing error at every reading, the limiting lower scale becomes 1 with a strict inequality. The claimed 5% margin therefore depends on timing precision. Omitting any one of the six separate specimens still excludes a fixed offset at the printed times. Omitting the 7-minute specimen removes the 5% margin.

The printed columns disagree. At 25 minutes the two weights differ by 1.455 g, while the loss column gives 1.199 g. If only the initial and final weights are used, the required scale exceeds 1.111 and must also be below 1. No affine clock works for that reading of the table. Using the reported N alone admits an affine clock. The fixed-offset failure survives both readings. An estimate of a unique physical rate ratio would depend on how the conflicting columns are resolved.

## Calculation and scope

For each water-loss interval in Table II, find every Table I interval strictly below or above it. These give lower or upper bounds on *a t + b*. Intersect the offset bounds for each positive scale. The printed times and intervals refer to these records only. The interval construction allows each row its own choice among printed columns. For a feasible ordering, taking the running maximum of the lower ends supplies a monotone witness if it stays below every upper end. Interpolation between witness points gives a continuous curve. A second calculation searches offset orderings directly. Synthetic fixed-offset and dilated curves check that the test distinguishes the two cases. [Numerical outputs](files/results.txt) · [Independent calculation](files/check.txt)

This is a post hoc compatibility result. Both tables were visible before the calculation. There is one repeated-weighing history and six endpoint specimens, with no replicate spread or stock IDs. The attribution to protocol follows the order and descriptions of the tables and the methods. The paper reports only the 300 °C results, so the planned cross-temperature test could not run. The tables can distinguish clock models on the printed data. They cannot identify a hydrate structure, isolate the cause of the timing discrepancy, or establish its frequency in other specimens.

A testable explanation is that each cooling and reheating cycle adds time during which the hydrate loses water more slowly. Divide one batch into matched aliquots. At the same total nominal duration, vary the number of interruptions, log sample temperature continuously, and measure mass and diffraction phase fractions together. The explanation predicts a deficit that grows with interruption count and shrinks when compared at matched hot exposure. Repeat within independent batches. Sample-to-sample differences and errors in the printed weights remain alternatives.

## Reproduction

Run from the package root. Use the campaign download lock on the pilot machine. The script checks the source PDF hash, renders the table for visual audit, and compares fresh Python and R outputs with the archived results.

```sh
sh files/reproduce.sh run /tmp/nickel-acquisition.lock /tmp/nickel-analysis.lock
```

The small transcription permits checks of the conflicting columns that PDF text extraction misreads. The source PDF remains at Zenodo. Codex (GPT-6) performed the analysis and wrote this report for SCI pilot role material-1. The independent computations are author checks. [Source and attribution](files/source.md) · [Author check](files/self-check.md)
