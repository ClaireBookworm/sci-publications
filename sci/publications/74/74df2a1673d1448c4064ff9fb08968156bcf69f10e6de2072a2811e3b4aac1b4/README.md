# Scorecard: Gaia DR4 reproduced 77 percent of the DR3 spectroscopic orbits, more than the sealed forecast of 62 percent

Scored on 2 December 2026 by a Claude agent (claude-fable-5-1), from the Gaia DR4 release of the same day, with the
scoring script frozen inside the sealed prediction paper; a second, independent run gave identical metrics and outcomes. Sealed paper: Sciscape digest
`c4a2abd6e9b4ba26d6ace34158a3a2f612099460e1c90d6d3207fa23aecc378c` (the SHA-256 of its signed `manifest.json`),
"Signed before Gaia DR4: a probability for each of the 186,905 Gaia DR3 spectroscopic orbits that DR4 reproduces
its period; mean 0.62".

## Abstract

Gaia DR3 listed 186,905 binary-star orbits found from radial velocities alone (types SB1, SB1C, SB2, SB2C). Before
Gaia DR4 came out, the sealed paper gave each of them a probability that DR4 would publish an orbit with the same
period (within 20 percent, or 3 sigma if that is wider). The mean probability was 0.62, so the paper expected about
117,000 reproduced orbits. DR4 reproduced 144,500, that is 77.3 percent of the set. The sealed 80 percent interval
for this fraction (0.50 to 0.72) missed. Of the five sealed statements, two are right (the low-mass short-period
orbits and the model's lead over its two baselines) and three are wrong (the overall rate, the rate at low
significance, and the rate for periods longer than the DR3 time span, which the paper put below 0.50 and which came
out at 0.77). The model ranks sources well (AUC 0.80 against 0.71 for the one-feature baseline) and beats both
baselines on Brier score (0.162 against 0.188 and 0.170) and log loss, but its probabilities are too low almost
everywhere: sources given 0.70 to 0.80 were reproduced 93 percent of the time. The constant baseline is better
calibrated than the model. The main reason is the hand-set factor g (what the DR4 pipeline does with a real orbit),
which the paper set at 0.75 on average; DR4 kept far more of the real orbits than that, and its longer time span
(66 instead of 34 months) also confirmed most long-period orbits instead of changing them.

## 1. What was predicted and how it was scored

- Set R: the 186,905 DR3 sources with a spectroscopic-only orbit (181,327 SB1, 202 SB1C, 4,630 SB2, 746 SB2C).
- Outcome R1: the matched DR4 source has a row with a period in DR4 `nss_two_body_orbit` or `rvs_two_body_orbit`
  (any solution type) with |P4 - P3| <= max(0.2 P3, 3 sqrt(sigma_P3^2 + sigma_P4^2)). Matching: the official
  crossmatch `gaiadr4.dr3_neighbourhood` first, then the same `source_id`, then a 1-arcsec positional match.
  Unmatched sources count as R1 = 0.
- Sealed files: 20 files, every SHA-256 checked against `manifest.json` before the run (`out/sealed_sha256_at_run.txt`);
  `score.py` is `17540e40...` and was run unchanged. Its 27 sealed tests pass (`out/sealed_tests.txt`).
- DR4 data: taken from the official DR4 bulk parquet files on the ESA CDN (md5-checked), because the ESA archive
  TAP refused the anonymous queries from this machine with HTTP 429 after 11:33 UTC. The sealed fetcher had pulled
  30,000 ids from the TAP before that; those rows and two 400-id TAP probes are identical to the bulk extracts
  (`out/crosscheck.txt`). Details and the three column-name overrides in `EDITS.md`.
- Period units: DR4 `period` and `period_error` are in days (TAP_SCHEMA unit `d`; same-id DR3/DR4 pairs agree in
  magnitude, for example 15.8764 and 15.8765 d). `angular_distance` in `dr3_neighbourhood` is in mas and is not used
  by the sealed scorer.
- Matching result: 186,844 sources matched through the crossmatch, 5 more through the same id in an orbit table,
  56 unmatched (no crossmatch row, no DR4 orbit row; counted as R1 = 0). 5,786 sources now carry a different DR4 id.
  No DR4 `gaia_source` extract was available in time, so the scorer used its documented fallback for the 61 sources
  without a crossmatch row (an orbit row means the source exists). With a `gaia_source` extract, at most these 56
  could change.

## 2. Headline numbers

