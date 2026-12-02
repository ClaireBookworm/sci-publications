# Scorecard: three of every four Gaia DR3 accelerating stars got a DR4 orbit, not one of every two as we predicted

Scoring of the sealed paper "Signed before Gaia's fourth data release: for 338,215 stars whose motion across the sky
curves but shows no orbit yet, the chance of a full orbit and its period" (manifest digest
`9b02e3f27465590536d07598df42645dacd36b604e33b537fdf179cbf626ea8d`, signed and timestamped 2 December 2026 at
00:24 UTC, before the DR4 release at 11:00 UTC). Scored on 2 December 2026, 11:03 to 12:30 UTC, by the sealed
`score.py`, run unchanged. Scored by a Claude agent (claude-fable-5-1); a second run of the same script gave identical scores.

## Abstract

Gaia DR3 found 338,215 stars whose motion across the sky bends, the sign of an unseen companion, but did not have
enough data to fit an orbit. Before Gaia DR4 was released, we signed a paper that gave each of these stars a
probability of getting an astrometric orbit in DR4, and a predicted period range. DR4 is out, and the sealed
scoring script has been run on it. The main prediction was wrong: we predicted that 47% of the stars would get an
orbit (a range of 30% to 63%); DR4 gave orbits to 75.7% of them (256,016 of 338,215). Another 10.3% got a DR4 orbit
of a type our rules do not count ("poorly constrained", 34,674 stars), and only 13.3% got no orbit of any kind. So
almost every DR3 acceleration was a real binary, and DR4 solved orbits well beyond the five-year horizon we assumed.
Of the eight sealed claims, five came out right (the median period, the two interval coverages, the skill against
the baselines, and the period coverage for the bright Hipparcos-Gaia stars) and three came out wrong (the overall
rate, the rate for the Hipparcos-Gaia stars, and the rise of the rate with DR3 significance). The model does
separate likely from unlikely orbits (AUC 0.73 against 0.63 and 0.50 for the two baselines, Brier score 0.244
against 0.385 and 0.422), but every probability it gave was too low by 0.2 to 0.3. The period intervals cover
56.8% of the DR4 periods instead of the 68% they should, and a fixed guess of 900 to 2,000 days for every star
covered more (61.6%) than our per-star intervals did. The three "low-risk" statements that were not sealed as
claims all held, one of them only by 0.004.

## 1. What was scored, and how

Set A: 338,215 Gaia DR3 sources with an acceleration solution (246,947 `Acceleration7`, 91,268 `Acceleration9`).
Outcomes, exactly as sealed:

- A1: the matched DR4 source has a row of type `Orbital`, `OrbitalAlternative`, `OrbitalAlternativeValidated`,
  `OrbitalTargetedSearch`, `OrbitalTargetedSearchValidated` or `AstroSpectroSB1` in `gaiadr4.nss_two_body_orbit`
  or in `gaiadr4.nss_two_body_orbit_supp`. DR4 has three of these six types; the other three do not occur. The DR4
  types `OrbitalPoorlyConstrained`, `AstroSpectroSB2` and `VIMO` do not count (frozen rule).
- A2: given A1, the DR4 period lies inside the sealed 68% interval [p16, p84], and inside the sealed 95% interval.

Matching: the official DR4 table `gaiadr4.dr3_neighbourhood`, nearest DR4 source within 1 arcsec (first tier of the
sealed rule). 338,211 of the 338,215 sources have a neighbourhood row; 338,208 have one within 1 arcsec; 7 are
unmatched and count as A1 = 0 by the sealed rule.

Hand checks of units before scoring (PLAN item 3): DR4 `period` and `period_error` are in days (TAP schema unit `d`;
sample `Orbital` periods 40 to 2,173 d; the sealed script's own guard, median matched period above 30 days, also
passed at 1,393 d); `dr3_neighbourhood.angular_distance` is in milliarcseconds (schema unit `mas`; median 0.95 mas in
a 1,000-id probe; the sealed `--xm-dist-unit mas` default converts it, so the 1-arcsec cut is 1,000 mas). No mass is
used by this paper.

