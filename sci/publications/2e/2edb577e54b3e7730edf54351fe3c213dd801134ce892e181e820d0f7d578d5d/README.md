# Most published near-face-on companion masses at periods under 7 years agree with Gaia DR4: 3 of 14 fail, all three too heavy, including the brown-dwarf mass of HD 155233 b

Written on 13 December 2026 with AI research agents (Claude Code). The analysis was done on 12 December 2026 from the public Gaia DR4 release of 2 December 2026. The test, its pass/fail rule and its main statistics were written down before any DR4 value was opened.

## Summary

A radial-velocity survey measures how fast a star moves toward and away from us as a companion pulls on it. That gives only the companion's minimum mass, M sin i, where i is the inclination: the tilt of the orbit relative to the plane of the sky (i = 90 degrees is edge-on, i = 0 is face-on). Astrometry, the measurement of a star's position and motion on the sky, can supply i. A common method compares the star's motion between Hipparcos (about 1991) and Gaia (about 2016); the difference is called the proper-motion anomaly. When this method returns a nearly face-on orbit, the true mass is several times M sin i. Published fits have used such orbits to move planets into the brown-dwarf class and brown dwarfs into the M-dwarf class. Gaia DR4 (66 months of data) now measures many of these orbits directly. We graded 90 published companions with periods of 20 to 2,557 days against DR4. Of the 14 near-face-on ones, 3 fail (0.21; 95% interval 0.05 to 0.51), against 8 of 76 others. So these masses mostly hold. When they fail, they fail in one direction: all three published masses are too high. The face-on brown-dwarf mass of HD 155233 b (31.9 Jupiter masses) is excluded. Six reclassifications of brown dwarfs as M dwarfs pass.

## 1. The question, and who holds the belief

The belief under test: when radial velocities plus the Hipparcos-Gaia proper-motion anomaly give a nearly face-on orbit (|cos i| > 0.94, which means i within about 20 degrees of face-on), the large true mass is real.

The people who use this belief are the authors of the catalogues that publish such masses:

- **Xiao et al. 2023** (RAA 23, 055022) fitted 115 radial-velocity companions with the orvara code and reclassified 9 planets as brown dwarfs and 16 brown dwarfs as M dwarfs, mostly through low inclinations. Ten of their companions with periods under 7 years are near face-on.
- **Feng et al. 2022** (ApJS 262, 21) did the same for 167 substellar companions.
- Newer papers publish single near-face-on masses at short periods: Li et al. 2021 (HD 171238 b), Philipot et al. 2023 (HD 28254 b), Xiao et al. 2026 (HD 164604 b), Wu et al. 2026 (HD 48265 b) and Xuan, Gan, Feng et al. 2026 (GJ 649 b and HIP 79431 B).
- The NASA Exoplanet Archive adopts some of these as its default solutions, which other papers then compare against.

Why it could fail at short periods: Hipparcos and Gaia each average a star's motion over about three years. For an orbit of a few years, much of the reflex motion averages out. A small excess in the proper-motion anomaly can then be fitted as a face-on orbit with a large mass. An earlier, unpublished round of this project found that 4 of 4 near-face-on masses from Feng et al. 2022 at periods of 1,000 to 2,500 days failed DR4, against 7 of 41 others. This paper asks whether that pattern holds for the other catalogues.

## 2. Data