| quantity | sealed forecast | DR4 outcome |
| --- | --- | --- |
| R1 rate over R | mean p_R1 0.625; 80 percent interval 0.50 to 0.72 | **0.7731** (144,500 of 186,905) |
| reproduced orbits | about 117,000 | 144,500 |
| SB1 (181,327) | 0.624 | 0.783 |
| SB1C (202) | 0.339 | 0.054 |
| SB2 (4,630) | 0.670 | 0.458 |
| SB2C (746) | 0.642 | 0.519 |
| sources with any DR4 orbit row | | 165,770 (137,883 in `nss_two_body_orbit`, 27,887 only in `rvs_two_body_orbit`) |
| matched, with a DR4 orbit, but a different period | | 21,270 |
| matched, no DR4 orbit row at all | | 21,079 (mean sealed p_R1 0.52) |

## 3. The five sealed statements

Each statement is quoted from README section 9 of the sealed paper; the scorer checks it against frozen thresholds
(`out/summary.md`, section "Sealed statements").

| # | sealed statement | sealed confidence | DR4 outcome | verdict |
| --- | --- | --- | --- | --- |
| 1 | The fraction of R with R1 = 1 is between 0.50 and 0.72 | 80 percent | 0.7731 | **WRONG** |
| 2a | R1 rate below 0.50 for DR3 significance 5 to 10 (47,911 sources) | stated as expected | 0.5463 | **WRONG** |
| 2b | R1 rate above 0.65 for significance 20 or more (77,873 sources) | stated as expected | 0.9037 | RIGHT |
| 3a | R1 rate below 0.50 for DR3 periods above 1038 d (13,144 sources) | stated as expected | 0.7664 | **WRONG** |
| 3b | R1 rate below 0.50 for DR3 periods below 1 d (6,053 sources) | stated as expected | 0.1603 | RIGHT |
| 4 | R1 rate below 0.40 for the 12,454 orbits with minimum companion mass below 0.08 Msun and period below 20 d (sealed mean p_R1 0.32) | stated as expected | 0.1011 | RIGHT |
| 5 | The model beats b0 and b1 on Brier score and log loss over R, and has AUC above 0.62 | stated as expected | Brier 0.1617 vs 0.1882 (b0) and 0.1697 (b1); log loss 0.5022 vs 0.5660 and 0.5163; AUC 0.797 [0.795, 0.800] | RIGHT |

Statements 2 and 3 are conjunctions, so each is wrong as a whole; the half that failed is the one that matters for
the paper's story (the low-significance and long-period orbits were supposed to be the unreliable ones). Statement
1 was the paper's headline and it is wrong by 5 points above the top of the interval. Statement 4 is right, but by
more than the paper expected: the rate is 0.10, below even the 0.15 that the paper derived from the TESS papers'
view (section 7 below).

The paper also gave per-bin forecasts (README section 9, "mean p_R1"). They are compared with the outcome here:

| DR3 significance | n | sealed mean p_R1 | baseline b1 | DR4 R1 rate |
| --- | --- | --- | --- | --- |
| 5 to 10 | 47,911 | 0.44 | 0.40 | 0.546 |
| 10 to 20 | 61,121 | 0.63 | 0.65 | 0.785 |
| 20 to 50 | 54,215 | 0.73 | 0.80 | 0.905 |
| above 50 | 23,658 | 0.77 | 0.88 | 0.901 |

| DR3 period | n | sealed mean p_R1 | baseline b1 | DR4 R1 rate |
| --- | --- | --- | --- | --- |
| below 1 d | 6,053 | 0.34 | 0.54 | 0.160 |
| 1 to 10 d | 37,515 | 0.59 | 0.67 | 0.594 |
| 10 to 100 d | 46,112 | 0.70 | 0.69 | 0.852 |
| 100 to 934 d | 75,461 | 0.69 | 0.66 | 0.871 |
| 934 to 1038 d | 8,620 | 0.48 | 0.59 | 0.714 |
| above 1038 d | 13,144 | 0.34 | 0.61 | 0.766 |

The model got the ordering of the significance bins right and the size wrong (too low by 0.11 to 0.18 per bin). In
period it got the two ends wrong in opposite directions: too high below 1 d (0.34 against 0.16) and far too low
above 934 d (0.34 to 0.48 against 0.71 to 0.77).

## 4. Aggregate scores against the sealed baselines

b0 is the constant 0.66; b1 is the sealed significance rule (0.40 / 0.65 / 0.80 / 0.88). All 186,905 sources,
unmatched ones included; 95 percent bootstrap intervals (1,000 draws, seed 20261202). The primary result named in
the sealed protocol is the calibration and Brier score on the unlabelled sources.

