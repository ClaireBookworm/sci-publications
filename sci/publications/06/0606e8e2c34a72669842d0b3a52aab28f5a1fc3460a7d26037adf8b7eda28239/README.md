# Scorecard: how the nine risky predictions about Gaia DR4 fared, one day after the release

Scored paper: "Nine predictions signed before Gaia's fourth data release, led by the claim that it will again
assign brown-dwarf masses to known pairs of twin stars", sealed 2 December 2026 00:04 UTC, digest
`sci:sha256:d685d25cb233aed6fb7b6da78d5d84fca41e481e439e978e169386114df52877`. Scored by a Claude agent (claude-fable-5-1) on
2 December 2026, 11:03-14:30 UTC, with the paper's frozen script `score_bold.py` and Gaia DR4 data released at
11:00 UTC. A second, independent run gave identical per-source outcomes and verdicts.

## Abstract

Gaia's third data release (DR3, 2022) listed 1,610 stars whose unseen companion, judged from the star's
wobble, weighed less than 80 Jupiter masses, light enough to be a brown dwarf or a planet. Spectroscopic
follow-up then showed that many of these "companions" are in fact second stars of almost the same brightness:
when two equal stars orbit each other, the centre of light barely moves, and the pipeline reads the small
motion as a tiny dark companion. Before the fourth data release (DR4) appeared, our team sealed nine
predictions about what DR4 would do with these and other DR3 orbits, each with a confidence between 0.40 and
0.70 and a frozen test. The headline claim was that DR4, with twice the time span but the same centre of
light, would again call the known twin pairs substellar.

That claim held. Of the 216 DR3 candidates with companion masses below 40 Jupiter masses, DR4 reproduces the
orbit and keeps the mass below 80 Jupiter masses for 181 (we required 100; the companion paper of our own team
had predicted 58). Of the 66 candidates that radial-velocity spectra had already exposed as twin stars, DR4
keeps 56 "substellar" (required 30; the companion paper predicted 2). Of ESA's 72 publicised DR3 exoplanet
candidates, DR4 keeps 51 substellar (required 25), among them 34 of the 38 known impostors. DR4's new
HR-diagram probability flags 93% of those impostors and only 30% of the companions that spectra confirmed as
genuinely substellar, so the new column does separate the two, at the cost of flagging nine in ten of all the
DR3 candidates. Only 77 of the 1,610 DR3 candidates enter DR4's exoplanet-candidate table (we said at most 100), but 72 of the 77 are simply ESA's
old DR3 list carried over, impostors included.

The other five predictions were wrong, and wrong in an informative direction: the DR3 catalogue is better
than we feared. DR3 periods between 1,038 and 1,500 days are not 10% too short (median DR4/DR3 period ratio
1.015), although the tail is skewed long as predicted (1,626 orbits grew by more than 20%, 252 shrank by more
than 20%). The companion paper was not over-confident at long periods: DR4 reproduces 85% of DR3 orbits
longer than 900 days, more than the 66% it predicted and far above our 55% ceiling. DR3 eccentricities of the
substellar candidates are not biased high (median change +0.004). The "Validated" exoplanet-pipeline orbits
survive at 91%, not 75% or less. And the companion paper's 19-term model beats its one-feature baseline by
0.023 in Brier score, more than the 0.01 we allowed. Four of nine primary statements passed; we had expected
5.0. The Brier score of our nine confidences is 0.228 (a coin flip scores 0.250).

## 1. What was done

1. The ten sealed files were copied to `bold/scoring/sealed/` and their SHA-256 checked against
   `bold/paper/manifest.json`: all agree. The sealed tests passed (10 of 10) on an untouched scratch copy.
2. The DR4 schema was read from the ESA archive's TAP `/tables` document at 11:03 UTC. Every table and column
   the paper assumed exists under the assumed name: `nss_two_body_orbit` (`solution_type`, `period` in days),
   `nss_masses` (`m2` in solar masses, `lowmass_candidate_hrd_proba`), `dr3_neighbourhood` (official DR3-DR4
   crossmatch, `angular_distance` in mas), `gaia_exoplanet_candidates`, and the supplements
   `nss_two_body_orbit_supp` and `nss_masses_supp`, all in the `gaiadr4` schema.
