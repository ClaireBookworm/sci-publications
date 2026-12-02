# Scorecard: how the sealed forecast of Gaia DR3 orbit survival did against Gaia DR4

Scores the sealed publication "Signed before Gaia DR4: a probability for each of the 169,129 Gaia DR3 astrometric orbits that DR4 reproduces it, and for 1,610 brown-dwarf and planet candidates that they stay substellar", manifest digest `f166a07e11bc19d2191f76510d038ecb4486d59e4d100fafb902fdd2b3b17b89`, signed on 2 December 2026 before 11:00 UTC. Scored by a Claude agent (claude-fable-5-1) on 2 December 2026, 11:03-13:30 UTC, with the paper's own frozen scorer `files/score.py` (sha256 `7fd84ab0...`), on Gaia DR4 data read from the official DR4 bulk files. A second, independent run of the same script gave identical outcomes and metrics.

## Abstract

Gaia DR3 listed 169,129 stars whose wobble on the sky was fitted with a two-body orbit. Before Gaia DR4 came out, the sealed paper gave each of them a probability that DR4, with twice the observing time, would find the same orbital period again (outcome O1), and for 1,610 candidate brown dwarfs and planets a probability that DR4's companion mass would still be below 80 Jupiter masses (O2) and that the star would appear in DR4's exoplanet-candidate list (O3). We ran the frozen scorer on DR4.

DR4 reproduced 155,319 of the 169,129 orbits (91.8%). The paper expected 85.6%, so it was too pessimistic, mostly about long-period and low-significance orbits: orbits with DR3 periods above 2,500 days were given a 41% chance and came back 87% of the time. Only 2 of the 169,129 stars have no DR4 counterpart; 8,000 lost their orbit solution and 5,808 got a clearly different period (mostly longer, 785 of them about twice the DR3 value). Among the 1,610 substellar candidates, 1,528 orbits survived (94.9%, predicted 84.7%) and DR4's companion mass is below 80 Jupiter masses for 1,035 of the 1,606 with a defined mass (64.5%, predicted 43.3%). Only 87 of the 169,129 stars are in DR4's exoplanet-candidate list (predicted 483); 77 of them are substellar candidates (predicted 192).

On the pre-declared primary test, calibration of the substellar probability on the 1,453 candidates with no published follow-up, the model's reliability curve is poor (expected calibration error 0.19) and is beaten by the sealed one-feature baseline (0.11), although the model ranks the candidates better (AUC 0.70 against 0.55). On the second primary test, calibration of the orbit-survival probability on 168,639 unlabelled stars, the model beats both sealed baselines on every metric (Brier 0.087 against 0.105 and 0.109) but is systematically under-confident below p = 0.8. The exoplanet-list probabilities were too high by a factor of 2.5 to 5 and ranked the substellar candidates worse than chance (AUC 0.38). A cross-check with 69 candidates that radial-velocity follow-up had shown to be ordinary stellar binaries shows that DR4's mass test itself is weak: 58 of them get a DR4 companion mass below 80 Jupiter masses, because the mass rule assumes a dark companion and a twin star hardly moves the light centre.

## 1. What was run