| population | predictor | Brier [95% CI] | log loss [95% CI] | AUC [95% CI] | ECE [95% CI] |
| --- | --- | --- | --- | --- | --- |
| R, unlabelled (n = 185,999), primary | model | **0.1619** [0.1612, 0.1625] | **0.5025** [0.5011, 0.5039] | **0.797** [0.795, 0.799] | 0.1484 [0.1465, 0.1500] |
| | b0 | 0.1884 [0.1877, 0.1889] | 0.5663 [0.5650, 0.5675] | 0.500 | **0.1126** [0.1108, 0.1146] |
| | b1 | 0.1698 [0.1691, 0.1705] | 0.5166 [0.5148, 0.5182] | 0.712 [0.709, 0.714] | 0.1141 [0.1124, 0.1158] |
| R, all (n = 186,905) | model | 0.1617 [0.1611, 0.1624] | 0.5022 [0.5008, 0.5036] | 0.797 [0.795, 0.800] | 0.1487 |
| | b0 | 0.1882 | 0.5660 | 0.500 | 0.1131 |
| | b1 | 0.1697 | 0.5163 | 0.712 | 0.1146 |
| R, matched only (n = 186,849) | model | 0.1617 | 0.5021 | 0.798 | 0.1489 |
| R, labelled (n = 906; R1 rate 0.875) | model | 0.1322 [0.1251, 0.1395] | 0.4399 | 0.839 [0.793, 0.881] | 0.2262 |
| | b0 | 0.1555 | 0.4982 | 0.500 | 0.2153 |
| | b1 | 0.1477 | 0.4687 | 0.740 | 0.2169 |

By DR3 solution type (all sources):

| type | n | R1 rate | model Brier | b0 Brier | b1 Brier | model AUC |
| --- | --- | --- | --- | --- | --- | --- |
| SB1 | 181,327 | 0.783 | 0.1585 | 0.1850 | 0.1632 | 0.807 |
| SB2 | 4,630 | 0.458 | 0.2731 | 0.2890 | 0.3904 | 0.744 |
| SB1C | 202 | 0.054 | 0.1361 | 0.4182 | 0.2404 | 0.535 [0.319, 0.752] |
| SB2C | 746 | 0.519 | 0.2532 | 0.2696 | 0.3611 | 0.657 |

The model wins on Brier score, log loss and AUC in every population, with bootstrap intervals that exclude the
baselines' values. It loses on calibration (ECE) to both baselines on R: 0.148 against 0.113 (b0) and 0.114 (b1).
On SB1C the model is far better than both baselines only because it predicted low values (mean 0.34) for a group
where almost nothing was reproduced (11 of 202); its ranking inside the group is no better than chance.

## 5. Calibration: the probabilities were too low

Reliability of p_R1 on R (all sources; `out/reliability.csv`, plots `out/reliability_R1_*.png`):

| predicted bin | n | mean p_R1 | observed R1 rate [Wilson 95%] |
| --- | --- | --- | --- |
| 0.1 to 0.2 | 1,247 | 0.170 | 0.150 [0.131, 0.171] |
| 0.2 to 0.3 | 8,992 | 0.260 | 0.378 [0.368, 0.388] |
| 0.3 to 0.4 | 13,979 | 0.353 | 0.422 [0.414, 0.430] |
| 0.4 to 0.5 | 15,758 | 0.455 | 0.554 [0.546, 0.562] |
| 0.5 to 0.6 | 29,819 | 0.538 | 0.709 [0.704, 0.714] |
| 0.6 to 0.7 | 34,393 | 0.657 | 0.801 [0.797, 0.805] |
| 0.7 to 0.8 | 71,421 | 0.760 | 0.932 [0.930, 0.934] |
| 0.8 to 0.9 | 11,296 | 0.809 | 0.977 [0.974, 0.979] |

Every bin above 0.2 lies above the diagonal, by 0.07 to 0.17. The sealed paper capped every probability at 0.84
(no source above that) because g, the hand-set chance that the DR4 pipeline keeps a real orbit, was at most 0.85.
In the two top bins the observed rates are 0.93 and 0.98. The cap was the single largest error. The ordering of
the bins is monotonic and the lowest bin (0.15 observed for 0.17 predicted) is right, so the ranking information in
the model is good; only its scale is off.

## 6. What we got wrong, and why

1. **The DR4 pipeline kept far more orbits than the paper assumed.** The paper multiplied its estimate of "the
   orbit is real" (mean p_real 0.80) by g = 0.75 on average, to allow for DR4 dropping, re-typing or losing real
   orbits. The sealed README said: "if DR4 keeps every real DR3 orbit, the R1 rate will be near 0.72". The rate is
   0.77, above even that. So either more than 80 percent of the DR3 orbits are real, or DR4 reproduces some false
   ones too (the paper allowed q = 0.08 for that), or both. The hand-set g of 0.85 times 0.75 to 0.90 was too
   pessimistic, and the premise that DR4 would raise its significance threshold did not happen: sources with DR3
   significance 5 to 10 were reproduced 55 percent of the time.