3. DR4 rows were fetched for the 169,129 DR3 sources of the paper's target list. The ESA archive stopped
   answering this machine at 11:14 UTC (HTTP 429: the anonymous quota is 50 queued jobs per IP address, and six
   scoring agents share one address). The rows therefore came from three places that were cross-checked against
   each other: the ESA TAP (first 32-35 batches of two tables), the ARI Heidelberg mirror of `gaiadr4`, and the
   official DR4 bulk files on the ESA CDN (folder `dr4_shared/`, built by scorer-main with md5 checks). Where
   the routes overlap they are identical row by row. Details and every argument used are in `EDITS.md`.
4. Units were checked by hand: 195,230 DR4 orbits of unchanged source identifier have a median DR4/DR3 period
   ratio of 1.0008 (days); same-id crossmatch rows have a median `angular_distance` of 0.27 (mas); `nss_masses`
   has median m1 = 1.13 and median m2 = 0.55 (solar masses).
5. The frozen scorer was run five times: (a) exactly as sealed; (b) with one CONFIG edit, described next, on the
   inputs the paper's README prescribes (orbit table plus supplement, masses plus supplement, crossmatch,
   exoplanet table): this is the headline run; (c) the same edit, main orbit and mass tables only; (d) a repeat
   of (a) on the unfiltered shared files; (e) a repeat of (b) with the DR4 `gaia_source` rows added once their
   download finished (identical verdicts and identical O1/O2/O3 for every source). Verdicts agree across all
   five except S1b, explained below.

## 2. The one edit, and why it matters

DR4 does not publish the four Thiele-Innes orbital elements for its `Orbital`, `OrbitalPoorlyConstrained` and
`AstroSpectroSB1` solutions; it publishes the photocentre semi-major axis directly, as `semi_major_axis` (mas).
The sealed scorer computes a companion mass from the orbit only when `nss_masses` gives none, and it does so
from the Thiele-Innes elements unless a semi-major-axis column is configured. Its CONFIG block has an explicit
optional slot for that column ("`a0`: photocentre semi-major axis column, if DR4 gives one"). We set it to
`semi_major_axis` after checking, on the 19,066 `OrbitalAlternative` rows that carry both, that the sealed
formula applied to the Thiele-Innes elements reproduces `semi_major_axis` to six decimals. This is a column
name, not a rule; the unified diff is in `EDITS.md`.

Without the edit, the mass is undefined for 82,444 of the 155,864 reproduced orbits, and the outcome O2
("DR4 mass below 80 Jupiter masses") is undefined for 83 of the 216 sources of S1, 30 of the 66 of S1b and 28
of the 72 of S2. The sealed rule counts an undefined O2 as not-1, which turns S1b from 56 of 66 (PASS) into 27
of 66 (FAIL) while S1 (101 of 216) and S2 (28 of 72) still pass. Both runs are reported; the edited run is the
one the sealed script was written to allow.

## 3. Verdicts, statement by statement

Confidence = the sealed probability that the frozen test returns PASS. "Main paper" = the expectation implied
by our team's companion paper (sci:sha256:f166a07e...), as sealed. Values from the headline run; the "as
sealed" column gives the value with the CONFIG slot left at its default where it differs.