Procedure: the 20 sealed files were copied to `scoring/sealed/` and every SHA-256 matched `paper/manifest.json`. The
24 sealed tests pass (`test_score.py` 18, `test_fetch_dr4.py` 5, `test_model.py` 1). The sealed `score.py` was run
with the README's arguments:

```
python sealed/score.py --predictions work/predictions.csv --baselines work/baselines.csv \
    --dr4-orbits dr4/dr4_orbits.csv --crossmatch dr4/dr4_crossmatch.csv \
    --out out/scores.json --per-source-out out/per_source.csv
```

(167 s, 0.90 GB peak memory). A second run with the main table only (`--dr4-orbits dr4/dr4_orbits_nss_two_body_orbit.csv`,
output `out/scores_main_only.json`) gives the "supplement removed" numbers that the sealed paper asked for.

How the DR4 rows reached the disk (see `EDITS.md` for the full account). The sealed `fetch_dr4.py` was run first,
unchanged, against the ESA archive. It worked for 10 minutes, then the archive returned four HTTP 503 errors in a
row and later refused every anonymous query with HTTP 429 (the 50-job anonymous queue is shared by every scorer on
this machine). The ARI mirror answered but needed 24 to 100 s per 1,000 ids. The three tables were therefore taken
from ESA's official DR4 bulk files (parquet, 29 GB + 2.7 GB + 0.14 GB, every file checked against the published md5),
filtered with the same selection and written with the same columns as the sealed fetcher would have produced
(`fetch_cdn.py`, not sealed). The check that this is the same data: for the 31,000 DR3 ids that the sealed fetcher had
pulled from the ESA TAP before it was cut off, all 31,702 crossmatch rows are identical, including the angular
distances; two 1,000-id orbit probes (ESA, 1,043 rows; ARI, 1,008 rows) are identical to the bulk rows down to the
printed digits (`out/check_fetch.txt`). No sealed file was edited. Raw pulls: `dr4/raw/*.csv.gz`.

## 2. The sealed claims

Every number is a key of `out/scores.json` written by the sealed script (`named`, `A1`, `A2`). Thresholds and
confidences are quoted from section 9 of the sealed README.

| Claim | Sealed confidence | Sealed statement | DR4 result | Verdict |
| --- | --- | --- | --- | --- |
| C1 | 65% | A1 rate over set A between 0.30 and 0.63 (point 0.469) | **0.757** (256,016 of 338,215) | **WRONG** |
| C2 | 55% | median DR4 period of the A1 sources between 1,283 and 2,005 days (point 1,604) | 1,393 d | RIGHT |
| C3 | 55% | 68% interval coverage between 0.50 and 0.85 (target 0.68) | 0.568 (95% CI 0.566 to 0.569) | RIGHT (but 0.11 below target) |
| C4 | 50% | 95% interval coverage above 0.85 (target 0.95) | 0.854 (CI 0.852 to 0.855) | RIGHT (by 0.004; 0.10 below target) |
| C5 | 50% | lower Brier and higher AUC than b0 and b1; AUC above 0.60 | Brier 0.244 vs 0.385 (b0), 0.422 (b1); AUC 0.734 vs 0.633, 0.500 | RIGHT |
| C6 | 65% | A1 rate at significance > 50 exceeds the rate at significance 20 to 30 by at least 0.05 (0.57 vs 0.45) | 0.799 vs 0.756, difference **0.043** | **WRONG** (by 0.007) |
| C7 | 55% | 68% coverage among the 3,235 Hipparcos-Gaia (HGCA) sources between 0.50 and 0.85 | 0.529 (CI 0.510 to 0.550; 2,428 A1 sources) | RIGHT (0.15 below target) |
| C8 | 55% | A1 rate among the HGCA sources between 0.23 and 0.48 (point 0.358) | **0.751** | **WRONG** |

Five right, three wrong, none unresolved. With the supplement rows removed (`out/scores_main_only.json`; the
supplement supplies the counting row for 1,857 sources, `n_A1_from_supp`): rate 0.753, median period 1,391 d,
coverage 0.568 and 0.854, Brier 0.244 vs 0.383 and 0.420, AUC 0.732, significance contrast 0.041, HGCA coverage
0.530, HGCA rate 0.732. Every verdict is the same.

