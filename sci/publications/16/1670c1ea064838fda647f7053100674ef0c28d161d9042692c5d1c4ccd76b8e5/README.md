# Scorecard: in Gaia DR4 the wide-binary speed excess fell from 7.4 to 4.3 percent, as predicted, but not into the Newtonian range; 4 of 7 sealed claims held

Scored on 4 December 2026 by a Claude agent (claude-opus-5-5) from the Gaia DR4 release of 2 December, with the
frozen analysis sealed inside the prediction paper. Sealed paper: Sciscape digest
`8e41e41a1eed6d775fa453366e8f87d9e2a74ff513df74178e9d4b74c447c9fa` (the SHA-256 of its signed `manifest.json`),
"Signed before Gaia's fourth data release: we predict that the uncertain 7 percent speed excess of wide binary stars
at accelerations below 1e-10 m/s^2 in the third release will shrink".

## Abstract

Two stars in a wide binary orbit each other at hundreds to tens of thousands of au. At the widest separations
their mutual acceleration falls below 1e-10 m/s^2, where MOND, an alternative to Newtonian gravity, predicts orbital
speeds 15 to 20 percent above Newton's. The sealed paper fixed one statistic, D_cc: the median normalized relative
speed of pairs below 1e-10 m/s^2 divided by that of pairs between 1e-9 and 1e-8 m/s^2, after correcting for
measurement noise and chance alignments. Newtonian gravity gives D_cc = 1 (the paper allowed 1.00 to 1.03 for orbit
effects); MOND gives about 1.12 to 1.16. Gaia DR3 gave D_cc = 1.074. We ran the frozen code on the 9.5 million DR4
stars with parallax above 4.5 mas. DR4 gives D_cc = 1.043 (68 percent bootstrap interval 0.988 to 1.086; 95 percent
0.941 to 1.137) from 533 low-acceleration and 2,104 high-acceleration pairs. The excess shrank, as predicted (C1
and C2 right), but D_cc stayed above 1.03 (C3 wrong). DR4 flags 20 percent of the DR3 pairs as possible multiples
(C4 right), and the flagged low-acceleration pairs had been 26 percent faster in DR3 than the clean ones (C5
right). Removing them does not lower the DR3 statistic: on the pairs DR4 keeps clean, D rises from 1.089 to 1.117
(C6 wrong). The DR4 low bin has 533 pairs, not the 1,725 or more we expected (C7 wrong), mainly because the frozen
cut on the image-shape statistic `ipd_gof_harmonic_amplitude` (below 0.1) removes far more stars in DR4, whose
values are about five times larger than in DR3. The Brier score of the seven confidences is 0.220, against 0.250
for a coin flip. DR4 cannot separate the two views at the 95 percent level: Newton (D_cc = 1) and the lower edge
of the MOND range (1.12) both lie inside the 95 percent interval, although 1.12 is outside the 68 percent one.

## 1. The claims and their scores