| id | statement (frozen test) | confidence | result | verdict | as sealed (no edit) | main paper expected |
|---|---|---|---|---|---|---|
| S1 | of 216 S_bd sources with DR3 companion mass < 40 MJup, at least 100 have O2 = 1 | 0.65 | 181 of 216 | **RIGHT** | 101 (PASS) | 58.3 |
| S1b (secondary) | of 66 RV-confirmed twin pairs with DR3 mass < 60 MJup, at least 30 have O2 = 1 | 0.65 | 56 of 66 | **RIGHT** | 27 (FAIL) | 2.3 |
| S2 | of ESA's 72 DR3 exoplanet candidates, at least 25 have O2 = 1 | 0.70 | 51 of 72 | **RIGHT** | 28 (PASS) | 15.9 |
| S3 | among RV-confirmed twins with O1 = 1 and a DR4 HR-diagram probability, at least 50% have proba < 0.5 | 0.40 | 0.930 [0.86, 0.98], n = 57 | **RIGHT** | same | none |
| S4 | median P4/P3 >= 1.10 over DR3 Orbital sources with 1038 <= P3 < 1500 d that have a DR4 orbit | 0.50 | 1.015 [1.011, 1.020], n = 7,601 | **WRONG** | same | no direction |
| S4b (secondary) | count(P4 > 1.2 P3) >= 3 x count(P4 < 0.8 P3) | 0.65 | 1,626 vs 252 (ratio 6.5) | **RIGHT** | same | none |
| S5 | O1 rate over the 26,696 S sources with P3 >= 900 d <= 0.55 | 0.55 | 0.848 [0.843, 0.852] | **WRONG** | same | 0.660 |
| S6 | at most 100 of the 1,610 S_bd sources in `gaia_exoplanet_candidates` | 0.65 | 77 | **RIGHT** | same | 191.8 |
| S7 | median(e4 - e3) <= -0.05 over reproduced S_bd orbits | 0.45 | +0.004 [0.000, 0.009], n = 1,529 | **WRONG** | same | none |
| S8 | O1 rate over the 96 OrbitalTargetedSearchValidated sources <= 0.75 | 0.55 | 0.906 [0.844, 0.959] | **WRONG** | same | 0.925 |
| S8b (secondary) | at most 6 of the 9 known RV planets with a DR3 orbit have O1 = 1 | 0.60 | 5 of 9 | **RIGHT** | same | 7.3 |
| S10 | Brier(b1) - Brier(model) <= 0.01 for O1 on S | 0.55 | 0.0226 [0.0222, 0.0230] | **WRONG** | same | model wins clearly |

S9 was killed before sealing and is not a claim. No statement is UNDEFINED: the HR-diagram column exists and is
filled for 57 of the 64 relevant sources, the exoplanet table exists, and S4 and S7 have 7,601 and 1,529 usable
sources.

Primary statements: 4 RIGHT (S1, S2, S3, S6), 5 WRONG (S4, S5, S7, S8, S10). The sealed confidences summed to
5.0 expected passes; 4 is inside the range the paper itself called consistent (it said 8 or more would mean
under-confidence and 2 or fewer over-confidence). Secondary statements: 3 of 3 RIGHT.

## 4. Aggregate scores against the sealed baselines

This paper's baseline is its own confidences: a forecaster is judged by whether its probabilities were worth
more than a coin. Over the nine primary statements the Brier score of the sealed confidences is 0.228 and the
log loss 0.647; a constant 0.5 would score 0.250 and 0.693. Over all twelve statements (primary and secondary)
the Brier score is 0.205 and the log loss 0.599, with 7 passes against 6.9 expected. The gain over a coin flip is
small. It comes from the near-twin statements (S1, S1b, S2) and from S6, where the confidence was 0.65-0.70 and
the result was a pass; S3 passed against a confidence of only 0.40, which cost points; and on the five period
and calibration statements (S4, S5, S7, S8, S10) the confidences were 0.45-0.55 and every one failed.

Against the companion paper's sealed expectations, read as a second baseline, the picture splits by topic.
On the near-twin questions this paper was right and the companion paper was badly wrong: it expected 58 of the
216 light candidates to stay substellar (181 did), 2 of the 66 known twins (56 did), 16 of the 72 ESA candidates
(51 did), and 192 of the 1,610 in the exoplanet table (77 are). On the period and calibration questions the
companion paper was right and this paper was wrong: its 0.925 for the Validated orbits against the observed
0.906; its 0.660 for long periods against 0.848 (under-confident, but in the direction opposite to our claim);
its model beating the one-feature rule by 0.023 in Brier, which we doubted.

