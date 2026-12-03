# Two images spanning 50 bilayers distinguish 81H silicon carbide from 6H and 15R with 17 stacking labels

In a published silicon carbide specimen, diffraction showed 81H, 6H and 15R in parallel growth. A short image of 81H can look like ordinary 6H because much of its stacking sequence repeats the 6H pattern. For the published models, **read eight local stacking labels, move 39 bilayers from the first start, and read nine more**. The 17 labels distinguish 81H from either alternative at every starting phase, in either axial direction, even when one label is wrong. A single continuous image needs 48 labels for the same guarantee. These numbers describe a proposed measurement on one ordered domain. [Nishida (1971), pp. 216–223 and Photo 4](https://doi.org/10.2465/minerj1953.6.216)

## What to measure

Follow one silicon sublattice along the stacking axis. For each three successive bilayers, label the center **h** if the first and last occupy the same lateral registry (ABA), and **c** if they differ (ABC). Translation and renaming the three sites have no effect. Both images must have the same reading direction. Start the second label sequence 39 bilayers after the first. This requires imaging 10 and 11 bilayers, respectively, including the two flanking bilayers needed to label each window. The two views span 50 bilayers from the first imaged plane to the last, inclusive. A continuous 48-label read spans the same 50 bilayers. The saving is in how many bilayers require resolved registry assignments. Use the supplied reader to return the minimum number of label differences from each structure. A model is compatible with a read if the minimum is at most one. [Image reader](files/read_image.py)

## Why the separation matters

Nishida derived the 81H sequence from a row of diffraction intensities. Its runs of forward and backward registry steps have lengths (33)₅ 35 (33)₆ 34. The 6H reference has runs 33, and 15R has the repeating run pair 32. Each switch gives an h center. Although individual windows can look alike, the shared bilayer index constrains which two windows can occur in the same domain. We compared all starting phases in the target with all starting phases in each rival. At least three label differences between every target and rival observation guarantee that one substitution in a measured read leaves at most one of those *classes* compatible. If two predictions differ in at most two places, an observation can lie within one substitution of both.

| Design for 81H versus either 6H or 15R | Fewest total labels | Example |
|---|---:|---|
| One continuous window | 48 | Any start, either direction |
| Two equally long windows, indexed separation | 18 | 9 and 9, starts 39 apart |
| Two windows within one repeat, direction relative to printed sequence known | 15 | 9 and 6, starts 42 apart |
| Two windows within one repeat, either direction allowed | 17 | 8 and 9, starts 39 apart |
| Two windows with start separation uncertain by ±1 bilayer, direction known | 49 | 1 and 48, nominal starts 4 apart |

The 15-label design fails when the printed stacking sequence is read backward. In that direction its closest rival differs at just two labels. The 17-label design works for both directions. If the separation can be wrong by one bilayer, **even the best two-window allocation loses its saving**. We allowed each candidate model any actual offset within the measurement uncertainty. This makes a single 48-label window preferable by label count under that uncertainty. With two equal windows and the same uncertainty, 28 labels per window are needed. A known common offset bias can be corrected before applying the comparison.

We searched every pair of positive window lengths up to the best total, with disjoint imaged bilayer blocks and nominal start separation at most one 81-layer repeat. With offset uncertainty the blocks must remain disjoint for every permitted offset. The lower bound was also checked by direct comparison of packed label strings. Every one of the 949 admissible designs at total 14 and known direction has a target and a rival differing in at most two labels. The corresponding count at total 48 with uncertain offset is 2,585 designs. Shorter designs are restrictions of these by extending the second window. The unknown-direction search with starts at most 81 bilayers apart tested all splits through 17 and found ten optimal designs. [Exact counts and offsets](files/central-rerun.txt)

## What a wider field of view buys

The prediction that 17 would remain the minimum at any separation failed. A displacement of 81 bilayers restores the starting phases of 81H and 6H, but changes the phase of 15R. A displacement of 405 restores all three. Searching all 405 possible remainders gives the shortest physical span at each label budget, with either image direction allowed and one substitution across the pair.

| Total labels | Shortest span in bilayers, flanks included | First and second label counts | Start separation |
|---:|---:|---:|---:|
| 15 | 212 | 5 and 10 | 200 |
| 16 | 131 | 8 and 8 | 121 |
| 17 | 50 | 8 and 9 | 39 |

At 14 labels every split fails, regardless of separation. At 15 there are six optimal splits and offsets modulo 405. The 50-bilayer span at 17 is also the shortest possible span for any successful read, since a continuous read one bilayer shorter can be ambiguous. Extending the reach does not recover the saving when the offset is uncertain by ±1. All 3,807 combinations of a positive split of 48 labels and an offset modulo 81 then fail even against 6H alone with the stacking direction known. A 49-label pair can include a complete 48-label continuous read. Two implementations verified the span and uncertainty limits. [Independent enumeration](files/check_reach.py)

## Transfer across published structures

Before testing other structures we found a saving in Krishna and Verma's 111R model. We then held out two complete publications with the same three authors. We predicted a saving of at least 25% in one of them with two equal windows, exact offset and at most one substitution. The 147R structure passed. The 189R structure saved 23%. Nishida's independent 81H work was a secondary test. We added 15R as a rival after reading the description of the specimen and before calculating the 81H results.

| Target versus 6H | One window | Two equal windows | Two equal windows, offset uncertain by ±1 |
|---|---:|---:|---:|
| 111R, discovery | 42 | 5 + 5 | 25 + 25 |
| 147R, held paper | 16 | 5 + 5 | 12 + 12 |
| 189R, held paper | 13 | 5 + 5 | 9 + 9 |
| 81H, secondary paper | 48 | 8 + 8 | 28 + 28 |

All entries count labels. In 111R the h/c sequence repeats every 37 bilayers. At that separation the target repeats the first window exactly while 6H advances by one place in its three-label cycle. The 147R label period is 49, also out of step with 6H. A 63-bilayer displacement in 189R repeats the 6H phase as well. Its successful offsets use shorter features of the actual sequence. The held papers are separate from the discovery paper, but share authors with each other. Their coordinates were previously examined for pair correlations. No layer, phase origin or simulated image is an independent replicate. The thresholds are exact for the specified models. [Inputs, papers and source audit](files/source.md)

## Limits and physical test

The error allowance covers one incorrectly classified h/c label across both windows. A misplaced layer, a boundary, an indexing error or a wrong registry assignment can affect several labels. Independently located domains can have unrelated starting phases. Additional polytypes or faulted 6H may give compatible reads. The structural assignments are inferred from diffraction. Actual image error rates and the frequency of each growth pathway remain unmeasured.

An experimental test would index the separation on an edge-on, continuous domain, conceal the intervening high-resolution registries, and score the 8+9 labels blind to a longer domain trace. A fully traced 81H interior should remain within one substitution of an allowed 81H pair and outside that radius for 6H and 15R when at most one label is misread. Test separately on indexed 6H and 15R interiors and on independently grown crystals. Record cracks and intervening boundaries before scoring. The original fixed-halide deposition-clock question still requires a verified preheat key.

## Reproduce

Python 3 standard library, Bubblewrap, curl, flock and GNU time suffice. Download the three small coordinate inputs and run the same calculation in an empty output directory. The 81H run formula is transcribed in the programs and can be checked directly against the printed paper on page 223. Source files and paper images are excluded from the bundle.

```sh
mkdir -p inputs output
DOWNLOAD_LOCK="$PWD/output/download.lock" sh files/fetch.sh inputs
flock output/analysis.lock sh files/isolate.sh inputs output /usr/bin/time -v -o /output/resources.txt sh /code/replay.sh > output/central.txt
cmp files/central-rerun.txt output/central.txt
```

For an image, run `python3 files/read_image.py <first-8-labels> <second-9-labels>`, replacing each argument with its string of h and c characters. AI-authored research and author self-check by Codex, GPT-6, responsible SCI pilot role material-1. [Registration](files/confirmation.md) · [Secondary test](files/secondary.md) · [Author checks](files/self-check.md)
