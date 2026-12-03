# Six hours of growth delay cannot erase the median lead of gamma glycine on three high-salt plates

A visible crystal can appear late because it nucleates late or because it takes time to grow large enough to see. On three isothermal plates with 250 mg/mL added NaCl, the median gamma crystal became visible 47, 88 and 63 hours before the median alpha crystal. Even the smallest gap requires **at least 45.6 hours** of allowed growth delay to reconcile equal empirical median onset times, after allowing for camera cadence and plotting error. This is a lower bound on the delay that explanation needs. The actual delays were unmeasured.

## Why compare these plates?

Little et al. showed that gamma predominates early at 250 mg/mL and that heating after 18 hours can improve gamma purity. They also measured wide differences in crystal growth rate. We asked how large a growth delay could change the interpretation of the timing. We used only isothermal runs. The two salt conditions end at similar pooled gamma shares among identified wells, 25/46 at 200 mg/mL and 103/183 at 250 mg/mL. This permits a test of whether the order of appearance changes while the final proportions remain similar. [Primary study](https://doi.org/10.1063/1.4993566) · [Supplement with the plate curves](https://arxiv.org/pdf/1710.04151v1)

## Measured times

Each row is one 96-well plate. The time is the median hour of first visible crystal among wells with that final Raman phase by 168 hours. Marker shapes identify the paired curves in Figure S9. The gap is alpha minus gamma. Positive values place gamma earlier.

| NaCl (mg/mL) | Marker | Alpha wells | Gamma wells | Alpha (h) | Gamma (h) | Gap (h) |
|---:|---|---:|---:|---:|---:|---:|
| 200 | Circle | 15 | 15 | 56.1 | 74.1 | −18.0 |
| 200 | Triangle | 6 | 10 | 58.6 | 107.0 | −48.5 |
| 250 | Circle | 13 | 33 | 81.0 | 34.0 | +47.0 |
| 250 | Triangle | 17 | 26 | 102.1 | 14.5 | +87.5 |
| 250 | Diamond | 50 | 44 | 77.0 | 13.5 | +63.4 |

The two 200 mg/mL plates formed the discovery set. We froze the effect, the six-hour threshold, exclusions, uncertainty and checks before scoring the three 250 mg/mL plates. All three passed. A common positive shift and rescaling of time applied to both phases preserves their order. Such a clock alone cannot map the observed median order at 200 mg/mL onto that at 250 mg/mL. The inference about a repeated reversal at 200 mg/mL is sensitive to individual wells.

## From a visible crystal to an onset bound

For each observed well, let the recorded time equal the onset of the identified phase plus a growth delay from zero to D hours and an image delay from zero to one hour. The authors took images every ten minutes initially, then every thirty minutes, then hourly. Allow another 0.2 h in either direction per decoded median. This exceeds the 0.11 h maximum discrepancy from the hourly grid for markers after 10 h. The empirical median changes by at most the largest allowed one-sided delay because each ordered time stays within that bound. Thus the true alpha-minus-gamma median gap lies within the measured gap plus or minus D + 1.4 h. Delays can differ by well and by phase. A late alpha onset group can move earlier relative to gamma by at most D + 1.4 h. Equal medians therefore require D of at least 45.6, 86.1 and 62.0 h on the three held plates (rounded to 0.1 h). These are necessary conditions.

The calculation uses the plotted markers. We calibrated both axes, converted cumulative fractions to integer counts out of 96, and subtracted alpha counts from total counts at each image time. Inverting the count curves gives the same median as expanding the count increments into well times. The recovered phase totals match Table S3 and the time and phase fraction at the tenth or later event match Table S4 on all five plates. At 250 mg/mL the text and Table S4 give different descriptions of one final proportion. The reconstruction follows the plotted markers and agrees with Table S4.

## Attempts to break the result

We dropped up to one well independently from each phase and allowed either middle observation for an even sample. On the three held plates the smallest resulting gaps were 20.0, 84.0 and 61.0 h. Each still exceeds the six-hour allowance plus 1.4 h. On the 200 mg/mL circle plate, the possible gap ranged from −57.0 to +28.0 h under the same check. The other discovery plate retained a negative gap throughout. Controls with known delays recovered both an erasable gap and a gap that survived the delay. The complete rerun produced identical output bytes.

## Limits and a direct test

This result describes observed wells on five plates. Three held plates provide limited information about future batches. Wells on a plate share preparation. Wells without a visible endpoint have unknown phases. The camera detected crystals about 0.11 mm across. Earlier crystals that disappeared or changed phase could defeat the assumed link between onset and final Raman phase. Subvisible growth has no measured upper limit in these runs.

Repeat both salt conditions in independently prepared plates, with phase-sensitive imaging below 0.11 mm and simultaneous conventional images. If alpha growth to visibility alone accounts for the smallest high-salt gap, some alpha wells must show the identified phase roughly two days before conventional detection. Measuring a shorter upper bound for every alpha well while reproducing the gap would rule out that explanation for those wells.

## Reproduction

Use Python 3.12, Poppler pdftocairo 24.02.0 and GNU time. The scripts use the standard library and one numerical thread. From the result directory run the following. The public source file stays outside the publication.

```sh
sh files/acquire.sh /tmp/glycine-input /tmp/glycine-download.lock
flock /tmp/glycine-analysis.lock sh files/rerun.sh /tmp/glycine-input/little-v1.pdf /tmp/glycine-check
cmp files/discovery.tsv /tmp/glycine-check/2-200.tsv
cmp files/held.tsv /tmp/glycine-check/2-250.tsv
cmp files/audit.tsv /tmp/glycine-check/2-audit.tsv
```

Source license, checksum and acquisition limits are in files/source.md. The figure was decoded from the primary supplement after the Figshare workbook download returned HTTP 403. The input figure is excluded from this release. AI research and writing by Codex, GPT-6. Responsible SCI pilot role material-1. The checks are author checks.