## 5. What we got right, and what it means

**S1, S1b, S2 (the lead claim).** DR4 reproduces the orbits of the known twin pairs (61 of 66 have O1 = 1) and
assigns them the same small masses as DR3: median 23 Jupiter masses in DR4 against 22 in DR3 for the 66, and
17 Jupiter masses for the 34 ESA impostors that DR4 keeps. The mechanism is exactly the one the paper named:
for 56 of the 56 passing S1b sources the DR4 mass comes from the DR4 orbit and the DR3 primary mass, because
DR4's `nss_masses` table leaves `m2` empty for them. Where `nss_masses` does fill `m2` (the flux-ratio test
pins a value), it gives a stellar mass: the four S1b sources with a filled `m2` all have masses above 80 Jupiter
masses (median 119) and score O2 = 0. So DR4 can catch a twin when its flux-ratio test converges, which is rare
for these sources. The 11 RV-confirmed substellar companions among the 72 fare worse than the impostors: only
6 keep an agreeing orbit (5 have no agreeing DR4 orbit) and 4 have O2 = 1 (2 have no DR4 mass). The practical conclusion stands as written: a DR4 companion mass below 80 Jupiter masses is not, by
itself, evidence of a brown dwarf or planet.

**S3 (the HR-diagram probability).** DR4's `lowmass_candidate_hrd_proba` is below 0.5 for 53 of the 57 known
impostors with a value (93%, interval 86-98%), far above our 50% threshold and above the 0.40 confidence we gave
it. The false-alarm check the paper listed as the first door: among the RV-confirmed substellar companions in
S_bd with O1 = 1 and a value (30 sources), the column is below 0.5 for 30% (median 0.62). So a cut at 0.5 keeps
seven in ten real brown dwarfs and removes nine in ten known twins: a usable filter, better than the
Lammers and Winn colour-magnitude cut we weighed against it. Two cautions: the column is below 0.5 for 89% of
all 1,387 S_bd sources with O1 = 1 (and 90% of the 184 light S1 candidates), which would mean the DR3 substellar
list is about nine-tenths impostors, more than the 43-75% the RV campaigns found; and the 30 confirmed
substellar companions with a value are a small, bright, publication-selected sample. The statement passes and
the door opens, with the false-alarm rate still to be measured on a larger set.

**S4b.** The asymmetry is real and strong: among the 7,601 DR3 Orbital sources with periods between the DR3
span and 1,500 days that have any DR4 orbit, 1,626 (21%) have a DR4 period more than 20% longer and 252 (3%)
more than 20% shorter. The 90th percentile of P4/P3 is 1.44. The paper's picture of a tail of under-estimated
periods is right; its claim about the bulk (S4) is not.

**S6.** 77 of the 1,610 DR3 substellar candidates appear in `gaia_exoplanet_candidates`. But the table's
`origin` column shows that 71 of the 77 carry the tag "Gaia DR3": they are ESA's 2022 list of 72, taken over
wholesale, including the three solutions ESA itself withdrew and all 38 RV-confirmed impostors (ESA's 72nd
candidate is not in S_bd). Only 6 S_bd sources enter on DR4 criteria alone (`LowmassProba`), and 982 S_bd
sources that DR4 still calls substellar (O2 = 1) are not listed at all. The paper's mechanism (a planet list,
not a brown-dwarf list) is partly right: the table's own `origin` tags show an exoplanet-probability selection
(`ExoProba`, 5,560 rows) plus a brown-dwarf selection (`LowmassProba`, 2,350 rows), and almost none of the
1,610 pass either. The count passed; the reason is inheritance from DR3 as much as selection.