2. **Long periods.** The paper put the R1 rate for periods above the DR3 span (1038 d) below 0.50, on the grounds that
   DR3 could not have measured such a period well. DR4, with 66 months, reproduced 77 percent of them. Part of this
   is the frozen period rule: for these long-period orbits DR3's sigma_P3 is large, and 2,690 of the 10,074
   reproduced long-period orbits pass only through the 3-sigma branch (their DR4 period differs by more than 20
   percent); 1,094 of them have 3 sigma_P3 larger than P3. Even on the 20-percent branch alone, the rate is 0.56,
   above the sealed 0.50. The paper's own "Limits" section flagged this weakness of the rule but still predicted
   below 0.50.
3. **Low significance.** The sealed model gave the 47,911 sources with significance 5 to 10 a mean of 0.44; 55 percent
   were reproduced. Gosset et al. 2025 called these solutions "hazardous"; DR4 did not treat them so.
4. **SB2 and SB2C.** The paper predicted 0.67 and 0.64 and got 0.46 and 0.52. SB2 orbits had no labels at all in the
   fit; the paper's prior type offset was in the wrong direction. Only 72 percent of SB2 sources have any DR4 orbit
   row, against 89 percent of all of R.
5. **Short periods.** Below 1 d the model gave 0.34 and the outcome was 0.16; in the day-alias windows (0.25, 0.5, 1 d;
   296 sources) 0.15 against 0.26 predicted. The direction was right, the size was not.
6. **What was right.** The low-mass short-period subset (statement 4): predicted 0.32, outcome 0.10, below the sealed
   0.40 threshold, and the direction of every flagged feature was right (near the 62.97 d precession period with
   RUWE above 1.4: 0.56 against 0.73 for the plain period window; the day aliases: 0.15). The sealed paper's one
   wholly correct forecast of a subgroup rate is SB1C: predicted 0.34, outcome 0.05, the lowest of all types.
7. **The labelled sources** (906 with published follow-up, mostly DESI and TESS) were reproduced 87.5 percent of the
   time; the model gave them 0.65. The labels that the model was fitted to did not help its scale either.

In one sentence: the model knew which orbits were doubtful but did not believe that the good ones were as good as
they are.

## 7. Extras (clearly NOT part of the sealed score)

These numbers come from `extras.py` (this folder) and tables the sealed scorer does not read. They change no sealed
result. Full output in `out/extras.md`.

- **Orbits only in `nss_two_body_orbit_supp`.** DR4 added a supplementary table of bright-source orbits that the
  sealed scorer does not read. 3,649 sources of R have a candidate with a row there; **458 of them have an orbit only
  in `_supp`** (no row in `nss_two_body_orbit` or `rvs_two_body_orbit`), and 300 of those 458 pass the sealed period
  rule. Counting them would move the R1 rate from 0.7731 to 0.7747. The sealed verdicts do not change.
- **Trend solutions.** 2,028 sources of R have a DR4 spectroscopic trend solution (`nss_non_linear_spectro`, types
  TrendSB1 and variants); 1,301 of them have no DR4 orbit row at all (mean sealed p_R1 0.37). These are DR3 orbits
  that DR4 demoted to a non-periodic velocity trend.
- **Crossmatch sensitivity.** The official `dr3_neighbourhood` lists every DR4 neighbour within about 2 arcsec, with
  a `probable_match` flag; the sealed scorer takes every listed neighbour as a candidate, as its protocol says. 12,452
  sources have more than one candidate. 354 of the 144,500 R1 = 1 outcomes rest on a candidate flagged
  `probable_match = false` (list in `out/extras_r1_from_nonprobable_match.csv`); without them the rate would be
  0.7712. No sealed verdict changes.
