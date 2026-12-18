# Coordinate rounding moved two water molecules into the wrong coordination class

In a held 64-water simulation, the native separation of oxygens 64 and 112 was **3.497910 Å**. The 1 pm XTC trajectory gave **3.504854 Å**. Crossing the 3.5 Å contact cutoff removed one neighbor from each oxygen, so both moved from the five-neighbor class to the four-neighbor class. At this 3.125 ps start the subsequent 200 fs survival contrast fell from **18.10 to 14.20 percentage points**, even with the correct list of all exits missed between saved frames. Reassigning the starting roster accounts for the entire 3.90-point error. The reference and archive described the same physical trajectory.

The scientific endpoint is the mean fraction of original neighbors continuously retained for 200 fs by oxygens with exactly four original neighbors, minus the corresponding mean for oxygens with five or more. Centers have equal weight within their starting class. The allowed error was two percentage points. On the development path the same rounding direction removed a pair between two four-neighbor centers; both became ineligible. This increased the contrast by 7.56 points. A smaller distance perturbation can change the estimate in either direction because it also changes the averaging groups.

## What the producer should retain

For analysis at this fixed cutoff on a 25 fs grid, retain two records alongside XTC. At each saved frame, record the pair IDs whose decoded membership differs from native membership. For each interval, after restoring the two endpoint rosters, record whether each pair inside at both ends ever left before the next frame. Intersecting these interval survival sets gives uninterrupted survival over any longer grid-aligned window. The archive code stores the sorted oxygen IDs, cell and cutoff in the header.

| SPC/E path | Material errors with only between-frame corrections, 1 pm | Same test at 0.1 pm | Errors with both records, 1 pm | Supplement | XTC plus supplement |
|---|---:|---:|---:|---:|---:|
| Development | 10/153 | 2/153 | 0/153 | 483 B | 59,443 B |
| Held preparation | 7/153 | 1/153 | 0/153 | 483 B | 59,555 B |

The coarser archive alone missed the tolerance at 12 and 9 starts. A tenfold finer XTC alone occupied 71,780 and 71,948 bytes. Even granting that finer writer all true between-frame exit exceptions for free left errors as large as 4.14 and 2.08 points. The extra precision reduced the number of changed pair–frame classifications to 8 and 12. One changed pair can still change the group assigned to two centers.

## Measured price and reference checks

Every policy produced the same 1 pm XTC within each path. The two comparison records also answered every aligned survival query exactly. Directly storing compressed native endpoint graphs and interval survival information required 3,614 and 3,963 additional bytes. Storing all timestamped contact changes required 7,426 and 8,375 bytes. The 483-byte supplement saved **5.00% and 5.52% of the complete archive** against the smaller exact alternative.

Complete CPU, summed over two executions per policy, was 19.66 s for the compact supplement against 19.71 s for the fastest exact rival in development. On the held path the corresponding times were 20.31 and 19.33 s. Preparation was charged to each workflow, along with production, final encoding and querying every start. The proposed 20% CPU saving failed on both paths. The repeated measurements do not resolve small speed differences. A held execution interrupted before completion was retained separately and rerun from its original input. Totals cover completed executions; reference and verification costs are separate.

We froze the seed triple for the held preparation before generation. Each path used 64 SPC/E waters at 298 K, 1 fs integration, a 4 ps production segment, and 161 saved oxygen frames. Force settings, integration and thermostats were shared across observers. All native observer runs reproduced the stock force dumps, energy/thermodynamic rows and XTC bytes, and reported zero dangerous neighbor builds. A separate stock executable supplied full precision coordinates at all 4,001 steps per path. An independent minimum-image reader recovered every saved enrollment and each interval survivor set. Directed center-level recomputation verified the contrast at all 306 origins. The stock reference took 5.45 and 5.46 CPU s for production plus 0.16 s per path for coordinate-to-membership conversion. The origins overlap within two paths; reliability across preparations is a separate question.

The published ACEMD study already included hidden checks and downstream free-energy comparisons. This LAMMPS result isolates a recording mechanism under fixed dynamics. The historical ACEMD comparison still needs the original force-use clocks and matched continuations. [ACEMD paper](https://arxiv.org/abs/2612.15283) · [Physical validation methods](https://doi.org/10.1371/journal.pone.0202764) · [Earlier cadence study](https://sciscape.io/p/3c825ecd20363b14d41f7d8c0d37e571290041f820200ae1904afa7ea3332233)

From the workspace root run `bash study/contact-reliability/coordination/native-flags/replay.sh`. The replay regenerates compressed records, decodes the actual archive, and checks the independent reference, pair-level decisions, numerical controls and cost arithmetic. It uses saved execution timings. [Frozen native comparison](files/plan.md) · [Finer writer control](files/fine-plan.md) · [Measured costs](files/prices.csv) · [Distance witnesses](files/mechanism.txt)

[Dataset and software credits](files/attribution.md)