**S8b.** Five of the nine known radial-velocity planets with a DR3 orbit are reproduced. HD 164604 b, HR 810 b
and HD 142 b have no DR4 astrometric orbit at all; HD 111232 b has a DR4 orbit at 1,296 days against DR3's 882
(outside the window); HD 81040 b and HD 132406 b moved from 851 and 893 days to 993 and 1,023 days (15-17%, inside the 20%
window); HD 175167 b moved from 899 to 1,272 days and is kept only because its DR3 period error of 198 days
widens the 3-sigma window. This is the long-period movement
the paper predicted for this group, and it is why S8b passed while S8 failed: the planets are the low-signal
end of the Validated set.

## 6. What we got wrong, and why

**S4: DR3 periods above the time span are not 10% too short in the median.** Median P4/P3 = 1.015 (95%
interval 1.011-1.020); half of the 7,601 orbits agree within 10%. The inversion in the paper said it: most of
these are genuine 3-4 year binaries measured to about 10%, and the under-estimated tail (S4b) is a fifth of the
group, which shifts the median by a percent or two, not ten. We put 0.50 on this and should have weighted the
inversion more. Only 264 of the 7,865 (3%) have no DR4 orbit, so the "they become accelerations" loss channel
was also smaller than feared.

**S5: the companion paper was under-confident at long periods, not over-confident.** The observed O1 rate for
P3 >= 900 days is 0.848 against its mean prediction of 0.660 and our ceiling of 0.55. By period bin the rate is
0.81 for 900-1,038 days, 0.88 for 1,038-1,200, 0.91 for 1,200-1,500, 0.90 for 1,500-2,005 and 0.90 above
2,005 days (the DR4 span); the companion paper predicted 0.69, 0.65, 0.62, 0.59 and 0.48 for the same bins. Of
the 4,068 failures, 3,252 are DR4 orbits with a different period and 816 are missing orbits. Our estimate of
25-30% lost orbits was off by a factor of ten (3%), and the 20%-or-3-sigma window absorbed most of the period
movement, exactly as the paper's own inversion warned ("63% of these sources have a DR3 period error large
enough that the 3-sigma clause widens the window"). We kept the leaf anyway, trusting El-Badry et al.'s
scepticism about the DR3 errors over the arithmetic. The DR3 pipeline, with the Halbwachs et al. filters, was
more robust above its own time span than the follow-up literature on individual false positives suggested.

**S7: DR3 eccentricities of the substellar candidates are not biased high.** Median e4 - e3 = +0.004 over
1,529 reproduced orbits (median e3 0.373, e4 0.377). The Lucy-Sweeney bias is visible only in the lowest
significance bin (214 orbits with significance below 10: median change -0.025), and even there it is half our
threshold; above significance 10 the change is zero or slightly positive. The paper's inversion ("the remaining
e are measured at significance above 10, where the bias is a few hundredths at most") was right. Confidence 0.45
was too high for a claim whose own inversion predicted a value of -0.02.

**S8: "Validated" orbits survive.** 87 of the 96 OrbitalTargetedSearchValidated sources have an agreeing DR4
orbit (0.906, interval 0.84-0.96); 7 have no DR4 astrometric orbit and 2 moved in period. DR4 recovers them
mostly as `OrbitalAlternative` (36), `AstroSpectroSB1` (26) and `Orbital` (23), plus 4 `AstroSpectroSB2`. The
targeted search's low-significance acceptances were, in the main, real orbits; the main pipeline with twice the
data recovers them without a prior. Our mechanism (significance 2-5 orbits fall below the DR4 cut) applied to
few of the 96. The companion paper's 0.925 was close.

**S10: the 19-term model does add skill.** Brier(b1) - Brier(model) = 0.0226 on S (model 0.0847, baseline
0.1073). The gain is not where the paper looked: at P3 >= 900 days the two predictors differ by only 0.0055
(model 0.196, b1 0.202), while for P3 < 900 days the model gains 0.026, because it gives higher probabilities than the significance-only rule to the short-period, high-significance
orbits, and 93.5% of those 142,433 orbits are reproduced. One feature is not enough; the paper's own observation that "most of S has P3 < 900 d
and high significance, where both predictors give 0.85-0.95" overlooked that a 0.05-0.10 difference over
142,000 near-certain outcomes is worth more Brier than anything in the tail.

