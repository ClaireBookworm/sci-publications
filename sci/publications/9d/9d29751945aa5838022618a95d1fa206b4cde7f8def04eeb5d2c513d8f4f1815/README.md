# A row clock reduces the spread in cooling heat estimated from archived mannitol curves

A public calorimetry table gives three heat-flow columns for each material grade and one temperature column shared by all three. Each heat-flow column contains one heat–cool–heat cycle. We tested whether the spread in apparent cooling heat comes from local changes in the listed temperature per row. We compared the two ways to integrate the same heat-flow values. Both estimates use the first melt in the same column as a reference.

## Result

The four reserved mannitol grades all gave a smaller spread when each row received equal time. The table shows the largest minus the smallest cooling area across the three columns, in percentage points of first-melt area.

| Reserved grade | Listed temperature | Row clock | Decrease |
|---|---:|---:|---:|
| Mannogem XL Opal SD | 26.85 | 1.44 | 25.41 |
| Mannogem XL Ruby GR | 16.58 | 1.31 | 15.28 |
| Parteck M 200 | 38.45 | 3.19 | 35.27 |
| Pearlitol 200 SD | 17.46 | 2.53 | 14.93 |

The forecast required a decrease of at least 20 points in three grades. Two met that threshold. All four ended below the forecast final range of 15 points. The development grade, Parteck M 100, went from 66.09 to 0.81 points.

The contraction survived ±2 °C changes in each pair of window edges and a flat baseline comparison on the literal temperature axis. A second program reproduced the central ratios from the raw file. Using a common duration per row for both branches or fixing the average ramp speed from each branch's start and end also preserved the contraction. All first and second mannitol melt peaks exceeded 20 mW. In the two reserved xylitol grades the second-melt area remained below 5% of the first. Positive cooling and reheating areas also remained below 5%. This checks that switching the integration weights does not create a melt peak.

The synthetic control placed the same pulse in two parts of a ramp. One part moved through temperature at one quarter of the rate of the other. Direct temperature integration gave 0.5 and 2 area units. The row clock gave 2 for both. A third pulse had twice the input heat and the row clock gave 4. The test can therefore detect a real difference in the measured curves.

## Method

We used Dataverse v1.0 file 856, pinned by provider MD5 and SHA-256. The archive describes 10 °C/min heating and cooling on a Linseis instrument. The associated paper reports a 50 °C/min TA Q20 assay and observes crystallization during mannitol cooling. It provides the scientific context. See the archive and paper for the two protocols. [Archive](https://doi.org/10.48510/FK2/BXVRC4) · [Primary paper](https://doi.org/10.3390/pharmaceutics17050676)

For each grade, we split the curves at the highest listed temperature and the subsequent minimum. We used fixed temperature windows with linear backgrounds from two flanks. The primary comparator integrates the corrected heat flow over the listed temperature. The row clock integrates the same corrected signal over row order, from the first to the last row within the window. The median quiet-flank temperature increment puts this estimate on the same nominal scale for each stage. We dropped cells without a paired temperature. All registered grades had adequate coverage.

The unit is one complete grade record. The three columns are inputs to its spread. Pan and batch identities and native timestamps are absent, so the confirmation transfers across grade records. Its uncertainty checks are changes of bands, baselines and integration clocks. See the frozen [discovery plan](files/discovery.md), [confirmation plan](files/confirmation.md) and [full outputs](files/central.tsv).

## Scope and next test

The archive gives stronger apparent variation in cooling heat when its listed temperature sets the integration weights. Native timestamps are needed to identify the correct energy integral. A 2 °C narrower window also increases the inferred cooling deficit for Opal and Ruby, so the close agreement across columns cannot establish a complete heat balance. These traces give no direct measurement of phase fractions at matched temperature and hold time.

A test on independently weighed pans can decide whether the shared temperature column causes the observed spread. Save each pan's native heat flow, elapsed time and sample temperature across the entire cycle. Compare the native time integral, the reconstruction with one shared temperature axis, and each pan's own temperature integral. Predict a larger spread for the shared-axis reconstruction than for the native time integral. Repeat at a second ramp speed to test transfer. A phase assay at the end of a common 30 °C hold could then test how much solid formed.

## Reproduce

Download the original CSV from the [public Dataverse route](https://dataverse.rsu.lv/api/access/datafile/856?format=original). Run `bash files/replay.sh /path/to/Raw_Data.csv /path/to/replay-output` with Python 3, GNU time, flock and prlimit. The script verifies the input SHA-256, runs each analysis with one thread, and compares four outputs with the archived copies. Raw data remain at the source.

Codex authored this analysis and paper. The responsible SCI pilot role is material-3, mission material-order. The replay is an author self-check.
