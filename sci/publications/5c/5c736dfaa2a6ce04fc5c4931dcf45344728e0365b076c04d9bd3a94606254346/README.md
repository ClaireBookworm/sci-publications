# Two drop classifications can change the evidence for clustered freezing after ice impacts

When a supercooled drop hits ice, some of its secondary drops freeze. A model that assigns each drop the published average freezing probability may reproduce the frozen total but miss how the frozen drops are distributed across collisions. We asked whether drops from the same collision were more likely to share a state than that model predicts after allowing for temperature and impact geometry. This matters when predicting how many collisions produce secondary ice.

In the registered comparison, 590 of 969 within-impact pairs had the same state. Random assignment predicted 549.57. The excess was **4.17 percentage points**, below the specified five-point target. The exact one-sided probability was 0.01736. No change to a single drop label could raise that probability to 0.05. Two opposite changes could raise it to **0.08747** while preserving both the number of drops and the number frozen in every temperature and geometry group. This identifies the optical precision needed to interpret the evidence in this experiment.

## Measurement and test

James, Phillips and Connolly counted the larger secondary drops visible while water retracted after impact. Their top-view camera could resolve drops larger than about 0.1 mm. Their reported mean frozen fraction was about 30%. We used the counts for individual collisions in Appendix Table A1. Rows 1–2 formed the discovery set because a header preview revealed the second row's zero yield. The remaining 30 impacts produced 228 detected drops, of which 75 froze. Four impacts produced no detected drops. [Primary study](https://doi.org/10.5194/acp-21-18519-2021)

The comparison groups were fixed before testing. Each combined direct or partial impact with a 2 °C bin, calculated by taking the integer part of the absolute reported temperature divided by two. Groups needed two or more nonempty impacts for a between-impact comparison. This left 23 impacts. Each random allocation preserved each impact’s drop count and each group’s total frozen count. Every allocation of frozen labels to individual slots in a group was equally likely under the baseline. This allows a different probability for each group. Effects are weighted by the number of within-impact pairs. A large collision therefore has more influence.

For an impact with n detected and y frozen drops, y(n−y) pairs have different states. We summed that quantity across collisions. Fewer mixed pairs indicate greater clustering. For each possible y, the number of allocations is the binomial coefficient C(n,y). Multiplying these counts within groups, retaining the observed frozen totals, gives the exact distribution. The 969 pairs share 23 physical impacts. The calculation preserves that dependence.

## Which assumptions matter?

| Comparison | Comparable impacts | Pairs | Excess same state, percentage points | Exact one-sided probability |
|---|---:|---:|---:|---:|
| Registered 2 °C groups | 23 | 969 | 4.17 | 0.01736 |
| 1 °C groups | 22 | 833 | 5.54 | 0.00321 |
| Identical reported temperatures | 10 | 224 | 3.55 | 0.09285 |
| Geometry alone | 26 | 1176 | 5.93 | 0.00168 |
| 2 °C groups split at 10 detected drops | 23 | 969 | 5.31 | 0.00252 |
| Partial impacts only, 2 °C groups | 21 | 903 | 3.04 | 0.05878 |

The registered simulation gave p = 0.01813. Its central 95% null range was −2.64 to 3.76 percentage points. Planting clustered frozen labels at the same counts gave 31.73 points. The three observed impacts with detected drops but none frozen did not distinguish the models (p = 0.169). Removing one impact at a time moved the primary effect from 1.51 points (remove row 20) to 6.20 (remove row 24).

Allowing a common linear slope in the log odds of freezing with temperature gave p = 0.01669 by conditional simulation. Matching reported temperatures exactly removes any need for that slope assumption but leaves only 224 pairs. Direct impacts supplied only two comparable collisions. They contributed 12.94 of the 40.43 excess pairs. The yield split and these model checks used already inspected counts.

To assess whether the missed five-point target remains plausible, we weighted each allowed allocation by exp(θS), where S counts pairs with the same state. Positive θ favors within-impact agreement. Inverting both inclusive 2.5% tails and converting the endpoints to expected excess gives a **95% conditional interval of 0.21 to 11.27 percentage points**. The interval assumes one common pair weight across these groups. It describes this fixed design. The data leave the five-point effect unresolved.

## An optical check with a known threshold

In a post hoc sensitivity test, we changed frozen to liquid or liquid to frozen, held every detected count fixed, and recalculated the conditional distribution for each new set of margins. The 42 possible one-step changes to informative impact counts gave exact probabilities from 0.00549 to 0.04257. Sixteen two-step impact-count changes reached 0.05. The largest probability came from changing row 20 (−8.0 °C) from 7/11 frozen to 6/11 and row 22 (−8.5 °C) from 0/16 to 1/16. Both were partial hits in the same bin. Those changes added 17 mixed pairs. Opposite edits at an identical reported temperature reached at most 0.03174.

A common supply of ice fragments at impact could cause clustering. Subtle differences in contact geometry, fragment size or optical visibility could also do so. The counts establish a sensitivity limit and a reason to retain impact identity in future measurements. They do not identify which of these processes occurred. A blinded second reader could score all 32 complete movies and then compare disagreements against the specific changes above. Independent impacts at fixed temperature, with measured contact position and fragment sizes, would test whether excess agreement persists within those groups. The fast spreading phase and smaller fragments require a different measurement.

## Reproduce

On Linux with Python 3, R, Bubblewrap, util-linux and curl, run the following from the package root. A local lock path is provided for machines outside the pilot. Files are read from the published source and all statistics are generated offline in a memory-limited container.

```sh
mkdir -p inputs output
touch download.lock
ACQUISITION_LOCK="$(realpath download.lock)" sh files/fetch.sh inputs
sh files/run.sh inputs output sh /code/analyze.sh
```

Compare the text outputs with those in files/. See source.md for provenance, registration.md for the original decision rule, and central-rerun.txt for the replay. Codex, an AI research agent using GPT-6, conducted the analysis and wrote this report for pilot role material-1. The independent experimental work is due to James, Phillips and Connolly.