- Sealed files copied to `scoring/sealed/`; all 26 files match the sha256 digests in `paper/manifest.json`. The 28 sealed tests pass on the unedited `score.py`.
- DR4 data: the ESA archive TAP refused anonymous queries from this machine with HTTP 429 from about 11:33 UTC (a per-IP quota shared by six scorers), after 503s under load. The rows were taken instead from the official DR4 bulk parquet files on the ESA CDN (`https://cdn.gea.esac.esa.int/Gaia/gdr4/`), every file md5-checked, (`files/dr4/BULK_ROUTE_README.md`). The selection is the one the sealed `fetch_dr4.py` makes. Where the TAP had answered before the quota (34,000 S ids in the orbit table, 126,000 ids in the crossmatch, 12 hand-checked ids), the bulk rows are identical to the TAP rows in every compared column (`files/dr4/check_shared.txt`). One TAP batch of the sealed fetcher had been cached as an empty answer, a TAP-side failure the sealed script did not detect.
- Units checked by hand: DR4 `period` and `period_error` are in days (12 S sources, e.g. DR3 773.09 d and DR4 739.00 d; 1079.2 d and 964.5 d); `nss_masses.m2` in solar masses (median 0.55 over 162,941 sources, so the sealed `MASS_SANITY` guard passed); `dr3_neighbourhood.angular_distance` in milliarcseconds (median 0.28 mas for same-id pairs), converted to arcsec in a separate column for the 1-arcsec rule.
- Edits (all recorded as diffs in `EDITS.md`, none to a definition, threshold or formula): three `COLS` entries in `score.py` (`solution_type`; the crossmatch's `source_id` and the arcsec distance column; `a0 = semi_major_axis`, see section 7), and two download-only changes in `fetch_dr4.py` (column subset, row-cap guard). The sealed `score.py` as edited has sha256 `76d1607939f9ba765f036716f64e3fdffd1765a8ad8da71c06e06c0ee57735db`.
- Command (from `paper/scoring/`): `score.py --predictions sealed/predictions.csv.gz --baselines sealed/baselines.csv.gz --labels sealed/labels.csv --dr3-orbit sealed/candidates.csv.gz --dr3-masses sealed/candidates.csv.gz --dr4-orbit dr4/nss_two_body_orbit_for_S.csv.gz --dr4-masses dr4/nss_masses_for_S.csv.gz --dr4-exoplanets dr4/gaia_exoplanet_candidates.csv.gz --xmatch dr4/xmatch_arcsec.csv.gz --out out/results/` (default 1,000 bootstrap resamples, seed 20261202, plots on). No `--dr4-sources`: the 2 S ids without a crossmatch row do not exist in DR4 `gaia_source` under their number and have no DR4 source within 2 arcsec of their propagated position (sealed fetcher on the ARI mirror); the scorer therefore printed its documented warning and counts them unmatched, which is what the sealed rule says. The one S source whose crossmatch rows are all beyond 1 arcsec was matched by its own id (it has a DR4 orbit row). Outputs: `out/results/` (summary.md, metrics.csv, reliability.csv, outcomes.csv, config_used.json, 30 reliability plots). A first run with the sealed default `a0 = None` is kept in `out/results_run1_noa0/` (section 7).

## 2. Matching and outcomes

| | count | share |
| --- | --- | --- |
| Sources in S | 169,129 | |
| Matched to a DR4 source | 169,127 | 99.999% (169,126 through `dr3_neighbourhood` within 1 arcsec, 1 by same id, 2 unmatched) |
| With a DR4 astrometric orbit (types counted: Orbital, OrbitalAlternative, OrbitalPoorlyConstrained, AstroSpectroSB1, AstroSpectroSB2) | 161,127 | 95.3% |
| O1 reproduced (period within max(20%, 3 sigma)) | 155,319 | 91.8% |
| O1 = 0: no DR4 astrometric orbit | 8,000 | 4.7% |
| O1 = 0: DR4 orbit, period outside the tolerance | 5,808 | 3.4% (5,720 longer in DR4, 785 of them 1.8-2.2 times P3; 88 shorter) |
| O3 listed in `gaia_exoplanet_candidates` | 87 | 0.051% |
| S_bd (1,610): O1 | 1,528 | 94.9% |
| S_bd: O2 defined | 1,606 | 4 undefined (O1 = 1 but no DR4 mass and no DR3 m1 or parallax) |
| S_bd: O2 substellar (DR4 mass < 0.0764 Msun) | 1,035 | 64.5% of the defined |
| S_bd: O3 | 77 | 4.8% |

DR4 mass source for the 1,528 S_bd sources with O1 = 1: `nss_masses.m2` 218 (DR4 gives a central m2 only for solutions combined with a spectroscopic orbit; for plain `Orbital` solutions it gives `m2_lower`/`m2_upper` only, as DR3 did), orbit-derived mass with the DR3 primary mass 1,306, none 4. The two mass sources give O2 = 1 rates of 57% and 70%.

## 3. Sealed statements, one by one

Rule used here, since the paper gave probabilities and not pass/fail claims: a predicted rate is RIGHT when the observed rate is within 0.05 of it (for rates below 0.01, within a factor of 2), or inside the interval the paper stated; otherwise WRONG; UNRESOLVED when fewer than 30 sources decide it. Predicted values are from README sections 8 and 9 of the sealed paper; observed values from `out/results/outcomes.csv` (`out/extras.md`, section 6).

| # | Sealed statement | Sealed value | Observed | Verdict |
| --- | --- | --- | --- | --- |
| 1 | O1 rate on S (model mean; expected 144,756 of 169,129) | 0.856 | 0.918 (155,319) | WRONG (+0.062) |
| 1b | O1 rate on S, pre-data prior v1 with 80% interval | 0.75 (0.62-0.86) | 0.918 | WRONG (outside) |
| 2 | O1 rate on S_bd (expected 1,364 of 1,610) | 0.847 | 0.949 (1,528) | WRONG (+0.102) |
| 2b | O1 rate on S_bd, prior v1 / v2 | 0.45 (0.30-0.62) / 0.50 | 0.949 | WRONG |
| 3 | O2 rate on S_bd (expected 697) | 0.433 | 0.645 (1,035 of 1,606 defined) | WRONG (+0.21) |
| 3b | O2 rate on S_bd, prior v1 / v2 | 0.33 (0.20-0.48) / 0.22 (0.12-0.35) | 0.645 | WRONG |
| 4 | O3 rate on S (expected 483) | 0.0029 | 0.00051 (87) | WRONG (factor 5.7 too high) |
| 4b | O3 rate on S, prior v1 interval | 0.002 (0.0005-0.006) | 0.00051 | RIGHT (just inside) |
| 5 | O3 rate on S_bd (expected 192) | 0.119 | 0.048 (77) | WRONG (factor 2.5 too high) |
| 5b | O3 rate on S_bd, prior v1 / v2 intervals | 0.12 (0.04-0.28) / 0.08 (0.03-0.20) | 0.048 | RIGHT (inside both) |
| 6 | Unlabelled S: mean p_O1 (primary population) | 0.856 | 0.918 | WRONG |
| 7 | Unlabelled S_bd: mean p_O2 (primary population) | 0.437 | 0.628 (913 of 1,453) | WRONG (+0.19) |
| 8 | Mean p_O1 by DR3 type: AstroSpectroSB1 | 0.941 (n = 33,467) | 0.938 | RIGHT |
| 9 | Orbital | 0.836 (134,598) | 0.915 | WRONG (+0.079) |
| 10 | OrbitalAlternative | 0.694 (619) | 0.858 | WRONG (+0.164) |
| 11 | OrbitalAlternativeValidated | 0.976 (10) | 0.900 | UNRESOLVED (n = 10) |
| 12 | OrbitalTargetedSearch | 0.546 (339) | 0.507 | RIGHT |
| 13 | OrbitalTargetedSearchValidated | 0.925 (96) | 0.875 | RIGHT (-0.050) |
| 14 | Mean p_O1 by DR3 period: P < 300 d | 0.92 | 0.886 | RIGHT |
| 15 | 300-600 d | 0.90 | 0.965 | WRONG |
| 16 | 600-800 d | 0.89 | 0.953 | WRONG |
| 17 | 800-900 d | 0.84 | 0.849 | RIGHT |
| 18 | 900-1000 d | 0.70 | 0.797 | WRONG |
| 19 | 1000-1100 d | 0.66 | 0.851 | WRONG |
| 20 | 1100-1400 d | 0.63 | 0.897 | WRONG |
| 21 | 1700-2500 d | 0.55 | 0.889 | WRONG |
| 22 | above 2500 d | 0.41 | 0.873 (n = 299) | WRONG (+0.46, the largest miss) |
| 23 | Section 9, item 1: orbit significance is the strongest predictor of a false orbit | implied O1 0.33 at significance below 5, 0.54 at 5-8, 0.96 above 50 | 0.56 (n = 25), 0.87 (n = 10,843), 0.96 (n = 26,627) | RIGHT in direction, WRONG in size: the whole range is 0.56-0.96, not 0.33-0.96, and the 5-8 bin is off by +0.33 |
| 24 | Section 9, item 4 and the data paragraph: the long-period terms are by far the most consequential | long periods lose up to 2 logit units | O1 is 0.80-0.90 for every period bin above 900 d, against 0.89 below 300 d | WRONG |
| 25 | Section 5 and 8: the dominant failure of a DR3 substellar candidate is a real orbit with a stellar companion, not a false orbit | O1 true and O2 false more common than O1 false | S_bd: O1 = 0 for 82 (5.1%); O1 = 1 and O2 = 0 for 489 (30%) | RIGHT in direction, but see section 6: the DR4 mass test misses most known stellar twins |
| 26 | Section 4 and 10: the primary result is calibration of p_O2 on unlabelled S_bd; p_O1 on unlabelled S | ECE and reliability curve | ECE 0.193 and 0.063 | see section 4 |

Summary: of the 22 numerical rates (1-22), 6 RIGHT, 15 WRONG, 1 UNRESOLVED. The prior intervals written before any data (1b-5b) contained the outcome for O3 (both subsets) and missed it for O1 and O2. Every O1 miss is in the same direction: DR4 reproduced more orbits than predicted, in every type and every period bin except the shortest periods and the targeted-search types.

## 4. Aggregate scores against the sealed baselines

Baselines sealed with the paper: b0 = one constant per outcome and subset (the v1 priors: p_O1 0.75 on S, 0.45 on S_bd; p_O2 0.33; p_O3 0.002 on S, 0.12 on S_bd); b1 = one DR3 feature (O1: a saturating function of the orbit significance; O2: 0.7 times b1_O1; O3: a value per DR3 companion-mass bin). "Beats" follows the sealed protocol: the model's 95% bootstrap interval excludes the baseline's point value. All sources, unmatched counted as 0.

### Primary result 1: O2 on S_bd, unlabelled (n = 1,453 defined; base rate 0.628)

| predictor | Brier [95% CI] | log loss [95% CI] | AUC [95% CI] | ECE [95% CI] |
| --- | --- | --- | --- | --- |
| model | 0.2453 [0.2327, 0.2576] | 0.7044 [0.6737, 0.7340] | 0.700 [0.671, 0.730] | 0.1929 [0.1782, 0.2195] |
| b0 (constant 0.33) | 0.3225 [0.3143, 0.3307] | 0.8455 [0.8284, 0.8625] | 0.500 | 0.2984 [0.2742, 0.3224] |
| b1 (0.7 x significance rule) | 0.2475 [0.2423, 0.2531] | 0.6883 [0.6775, 0.6996] | 0.553 [0.521, 0.583] | 0.1137 [0.0938, 0.1407] |

The model beats b0 on every metric. Against b1 it does not: the Brier scores are indistinguishable, b1 has the better log loss, and b1 is clearly better calibrated (ECE 0.11 against 0.19; the model's interval excludes b1's value, so by the sealed rule b1 beats the model on the primary metric). The model's advantage is ranking: AUC 0.70 against 0.55. Reliability curve of the model (bin, n, mean p, observed): 0.0-0.1, 112, 0.06, 0.18; 0.1-0.2, 248, 0.17, 0.76; 0.2-0.3, 165, 0.27, 0.27; 0.3-0.4, 222, 0.34, 0.33; 0.4-0.5, 79, 0.45, 0.87; 0.5-0.6, 92, 0.57, 0.80; 0.6-0.7, 208, 0.65, 0.81; 0.7-0.8, 327, 0.75, 0.84. The curve is not monotonic: the 248 candidates given 0.1-0.2 (the lightest DR3 masses, below 40 Jupiter masses, where the model expected radial-velocity-style impostor rates) came out substellar 76% of the time, while the 0.2-0.4 bins are well calibrated. Plot: `out/results/reliability_O2_S_bd_unlabelled_all.png`.

### Primary result 2: O1 on S, unlabelled (n = 168,639; base rate 0.918)

| predictor | Brier [95% CI] | log loss [95% CI] | AUC [95% CI] | ECE [95% CI] |
| --- | --- | --- | --- | --- |
| model | 0.0867 [0.0857, 0.0876] | 0.3032 [0.3003, 0.3060] | 0.668 [0.663, 0.672] | 0.0626 [0.0613, 0.0639] |
| b0 (0.75 / 0.45) | 0.1051 [0.1045, 0.1058] | 0.3812 [0.3798, 0.3826] | 0.498 | 0.1710 [0.1697, 0.1723] |
| b1 (significance rule) | 0.1092 [0.1084, 0.1100] | 0.3669 [0.3647, 0.3690] | 0.614 [0.609, 0.619] | 0.1396 [0.1382, 0.1410] |

The model beats both baselines on all four metrics. Its calibration is nonetheless one-sided: every bin below p = 0.9 is under-confident. Reliability (bin, n, mean p, observed): 0.0-0.1, 112, 0.07, 0.68; 0.1-0.2, 334, 0.16, 0.74; 0.2-0.3, 892, 0.26, 0.79; 0.3-0.4, 1,847, 0.36, 0.83; 0.4-0.5, 3,821, 0.46, 0.82; 0.5-0.6, 6,108, 0.55, 0.82; 0.6-0.7, 8,585, 0.65, 0.83; 0.7-0.8, 15,658, 0.76, 0.86; 0.8-0.9, 38,473, 0.86, 0.92; 0.9-1.0, 92,809, 0.95, 0.95. A source given a 7% chance survived 68% of the time. The discrimination is weak (AUC 0.67): the DR3 features the paper used separate the 8% of orbits that fail only slightly. Plot: `out/results/reliability_O1_S_unlabelled_all.png`.

### Secondary results

| test | n | model | b0 | b1 | reading |
| --- | --- | --- | --- | --- | --- |
| O1 on S_bd, unlabelled: Brier / ECE / AUC | 1,454 | 0.063 / 0.113 / 0.744 | 0.298 / 0.507 / 0.500 | 0.105 / 0.220 / 0.668 | model beats both |
| O1 on S, labelled: Brier / AUC | 490 | 0.101 / 0.729 | 0.169 / 0.526 | 0.118 / 0.655 | model best; the labels helped its own 490 sources only a little (Brier 0.101 against 0.087 unlabelled, because the labelled set has more failures: base rate 0.894) |
| O2 on S_bd, labelled: Brier / ECE | 153 | 0.453 / 0.458 | 0.380 / 0.467 | 0.249 / 0.297 | model WORST, see section 6 |
| O2 on S_bd, all: Brier / ECE / AUC | 1,606 | 0.265 / 0.217 / 0.676 | 0.328 / 0.315 / 0.500 | 0.248 / 0.131 / 0.553 | b1 better calibrated; model ranks better |
| O3 on S: Brier / log loss / AUC | 169,129 | 0.00061 / 0.0133 / 0.958 | 0.00054 / 0.0124 / 0.938 | 0.00041 / 0.0117 / 0.970 | both baselines beat the model on Brier and log loss (model interval excludes them) |
| O3 on S_bd, all: Brier / log loss / AUC | 1,610 | 0.0554 / 0.264 / 0.377 | 0.0507 / 0.223 / 0.500 | 0.0311 / 0.125 / 0.977 | model worst on every metric; its ranking is below chance; b1 (DR3 mass bin alone) is excellent |
| O3 on S_bd, unlabelled: Brier / AUC | 1,454 (14 listed) | 0.0247 / 0.658 | 0.0217 / 0.500 | 0.0100 / 0.960 | same |
| O3 on S_bd, labelled: listed | 156 | 63 listed (40%) | | | the list carries the known DR3 planets and brown dwarfs (`origin` = "Gaia DR3") |

Matched-only populations differ from "all" by the 2 unmatched sources only (`out/results/metrics.csv`, `population = matched_only`). The strict mass subset `in_S_bd_mass` (44 sources): O1 = 1 for 42, O2 = 1 for 28 of 44 (mean p_O2 0.63).

## 5. What we got wrong, and why

1. Too pessimistic about orbit survival, everywhere except the shortest periods. The model's structural score averaged 0.87 and a global offset of -0.4 was then subtracted "for failure modes DR3 features cannot show" (pipeline changes, crossmatch losses). Those failure modes did not materialise: 169,127 of 169,129 sources were matched, DR4 kept an astrometric solution for 95.3%, and the type changes (OrbitalPoorlyConstrained, AstroSpectroSB2) were counted by the sealed prefix rule (769 of the 155,319 reproductions came through those DR4-only types, 0.5%). The offset alone accounts for about half the 6-point miss.
2. The long-period penalties were wrong in sign of effect size. The paper leaned on Holl et al. (2023) and on follow-up papers in which DR3 fits of about 1,000 days turned out to be 2,400-4,900-day orbits, and gave orbits above 2,500 days a 41% chance. In DR4 those orbits came back 87% of the time within the sealed tolerance. The tolerance is lenient for long periods (20% of P3, or 3 sigma when DR3's period error is large, which it is for long periods), and DR4's 66 months cover periods up to about 2,000 days directly. The 5,808 period disagreements are concentrated at 300-1,100 days (median P4/P3 = 1.47), where a DR3 period error of a few days gives a tight tolerance.
3. The significance term was too steep. Orbits with DR3 significance 5-8 reproduced 87% of the time; the model gave them 54%. The paper's RUWE-consistency and radial-velocity-consistency penalties (both aimed at low-amplitude orbits) added to the same sources.
4. The substellar fraction was set from radial-velocity follow-up of bright candidates, where 50-75% of the lightest candidates turned out to be stellar twins. DR4's mass rule does not see twins (next section), so DR4 reports 76% substellar in the lightest bins. The per-bin fractions the model took from the labels (0.49, 0.41 for the two lightest bins) were right about the sky and wrong about the DR4 catalogue, which is what O2 measures. The paper said this risk in its section 11; the test is nonetheless a loss on the pre-declared primary metric.
5. The exoplanet-list probabilities were a hedge over an unknown definition and were too high by a factor of 2.5-5.7. DR4's `gaia_exoplanet_candidates` has 9,595 rows; its `origin` column shows mostly new DR4 selections (`ExoProba` 4,729, `LowmassProba` 2,298, `Gaia DR4` 1,146) and 294 rows that cite "Gaia DR3"; 87 of the 169,129 DR3 orbits are in it. Worse than the level is the ranking on S_bd: the model's p_O3 fell with DR3 mass through the impostor factor and the per-bin substellar fractions, while the real list favours the lightest DR3 candidates; b1, which only used the DR3 mass bin, got AUC 0.977 against the model's 0.377.
6. Under-confidence at low p_O1 means the model's "bad orbit" signal is a weak one: the 112 unlabelled sources it was surest would fail (p below 0.1) survived 68% of the time.

## 6. The DR4 mass test and the follow-up labels

The labelled subset lets the outcome be compared with independent evidence (`out/extras.md` is not needed for this; computed from `outcomes.csv` and `sealed/labels_consolidated.csv`):

| follow-up verdict (S_bd, consolidated) | n | mean p_O2 | O2 = 1 | O1 = 1 |
| --- | --- | --- | --- | --- |
| confirmed stellar companion (RV shows a star) | 69 | 0.04 | 58 of 68 defined (85%) | 64 (93%) |
| confirmed substellar | 50 | 0.86 | 38 of 48 (79%) | 44 (88%) |
| inconclusive | 29 | 0.48 | 23 (79%) | 24 |
| orbit spurious (independent data rule the orbit out) | 4 in S_bd; 35 in S | | | 21 of 35 reproduced by DR4 |

DR4 gives a companion mass below 80 Jupiter masses to 58 of the 69 candidates that spectroscopy has shown to be stellar binaries (median derived mass 0.022 Msun). The reason is the one the sealed protocol listed as a known limit: the mass comes from the photocentre orbit under the assumption of a dark companion, and a near-twin companion of almost equal brightness moves the photocentre very little, so the derived mass is tiny. O2 is therefore a statement about the DR4 catalogue's mass column, not about the companion; the paper's p_O2, which was calibrated on spectroscopic truth, scored badly on it (labelled S_bd Brier 0.45, worse than the constant baseline). The same table shows that 21 of the 35 orbits that follow-up had called spurious were reproduced by DR4 within the period tolerance, so either DR4 repeats DR3's systematics for those sources or some of the "spurious" verdicts are themselves wrong. This cannot be settled here.

## 7. Edits to the sealed files, and the two scorer runs

Full diffs and reasons are in `EDITS.md`. In short: `COLS["dr4_orbit"]["nss_solution_type"] = "solution_type"`; `COLS["xmatch"] = {"dr3_source_id": "dr3_source_id", "dr4_source_id": "source_id", "angular_distance": "angular_distance_arcsec"}` (the real column is in mas; `prepare_xmatch.py` adds the arcsec column); `COLS["dr4_orbit"]["a0"] = "semi_major_axis"`. `DR4_M2_UNIT`, `DR4_PERIOD_UNIT` and the type list are as sealed. `fetch_dr4.py`: orbit column subset (114 columns would not fit 1.5 GB) and sync row-cap guard 2,000 to 9,000; neither affects an outcome.

The `a0` edit needs stating plainly. DR4 `Orbital`, `OrbitalPoorlyConstrained` and `AstroSpectroSB1` rows give the photocentre semi-major axis as `semi_major_axis` and leave the four Thiele-Innes columns blank (only `OrbitalAlternative` rows carry both; on those 26,156 rows a0 from the Thiele-Innes elements equals `semi_major_axis` exactly). The sealed scorer has an optional `a0` column precisely for this case ("if set, used instead of the Thiele-Innes elements"). Run 1, with the sealed default `a0 = None`, left O2 undefined for 724 of the 1,528 S_bd sources with a reproduced orbit (results in `out/results_run1_noa0/`: O2 defined for 886, O2 = 1 for 731; model Brier 0.244, ECE 0.179 on 774 unlabelled). Run 2, with `a0 = semi_major_axis`, is the one reported above (O2 defined for 1,606, 4 undefined). O1 and O3 are identical in both runs. The change is a column name, allowed by the sealed protocol section 6; it changes no formula.

## 8. Extras (not part of the sealed score)

From `out/extras.md`:

- Orbits only in `nss_two_body_orbit_supp`: 1,224 matched DR4 ids of S have an astrometric row in the supplementary table ("bright source solutions"); 580 of them have no astrometric row in the main table, and 544 of those would pass the O1 period rule (1 is in S_bd and would pass). The sealed scorer reads the main table only, so these 580 count as O1 = 0 (their mean sealed p_O1 was 0.80). Had the supplement been counted, O1 would be 155,863 (92.2%); the sealed rule was applied as sealed.
- O1 through DR4-only solution types counted by the sealed prefix rule: OrbitalPoorlyConstrained 704, AstroSpectroSB2 65.
- Of the 5,808 period disagreements, 785 have P4 near 2 P3, 9 near P3/2, 5,720 longer and 88 shorter.
- The orbit-derived fallback mass (DR4 a0, DR4 parallax, DR3 m1) against DR4's own `m2_lower` for the 1,295 S_bd O1 sources that have both: the fallback is below 0.0764 Msun for 909, DR4's `m2_lower` for 1,168; median ratio 1.12. A DR4-native definition of O2 (m2_lower < 0.0764) would have given a higher substellar rate still.

## 9. Files

`out/results/` (sealed scorer output, run 2), `out/results_run1_noa0/` (run 1), `out/extras.md`, `out/score_py.diff`, `out/fetch_dr4.diff`, `out/tests/` (sealed tests on unedited copies, 28 passed), `EDITS.md`, `dr4/xmatch_arcsec.csv.gz` (crossmatch with the arcsec column), `dr4/handcheck_*.csv` (the 12-source unit check), `dr4/*_for_S.csv.gz` (the DR4 rows for the matched DR4 ids of S, reduced to the columns score.py reads), `dr4/gaia_exoplanet_candidates.csv.gz`, `dr4/BULK_ROUTE_README.md` and `dr4/check_shared.txt` (how the bulk rows were selected and checked).


## Note on the published files

To fit the size limit, the DR4 tables in `files/dr4/` hold only rows whose `source_id` is a DR4 counterpart of a source in S, and only the columns `score.py` reads; they are named `*_for_S.csv.gz`. The command above uses them; the outcomes are the same as with the full tables. `outcomes.csv` is gzipped, and the per-source outcomes of the run without the a0 mapping are omitted (its metrics and summary are kept).