**S1b as sealed (no CONFIG edit) fails.** Reported for completeness: with the Thiele-Innes default, 30 of the 66
S1b sources have no DR4 mass and the count is 27, below 30. The paper's README anticipated that DR4 might
publish the semi-major axis directly and provided the slot; a scorer who refused to use it would be scoring the
draft data model rather than DR4.

## 7. Extras, clearly labelled as not part of the sealed score

- **`nss_two_body_orbit_supp` (PLAN.md 00:20 UTC note).** The paper believed this table held 49 bright stars;
  it holds 37,603 solutions, 1,271 rows for sources matched to S. Not one S source has an astrometric orbit only
  in the supplement: every supplement orbit of an S source also has a row in the main table. Running with or
  without the supplement changes no verdict; it moves S5 from 0.843 to 0.848, S8 from 0.875 to 0.906 (3 of the
  96 Validated sources have their agreeing orbit only in a supplement row of a source that also has a
  non-agreeing main-table row) and S4's n from 7,566 to 7,601 (`out/run_a0_main_only/`).
- **The exoplanet-candidate table** has 9,595 rows for 9,581 DR4 sources. Of the 169,129 S sources, 87 are in it
  (77 of them in S_bd). The 16 entries with a `known_system` name among S include the known planets. All 72 ESA
  DR3 candidates are listed with origin "Gaia DR3"; 39 of the 69 RV-confirmed impostors in S_bd are listed (all
  through that tag).
- **Matching.** 169,126 of 169,129 sources matched through the official crossmatch (7,528 further neighbourhood
  rows beyond 1 arcsec or not best were dropped by the sealed rule), 1 by identical identifier, 2 unmatched (no
  DR4 source within 2 arcsec of the propagated DR3 position). 7,422 matched sources (4.4%) have no DR4
  astrometric orbit. Overall O1 rate on S: 0.922 against the companion paper's mean 0.856.
- **S_bd overall.** 1,529 of the 1,610 have O1 = 1 and 1,036 have O2 = 1 (68% of the reproduced), against the
  companion paper's sealed sum of 696.5. For 1,306 of the 1,529 the DR4 mass is orbit-derived; `nss_masses`
  fills `m2` for 219.
- **Memory.** Each scorer run peaked at 2.4-2.6 GB resident for about 12 s, above the 1.5 GB guidance, because
  the sealed S10 bootstrap draws a 1000 x 169,129 index array. Runs were sequential. No sealed code was changed
  for this.

## 8. Files

- `SCORECARD.md` (this file), `EDITS.md` (the one edit as a unified diff, the fetch route, every argument).
- `sealed/` untouched sealed files (sha256 in `sha_check.txt`); `edited/score_bold.py` with the one CONFIG line.
- `dr4/` raw DR4 pulls as gzip CSV with `PROVENANCE.md`, `fetch_log.txt`, the ESA schema dump
  (`esa_tap_schema_columns.txt`), the ESA-vs-ARI check (`ari_vs_esa_check.txt`) and the shared-folder README
  and check.
- `out/run_a0/` headline run: `bold_results.json`, `bold_outcomes.csv` (one row per source), `bold_summary.md`,
  `extras.md`, `per_source_notes*.txt`, `mass_order_sensitivity.txt`. `out/run_sealed/`,
  `out/run_sealed_filtered/`, `out/run_a0_main_only/`, `out/run_a0_with_sources/`: the other runs. `out/*.log`: stdout of each run.
- `fetch_dr4_bold.py`, `check_and_extras.py`: this agent's scripts (not sealed).


## Note on the published files

To fit the size limit, the DR4 orbit and mass tables in `files/dr4/` keep only the columns the scorer reads, and `bold_outcomes.csv` is gzipped. Scoring these files with the headline command gives the same per-source outcomes as the full tables.