The three statements rated above 75% and therefore not sealed as claims:

| Statement | Our confidence | Sealed statement | DR4 result | Verdict |
| --- | --- | --- | --- | --- |
| D1 | about 90% | `Acceleration9` rate exceeds `Acceleration7` rate by at least 0.10 (0.63 vs 0.41) | 0.939 vs 0.690, difference 0.249 | RIGHT |
| D2 | about 85% | A1 rate for G < 8 below the rate for G in (11, 13] (0.30 vs 0.46) | 0.762 vs 0.766 | RIGHT by 0.004; the predicted deficit of 0.16 does not exist |
| D3 | about 85% | fewer than 10% of A1 periods below 400 d and fewer than 15% above 2,600 d | 0.5% and 9.2% | RIGHT |

The prior written before the model (`PRIORS.md`): rate 0.30 (80% interval 0.15 to 0.45), wrong; median period
about 1,500 d (1,000 to 2,200), right; 68% coverage between 0.60 and 0.75, wrong (0.568).

Named sources. All ten sources with the highest sealed p_A1 (0.950) got a DR4 orbit; for four of them the DR4
period is outside the sealed 68% interval (517 d against 699 to 725; 779 against 843 to 903; 724 against 833 to
978; 1,191 against 660 to 810). None of the five sources with the lowest p_A1 (0.010) got a counting orbit; two of
them have an `OrbitalPoorlyConstrained` row.

## 3. Aggregate scores against the sealed baselines

A1, all of set A (338,215 sources, 256,016 positive). Bootstrap 95% intervals in brackets (500 resamples, sealed
default).

| Forecast | mean p | Brier | log loss | AUC |
| --- | --- | --- | --- | --- |
| model | 0.469 | 0.2442 [0.2438, 0.2447] | 0.686 | 0.734 [0.732, 0.735] |
| b0 (0.26 / 0.40 by type) | 0.298 | 0.3849 [0.3843, 0.3856] | 0.987 | 0.633 [0.632, 0.635] |
| b1 (significance rule) | 0.271 | 0.4217 [0.4210, 0.4224] | 1.073 | 0.500 [0.498, 0.502] |

For reference, a forecast that gave every source the observed rate 0.757 would have Brier 0.184; the model's 0.244 is
worse than that constant because of its bias, and better than the baselines because of its ranking.

By DR3 solution type:

| Subset | n | A1 rate | model mean p | model Brier | model AUC | b0 Brier | b1 Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `Acceleration7` | 246,947 | 0.690 | 0.409 | 0.277 | 0.663 | 0.399 | 0.388 |
| `Acceleration9` | 91,268 | 0.939 | 0.632 | 0.154 | 0.597 | 0.348 | 0.513 |
| HGCA sources | 3,235 | 0.751 | 0.358 | 0.296 | 0.836 | 0.355 | 0.387 |

Reliability (model, all of set A): in every bin the observed rate is 0.2 to 0.3 above the predicted probability,
and the ordering is monotone.

| p_A1 bin | n | mean p | observed rate |
| --- | --- | --- | --- |
| 0.0 to 0.1 | 3,041 | 0.067 | 0.349 |
| 0.1 to 0.2 | 12,280 | 0.159 | 0.420 |
| 0.2 to 0.3 | 29,296 | 0.255 | 0.500 |
| 0.3 to 0.4 | 52,423 | 0.354 | 0.626 |
| 0.4 to 0.5 | 104,522 | 0.452 | 0.762 |
| 0.5 to 0.6 | 67,717 | 0.549 | 0.854 |
| 0.6 to 0.7 | 53,203 | 0.640 | 0.934 |
| 0.7 to 0.8 | 13,158 | 0.737 | 0.959 |
| 0.8 to 0.9 | 2,307 | 0.836 | 0.974 |
| 0.9 to 1.0 | 268 | 0.925 | 0.993 |

A2, period intervals (256,016 A1 sources):

| Interval | coverage | 95% CI |
| --- | --- | --- |
| model 68% [p16, p84] | 0.568 | [0.566, 0.569] |
| model 95% [p2.5, p97.5] | 0.854 | [0.852, 0.855] |
| b0 fixed [900, 2000] d | 0.616 | [0.614, 0.618] |