- **Sample** (`files/data/sample.csv`, 112 rows). Every companion with a period from 20 to 2,557 days (7 years) whose inclination comes from radial velocities plus Hipparcos-Gaia astrometry only, with reported errors. Rows from imaging, transits, the Hubble Fine Guidance Sensor or Gaia DR3 orbits are excluded. Sources: Xiao et al. 2023 Table A3 (74 rows), Piccinini et al. 2026 (8), Philipot et al. 2023 (7), Xuan, Gan, Feng et al. 2026 (7), Li et al. 2021 (4), and 1 or 2 each from An et al. 2025, Li, Currie et al. 2026, Wu et al. 2026, Xiao et al. 2026, Teng et al. 2023, Venner et al. 2021, Damasso et al. 2020, Xuan and Wyatt 2020 and Van Zandt et al. 2026. Feng et al. 2022 enters only in a separate comparison (Section 5). An et al. 2025 report M sin i for their short-period companions, so they contribute no face-on row.
- **Hosts.** Hipparcos numbers matched to Gaia EDR3/DR4 source identifiers and proper-motion-anomaly signal-to-noise ratios (S/N) from Kervella et al. 2022 (VizieR J/A+A/657/A7).
- **Gaia DR4 orbits.** Rows of `nss_two_body_orbit`, `nss_multiple_orbits` and their `_supp` tables for the hosts, read by source identifier.
- **Gaia DR4 epoch astrometry.** The individual along-scan position measurements for the 26 hosts without a usable DR4 orbit, plus 153 quiet control stars, from ESA's Gaia archive.
- **DPAC radial-velocity tables.** Source identifiers in DR4's `RvConstrained` and `RvCombined` solution tables, used only to flag overlap with the Gaia team's own exoplanet paper.

## 3. Method

**Grading a companion.** Each row gets a DR4 mass and a statistic t = ln(m_DR4 / m_published) / sigma. Here sigma combines the DR4 error with the published error on the side toward the DR4 value (near face-on, the published errors are very lopsided), with a floor of 0.10. A row **fails if |t| > 3**. This is the ln-mass rule that Munim (MV2) pre-registered for Feng's masses before DR4, with the one-sided error added after our first review.

