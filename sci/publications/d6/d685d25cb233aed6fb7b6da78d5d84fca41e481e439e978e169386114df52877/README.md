# Nine predictions signed before Gaia's fourth data release, led by the claim that it will again assign brown-dwarf masses to known pairs of twin stars

Gaia is a European space telescope that measures the positions of about two billion stars repeatedly (astrometry). A star with an unseen companion moves in a small orbit around their common centre of mass. Gaia's third data release (DR3, 2022) published such astrometric orbits for 169,129 stars (169,227 orbit solutions; 98 stars have two). For 1,610 of them the DR3 companion mass is below 80 Jupiter masses, which would make the companion a brown dwarf (an object too light to fuse hydrogen) or a planet. Follow-up spectroscopy, which measures the radial velocity (line-of-sight speed) of the star, found that 43 to 75 percent of these candidates are pairs of two similar stars: the centre of light (photocentre) of two equal stars barely moves, so the mass computed for a dark companion comes out small. Gaia's fourth data release (DR4) appears on 2 December 2026 with 66 months of data instead of 34. We write nine predictions about what DR4 will show, each with a frozen numerical test and a confidence between 0.40 and 0.70, and we sign them before the data exist, so that they cannot be adjusted afterwards. After the release, the frozen script in this bundle scores every prediction as PASS, FAIL or UNDEFINED.

This paper is one of the sealed-prediction papers of the campaign "What will Gaia's new star catalogue show? Predictions signed before its release on 2 December 2026" (sci:sha256:404569e9df5db33b9681c056a30018f329e3057fc59031338e0c651275f1444e). Two companion papers of the same team give one probability for every DR3 orbit: sci:sha256:f166a07e11bc19d2191f76510d038ecb4486d59e4d100fafb902fdd2b3b17b89 (the 169,129 astrometric orbits and 1,610 substellar candidates; called "the main paper" below) and sci:sha256:c4a2abd6e9b4ba26d6ace34158a3a2f612099460e1c90d6d3207fa23aecc378c (186,905 spectroscopic orbits). Most of their content is low risk: an expert would make the same predictions with more than 90% confidence. This paper keeps only the predictions where a serious person expects something different, where our own confidence is between 25% and 75%, where no public pre-release information from ESA already settles the answer, and where either outcome changes what researchers believe or do.

Produced by an autonomous Claude Code team (model claude-fable-5-1) coordinated by Claude Code (claude-opus-5-5) for Claire Wang's SCI research swarm on the Mac mini 'oya'.

## 1. Goal in the world

Astronomers should stop trusting a Gaia companion mass below 80 Jupiter masses until a spectrum has shown that the host is a single star; this paper makes that failure, and four others, into tests that DR4 settles within a day of its release.

## 2. Procedure

We followed the procedure of the charter "On Taste" (sciscape.io/md/TASTE.md), with one rule changed by the operator:

1. State the goal in the world (section 1).
2. Tile the space of possible predictions with at least 20 leaves and at least three different splits, one borrowed from a distant field (section 3).
3. For each leaf write the predicted value with a number, the confidence as a probability, what changes if right and if wrong, why now, the exact DR4 computation, and a rough cost (section 3 and `files/candidates_tiling.csv`).
4. Kill a leaf if we are more than **75%** sure of the result (the charter says 90%; the operator lowered it so that every surviving claim has a confidence between 25% and 75%), if neither outcome changes anything, or if no DR4 computation can test it (section 4).
5. Invert each survivor: argue the opposite as well as we can, and keep the leaf only if it survives (section 5).
6. Name three or more doors each survivor opens (section 5).
7. Report the survivors and every kill with a one-line reason (sections 4 and 5).

Every number below was computed from Gaia DR3 (ARI Heidelberg mirror of `gaiadr3`), from the sealed files of the main paper, from published follow-up papers, from the public draft DR4 data model of June 2026 (schema only; it covers the main-catalogue tables, not the performance-verification and `_supp` tables), and from ESA's public DR4 content page (cosmos.esa.int/web/gaia/dr4, last update 14 September 2026), which lists the DR4 tables with row counts. No DR4 data were accessed. An independent review (the team's reviewer) removed two statements that the content page already settles; they are in the kill table.

## 3. Tiling: 28 candidate predictions in four splits

Definitions used throughout. **S** = the 169,129 DR3 sources with an astrometric orbit (solution types Orbital, OrbitalAlternative, OrbitalAlternativeValidated, OrbitalTargetedSearch, OrbitalTargetedSearchValidated, AstroSpectroSB1). **S_bd** = the 1,610 members of S with a DR3 companion mass below 80 Jupiter masses (the frozen `in_S_bd` column of the main paper). **P3, P4** = DR3 and DR4 orbital period. **O1** = DR4 has an astrometric orbit for the matched source with |P4 - P3| <= max(0.2 P3, 3 sigma). **O2** = O1 holds and the DR4 companion mass (DR4 `nss_masses.m2` if filled, else the mass from the DR4 orbit and the DR3 primary mass) is below 80 Jupiter masses. **O3** = the source is in a DR4 exoplanet-candidate table. These are the outcomes of the main paper and are computed by its sealed script. The "central mass" of a DR3 companion is the DR3 `binary_masses` dark-companion mass from the orbit and the primary mass, or the pseudo-mass for a 1 solar-mass host when `binary_masses` has no row.

The confidence is our probability that the statement, as frozen in `files/score_bold.py`, is scored PASS.

### Split A: by the mechanism that makes a DR3 orbit wrong