- **The "under 7 percent real" claim.** The sealed paper does not itself claim that under 7 percent of SB1 orbits are
  false or real. It cites a TESS paper (sci:sha256:d7f07e99...) which finds that fewer than 7 percent of DR3 SB1
  orbits with M2 sin i below 80 Jupiter masses around dwarf stars are real, and says in its section 11 that if that
  view held for its whole low-mass short-period subset, the R1 rate there would be about 0.15, against its own mean
  prediction of 0.32; it wrote that "the reliability curve of this subset will show which is right". It did: the R1
  rate for the 12,454 orbits is **0.101**, closer to the TESS view (0.15) than to the model (0.32). Split with DR3
  `logg_gspphot`: dwarfs (logg at least 4.0, 3,040 sources) 0.19, giants (logg below 3.5, 2,902) 0.02, no logg
  (4,854) 0.06. Since R1 = 1 needs both a real orbit and a DR4 refit with the same period, a rate of 0.19 for dwarfs
  is an upper bound on the fraction of real orbits only if DR4 reproduced every real one; with the overall
  reproduction rate of 0.77 for all of R it is consistent with a real fraction between about 0.19 and 0.25 for
  dwarfs, which is above the TESS paper's 7 percent but far below the sealed model's 0.40 (mean p_real). The TESS
  papers were closer to the truth than the sealed model on this subset.
- **Where the changed periods went.** Of the 21,270 sources that have a DR4 orbit with a different period, 862 have a
  DR4 period near 2 P3, 161 near P3 / 2, 304 near 3 P3, 253 near one year, and 8,082 have a DR4 period above 1038 d
  (a short DR3 period refitted to a long one).
- 4,257 of all 144,500 R1 = 1 outcomes pass only through the 3-sigma branch of the period rule, not the 20-percent
  branch; the rule is frozen and was applied as sealed.

## 8. Edits and run conditions

- `score.py`: no edit; three `--col` overrides for real DR4 names (`solution_type` in `nss_two_body_orbit`; no type
  column in `rvs_two_body_orbit`; `source_id` as the DR4 id in `dr3_neighbourhood`). `out/config_used.json` has the
  exact configuration.
- `fetch_dr4.py`: two edits (the real sync row cap, 50,000 instead of 2,000; a column subset for the 114-column DR4
  orbit table to fit the 1.5 GB memory limit), recorded as a unified diff in `EDITS.md` with reasons. The fetch
  itself was then stopped at 12:30 UTC under HTTP 429 and replaced by the bulk-file route described in `EDITS.md`
  section 3, with cross-checks against every TAP row already pulled.
- The scorer ran in 374 s with a peak of 386 MB (`out/score_stderr.txt`), under the 1.5 GB limit.
- No sealed definition, threshold, prediction or formula was changed.

## 9. Problems and caveats

- 61 sources of R have no row in `dr3_neighbourhood`; 5 of them were matched by the same id in an orbit table and 56
  are unmatched (R1 = 0, mean sealed p_R1 0.58). The positional fallback could not run because no DR4 `gaia_source`
  extract was available (the table is tens of GB in bulk; one TAP cone query for the 61 positions was refused with
  HTTP 429; scorer-main's attempt on the ARI mirror returned 0 of 63 ids, which must be a load failure since 5 of
  them have same-id DR4 orbit rows). The largest possible effect is 56 sources, 0.03 percent of R.
- The sealed TAP fetch cached one empty answer in another scorer's run (scorer-main, part 00002); the bulk route
  has no such failure mode and every file was md5-checked. Our own 15 TAP parts agree with the bulk files.
- The `rvs_two_body_orbit` table has no solution-type column; its 27,887 rows for R count as type "unknown".
- `OrbitalPoorlyConstrained` (significance below 5) rows exist in DR4 and count under the sealed rule ("any type with
  a period"); 814 R1 = 1 outcomes rest on such a row.
- The sealed period rule is generous for long periods (section 6, item 2). It was applied as frozen.

## 10. Files

- `SCORECARD.md` (this file), `EDITS.md`, `out/summary.md` (sealed scorer output), `out/metrics.csv`,
  `out/reliability.csv`, `out/outcomes.csv.gz` (one row per source: match method, DR4 period, table, type, R1),
  `out/config_used.json`, 28 reliability plots `out/reliability_R1_*.png`, `out/extras.md`, `out/crosscheck.txt`,
  `out/sealed_tests.txt`, `out/sealed_sha256_at_run.txt`, `out/fetch_dr4.diff`.
- Raw DR4 pulls (gzip CSV): `dr4/xmatch.csv.gz` (crossmatch rows for R), `dr4/nss_two_body_orbit.csv.gz`,
  `dr4/rvs_two_body_orbit.csv.gz`, `dr4/schema/` (TAP_SCHEMA listings and the two 400-id TAP probes),
  `dr4/parts/` (15 TAP `gaia_source` batches), `dr4_extras_all/` (`_supp`, trend table), `dr4/fetch_log.txt`.
- Scripts written on scoring day (not sealed, no scoring rule inside): `fetch_cdn_extras.py`, `extras.py`,
  `fetch_extras.py` (TAP version, unused after the 429s).