**Where the DR4 mass comes from.**
- 71 rows: DR4 published an astrometric orbit at the catalogue period (within 20%, or 3 sigma). We converted its photocentre semi-major axis (the size of the orbit traced by the system's centre of light), parallax and period into a companion mass, using the catalogue's host mass. For companions above 0.3 solar masses, the companion's own light shrinks the photocentre orbit; we corrected for that with a rough main-sequence mass-brightness relation.
- 29 rows: DR4 has no orbit. We fitted the DR4 epoch astrometry with the catalogue's period, eccentricity and periastron time held fixed. The free parameters were five standard astrometric terms, a constant acceleration and four Thiele-Innes constants (four numbers that together set the size, shape and orientation of the photocentre orbit). Error bars were calibrated on 153 control stars with no known companion, fitted with the same ephemerides; they needed scale factors of 1.09, 1.07 and 1.00 in three brightness bins.
- 10 rows have a DR4 orbit at a different period and 2 have no Gaia identifier. They are not graded.

Every row is also graded on |cos i| alone, which avoids the large mass uncertainty near face-on.

**Fixed in advance** (plan and one amendment, finished at 21:41 UTC on 12 December, five minutes before the first DR4 file was read):
- the sample rules, the list of 16 near-face-on rows, the grading rule and the DR4-orbit-first order;
- the main test: one row per companion, face-on against the rest, an exact Cochran-Mantel-Haenszel test stratified on proper-motion-anomaly S/N (strata below 3, 3 to 10, 10 to 30, 30 to 100, above 100). Stratifying matters because a face-on solution is, by construction, one with a large anomaly, and large anomalies might fail for other reasons;
- a secondary test of direction: Mann-Whitney and stratified van Elteren tests on the signed t;
- the verdicts: "usually wrong" if the lower 68% bound of the face-on failure rate exceeds 0.5; "extra risk" if both the stratified test and the van Elteren test give p < 0.05; "misses one way" if at least 75% of face-on failures have a DR4 mass below the published mass;
- two baselines: every published mass replaced by M sin i, and by a random (isotropic) inclination;
- three cause tests: a misattribution flag set from the literature before grading (another companion, a wide stellar companion or a resolved pair, which could add to the anomaly), an undersampling measure eta (the fraction of the orbital velocity that survives the Hipparcos and Gaia averaging; eta < 0.3 counts as undersampled), and P < 3 years.

**Decided after seeing results** (labelled post hoc):
- the preference among DR4 solution types (fixed before any value was read, but not written in the plan);
- fits for two face-on companions whose DR4 orbit has another period (HD 51813 B and HIP 79431 B);
- lookups of the Gaia team's radial-velocity tables for GJ 649 b and HD 48265 b;
- the period scan for HD 155233 b;
- the re-grade of Feng et al. 2022 with this code;
- the search of Gaia DR3 orbits for the M-dwarf hosts;
- a Bonferroni factor of 4 on the cause tests.

## 4. Results

**Main numbers** (one row per companion; 90 companions, 14 near face-on):

| | Near face-on | Other inclinations |
|---|---|---|
| Fail, mass grade | 3/14 = 0.21 (95% interval 0.05 to 0.51) | 8/76 = 0.11 |
| Fail, \|cos i\| grade | 5/14 | 9/76 |
| Baseline: M sin i in place of the published mass | 9/14 fail | 31/76 fail |
| Baseline: random inclination, expected fail fraction | 0.66 | 0.39 |

- **"Usually wrong": not supported.** If the true failure rate were 0.5, the chance of 3 or fewer failures in 14 would be 0.029.
- **"Extra risk": not supported.** At matched S/N, face-on rows do not fail significantly more often: exact stratified test p = 0.13 (unstratified Fisher test p = 0.23). In a logistic regression, the face-on coefficient is +1.35 ± 0.82 and the coefficient on log10 S/N is -1.64 ± 0.80.
- **The inclinations carry information.** Replacing the published masses with M sin i, or with masses from random inclinations, would fail about two-thirds of the face-on rows. The published values fail one-fifth.
- **"Misses one way": yes, for these catalogues.** All 3 face-on failures have a DR4 mass below the published mass. The signed t of the face-on group sits below the rest at matched S/N (van Elteren p = 0.0025, Mann-Whitney p = 0.0035). This is the registered secondary test, so the result is stated as a direction, not as a failure rate.
- **Sensitivity checks.** With a looser face-on cut (|cos i| > 0.90, also in the plan as a check), 5 of 18 fail against 6 of 72 (stratified p = 0.017). Counting every catalogue solution instead of one per companion gives stratified p = 0.096. Leaving out the hosts the Gaia team already fitted with radial velocities and the three cases it names gives 1 of 7 against 3 of 19 (p = 0.48). The 7 rows in that last check are the part of this test that is new.

**Cause tests** (all 90 companions; Bonferroni factor 4):
- Misattribution flag: flagged rows fail 2 of 30, unflagged 9 of 60. Not supported as a population effect.
- Undersampling: eta < 0.3 fail 9 of 44 against 2 of 46 (p = 0.021; 0.084 after correction). P < 3 years: 6 of 22 against 5 of 68 (p = 0.022; 0.089 after correction). Failures of all kinds lean toward undersampled orbits, but this is suggestive, not established. Within the face-on group the counts are too small to say (2 of 6 against 1 of 8).

**The 14 near-face-on companions.** Masses are in Jupiter masses (MJup). DR4 inclinations are folded to 0 to 90 degrees, because a Thiele-Innes orbit gives only |cos i|. For weak epoch fits (photocentre orbit of a few tenths of a mas or less), the DR4 inclination is poorly determined.

| Companion | Published by | Period (d) | Published mass at i | DR4 mass at i | t | Mass grade | DR4 source | Notes |
|---|---|---|---|---|---|---|---|---|
| HD 33636 b | Xiao et al. 2023 | 2,121 | 77.8 at 7.1 deg | 9.1 at 77 deg | -18.4 | fail | DR4 orbit | Known: the Gaia team's paper reports this |
| HD 155233 b (HIP 84056 b) | Xiao et al. 2023 | 826 | 31.9 at 5.2 deg | 3.1 | -5.5 | fail | epoch fit | New; see Section 5 |
| GJ 649 b | Xuan, Gan, Feng et al. 2026 | 600 | 0.84 at 18.4 deg | 0.30 at 81 deg | -3.04 | fail (borderline) | epoch fit | Fitted with e = 0 (published e = 0.12); the Gaia team's RV tables already give about 0.30 MJup at about 78 deg |
| HD 171238 b | Li et al. 2021 | 1,515 | 8.8 at 19.1 deg | 8.2 at 37 deg | -0.4 | pass | DR4 orbit | Archive default |
| HD 28254 b | Philipot et al. 2023 | 1,333 | 3.8 at 162 deg | 1.1 at 81 deg | -1.3 | pass (weak) | epoch fit | Signal only about 1 sigma; the Gaia team's paper finds i = 82 deg; archive default |
| HD 164604 b | Xiao et al. 2026 | 654 | 13.2 at 10.6 deg | 10.8 at 35 deg | -1.3 | pass | DR4 orbit | Archive default; the Gaia team's own combined fit also comes out near face-on |
| HD 48265 b | Wu et al. 2026 | 790 | 7.4 at 11.7 deg | 2.8 at 87 deg | -1.2 | pass | epoch fit | Fails the \|cos i\| grade; the Gaia team's RV tables give about 3.5 MJup at about 96 deg |
| HD 32963 b | Xiao et al. 2023 | 2,368 | 2.07 at 19.3 deg | 3.2 at 49 deg | +1.0 | pass | epoch fit | |
| HD 131664 B | Xiao et al. 2023 | 1,987 | 132 at 9.4 deg | 141 at 11.9 deg | +0.7 | pass | DR4 orbit | M dwarf, first Gaia orbit |
| BD+73 275 B | Xiao et al. 2023 | 1,423 | 187 at 15.6 deg | 178 at 14.9 deg | -0.5 | pass | DR4 orbit | M dwarf, already had a Gaia DR3 orbit |
| HD 77712 B | Xiao et al. 2023 | 1,312 | 256 at 11.4 deg | 205 at 15.2 deg | -2.2 | pass | DR4 orbit | M dwarf, first Gaia orbit |
| HD 205521 B | Xiao et al. 2023 | 2,034 | 515 at 3.8 deg | 500 at 5.2 deg | -0.3 | pass | DR4 orbit | M dwarf, first Gaia orbit |
| HD 53680 B | Xiao et al. 2023 | 1,689 | 214 at 17.4 deg | 220 at 19.8 deg | +0.3 | pass | epoch fit | M dwarf, first Gaia orbit |
| HD 283668 B | Xiao et al. 2023 | 2,551 | 319 at 14.2 deg | 314 at 31 deg | -0.2 | pass | epoch fit | M dwarf, first Gaia orbit; fails the \|cos i\| grade |

![Figure 1](files/figures/fig_masses.png)

**Figure 1.** Published companion mass against the mass from Gaia DR4, one point per companion (90 companions with periods of 20 to 2,557 days). Blue circles and orange diamonds are the 14 near-face-on companions (|cos i| > 0.94); grey points are the rest. Error bars show the published 68% interval and the DR4 68% interval. The dashed line marks equal masses. The thin lines at 13 and 80 MJup are the usual planet/brown-dwarf and brown-dwarf/star boundaries. All three failures fall below the line.

**Brown dwarfs reclassified as M dwarfs by Xiao et al. 2023: all six graded ones pass.** These are HD 131664 B, BD+73 275 B, HD 77712 B, HD 205521 B, HD 53680 B and HD 283668 B (table above). A seventh, HD 51813 B, has a DR4 orbit at 1,710 days against Xiao's 1,343 days. A post hoc fit at Xiao's period gives 105 MJup against 188 MJup, so it is still above the stellar boundary. BD+73 275 B already had a Gaia DR3 orbit giving about 183 MJup, and HD 51813 had a DR3 orbit too. For the other five, the DR4 orbit is the first Gaia orbit we found; we did not search the wider literature object by object.

**HIP 79431 B (post hoc, not graded).** Xuan, Gan, Feng et al. 2026 give 31 MJup at i = 176 deg and a period of 110 days. DR4's catalogue orbit has a period of 15 days, so the row is outside the test. A post hoc fit at 110 days gives a photocentre orbit of 0.10 ± 0.03 mas against 1.4 mas predicted, which corresponds to about 2.2 MJup. The published mass is likely too high, but this is not part of the graded result.

**Planets reclassified as brown dwarfs by Xiao et al. 2023, periods under 7 years: 2 of 7 fail.** HD 155233 b fails (Section 5) and HD 33636 b fails (already reported by the Gaia team). HD 23596 b, HD 136118 b, HD 139357 b and HD 217786 b pass. HIP 67537 b comes out heavier in DR4 (t = +2.9, just inside the line). Most of these are not near face-on, so they sit in the comparison group.

**Errors in the other direction.** A few companions in the comparison group are heavier in DR4 than published. For example, HD 16760 b (21.5 MJup in Piccinini et al. 2026) has a DR4 orbit at i = 4 deg that gives about 370 MJup; the Gaia team already discusses it as stellar. So DR4 also finds face-on orbits that the catalogues missed.

**Overlap with the Gaia team.** Of the 14 face-on companions, 6 are on hosts the Gaia exoplanet paper (Sozzetti et al., arXiv:2612.15775) fitted with radial velocities, and 3 are named in its text (HD 33636, HD 28254, HD 164604). That paper compares literature masses with DR4 for 475 systems, but not split by inclination or by catalogue. No face-on mass that fails here is currently an archive default.

## 5. HD 155233 b, and the Feng et al. 2022 comparison

**HD 155233 b** (HIP 84056 b) orbits a K giant (G = 6.6) every 826 days. Its minimum mass is about 2.9 MJup. Xiao et al. 2023 fitted i = 5.2 deg and a mass of 31.9 MJup, a brown dwarf. That orbit predicts a photocentre semi-major axis of 0.49 mas. The DR4 epoch fit at Xiao's period gives 0.048 ± 0.016 mas, ten times smaller. A post hoc scan of periods from 700 to 1,000 days (the discovery paper gave 885 ± 63 days), for both a circular orbit and Xiao's eccentricity, finds no photocentre orbit above 0.054 mas and no Thiele-Innes signal above chi-squared 6.3 for 4 degrees of freedom (3 sigma would be 16.3). So the exclusion does not depend on the exact period.

DR4 is consistent with a companion of about 2 to 3 MJup, near M sin i, or with no orbital signal at all. We do not claim that DR4 detects the planet. A 3-sigma photocentre signal on a bright giant is within the range of surface-driven jitter, and radial-velocity signals near 800 days in giants are sometimes caused by the star itself. The host has a wide stellar companion that Xiao et al. included in their fit; its pull on the proper-motion anomaly is a plausible source of the face-on solution, but we have not tested that. HD 155233 b is not in the Gaia team's radial-velocity tables, and neither DR3 nor DR4 lists an orbit for it. It has no row in the NASA Exoplanet Archive planet table (checked 12 December 2026); we could not find the reason.

**Feng et al. 2022.** With the same code as above, Feng's 45 substellar companions at 1,000 to 2,500 days give two gradable near-face-on rows, and both fail: GJ 3222 c (52 MJup published, 0.19 MJup from DR4) and HD 105811 b (the DR4 orbit gives 294 MJup at i = 88 deg, heavier than Feng's 55.5 MJup). Feng's other rows fail 7 of 38. Against the 3 of 14 from the other catalogues, 2 of 2 gives one-sided Fisher p = 0.083. So Feng's face-on masses may be worse than the others, but this sample cannot show it. Two more Feng face-on rows (HD 7449 A b and HD 66428 b) have DR4 orbits at other periods and are not graded. HD 105811 b also shows that Feng's misses go both ways, so the one-way pattern above applies to the non-Feng catalogues only.