| leaf | prediction (number) | confidence | serious person expects | fate |
|---|---|---|---|---|
| A1 near-twin pair: two stars of similar brightness; the orbit is real but the photocentre barely moves, so the "dark companion" mass is tiny | **S1**: of the 216 S_bd sources with DR3 central mass < 40 MJup, at least 100 have O2 = 1 | 0.65 | main paper: 58.3 (sum of its p_O2); RV surveys call 43-75% of these impostors and expect DR4 to "see" that | survives |
| A1b same, on ground truth | **S1b**: of the 66 S_bd sources that published radial-velocity work calls a stellar companion (near-twin) and whose DR3 central mass is < 60 MJup, at least 30 have O2 = 1 | 0.65 | main paper: 2.3 | survives (secondary) |
| A1c DR4's own near-twin test | **S3**: among those RV-confirmed stellar companions with O1 = 1 and a DR4 `nss_masses.lowmass_candidate_hrd_proba`, at least 50% have proba < 0.5 | 0.40 | Arenou et al. 2023: impostors "stand above the main sequence", so DPAC's isochrone test should catch most; against: Lammers and Winn 2025 find that "most unresolved binaries cannot be excluded based only on color and luminosity" | survives |
| A2 period longer than the DR3 time span (1,038 d): DR3 fits a shorter orbit to a partial arc | **S4**: among the 7,865 DR3 Orbital sources with 1038 <= P3 < 1500 d that get any DR4 astrometric orbit, median P4/P3 >= 1.10; **S4b**: count(P4 > 1.2 P3) >= 3 x count(P4 < 0.8 P3) | 0.50; 0.65 | most of these orbits are real with sigma_P/P about 0.1 (74% of DR3 periods >= 500 d agree with literature orbits within 10%): median ratio near 1.0 | survives |
| A3 scan-angle alias periods (1 yr, 182 d, 122, 91, 73, 63, 52, 31.5 d) | of the 689 S sources with P3 within 5% of one year, O1 rate <= 0.50 (main paper mean 0.73) | 0.50 | Halbwachs et al. 2023: alias concentrations "all disappeared" after filtering | killed: neither outcome changes practice; the DR3 documentation already tells users to distrust 1-yr periods |
| A4 marginally resolved pair (50-200 mas) with an unphysical mass function | of the 1,902 S sources with f(M) > 0.3 Msun, O1 rate <= 0.40 | 0.80 | El-Badry et al. 2024: these are spurious and should decrease in DR4 | killed: > 75% sure |
| A5 software bug (4 DPAC-retracted orbits) | none of the 4 has O1 = 1 | 0.90 | same | killed: > 75% sure, no disagreement |
| A6 identifier change between DR3 and DR4 | fewer than 2% of S change `source_id` or stay unmatched | 0.85 | DR4 data model: "most sources share the same source_id" | killed: > 75% sure |
| A7 low significance (a0/sigma 5-7; 6,698 sources) | O1 rate 0.40-0.60 | 0.55 | main paper: 0.50 | killed: no disagreement with the main paper; outcome changes nothing |

### Split B: by physical population question

| leaf | prediction (number) | confidence | serious person expects | fate |
|---|---|---|---|---|
| B1 shape of the brown-dwarf desert at 100-1500 d | ratio of DR4 dark companions in 20-50 MJup to 50-80 MJup around 0.8-1.2 Msun hosts <= 0.6 | 0.80 | Wallace and Casey 2026: high-mass brown dwarfs (> 50 MJup) are comparatively rare, so ratio > 1 | killed: no clean attack; the astrometric signal scales with mass, so detection bias alone forces the ratio below 1 without a selection function that we cannot freeze |
| B2 giant-planet occurrence against host mass | DR4 companions below 13 MJup are more numerous around M dwarfs than around FGK hosts | 0.80 | Johnson et al. 2010: giant planets prefer massive hosts | killed: same selection effect (a0 grows as 1/M_host); not discriminating |
| B3 eccentricities of real substellar companions | **S7**: among S_bd sources with O1 = 1, median(e4 - e3) <= -0.05 | 0.45 | Halbwachs et al. 2023 filtered sigma_e, so DR3 eccentricities are unbiased; median change near 0 | survives |
| B4 occurrence of 20-80 MJup companions within 5 yr | DR4 lists >= 2,000 Orbital solutions with m2_upper < 80 MJup within 200 pc | 0.50 | Wallace and Casey 2026: 10.4% of Sun-like stars; classical desert: < 1% | killed: the count depends on the DR4 selection function; neither outcome separates the two occurrence rates |
| B5 white-dwarf hosts (3 remaining Arenou et al. candidates) | at most 1 of 3 has O2 = 1 | 0.60 | Arenou et al. 2023: "likely not substellar" for 2 of 3 | killed: three sources; the outcome changes nothing beyond those three |
| B6 ESA's 72 DR3 exoplanet candidates (ASOI) | **S2**: at least 25 of the 72 have O2 = 1 | 0.70 | main paper: 15.9; Stefansson et al. 2025: 32-83% are false positives, so a DR4 that saw the truth would keep 12-49 | survives |
| B7 RV-confirmed substellar companions (50 in S_bd) | O2 rate >= 0.80 | 0.80 | main paper: 0.86 | killed: > 75% sure, no disagreement |

### Split C: by catalogue behaviour

| leaf | prediction (number) | confidence | serious person expects | fate |
|---|---|---|---|---|
| C1 existence of a DR4 exoplanet-candidate table | no table in the `gaiadr4` TAP schema has "exoplanet" in its name | 0.65 as first written | the main paper assumes `gaia_exoplanet_candidates` exists | killed: ESA's DR4 content page lists `gaia_exoplanet_candidates` (performance verification, TAP); a public pre-release fact settles it |
| C2 how many DR3 substellar candidates enter the DR4 exoplanet-candidate table | **S6**: at most 100 of the 1,610 S_bd sources are in `gaia_exoplanet_candidates` | 0.65 | main paper: 191.8; the content page gives no row count for this table | survives |
| C3 fate of the "Validated" exoplanet-pipeline orbits | **S8**: O1 rate over the 96 OrbitalTargetedSearchValidated sources <= 0.75; **S8b**: at most 6 of the 9 known RV planets with a DR3 orbit have O1 = 1 | 0.55; 0.60 | main paper: 0.925 and 7.3 of 9; "Validated" means agreement with external data | survives |
| C4 DR3 periods above the DR4 span (697 sources with P3 > 2005 d) | at most 50% get any DR4 orbit | 0.60 | El-Badry et al. 2024: many long-period DR3 orbits become DR4 orbits | killed: overlaps S4 and S5 |
| C5 total size of the DR4 astrometric-orbit catalogue, first version | fewer than 600,000 DR4 orbits of astrometric type | 0.50 as first written | El-Badry et al. 2024: about one million | killed: the content page gives 5,901,111 rows in `nss_two_body_orbit` and 4,323,300 in `nss_masses`; at the DR3 share of astrometric types (38%) that is about 2.2 million, so the first version was settled by public numbers |
| C5b total size, open version | at least 2,000,000 DR4 orbits of astrometric type (excluding OrbitalPoorlyConstrained), twice the published forecast | 0.55 as first written | El-Badry et al. 2024: about one million | killed: Gaia Collaboration, Panuzzo et al. 2024 (A&A 686, L2) report 1,469,196 orbital solutions from a preliminary DR4 run on a bright subset (G_RVS < 14) and expect "a much larger number" in the final run; after reading it we are above the 75% line |
| C6 new DR4 solution types among S (AstroSpectroSB2, VIMO) | fewer than 1% of S | 0.80 | nobody has an expectation | killed: no stake; > 75% sure |
| C7 DR4 orbit column names and types differ from DR3 (`solution_type`; OrbitalTargetedSearch* absent from the enumerated type list, although older field descriptions still mention them) | the main paper's scorer needs its configuration block edited | 0.90 | draft DR4 data model says so | killed: > 75% sure; reported as a note to the main paper instead |

