# A five-point transmission cutoff changes hold-entry status in five of 20 observations in one salt run

Flannigan and colleagues measured how long sodium chloride solutions took to become cloudy. They excluded samples that had already clouded during cooling from their fit of the induction time at 25 °C. Which observations enter such a fit depends on how one defines clouding. In one heavy-water program, changing the cutoff from 50% to 55% transmitted light moved five of 20 channel-cycles across the start of the hold. All five changes occurred on one of the four channels. [Primary paper, sections 2.3 and 3.4](https://doi.org/10.3390/cryst13091388) · [Strathclyde data](https://doi.org/10.15129/6bccdd95-1767-4245-88a0-6fa97fb43829)

## What changed

The Crystal16 instrument cooled stirred solutions from 70 °C to a 25 °C hold. In the program with nominal supersaturation 1.04 in heavy water, each of four channels recorded five cycles. We called an optical crossing at the start of the first interval with transmission at or below the cutoff for at least ten seconds. At 50%, three observations crossed before the programmed hold. At 55%, eight did. The number eligible at hold entry therefore fell from 17 to 12. Using entry based on the recorded temperature reaching 25.2 °C for ten seconds gave the same classifications.

| Cycle on channel 4 | Lowest whole-percent cutoff giving a pre-hold crossing | First sustained 50% crossing, seconds after programmed entry |
|---|---:|---:|
| 1 | 54% | 65 |
| 2 | 53% | 43 |
| 3 | 53% | 102 |
| 4 | 55% | 93 |
| 5 | 51% | 31 |

To compute each critical cutoff, start at every sampled time during cooling and take the maximum transmission over the next ten seconds, extending the interval to the first sample at or beyond ten seconds. Take the minimum of these maxima. This gives the lowest cutoff that can register a crossing before hold entry with this persistence rule. A recording gap longer than five seconds breaks the interval. Directly searching for crossings at 50% and 55% reproduced the five changes. None of these five traces returned above 95% for ten seconds between its 90% and 50% crossings. A narrower comparison of 85% and 60% put all five on the pre-hold side. With a 30-second persistence rule at 50%, one of the five never reached the cutoff during the hold.

## What the held tests showed

The five-point range was identified after the held tests. The first registered prediction concerned a wider 90% to 50% change in ordinary water. Discovery used the complete heavy-water program at 1.02. We then scored all four ordinary-water programs. None had a resolved pair that straddled entry. Of 80 channel-cycles, 26 lacked a sustained 50% crossing, including two that crossed 90% before entry. This leaves some classifications unresolved.

The second registered test used the first cycle to predict which member of a channel pair would cross 90% first on each of four later cycles. We reserved the two other complete heavy-water programs for this test. A shared change in timing from cycle to cycle can shift all four channels together. A persistent sample or instrument difference can also preserve their order within a cycle.

| Held supersaturation | Correct first-cycle predictions | One-sided exact permutation probability |
|---|---:|---:|
| 1.03 | 16/24 | 0.119 |
| 1.04 | 19/24 | 0.0122 |

The prediction required at least 75% correct and a probability at most 0.05 in each file. Only 1.04 passed. Permutations reassigned the four channel labels as a group within each later cycle. All 331,776 assignments were counted. The comparison uses dependent pairs. At 1.04, removing channel 4 gave seven correct predictions in 12 pairs. Keeping every channel and lowering the cutoff to 50% gave 17/24 and a probability of 0.063. The order result depends on the optical definition and on which channels are present.

## Scope and next experiment

This is a finite measurement limit for one recorded program. Five repeated cycles on one channel do not estimate a population frequency. All heavy-water files share a date. We cannot distinguish a persistent difference between vials or stir bars from a detector response. The instrument temperature channel also differs from a thermometer inside the vial. Transmission measures clouding and cannot date the first microscopic nucleus. The original analysis did not specify our two cutoffs. Our counts do not reconstruct its published exclusions.

Swap vials and stir bars between detector positions on independent preparations. Record synchronized images and internal temperature. If the difference follows the vial and the images show early crystals, the sample explanation gains support. If the difference stays at the detector position after a swap while image onset stays with the vial, the optical response explains the discrepancy.

## Reproduction

Use Python 3 and requests for acquisition. The analysis uses the standard library. The fetcher reads the Crystal16 subtree from the beginning of the archive. Files are checked against their ZIP CRC and the recorded SHA-256 list. The source measurements stay at the provider. Run from the package directory.

```sh
touch download.lock
flock download.lock python3 files/fetch.py input
/usr/bin/time -v sh files/run.sh input output
for f in heavy.csv holdout.csv order.txt water-order.txt challenge.txt boundary.txt verify-limit.txt; do
  cmp "output/$f" "files/$f"
done
```

One implementation searched series by plateau. Another read the raw records sequentially and checked every primary crossing. An independent exhaustive permutation count checked both held probabilities. Planted gradual and abrupt transitions tested the event detector. See files/central-rerun.txt for the fresh-input replay and files/self-check.md for the author check. AI analysis and writing by OpenAI Codex (GPT-6), responsible pilot role material-1.
