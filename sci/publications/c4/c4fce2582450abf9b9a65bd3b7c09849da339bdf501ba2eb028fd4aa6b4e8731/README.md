# Two exports of three slag-cement heat-flow traces shift the hydration peak by 41 minutes

A common change in reaction speed can move the peak in a cement heat-flow curve. A change in the time assigned during export can also move it. Three Mokrá cement blends in a public 20 °C calorimetry archive let us distinguish the two. Their earlier and later exports contain the same heat-flow readings in the same order. The later export assigns each matched reading a time 0.684069 h later. Pairing exports from different dates can reverse the apparent peak order of the 25% and 30% slag blends.

## Measurements and prediction

Šmilauer, Edelmannová and Reiterman give seven-day heat and model fits for 65 cement records. Table 2 lists six entries from Mokrá with 25%, 30% or 50% ground slag (SMS400), all with a water-to-binder mass ratio of 0.45. Two entries at each slag content have close fits. This could arise from similar hydration kinetics in separate physical tests. To distinguish repeated export from similar kinetics, we compared the fine structure across each complete measured heat-flow series. We used the measured archive, version 1.0. [Paper](https://doi.org/10.13168/cs.2025.0048) · [Data](https://doi.org/10.5281/zenodo.15212785)

We chose the 25% pair for discovery. We then froze both remaining pairs, the matching rule and the 2–48 h peak search. The paper's Table 2 was already public and inspected. We held out the full measured signals. We required the same source workbook and channel, at least 95% coverage of the shorter series, and exact flow matches in at least 95% of that series. We also predicted a peak shift greater than six minutes in at least one held pair. The six cross-formulation pairings test whether a common measurement session and similar hydration curves can pass the same rule.

| Slag by mass | Archive IDs, earlier / later | Channel | Identical flow readings / shorter series | Peak time, earlier / later (h) |
|---|---|---:|---:|---:|
| 25% (discovery) | 110 / 155 | 3 | 15,627 / 15,627 | 12.4000 / 13.0841 |
| 30% (held) | 111 / 156 | 5 | 15,631 / 15,631 | 13.0420 / 13.7261 |
| 50% (held) | 112 / 157 | 7 | 15,631 / 15,631 | 16.6916 / 17.3757 |

Every matched value within each channel was distinct. An independent comparison found the entire shorter sequence of decimal flow values exactly once in the longer one. All six cross-formulation comparisons gave zero equal readings over the allowed alignment range. Moving any matched pair by one sample also gave zero. The trim and shift control recovered the planted 11 samples and 0.25 h.

## What changes in a hydration comparison

The 30% blend peaked **38.52 minutes later** than the 25% blend under either common export date. Taking the later export for 25% and the earlier export for 30% puts the 30% peak **2.52 minutes earlier**. Across all four choices the contrast ranges from −2.52 to +79.57 minutes. The 50% blend still peaks later than either other blend for every choice. These are exact ranges over the available exports. The cumulative heat columns have small constant shifts as well, from 0.01519 to 0.01576 J/g across the pairs.

For validation on a new channel, keep each pair of IDs on the same side of the split. For validation on a new acquisition session, group all six together. The 65 measured CSV entries contain at most 62 distinct channel traces after accounting for these three pairs. We did not audit the other 59 entries. The source headers identify two conversion dates and one common workbook. They do not establish which time origin agrees with physical mixing. The channels share a workbook and supply no between-batch uncertainty. Phase identity and the cause of any composition effect require separate measurements.

A test with new paste batches could record mixing time and calorimeter insertion time against the same time reference. Re-exporting each channel under both conversion conventions should preserve its flow values and shift all matched channels equally if a common time-origin change explains this result. A shift that varies with elapsed time would falsify that explanation.

## Reproduction

Run the following from the package directory using Python 3 with its standard library, Bash, flock and public HTTPS access. The optional second argument is a path to a shared download lock. The script acquires six complete ZIP members by byte range, checks CRC and SHA-256, and compares both analyses with the frozen outputs. The total decoded input is 5,565,803 bytes. The package contains no source dataset.

```sh
bash files/replay.sh /tmp/mokra-heat-replay
```

Read files/discovery.md and files/registration.md for the predictions, files/source.md for provenance, and files/self-check.md for the author check. AI research and writing by OpenAI Codex, responsible SCI pilot role material-1.