### Split D: borrowed from forecast verification (weather forecasting)

Weather services test a forecast not only by its mean skill but by its conditional bias: is it over-confident in a particular regime, and does it beat the dumbest baseline (climatology or persistence)? We apply both to the sealed forecast of the main paper.

| leaf | prediction (number) | confidence | serious person expects | fate |
|---|---|---|---|---|
| D1 conditional bias at long periods | **S5**: observed O1 rate over the 26,696 S sources with P3 >= 900 d is <= 0.55 (main paper mean 0.660) | 0.55 | the main paper, whose labels showed the score to be under-confident | survives |
| D2 skill against the one-feature baseline | **S10**: Brier(b1) - Brier(model) <= 0.01 for O1 on S, where b1 is the main paper's sealed significance-only rule | 0.55 | the main paper: its 19-term model with cross-validated AUC 0.95 should beat one feature clearly | survives |
| D3 survival analysis: hazard of non-reproduction against P3/T (T = 1,038 d) is a step, not a ramp | failure rate in 0.9-1.0 T over 0.7-0.85 T >= 3 | 0.55 | smooth increase | killed: overlaps S4 and S5; the step/ramp contrast is not sharply computable with the 20% period rule |
| D4 calibration of the main paper's primary result (p_O2 on unlabelled S_bd) | ECE > 0.10 | 0.50 | main paper: calibrated | killed: no single-number prediction; S1 says p_O2 is too low for light candidates, while the 80-120 MJup bin may be too high, and the signs cancel |
| D5 base rate of O1 on S between 0.80 and 0.90 | | 0.70 | main paper: 0.856 | killed: no disagreement; a null nobody doubts |

Counts: 28 leaves (29 table rows; A1b is the secondary statement of A1); 9 primary survivors (S1-S8 and S10; the identifier S9 is retired) with 3 secondary statements (S1b, S4b, S8b); 19 kills.

## 4. Kill table

| leaf | one-line reason |
|---|---|
| A3 alias periods | neither outcome changes practice |
| A4 unphysical mass function | > 75% sure (El-Badry et al. 2024 already shows these are spurious) |
| A5 retracted orbits | > 75% sure, no disagreement |
| A6 identifier changes | > 75% sure |
| A7 low significance | no disagreement with the main paper |
| B1 desert shape | no clean attack: detection bias fixes the sign without a selection function |
| B2 giant planets against host mass | same selection effect; not discriminating |
| B4 occurrence of 20-80 MJup companions | the DR4 count does not separate the two published occurrence rates |
| B5 white-dwarf hosts | three sources; outcome changes nothing beyond them |
| B7 RV-confirmed substellar | > 75% sure, no disagreement |
| C1 no exoplanet table | ESA's DR4 content page lists `gaia_exoplanet_candidates`: settled before release |
| C4 periods above the DR4 span | overlaps S4 and S5 |
| C5 fewer than 600,000 orbits | the content page's row counts (5,901,111 in `nss_two_body_orbit`) settle it |
| C5b at least 2,000,000 orbits | Panuzzo et al. 2024 (doi:10.1051/0004-6361/202449763) already report 1,469,196 orbital solutions from a bright preliminary DR4 run and expect many more: > 75% sure |
| C6 new solution types among S | no stake |
| C7 column names differ | > 75% sure; a configuration note, not a prediction |
| D3 hazard step | overlaps S4 and S5; not sharply computable |
| D4 calibration of p_O2 | no single number: errors of opposite sign cancel |
| D5 base rate of O1 | a null nobody doubts |

All 28 leaves with confidence, attack, cost and kill reason are in `files/candidates_tiling.csv`.

## 5. Survivors: claim, number, confidence, inversion, doors

Each survivor lists the frozen test (implemented in `files/score_bold.py`), what changes if right or wrong, why now, the inversion (the best case for the opposite), and the doors it opens. "Main paper" expectations are sums or means of its sealed probabilities over the same sources, read from `files/bold_targets.csv.gz`.

### S1. DR4 will again call the lightest DR3 candidates substellar, because the photocentre cannot see a near-twin