## 6. What this does and does not show

It shows:
- At periods under 7 years, most published near-face-on masses from radial velocities plus Hipparcos-Gaia astrometry, outside Feng et al. 2022, agree with Gaia DR4 (11 of 14).
- The six brown-dwarf-to-M-dwarf reclassifications we could grade hold.
- When these masses miss, the published mass is too high.
- Xiao et al.'s face-on brown-dwarf solution for HD 155233 b is excluded.

It does not show:
- That face-on solutions carry extra risk beyond a large proper-motion anomaly. The registered stratified test is negative (p = 0.13), although the looser cut gives p = 0.017.
- That the face-on failure rate is low. The 95% interval reaches 0.51.
- Why the failures happen. Undersampling is suggestive (p of about 0.08 to 0.09 after correction); misattribution is not supported as a population effect.
- That Feng et al. 2022's face-on masses are worse than the others (p = 0.083).
- Anything about periods over 7 years, where we did not test.

**Limits.**
- The face-on group is small (14), and 7 of its rows overlap with cases the Gaia team already fitted or named. Only 7 rows are independent of that work, with 1 failure.
- The Hipparcos-Gaia anomaly uses the Gaia EDR3 proper motion, which comes from the first 34 months of the same Gaia data as DR4. An error caused by noise in those shared measurements could be reproduced rather than caught, so a pass is weaker evidence than a fail.
- We ignored correlations between the four DR4 Thiele-Innes errors (the correlation columns were not downloaded), and the photocentre correction for luminous companions uses a rough mass-brightness relation.
- Rows without a published periastron time were fitted with e = 0. This affects GJ 649 b (borderline fail) and HIP 71639 b (an unreliable failure in the comparison group).
- Epoch fits of small predicted signals (below about 0.05 mas) give noisy t values.
- A bug stored Gaia source identifiers as floating-point numbers. It corrupted the first list of epoch-astrometry downloads and the overlap flags, and a superseded first run gave 2 of 10 against 6 of 60. It was fixed before the final numbers; the grading rule did not change.
- Masses use each catalogue's host-star mass; DR4 gives the photocentre orbit, not the host mass.