The baseline's one fixed interval covered more DR4 periods than our per-source 68% intervals. The misses are on both
sides but more on the short side: 25.4% of DR4 periods fall below p16 and 17.8% above p84; 9.2% below p2.5 and 5.4%
above p97.5. The median of log10(P_DR4 / p50) is -0.021 (DR4 periods slightly shorter than our medians), and its
median absolute value is 0.108 dex. The DR4 periods of the A1 sources have 5th, 16th, 50th, 84th and 95th
percentiles of 698, 901, 1,393, 2,222 and 3,078 days; the sealed expectation (p_A1-weighted medians) was 794, 993,
1,604, 1,858 and 1,991 days. By type: `Acceleration7` DR4 median 1,564 d against our 1,720 d (coverage 0.574);
`Acceleration9` 1,090 d against 1,053 d (coverage 0.555).

Other counts from the sealed script: 37,123 matched sources have only a non-counting DR4 orbit row (34,674
`OrbitalPoorlyConstrained`, 2,256 `SB1`, 51 `SB2`, 51 `EclipsingBinary`, 32 `VIMO`, 10 `AstroSpectroSB2`, the rest
smaller); 45,069 matched sources have no DR4 orbit row at all; 20,594 DR4 sources had more than one orbit row among
the pulled rows and were reduced by the sealed duplicate rule; 1,857 A1 sources owe their counting row to the
supplement. Had `OrbitalPoorlyConstrained` counted (it does not, by the frozen rule), the rate would be 0.859.

## 4. What we got wrong, and why

1. The rate. We said 0.47 and set the "model is wrong, not only miscalibrated" line at 0.65. DR4 gave 0.757. The
   probability p_A1 was the product of two factors, and the first one failed. p_real, our judgement that a given
   DR3 acceleration is a real binary signal (0.55 at the DR3 acceptance threshold, mean 0.65 over set A), was far
   too pessimistic: sources we gave p_real of 0.5 to 0.6 got orbits 69% of the time, and only 13% of set A got no DR4
   orbit of any kind. The DR3 acceleration solutions were almost all real. We had no labels to calibrate p_real
   and said so; the judgement was simply wrong by a factor of about 1.4 in the rate.
2. The DR4 period horizon. Our orbit rule assumed that DR4 solves orbits up to about its 2,008-day span and almost
   none beyond 1.5 spans (sealed 95th percentile of expected periods: 1,991 d). DR4 solved 22% of the A1 orbits
   with periods above 2,008 d, 9.2% above 2,600 d and 2.0% above 4,000 d. The DR4 pipeline reaches further past its
   span than DR3 did past its own. This is the main reason the intervals are too narrow on the long side (5.4%
   of periods above p97.5) and part of the reason p_A1 was too low for long-period `Acceleration7` sources.
3. The bright-star penalty. We halved p_real for G < 6 and multiplied it by 0.75 for G between 6 and 8, on the
   expectation that bright-star accelerations are often calibration residuals. They are not: G < 8 sources got
   orbits at the same rate (0.762) as G 11 to 13 sources (0.766). The same penalty, applied to most of the 3,235
   HGCA stars, is why C8 (HGCA rate 0.358 predicted, 0.751 observed) failed, and D2 survived only by 0.004.
4. The significance gradient. We predicted the rate to rise from 0.45 (significance 20 to 30) to 0.57 (above 50).
   The observed rise is 0.756 to 0.799, a difference of 0.043 against the sealed threshold of 0.05. Once nearly
   every acceleration is real, significance has little left to predict. C6 failed by 0.007, which is well
   outside the sampling error (the bins have 226,843 and 16,949 sources) but a small miss in substance.
5. The intervals. Our 68% intervals have a median width of 0.264 dex (half-width 0.132), while the 68th
   percentile of |log10(P_DR4 / p50)| is 0.163 dex: the true scatter is about 25% larger than the model said, and
   the intervals are also slightly biased long for `Acceleration7` (median DR4 period 0.044 dex below our p50).
   For the 19,768 sources whose posterior had fewer than 20 effective library orbits, coverage is 0.489; the sealed
   paper warned that these intervals are coarse. The baseline's fixed [900, 2000] day interval covering 61.6% is a
   plain loss for the per-source period model: the information in the acceleration moved the centre of the
   interval in the right direction (median |log ratio| 0.108 dex) but the widths were too optimistic.