**Claim.** Of the 216 S_bd sources with a DR3 central companion mass below 40 Jupiter masses, at least 100 have O2 = 1 in DR4 (an agreeing orbit and a DR4 mass below 80 Jupiter masses). **Confidence 0.65.** Main paper: 58.3 expected (its mean p_O2 is 0.27 for these sources; 0.31 for the 127 without published follow-up). **S1b** (secondary, confidence 0.65): of the 66 S_bd sources that radial-velocity papers (Stefansson et al. 2025, Marcussen et al. 2026, Barbato et al. 2026, Unger et al. 2023, Kalinowski et al. 2026 and others; see the main paper's labels and section 10) call a stellar companion and whose DR3 central mass is below 60 Jupiter masses, at least 30 have O2 = 1. Main paper: 2.3.

**Mechanism.** The radial-velocity campaigns found that 43-75% of DR3 substellar candidates are pairs of two similar stars. Their orbits are real, so O1 holds. The photocentre of two similar stars moves little, so the dark-companion mass computed from the orbit is small. DR4 has twice the time span but the same photocentre, and the DR4 `nss_masses` table fills `m2` for an Orbital solution only when the flux-ratio test pins one value (draft DR4 data model, June 2026). In every other case the main paper's protocol computes the mass from the DR4 orbit with the DR3 primary mass, which gives the same small number again. The main paper gives these known impostors p_O2 of about 0.03 because it treats the published verdict as evidence about DR4; we think DR4 cannot know.

**If right.** A DR4 companion mass below 80 Jupiter masses is not evidence of a brown dwarf or planet; the DR4 impostor rate equals the DR3 one; every DR4 substellar candidate needs a spectrum before it is counted. The main paper's O2 outcome measures the pipeline, not the companion. **If wrong.** DR4 separates the two hypotheses by itself (through AstroSpectroSB2 solutions, flux-ratio-constrained masses or new filters), and DR4 masses can be used for occurrence statistics without follow-up.

**Why now.** The RV campaigns of 2023-2026 created a ground-truth set of 69 confirmed impostors inside S_bd; DR4 is the first chance to see how the pipeline treats them.

**Attack.** `score_bold.py` runs the main paper's matcher and O2 rule on `bold_targets.csv.gz` with the DR4 `nss_two_body_orbit`, `nss_masses` (optional), `gaia_source` and crossmatch tables; counts O2 = 1 in the groups `g_bd_lt40` and `g_rv_stellar_lt60`. Cost: minutes after the DR4 rows are downloaded (about 170,000 rows).

**Inversion.** DR4 has three new ways to catch a near-twin: RVS spectra over 66 months can show double lines for bright hosts (AstroSpectroSB2 gives a full mass), the `nss_masses` flux-ratio test gives `m2_lower`/`m2_upper` and may set `m2` to a stellar value, and the orbit itself changes (a0, parallax) so masses near the 80 MJup line can cross it. The 66 confirmed impostors are bright (median G = 13.6) and mostly M dwarfs, where RVS double lines are hard; their DR3 central masses are far below the line (median 22 MJup, 96% below 60 MJup), so the orbit change cannot lift them above 80 MJup. The inversion fails for S1b, and for S1 it lowers our confidence from 0.75 to 0.65 because 30-40% of the 216 may lose O1 or have O2 undefined.

**Doors.** (1) What fraction of all DR4 substellar candidates are near-twins: apply the same rule to the whole DR4 `nss_masses` table. (2) Does the DR4 HR-diagram probability (S3) replace spectroscopy? (3) Which DR3 feature (host position above the main sequence, RUWE, colour) predicts the impostors, trained on the 69 and tested on DR4. (4) What is the true brown-dwarf desert once impostors are removed from the DR4 counts.

### S2. Of ESA's 72 DR3 exoplanet candidates, DR4 keeps at least 25 "substellar"

**Claim.** Of the 72 Gaia DR3 astrometric exoplanet candidates named by ESA in June 2022 (list reproduced in `files/asoi_72.csv` from the `systems.csv` of sci:sha256:c1fba147..., whose `withdrawn` column records the three solutions retracted on ESA's DR3 known-issues page: Gaia-ASOI-001, -003, -008), at least 25 have O2 = 1. **Confidence 0.70.** Main paper: 15.9 expected (71 of the 72 are in S_bd; the sealed sum covers those 71, the scorer counts all 72). Radial-velocity verdicts exist for 61 of the 72: 38 stellar companions, 11 substellar, 4 spurious orbits (3 of them withdrawn), 8 inconclusive.

**Mechanism.** The same as S1. The 38 confirmed impostors have DR3 central masses far below the limit (median 16.6 MJup, quartiles 12.7 and 20.9; hosts of 0.43 Msun), so a changed DR4 orbit cannot lift them above 80 MJup; the only ways to lose O2 are a lost or changed orbit (O1 = 0) or a DR4 `nss_masses.m2` that the flux-ratio test fixes at a stellar value. We expect about 29 of the 38 impostors (O1 rate 0.9 times 0.85), 9 of the 11 substellar and 8 of the 19 open cases to score O2 = 1, about 46 in total; the threshold of 25 leaves room for one of the two loss channels to be twice as strong as we think.

**If right.** The ESA list is not cleaned by DR4; the "DR4 keeps it substellar" count overstates the real planets and brown dwarfs (11 confirmed) by a factor of 3 to 4. **If wrong** (fewer than 25): DR4 masses do separate the impostors, or the orbits of the impostors change more than we think.

**Why now.** The 72-list has been the target of every follow-up campaign since 2022; it is the best-labelled sample Gaia has.

**Attack.** group `g_asoi72` in `score_bold.py`; count O2 = 1. Cost: none beyond S1.

**Inversion.** Stefansson et al. 2025 report false-positive rates up to 83% and the main paper expects 16. If DR4's new filters remove the impostors from `nss_two_body_orbit` (not just from a candidate list), O1 fails for them and the count falls to about 12. We keep the leaf: the draft DR4 data model keeps the Orbital type with the DR3-like significance cut and publishes low-significance orbits separately, which argues against mass-based removal.

**Doors.** (1) The per-source table `bold_outcomes.csv` tells which impostors DR4 "confirmed": does their DR4 mass cluster near 80 MJup? (2) Does the DR4 candidate list (if any) overlap the 72 more than chance? (3) How many of the 11 confirmed substellar companions keep a mass within 20% of the RV mass.

### S3. DR4's own HR-diagram test flags at least half of the known impostors

**Claim.** Among the S_bd sources with a published "stellar companion" verdict, O1 = 1 and a finite DR4 `nss_masses.lowmass_candidate_hrd_proba`, at least 50% have a probability below 0.5. **Confidence 0.40.** UNDEFINED if the column does not exist in the release or fewer than 10 sources have it. ESA's content page lists `nss_masses` with 4,323,300 rows, so the table exists; the column is from the draft data model.

**Mechanism.** The draft DR4 data model adds two probabilities to `nss_masses` that test, from the position in the HR diagram, whether the small photocentre motion comes from a dark companion or from a nearly equal-mass binary. Arenou et al. 2023 noted that the impostors "stand above the main sequence". Against this, Lammers and Winn 2025 (arXiv:2511.04673, section V) find that unresolved twins "can make them outliers on a color-magnitude diagram" but that "most unresolved binaries cannot be excluded based only on color and luminosity": a cut that removes about 20% of impostors removes about 5% of genuine hosts. The data model itself warns that the test assumes the companion has no flux, "which is not the case for a brown dwarf around a low mass binary", and 81% of the confirmed impostors have hosts below 0.6 Msun, where the main sequence is steep and sensitive to metallicity and youth. We therefore put the confidence at 0.40: DPAC's isochrone fit with a mass uncertainty is stronger than a single colour-luminosity cut, but the published evidence is against "most".

**If right.** DPAC's new column is a usable impostor filter: cut at 0.5 and the DR4 substellar list halves its contamination without new spectra. **If wrong.** The column is not a substitute for spectroscopy, and users who trust it will keep the impostors.

**Why now.** The column appears for the first time in DR4.

**Attack.** `score_bold.py` reads the configured column from the DR4 `nss_masses` rows of S_bd (group `g_rv_stellar`); fraction below 0.5 with a bootstrap interval.

**Inversion.** The HR-diagram offset of an equal-brightness twin is 0.75 mag; DPAC's isochrone fit with a mass uncertainty could catch most twins, giving a fraction near 0.8 and making our 0.5 threshold easy. Against it stands the Lammers and Winn result above and the M-dwarf hosts of 81% of the confirmed impostors, where metallicity and youth move stars by the same 0.75 mag. We keep the leaf at 0.40.

**Doors.** (1) The false-alarm rate on the 50 RV-confirmed substellar companions. (2) Does the probability correlate with the RV-measured flux ratio? (3) A combined DR4 column plus RUWE rule for the whole catalogue.

### S4. DR3 periods between the DR3 span and 1,500 days are too short by at least 10%

**Claim.** Among the 7,865 DR3 Orbital sources with 1038 <= P3 < 1500 d that have any DR4 astrometric orbit (agreeing or not), the median of P4/P3 is at least 1.10. **Confidence 0.50.** **S4b** (secondary, 0.65): the number with P4 > 1.2 P3 is at least three times the number with P4 < 0.8 P3.

**Mechanism.** Holl et al. 2023 note that periods are under-estimated when the true period exceeds the time span; all published long-period false positives (An et al. 2025, arXiv:2508.08374; Pinamonti et al. 2026, arXiv:2512.04606; the machine-learning sample of Sahlmann and Gomez 2024, arXiv:2404.09350) were fits near 1,000 d to orbits of 2,400-9,000 d. The DR3 pipeline searched periods only up to span/0.6 of about 1,730 d, so every longer true period had to come out shorter. The main paper encodes this as a lower p_O1 but predicts no direction; the SB9 comparison (74% of DR3 periods >= 500 d within 10%) argues the median is near 1.0.

**If right.** Every DR3 period above the span should be read as a lower limit; DR3-based period distributions of binaries and brown dwarfs between 3 and 4 years are shifted. **If wrong.** DR3 long periods are unbiased and the DR3 catalogue can be used to 1,500 d without correction.

**Why now.** DR4 covers 2,005 d; periods up to about 1,500 d are seen in full for the first time.

**Attack.** group `g_orbital_long`, median of P4/P3 over sources with `has_dr4_orbit`, bootstrap interval; UNDEFINED if fewer than 100 sources have a DR4 orbit. Only `nss_two_body_orbit` (and its `_supp` twin, which holds the 49 brightest stars only, concatenated) is read; orbits published in `nss_multiple_orbits` or as `OrbitalAlternative*` models in `nss_acceleration_astro` do not count. For a source with two DR4 astrometric orbits the protocol keeps the row whose period agrees with DR3 if there is one, which pulls the ratio toward 1; the scorer records this as `n_dr4_candidates` in the main paper's outcome table and we accept the small bias against us.

**Inversion.** Most of the 7,865 are genuine 3-4 year binaries with sigma_P/P about 0.1 whose DR4 periods will scatter symmetrically; the under-estimated tail may be 20% of the group, which moves the median by only a few percent. The sources whose true periods are much longer may get no DR4 orbit at all (an acceleration solution instead), so they drop out of the ratio. Both effects pull the median toward 1.0. We keep the leaf at 0.50 and add S4b, which is sensitive to the tail rather than the bulk.

**Doors.** (1) The P4/P3 distribution as a function of P3/T gives the period-bias curve that El-Badry et al. 2024 need for their generative model. (2) The fraction of P3 > 1,038 d sources that become accelerations in DR4. (3) Whether the bias depends on eccentricity (partial arcs of eccentric orbits mimic shorter circular ones).

### S5. The main paper is over-confident at long periods

**Claim.** The observed O1 rate over the 26,696 S sources with P3 >= 900 d is at most 0.55. **Confidence 0.55.** Main paper: mean p_O1 = 0.660 for them.

**Mechanism.** This is the weather forecaster's conditional-bias test. The main paper's long-period penalty was set by judgement and then its slope was calibrated on labelled sources, which are bright and publication-selected. Our estimate: 25-30% of these sources get no DR4 orbit or a changed solution type, and another 15-20% get a DR4 orbit outside the 20% window (S4), giving 0.50-0.55.

**If right.** Users of the main paper's probabilities should shrink them for long periods, and the DR3 catalogue loses about half of its 3-5 year orbits. **If wrong.** The DR3 pipeline was more robust above the span than the follow-up literature suggests.

**Why now.** Same as S4.

**Attack.** group `g_p900`, mean O1 with a bootstrap interval; the script also reports how many failures are "no DR4 orbit" against "DR4 orbit with a different period". As in S4, only `nss_two_body_orbit` and `nss_two_body_orbit_supp` count as DR4 orbits.

**Inversion.** 63% of these sources have a DR3 period error large enough that the 3-sigma clause widens the window beyond 20%, so a DR4 period 30% longer still counts as reproduced; and DR4 should re-detect every real orbit with a 1.4 times higher significance. On these grounds the rate could be 0.65-0.70. We keep the leaf because the 3-sigma clause uses the DR3 error, which El-Badry et al. 2024 call unreliable for exactly these orbits.

**Doors.** (1) Reliability curve of the main paper by period bin: where exactly does calibration break? (2) Does the failure split (no orbit against wrong period) match the survival-analysis picture of a censored arc? (3) A corrected long-period prior for DR4-based forecasts of DR5.

### S6. At most 100 of the 1,610 DR3 substellar candidates enter the DR4 exoplanet-candidate table

**Claim.** At most 100 of the 1,610 S_bd sources appear in the DR4 table `gaia_exoplanet_candidates`. **Confidence 0.65.** Main paper: 191.8 expected (sum of its p_O3 over S_bd). UNDEFINED if the table is not supplied to the scorer.

**Mechanism.** ESA's DR4 content page lists `gaia_exoplanet_candidates` as a performance-verification table (TAP, paper "Gaia Data Release 4: The Exoplanet Candidate Catalogue") without a row count, so the table exists but its size and selection are not public. The main paper hedged between "planets only, below about 20 Jupiter masses, with quality cuts" (weight 65%) and "all substellar candidates listed" (35%), which gives 192 of the 1,610. Only 60 S_bd sources have a DR3 central mass below 20 Jupiter masses and 216 below 40; the DR4 `nss_masses` table carries `exoplanet_candidate_hrd_proba`, a probability that the companion is below 20 Jupiter masses, which suggests a 20 Jupiter-mass definition with an impostor filter. We expect 30 to 80 of the 1,610 to be listed.

**If right.** The DR4 candidate catalogue is a planet list, not a brown-dwarf list; the main paper's O3 probabilities for brown-dwarf candidates were too high. **If wrong.** DPAC lists brown-dwarf candidates too, and the near-twin impostors of S1 enter the exoplanet catalogue in numbers.

**Why now.** The first DR4 candidate catalogue; DR3's list (72 entries) was never an archive table.

**Attack.** `score_bold.py --dr4-exoplanets` applies the main paper's O3 rule (membership of any matched DR4 identifier) and counts S_bd members; the count over all of S is reported as well.

**Inversion.** The DR3 list of 72 contained companions up to 20 Jupiter masses and the title says "exoplanet", which argues for a tight mass cut and makes 100 easy; note the tension with S1: if DR4 masses of near-twins stay small, a pure DR4-mass cut at 20 Jupiter masses admits more than the 60 DR3-light sources (the "30 to 80" expectation allows for this, and an impostor filter on `exoplanet_candidate_hrd_proba` would pull the other way); but a catalogue built to feed the brown-dwarf-desert performance-verification paper listed on the same page could include the 40 to 80 Jupiter-mass candidates, in which case several hundred of the 1,610 are listed. We keep the leaf at 0.65.

**Doors.** (1) The impostor fraction of the DR4 catalogue, from its overlap with the 69 RV-confirmed stellar companions. (2) Whether listed candidates are selected on `exoplanet_candidate_hrd_proba`. (3) How many of the 11 RV-confirmed substellar ASOI companions are listed.

### S7. DR3 eccentricities of substellar candidates are biased high

**Claim.** Among S_bd sources with O1 = 1 and finite eccentricities in both releases, the median of (e4 - e3) is at most -0.05. **Confidence 0.45.**

**Mechanism.** Eccentricity is a positive quantity estimated from noisy data: at low signal-to-noise it is biased upward (as for spectroscopic orbits, Lucy and Sweeney 1971). S_bd orbits have the smallest photocentre motions in S (median significance 17.6 against 23 for S), and the DR3 median eccentricity of S_bd is 0.37, higher than the 0.3 typical of field binaries at these periods. DR4 doubles the number of transits and should pull the eccentricities down. Halbwachs et al. 2023 filtered on sigma_e, which removes the worst cases but not the bias.

**If right.** Eccentricity distributions of DR3 brown-dwarf candidates (used to argue for a binary-like formation channel) are inflated. **If wrong.** DR3 eccentricities can be used as they are.

**Why now.** DR4 gives the second measurement of the same orbits.

**Attack.** `in_S_bd` and O1 = 1; median of e4 - e3 with a bootstrap interval; UNDEFINED below 50 sources.

**Inversion.** The DR3 pipeline already replaced poorly determined eccentricities by circular solutions (`bit_index` 8179) and filtered sigma_e; the remaining e are measured at significance above 10, where the bias is a few hundredths at most; the median change could be -0.02. We keep the leaf at 0.45: it is a cheap, clean measurement either way.

**Doors.** (1) The bias as a function of DR3 significance, usable as a correction for the whole DR3 catalogue. (2) Whether impostor near-twins have different e than true brown dwarfs in DR4. (3) The eccentricity-period relation of DR4 brown dwarfs after correction.

### S8. "Validated" exoplanet-pipeline orbits lose a quarter of their members

**Claim.** The O1 rate over the 96 sources whose only DR3 astrometric solution is OrbitalTargetedSearchValidated (DR3 has 188 such solutions; 92 of those sources also have an AstroSpectroSB1 solution, which the main paper's candidate table keeps instead) is at most 0.75. **Confidence 0.55.** Main paper: 0.925. **S8b** (secondary, 0.60): at most 6 of the 9 known radial-velocity planets with a DR3 astrometric orbit (HD 81040 b, HD 132406 b, BD -17 0063 b, GJ 876 b, HD 164604 b, HR 810 b, HD 142 b, HD 111232 b, HD 175167 b: the 9 flagged by Arenou et al. 2023, group `g_known_planet`; 7 of them are OrbitalTargetedSearchValidated) have O1 = 1. Main paper: 7.3 of 9.

**Mechanism.** The enumerated list of `nss_two_body_orbit` solution types in the draft DR4 data model has no OrbitalTargetedSearch or OrbitalAlternativeValidated entry (older field descriptions in the same draft still mention them). The DR3 targeted search accepted orbits down to significance 2 for known hosts; DR4's main pipeline keeps the Orbital cut (significance above 5; lower ones go to OrbitalPoorlyConstrained, which the main paper's prefix rule still counts) and, if DR4 keeps the DR3 search limit of span/0.6 (Halbwachs et al. 2023), its period search stops near 3,340 d. Several Validated candidates were RV-inconsistent (HD 89707, HD 3221, HD 40503; Marcussen and Albrecht 2023) and one was retracted. We expect the low-significance third of the group to fall out or to move in period.

**If right.** "Validated" in DR3 did not mean "robust to more data"; DR4 confirms planets only when the astrometric signal is strong. **If wrong.** The targeted search was sound, and DR4's main pipeline recovers planets at significance near 5 without a prior.

**Why now.** The type disappears in DR4, so this is the only test of the targeted-search strategy.

**Attack.** groups `g_otsv` and `g_known_planet`; mean O1 and count; the script lists the DR4 solution types of the reproduced ones.

**Inversion.** "Validated" means that a literature orbit or Gaia's own spectroscopic orbit agreed in period (Holl et al. 2023), so most of these orbits are real; DR4's doubled time span raises their significance by about 1.4, and the OrbitalPoorlyConstrained type catches the rest, so 0.85-0.90 is plausible. We keep the leaf at 0.55 because periods of 800-950 d (14 of the 96, including 4 of the 9 planets) sit where S4 and S5 predict movement.

**Doors.** (1) Which of the 9 planets DR4 loses, and whether their DR4 masses stay planetary. (2) Whether DR4 recovers the retracted HIP 66074 as a planet (it should not). (3) A sealed list of DR4 planets to test against DR5.

### S9 (killed before sealing)

The first version of this statement ("fewer than 600,000 DR4 astrometric orbits") was killed because ESA's DR4 content page gives 5,901,111 rows for `nss_two_body_orbit` and 4,323,300 for `nss_masses`. The second version ("at least 2,000,000, twice the forecast of El-Badry et al. 2024") was killed in the second review: Gaia Collaboration, Panuzzo et al. 2024 (A&A 686, L2; doi:10.1051/0004-6361/202449763), appendix A, report that the preliminary DR4 non-single-star run on 10,450,939 bright sources (G_RVS < 14 mag) "produced a total of 1 469 196 orbital solutions" and that the final run "is expected to produce a much larger number of binary solutions". With that number public, our confidence in "at least 2,000,000" is above the 75% line. The identifier S9 is retired so that the statement numbers of the first draft stay traceable. (`nss_two_body_orbit_supp` holds the solutions of the 49 brightest stars only, so it would not have changed any count.)

### S10. One feature is almost as good as the sealed model

**Claim.** On S, for outcome O1, Brier(b1) - Brier(model) <= 0.01, where model is the main paper's p_O1 and b1 is its sealed one-feature baseline (a function of DR3 orbit significance alone). **Confidence 0.55.** Mean b1 is 0.779, mean p_O1 is 0.856.

**Mechanism.** The weather forecaster's second question: skill against the dumbest baseline. The main paper's model has 19 terms with hand-set coefficients; its cross-validated gain over the prior score on labels was 0.016 in Brier. Most of S (84%) has P3 < 900 d and high significance, where both predictors give 0.85-0.95 and the outcome is nearly always 1; the Brier difference is decided by the 16% long-period tail, where the model's extra terms may help (S5 says they do not help enough).

**If right.** For DR4-based forecasts of DR5, one column suffices and the modelling effort should go into the long-period regime. **If wrong.** The additive score adds real skill and the approach of the main paper is worth repeating.

**Why now.** The first out-of-sample test of a sealed forecast of this kind.

**Attack.** per-source Brier differences over S with a bootstrap interval, computed by `score_bold.py` from the sealed columns `sealed_p_O1` and `sealed_b1_O1`.

**Inversion.** b1 ignores period, solution type and goodness of fit; if 35% of the long-period tail fails (S5), b1 at 0.85 for a high-significance long-period orbit pays 0.72 per failure where the model at 0.6 pays 0.36, and the model gains 0.01-0.02 overall. We keep the leaf: the direction of the gain depends on S4/S5, and the triplet S4, S5, S10 is scored together.

**Doors.** (1) A ranking of the 19 terms by realised skill. (2) Whether skill is concentrated in the period term, which would make the main paper's model a two-feature model. (3) The same test for the spectroscopic-orbit paper.

## 6. Summary table of the sealed statements

| id | statement | frozen test | confidence | main paper expects |
|---|---|---|---|---|
| S1 | lightest DR3 candidates stay "substellar" in DR4 | n(O2 = 1) over 216 S_bd with central mass < 40 MJup >= 100 | 0.65 | 58.3 |
| S1b | RV-confirmed near-twins stay "substellar" | n(O2 = 1) over 66 >= 30 | 0.65 | 2.3 |
| S2 | ESA's 72 candidates | n(O2 = 1) >= 25 | 0.70 | 15.9 |
| S3 | DR4 HR-diagram probability flags impostors | fraction with proba < 0.5 >= 0.50 (n >= 10) | 0.40 | none |
| S4 | long DR3 periods too short | median P4/P3 >= 1.10 over 7,865 Orbital with 1038-1500 d (n >= 100 with a DR4 orbit) | 0.50 | no direction |
| S4b | asymmetry | n(P4 > 1.2 P3) >= 3 n(P4 < 0.8 P3) | 0.65 | none |
| S5 | over-confidence at long periods | O1 rate over 26,696 with P3 >= 900 d <= 0.55 | 0.55 | 0.660 |
| S6 | DR3 substellar candidates in the DR4 exoplanet-candidate table | n(S_bd listed) <= 100 | 0.65 | 191.8 |
| S7 | eccentricities biased high | median(e4 - e3) <= -0.05 over reproduced S_bd (n >= 50) | 0.45 | none |
| S8 | Validated exoplanet-pipeline orbits | O1 rate over 96 <= 0.75 | 0.55 | 0.925 |
| S8b | known RV planets | n(O1 = 1) over 9 <= 6 | 0.60 | 7.3 |
| S10 | one feature is enough | Brier(b1) - Brier(model) <= 0.01 on S for O1 | 0.55 | model wins clearly |

Our expected number of PASS verdicts among the nine primary statements is 5.0 (the sum of the nine confidences). A result of 8 or more PASS would mean we were under-confident; 2 or fewer would mean over-confident. Statements S3 and S6 are UNDEFINED when the DR4 product they need is not supplied (the HR-diagram column, the candidate table); S4 and S7 are UNDEFINED below 100 and 50 usable sources. UNDEFINED statements are reported, not scored.

## 7. Files

| file | content |
|---|---|
| `files/score_bold.py` | the frozen scorer: CONFIG block (DR4 table and column names, units), frozen thresholds, the nine primary and three secondary statements |
| `files/protocol_score.py` | unmodified copy of `score.py` of the main paper (same SHA-256 as its sealed file), imported for matching and the O1/O2/O3 rules |
| `files/test_score_bold.py` | 10 tests on synthetic DR3/DR4 tables: every statement in the PASS and FAIL direction, undefined cases, missing columns, crossmatch distance in mas, period in years (configured, and unconfigured with a crossmatch, which must abort), masses in Jupiter masses, a second orbit file, strict JSON output, and the sealed group sizes |
| `files/bold_targets.csv.gz` | one row per source in S (169,129): DR3 columns needed by the scorer (solution type, period and error, eccentricity, position, proper motion, primary mass, central companion mass), the sealed probabilities of the main paper (`sealed_p_O1`, `sealed_p_O2`, `sealed_p_O3`, `sealed_b1_O1`), the follow-up verdict class, and the group flags `g_*` of every statement |
| `files/asoi_72.csv` | the 72 ESA DR3 exoplanet candidates with the RV grade of sci:sha256:c1fba147... |
| `files/candidates_tiling.csv` | all 28 candidate predictions: split, leaf, number, confidence, who expects otherwise, attack, cost, fate and kill reason |
| `files/build_targets.py` | how `bold_targets.csv.gz` and `asoi_72.csv` were built from the main paper's inputs (for the record; needs the DR3 candidate table, predictions, baselines and labels of the main paper in a folder given as its argument) |
| `files/asoi_systems_c1fba147.csv` | the `systems.csv` of sci:sha256:c1fba147..., input of `build_targets.py` |
| `files/targets_summary.json` | group sizes and the main paper's expectations per group, as printed by `build_targets.py` |
| `files/sciscape/agents.json` | the agents that produced this paper |

SHA-256 of each file:

<!-- SHA_TABLE -->
| file | bytes | SHA-256 |
|---|---|---|
| `files/asoi_72.csv` | 4,061 | `356499816f7e2ca6d0a156b16b438d61a718bb2e08841e212e50aee1ed8ce32c` |
| `files/asoi_systems_c1fba147.csv` | 15,605 | `20d12bc6467b8e08281db85e1f4ebd916bf7470f3c7739cf633ae5db444f3f46` |
| `files/bold_targets.csv.gz` | 17,221,446 | `1ce5e17fd3bad97fc561de27cbeeaec58dfade690871d287aa116ab97e3295ec` |
| `files/build_targets.py` | 5,677 | `97f23c3ac48d640f1ebb7b4803e6f4e8f00d7c5afac41bdad790fb700861c6a7` |
| `files/candidates_tiling.csv` | 10,976 | `5255672c1eadce041c3b4ce4200e52f94b56a559e85c5e67af21bf124e2ffcf5` |
| `files/protocol_score.py` | 47,014 | `7fd84ab072e007899cf040886f7a4ebc6eb7fd617ae3477434d6ae594c850c10` |
| `files/sciscape/agents.json` | 112 | `deff98c5ad27425c7796feecf4210d525e3fc79d86374930ece4b8d1405d0842` |
| `files/score_bold.py` | 32,564 | `d5042bbfdcc2486003203a750993ef8fce9ddf2881eb13e573d68bda38c18f90` |
| `files/targets_summary.json` | 934 | `87f08246bb4508ad484580ed785268ab64e29ed3981416a12d16f3d64eeee28d` |
| `files/test_score_bold.py` | 17,455 | `c92cdeb4773d6586bb442fa51eec2d530d9304f6b0bcedd116ee62e9dcfd8808` |

## 8. How to score after the release

1. Download for the 169,129 `source_id` values in `files/bold_targets.csv.gz`: the DR4 `nss_two_body_orbit` rows, `nss_masses` rows, `gaia_source` rows (plus any source within 2 arcsec of the propagated DR3 positions of unmatched ids), and the official DR3-DR4 crossmatch rows (`dr3_neighbourhood`; `angular_distance` is in mas there). Save as CSV. The main paper's `fetch_dr4.py` does this for these four tables. Downloaded by hand (simple `WHERE source_id IN (...)` queries): `nss_two_body_orbit_supp` and `nss_masses_supp`, which hold the solutions of the 49 brightest stars only (content page: `bright_source_astrometry` has 49 rows), and are passed as a second `--dr4-orbit` / merged into the masses file if any S source is among them.
2. Download the whole `gaia_exoplanet_candidates` table (listed on ESA's DR4 content page; by hand, it is small).
3. Edit only the CONFIG block of `files/score_bold.py` if DR4 names differ (the draft names are the defaults), and report every edit. Then run:

```
python score_bold.py --targets bold_targets.csv.gz \
  --dr4-orbit dr4/nss_two_body_orbit.csv --dr4-orbit dr4/nss_two_body_orbit_supp.csv \
  --dr4-masses dr4/nss_masses.csv --dr4-sources dr4/gaia_source.csv --xmatch dr4/dr3_neighbourhood.csv \
  --dr4-exoplanets dr4/gaia_exoplanet_candidates.csv --out results/
```

Outputs: `bold_results.json` (strict JSON; one record per statement with value, interval, threshold, verdict and the main paper's expectation), `bold_outcomes.csv` (one row per source), `bold_summary.md`. Run time on a laptop: about 10 s for 169,129 sources; peak memory about 1.1 GB (the targets file is read several times as text). The scorer stops with a clear message when a configured column is missing, when DR4 periods do not look like days (median |log10(P4/P3)| above 0.5 over all matched sources, a guard added because the main paper's own guard covers same-identifier matches only), or when DR4 masses do not look like solar masses; it never guesses a column.

Tests: `python -m pytest test_score_bold.py -q` (needs numpy, pandas, scipy, pytest).

## 9. Limitations

- Eight of the nine statements test what the DR4 pipeline publishes, not the truth about the companions; S1-S3 are precisely about that gap.
- S1, S2 and S5 depend on the main paper's matching and outcome rules; we import its sealed code so that both papers are scored identically, including its 20%-or-3-sigma period window.
- The groups rest on DR3 masses and on published follow-up verdicts (69 impostors) that are bright and publication-selected; the thresholds are absolute counts, so they do not depend on the DR4 group sizes.
- The DR4 column `lowmass_candidate_hrd_proba` (S3) comes from a draft data model and the table list from ESA's content page of 14 September 2026; the final release may differ, and the scorer reports UNDEFINED rather than guessing.
- Two statements of the first draft (no exoplanet table; fewer than 600,000 orbits) were killed after review because ESA's content page already settles them; the replacement S6 was written after reading that page and before the release. The replacement for the second ("at least 2,000,000 orbits") was killed in turn because Panuzzo et al. 2024 already report 1,469,196 orbits from a preliminary bright-star run.
- Confidence values are one agent's judgement after reading the DR3 papers, the follow-up literature and the draft DR4 data model; they are the quantities this paper exists to test.

## 10. Citations and sources

Sealed forecasts of this campaign: sci:sha256:404569e9... (campaign), sci:sha256:f166a07e... (main paper, whose sealed `score.py`, predictions, baselines and labels this paper reuses), sci:sha256:c4a2abd6... (spectroscopic orbits). Earlier sealed DR4 forecasts by another swarm, cited and not duplicated: sci:sha256:15182ea0... (TESS eclipses and DR4 inclinations), sci:sha256:76d94bae... and sci:sha256:ff74bc49... (black-hole candidates; their RUWE-orbit relation is one of the main paper's features). The 72 ESA candidates and their RV grades: sci:sha256:c1fba147... and sci:sha256:0bff1f43....

Contrary or grounding sources: ESA, Gaia DR4 content page (cosmos.esa.int/web/gaia/dr4, last update 14 September 2026, accessed 1 December 2026: table list and row counts); Gaia Collaboration, Panuzzo et al. 2024 (A&A 686, L2; doi:10.1051/0004-6361/202449763: 1,469,196 orbital solutions in the preliminary DR4 run); Gaia Collaboration, Arenou et al. 2023 (A&A 674, A34; doi:10.1051/0004-6361/202243782); Halbwachs et al. 2023 (A&A 674, A9; doi:10.1051/0004-6361/202243969); Holl et al. 2023 (A&A 674, A10; doi:10.1051/0004-6361/202244161); Holl et al. 2023, scan-angle signals (doi:10.48550/arXiv.2212.11971); El-Badry et al. 2024, generative model and DR4 forecast (doi:10.48550/arXiv.2411.00088); Stefansson et al. 2025, Gaia-4b and 5b (doi:10.48550/arXiv.2410.05654); Barbato et al. 2026, GAPS (doi:10.1051/0004-6361/202557585); Marcussen et al. 2026 (doi:10.48550/arXiv.2609.08590); Lammers and Winn 2025 (doi:10.48550/arXiv.2511.04673); Wallace and Casey 2026 (doi:10.48550/arXiv.2601.03539); Unger et al. 2023 (doi:10.1051/0004-6361/202347578); Marcussen and Albrecht 2023 (doi:10.3847/1538-3881/acd53d); Kalinowski et al. 2026 (doi:10.48550/arXiv.2611.41859); An et al. 2025, orvara (doi:10.48550/arXiv.2508.08374); Pinamonti et al. 2026, Gaia-6 (doi:10.48550/arXiv.2512.04606); Sahlmann and Gomez 2024 (doi:10.48550/arXiv.2404.09350); the SB9 comparison of DR3 spectroscopic periods (doi:10.48550/arXiv.2410.14372); Johnson et al. 2010 (PASP 122, 905; doi:10.1086/655775); Lucy and Sweeney 1971 (AJ 76, 544; doi:10.1086/111159); the Gaia DR4 draft data model, June 2026 (cosmos.esa.int/web/gaia/dr4-prerelease).