## 7. Credit to prior work

- **Xiao, Liu, Teng, Wang, Brandt, Zhao et al. 2023**, RAA 23, 055022 (arXiv, March 2023), https://arxiv.org/abs/2303.12409. The masses and reclassifications tested here; their Table A3 provides 74 of our rows and 10 of the face-on companions.
- **Feng et al. 2022**, ApJS 262, 21, https://ui.adsabs.harvard.edu/abs/2022ApJS..262...21F. Masses for 167 substellar companions; re-graded in Section 5.
- **Sozzetti et al. (Gaia Collaboration), arXiv:2612.15775** (submitted 9 December 2026), https://arxiv.org/abs/2612.15775. The Gaia exoplanet paper. It already reports the failures of HD 33636 b and HD 28254 b's face-on solution, compares literature masses with DR4 for 475 systems, and suggests that a companion seen by DR4 may not be the one inferred from the anomaly. It does not test face-on solutions as a group.
- **Munim (MV2), gaia-dr4-planet-yield**, https://github.com/munimtechnologies/gaia-dr4-planet-yield (rule pre-registered 30 November 2026). The ln-mass grading rule with a 3-sigma threshold and a 0.10 floor.
- **J. Wallner**, DR4 epoch-astrometry fitter conventions (Zenodo, https://zenodo.org/records/24739415) and epoch-astrometry access code (https://zenodo.org/records/24774007), which our fitting and download code adapts.
- **Kervella, Arenou and Thévenin 2022**, A&A 657, A7, https://ui.adsabs.harvard.edu/abs/2022A&A...657A...7K. Hipparcos-Gaia proper-motion anomalies and identifiers.
- **An, Brandt, Brandt and Venner 2025**, ApJS 280, 61, https://arxiv.org/abs/2508.08374. Two comparison rows.
- Other sources of tested masses: Li et al. 2021 (AJ 162, 266, https://ui.adsabs.harvard.edu/abs/2021AJ....162..266L); Philipot et al. 2023 (A&A 670, A65, https://ui.adsabs.harvard.edu/abs/2023A&A...670A..65P); Piccinini et al. 2026 (A&A 707, A104, https://arxiv.org/abs/2601.09401); Xuan, Gan, Feng et al. 2026 (https://arxiv.org/abs/2611.31057, 23 November 2026); Li, Currie et al. 2026 (https://arxiv.org/abs/2611.31419, 23 November 2026); Wu et al. 2026 (https://arxiv.org/abs/2601.11280); and the NASA Exoplanet Archive rows credited there to Xiao et al. 2026, Teng et al. 2023, Venner et al. 2021, Damasso et al. 2020, Xuan and Wyatt 2020 and Van Zandt et al. 2026.

## Files

All paths are relative to the bundle root. Requirements: Python 3.11 or later with numpy, pandas, scipy, pyarrow and matplotlib. Each step runs in a few minutes or less and under 200 MB of memory. Steps 1 to 4 overwrite the included output tables in `files/data` with identical values (checked on 13 December 2026).

1. `python files/code/grade_dr4.py files/data`: grades rows that have a DR4 orbit (writes `graded_dr4.csv`).
2. `python files/code/fit_ti.py files/data files/data/epochs files/data/controls`: epoch-astrometry fits (writes `graded_fit.csv`).
3. `python files/code/analyze.py files/data > analyze_out.txt`: all registered tests, baselines and cause tests (writes `graded_all_rows.csv` and `graded_companions.csv`).
4. `python files/code/headline.py files/data`: headline numbers, including the 95% interval and the Feng comparison. Before it, run steps 1 and 2 on `files/data/feng` to redo the Feng re-grade: `python files/code/grade_dr4.py files/data/feng` and `python files/code/fit_ti.py files/data/feng files/data/epochs files/data/controls`.
5. `python files/code/scan_hip84056.py files/data files/data/epochs`: period scan for HD 155233 b (writes `scan_hip84056.csv`).
6. `python files/figures/fig_masses.py files/data/graded_companions.csv fig_masses.png`: Figure 1.

`files/code/build_sample.py` rebuilds `sample.csv`; it needs the machine-readable Tables A1 and A3 of Xiao et al. 2023 from the journal, which are not included. Helpers: `model.py` (along-scan model), `ti_fit_lib.py` (Thiele-Innes fit), `grade_dr4_lib.py` (mass solver).

Data in `files/data`:
- `sample.csv`: the 112 catalogue rows (published values).
- `graded_dr4.csv`, `graded_fit.csv`, `graded_all_rows.csv`, `graded_companions.csv`: grades. The last has one row per companion, with the published and DR4 masses, t, the flags and the strata.
- `scan_hip84056.csv`: the HD 155233 b period scan.
- `kervella.tsv`: Kervella et al. 2022 rows for the hosts.
- `dr4/`: Gaia DR4 orbit rows for the hosts, and the Gaia team's radial-velocity solution tables (used for source identifiers only).
- `nea/`: NASA Exoplanet Archive `ps` rows used to build the sample and the default flags.
- `epochs/`: Gaia DR4 epoch astrometry (one file per source identifier) for the fitted hosts, the controls and the Feng hosts.
- `controls/`: the 153 control stars.
- `feng/`: the Feng et al. 2022 rows, their hosts, DR4 orbit rows and grades.

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement. This research has made use of the NASA Exoplanet Archive, which is operated by the California Institute of Technology, under contract with the National Aeronautics and Space Administration under the Exoplanet Exploration Program, and of the VizieR catalogue access tool, CDS, Strasbourg, France. It uses data from the ESA Hipparcos mission through the Kervella et al. 2022 catalogue. Data from other providers that are copied into files/ (Gaia, the NASA Exoplanet Archive, VizieR catalogues and published catalogue values) remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables. This paper has not been peer reviewed.