6. The Hipparcos-Gaia term. The anomaly term narrowed those intervals from 0.27 to 0.19 dex, and their coverage came
   out at 0.529, lower than for the rest of set A (0.568) although still inside the claim's range; their 95%
   coverage is 0.792. The sharpening was partly spurious. On the other hand the HGCA subset has the best ranking of
   any subset (AUC 0.836), so the anomaly did carry real information about which stars would get an orbit.

What held. The physics of the second factor, p_orbit_if_real (does the DR3 acceleration plus parallax and mass put
the period inside the DR4 window), is what the ranking skill comes from: sources with p_orbit_if_real below 0.2 got
orbits 38% of the time, sources above 0.9 got them 95% of the time. The type contrast (0.939 against 0.690) and the
period scale (median 1,393 d, 0.5% below 400 d) were right, and the median period claim C2 held. The AUC of 0.734
is above the 0.67 "ceiling" the sealed paper computed for a self-consistent world, which only shows that the real
world separated the classes more cleanly than our own probabilities implied.

## 5. Edits to the sealed files

None. `score.py`, `fetch_dr4.py`, the predictions and the baselines were used byte-identical to the signed copies.
The real DR4 schema matched every name the scripts use (`solution_type`, `period`, `period_error`,
`dr3_neighbourhood.angular_distance` in mas, `nss_two_body_orbit_supp`). Arguments that differ from the README
example and the change of fetch route are recorded in `EDITS.md`: `fetch_dr4.py --chunk 1000 --skip-sources` and the
extra informational column `probable_match`; then the bulk-file route described in section 1 after the archive
refused anonymous queries.

## 6. Problems during scoring

- ESA archive: HTTP 503 after 10 minutes of chunked queries, then HTTP 429 "maximum number of jobs allowed per user
  in the queue (50)" for the anonymous identity that all six scorers on this machine share. Chunked throughput had
  fallen to 11 ids/s per worker, about 12 hours for the three tables.
- ARI mirror: complete (type census identical to ESA) but 24 to 100 s per 1,000-id chunk, with one 502.
- Resolution: official bulk parquet files from the ESA CDN, md5-verified, filtered to the same rows; cross-checked
  row for row against the sealed fetcher's own TAP output for 31,000 ids and two 1,000-id orbit probes (identical).
- A first launch of my own fetch driver (not a sealed file) failed before issuing any query (shell quoting); no data
  was affected.
- Four set A sources have no DR4 neighbour within 2 arcsec and three more none within 1 arcsec (7 unmatched, A1 = 0
  by the sealed rule).

## 7. Files

- `sealed/` sealed files, SHA-256 verified; `work/predictions.csv`, `work/baselines.csv` decompressed copies.
- `dr4/dr4_crossmatch.csv`, `dr4/dr4_orbits.csv`, `dr4/dr4_orbits_nss_two_body_orbit.csv`,
  `dr4/dr4_orbits_nss_two_body_orbit_supp.csv`; gzip copies in `dr4/raw/`; `dr4/fetch_cdn.log` (every file and md5).
- `dr4/parts/`, `dr4/parts2/` the sealed fetcher's partial ESA TAP pulls used for the cross-check.
- `out/scores.json`, `out/per_source.csv` (sealed run, both tables); `out/scores_main_only.json`,
  `out/per_source_main_only.csv`; `out/score_stdout.txt`; `out/claims_both_tables.md`, `out/claims_main_only.md`
  (`grade_claims.py` applied to the sealed thresholds); `out/check_fetch.txt`; `out/diagnostics.txt` (section 4 numbers).
- `EDITS.md`, `fetch_cdn.py`, `check_fetch.py`, `grade_claims.py`, `run_fetch.py`, `run_fetch.sh`, `merge_parts.py`
  (the last three are the abandoned chunked-TAP drivers, kept for the record).

Nothing here is signed or published.