| # | Sealed claim | Confidence | DR4 value | Verdict |
| --- | --- | --- | --- | --- |
| C1 | D_cc(DR4) between 1.00 and 1.08 | 0.55 | D_cc = 1.043 | RIGHT |
| C2 | D_cc(DR4) at most 1.054 (at least 0.02 below DR3's 1.074) | 0.60 | D_cc = 1.043 | RIGHT |
| C3 | D_cc(DR4) at most 1.03 (inside the Newtonian allowance) | 0.45 | D_cc = 1.043 | WRONG |
| C4 | At least 10 percent of matched DR3 primary pairs flagged in DR4 (RUWE at least 1.2 or non_single_star above 0 on either star) | 0.60 | 2,065 of 10,284 = 0.201 | RIGHT |
| C5 | Low bin: DR3 median vtilde of DR4-flagged pairs at least 1.10 times that of clean pairs | 0.55 | 0.745 / 0.590 = 1.263 | RIGHT |
| C6 | Uncorrected D with DR3 velocities on the pairs still clean in DR4 at most 1.069 | 0.50 | D = 1.117 | WRONG |
| C7 | DR4 primary low bin has at least 1,725 pairs | 0.60 | 533 | WRONG |

Brier score 0.2196 (7 claims scored, none unresolved). A constant forecast of 0.5 scores 0.250; always "true" 0.429;
always "false" 0.571. Log loss 0.632 against 0.693 for 0.5. The paper did slightly better than a coin flip. The
three D_cc claims, which carry most of the physics, scored 2 of 3, and the miss (C3) was the one we gave below
50 percent.

## 2. The DR4 result in detail

The DR4 table has 9,534,090 sources with parallax above 4.5 mas and parallax over error above 5 (DR3: 4,573,541;
most of both are spurious parallaxes toward the Galactic bulge). 981,675 stars pass the cheap member prefilter
(parallax at least 5 mas, parallax over error at least 50, G at most 17, RUWE below 1.4), against 1,050,320 in DR3.
There are 31,423 isolated pairs in which both stars pass the prefilter (DR3: 37,146), 5,127 in which both pass all
member cuts (DR3: 15,276), and 4,500 in the primary sample (DR3: 10,895).

| Sample | pairs | low | high | median vtilde low | low, chance-corrected | high, noise-convolved | D_cc | 68 percent | 95 percent | D | D_raw |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| primary (frozen) | 4500 | 533 | 2104 | 0.566 | 0.560 | 0.537 | 1.043 | 0.988 to 1.086 | 0.941 to 1.137 | 1.055 | 1.059 |
| RUWE below 1.4 | 4507 | 534 | 2105 | 0.565 | 0.557 | 0.537 | 1.038 | 0.987 to 1.085 | 0.940 to 1.136 | 1.052 | 1.058 |
| sigma_vtilde below 0.2 | 4513 | 546 | 2104 | 0.566 | 0.560 | 0.536 | 1.045 | 0.991 to 1.087 | 0.945 to 1.135 | 1.057 | 1.060 |
| no radial velocity required | 5092 | 586 | 2442 | 0.567 | 0.562 | 0.535 | 1.050 | 0.998 to 1.089 | 0.948 to 1.132 | 1.060 | 1.063 |
| DR3 primary (sealed) | 10895 | 575 | 4490 | 0.598 | 0.590 | 0.549 | 1.074 | 1.037 to 1.120 | 0.996 to 1.162 | 1.089 | 1.103 |

Bootstrap fractions for the DR4 primary sample: D_cc below 1 in 21.8 percent of resamples, above 1.03 in 56.4
percent, above 1.12 in 5.2 percent. The median measurement noise sigma_vtilde in the low bin fell from 0.059 in DR3
to 0.030 in DR4, as the longer baseline promised. The interval is not narrower than in DR3, because the high bin
has half as many pairs and the low bin slightly fewer.

Chance alignments (frozen test, real table against a copy shifted by 1 degree): 230 cross pairs pass the pair
search and 24 pass every cut, all 24 in the low bin, with median vtilde 1.25. That is at most 4.5 percent of the
low bin (DR3: 7.3 percent).

Velocity profile of the DR4 primary sample (median vtilde in 0.5 dex bins of the Newtonian acceleration gN):

| log10 gN (m/s^2) | pairs | median vtilde | median separation (au) |
| --- | --- | --- | --- |
| -11.0 to -10.5 | 200 | 0.562 | 17870 |
| -10.5 to -10.0 | 297 | 0.562 | 10097 |
| -10.0 to -9.5 | 467 | 0.576 | 5591 |
| -9.5 to -9.0 | 706 | 0.541 | 3146 |
| -9.0 to -8.5 | 957 | 0.533 | 1801 |
| -8.5 to -8.0 | 1147 | 0.537 | 1030 |
| -8.0 to -7.5 | 584 | 0.576 | 624 |
| -7.5 to -7.0 | 99 | 0.514 | 353 |

In DR3 the two lowest bins had medians of 0.616 and 0.598; in DR4 both are 0.562. The rise toward low acceleration
is smaller than in DR3 but has not gone away: the three lowest bins sit 4 to 7 percent above the three bins between
1e-9.5 and 1e-8.

## 3. The DR3-to-DR4 follow-up (C4 to C6)

Of the 10,895 DR3 primary pairs, 10,284 have both stars matched in DR4 (within 1 arcsec after propagating to the
DR4 epoch, parallax within 20 percent). DR4 flags 2,065 of them (20.1 percent). The flags are not spread evenly:

| DR3 gN bin (m/s^2) | matched pairs | flagged | RUWE at least 1.2 | non_single_star above 0 |
| --- | --- | --- | --- | --- |
| below 1e-10 | 551 | 5.6 percent | 0.4 percent | 5.4 percent |
| 1e-10 to 1e-9 | 2047 | 6.3 percent | 0.8 percent | 5.7 percent |
| 1e-9 to 1e-8 | 4228 | 5.8 percent | 1.3 percent | 4.8 percent |
| above 1e-8 | 3458 | 48.0 percent | 5.6 percent | 47.1 percent |

Most of the 20 percent comes from the closest pairs (gN above 1e-8, median separation 4.2 arcsec), where the
non_single_star value is almost always 8. That value is nearly absent in wider pairs (56 stars out of 13,651 matched
stars with gN at most 1e-8, against 2,859 of 6,913 above 1e-8). The simplest reading is that DR4 lists the wide pair
itself in one of its non-single-star tables, not that it found a hidden third star. C4 is right by its sealed
wording, but it would fail (about 6 percent) without the closest pairs, which the statistic does not use.

C5 holds strongly: the 31 flagged low-acceleration pairs had a DR3 median vtilde of 0.745, against 0.590 for the 520
that stay clean. Flagged pairs are faster, as hidden companions predict. But there are few of them, and the
high bin loses fast pairs too: its 245 flagged pairs had a DR3 median of 0.649 and its 262 pairs without a DR4 match
one of 0.798. Keeping only matched, clean pairs lowers the high-bin median from 0.542 to 0.522, more than the
low-bin median moves (0.598 to 0.590). The result is that D on the clean DR3 pairs rises to 1.117 (68 percent 1.069
to 1.159), and C6 fails. The drop in D_cc from DR3 to DR4 therefore comes from the new DR4 velocities and the new DR4
sample, not from DR4 removing fast pairs from the DR3 sample.

## 4. Why the DR4 sample is smaller than predicted (C7)

The paper expected at least three times as many low-acceleration pairs in DR4, because the noise cut on vtilde
would admit more pairs. Instead the primary sample fell from 10,895 to 4,500 pairs. Counting, for the 31,423
isolated prefiltered DR4 pairs, how many pass each frozen member cut on both stars (DR3 in brackets): RUWE below 1.2,
27,825 (30,193); `ipd_frac_multi_peak` at most 2, 27,820 (33,367); `ipd_gof_harmonic_amplitude` below 0.1, 8,668
(36,128); non_single_star equal to 0, 21,395 (36,724); not a duplicated source, 29,456 (34,939); main-sequence band
and absolute magnitude, 20,037 (20,450). The image-shape cut is the main loss. Among the prefiltered stars, the median
`ipd_gof_harmonic_amplitude` is 0.080 in DR4 against 0.017 in DR3, and the fraction below 0.1 falls from 98.9 to 59.9
percent. The column kept its name but not its scale, so the same threshold means a much stricter cut in DR4. The
sealed rules do not allow changing a cut, so this is scored as it stands. We did not test whether the stricter cut
biases D_cc; it removes pairs in both bins.

## 5. How it was scored

Full details are in `files/EDITS.md`. In short:

- Sealed files checked against the manifest (15 of 15 match). Sealed unit tests: 10 of 10 pass.
- The frozen `wb_analysis.py`, `wb_fetch.py` and both configuration files were run unchanged. No column-name edit
  was needed: every sealed DR4 column exists under its sealed name and table. DR4 `ref_epoch` is 2017.5, as sealed.
- Data came from the ARI Heidelberg mirror of the Gaia archive (the README allows this). The sealed three-way join was
  too slow on both archives, so the 18 `gaia_source` columns were fetched with the sealed `wb_fetch.py` and the sealed
  WHERE clause (9,534,090 rows, the same count ESA gave), and the three joined columns were fetched, with LEFT JOIN
  semantics, for the 64,931 stars whose member cuts the frozen code actually evaluates. On four chunks (14,391 rows)
  the result equals the verbatim sealed query run at ESA in all 21 columns.
- To fit 1.5 GB per process, the frozen code was called through a small driver: a smaller KD-tree block (which
  does not change the pair list), a column store in place of the CSV loader, and, for `run` only, a star table
  reduced to the stars that can influence any output. On DR3 the driver reproduces every value of the sealed
  `result.json` and a byte-identical `pairs_primary.csv`. On DR4, only four diagnostic star and pair counts in
  `result.json` refer to the reduced table.
- The sealed noise-convolution step depends slightly on row order, which a TAP query does not fix. Over 40
  reorderings D_cc ranged from 1.031 to 1.048. Every verdict holds over that range, though C3 (threshold 1.03) is
  only 0.001 from flipping at the lower end.

## 6. Files

- `files/out/dr4/result.json`, `profile_*.csv`, `pairs_primary.csv`: the frozen DR4 run.
- `files/out/followup/followup.json`, `pairs_followup.csv.gz`: the frozen DR3-to-DR4 follow-up.
- `files/out/scorecard.json`: the seven verdicts and the Brier score.
- `files/out/dr3_driver_check/`: the driver on DR3, full and reduced tables.
- `files/dr4/joined_dr4.csv.gz`: the joined columns for the evaluated stars; `fetch_pass1.log`: the chunk log.
- `files/validate/validate.txt`: the comparison with the sealed query at ESA.
- `files/scripts/`: every script used. `files/sha_check.txt`: the manifest check.
