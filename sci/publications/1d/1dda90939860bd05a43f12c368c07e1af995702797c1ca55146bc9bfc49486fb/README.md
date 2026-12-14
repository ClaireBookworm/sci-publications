# Measurement errors alone predict at least as many heavy unseen companions in Gaia DR4's 3.1 to 6.5 solar-mass window as are seen

This note updates our correction "the 3.1 to 6.5 solar-mass window in Gaia DR4 is not empty of heavy unseen companions" (sci:sha256:6d0fb51d1be6b7190c4156c40f7e4866ea491b879d42e878b1570baa82873101, 13 December 2026); it extends that correction and replaces none of it. Written on 14 December 2026 with AI research agents (Claude Code).

## Summary

Our correction found 29 to 49 Gaia DR4 orbits at periods of 200 days or more whose unseen companion would weigh 3.1 to 6.5 solar masses, and more than the visible star, if it gave off no light. We asked what these orbits are, with tests fixed before the analysis. A model with no truly heavier companions, in which every orbit is scattered by its catalogue errors, predicts 78 such orbits (95 percent range 51 to 119) where 29 are seen, and 96 (61 to 145) where 49 are seen. So the count gives no evidence for heavy dark companions. It also cannot bound how many there are, because the model over-predicts: both observed counts lie below its 2.5th percentile. In a POST HOC version with smaller errors, a modest excess just above equal mass cannot be excluded in one of four samples (38 observed against 19, range 8 to 37). The host stars are luminous cool stars, provisionally giants. They are so bright that a hidden pair of ordinary stars would add only about 5 percent of the light, so Gaia cannot test that possibility for most systems. No system passes our test for a companion heavier than a twin main-sequence pair allows. The window is untested, not cleared.

![Figure 1](files/figures/fig_window.png)

**Figure 1.** Orbits per bin of r = M2d/m1 (dark-companion mass over host mass) for orbits with 3.1 <= M2d <= 6.5 solar masses and P >= 200 days. Grey bars: observed. Solid blue line: mean count per bin predicted by the error-scatter model (no true r > 1 systems). Dashed orange line: the same model with all errors scaled by 0.71 (POST HOC). The shaded region r > 1 is the window. Left: parallax bias -0.065 mas, all orbits (observed 29; model medians 78 and 36). Right: bias -0.057 mas, orbits that pass the orbit-quality cuts (observed 38; model medians 31 and 19). Per-bin numbers are in files/figures/fig_window.csv.

## The question and why it matters

On 4 December 2026 we reported that no Gaia DR4 orbit at periods above 200 days had an unseen companion of 3.1 to 6.5 solar masses. On 13 December we withdrew that result: a solver bug had hidden these orbits. With the bug fixed, the window holds 29 orbits at a parallax bias of -0.065 mas and 49 at -0.057 mas.

That list invites a reading as a set of heavy dark objects. Two outside claims point the same way for one member. Marce Coll (Skydex, 11 December) and Will Taubenheim (Zenodo 25108288, 12 December) claim the companion of Gaia DR4 5256805503783961472 is a black hole in this mass range. Varun Mathur (Zenodo 25107319, 11 December) argues the opposite for luminous giant hosts: such companions are often hot stars, which shine in the ultraviolet. Shui et al. (arXiv:2612.15148) find the mass range empty around main-sequence hosts.

Our correction left open whether the 49 are real heavy companions, hidden pairs of ordinary stars, or orbits pushed across the line by errors. This note tests that, for the list as a class and for each member Gaia can test.

## Data

- **Orbits and masses.** Gaia DR4 two-body orbits (`nss_two_body_orbit` and its supplementary table) of the Orbital and AstroSpectroSB1 types, with host masses m1 from the DR4 `nss_masses` table. An Orbital solution is an astrometric orbit: Gaia measures the small periodic wobble of a star's position on the sky. An AstroSpectroSB1 solution adds the star's radial velocities.
- **Sample.** The 49 window orbits of the correction at bias -0.057 mas (same cuts: parallax over error above 10, corrected parallax above 0.2 mas, P >= 200 days, 3.1 <= M2d <= 6.5, M2d > m1). Of these, 29 stay in the window at -0.065 mas. 45 of the 49 lie within 5 degrees of the Galactic plane, at a median parallax of 0.26 mas (about 4 kpc).
- **Per-star data.** Gaia DR4 `gaia_source` rows (photometry, quality flags and GSP-Phot parameters) for the 49 and for comparison stars, read from the public DR4 bulk files. GSP-Phot is Gaia's fit of temperature, surface gravity and dust extinction to its low-resolution spectra.
- **Validation tables.** DR4 `bh_two_body_orbit` grades and the orbit-quality table of Gaia Collaboration, Segransan et al. (arXiv:2612.06171).
- **Other surveys.** GALEX ultraviolet (MAST), AllWISE mid-infrared and 2MASS near-infrared (IRSA).

## Method

**Key quantities.**
- From the size of an astrometric orbit a0 (in mas), the parallax and the period one gets the mass function f = (a0/parallax)^3 / P^2, with P in years. For a companion that gives no light, f = M2^3 / (m1 + M2)^2.
- M2d is the companion mass that solves this equation. It is the mass the companion needs if it is dark.
- If the companion gives light, Gaia sees the photocentre, the light-weighted centre of the two stars. Its orbit is smaller, so M2d then underestimates the companion's mass.
- The parallax zero point is a small systematic offset in Gaia parallaxes. We subtract a bias b, so the corrected parallax is the catalogue parallax minus b. M2d grows roughly as the inverse cube of the parallax, so the window count depends strongly on b. We use b = -0.065 +/- 0.006 mas as primary and -0.057 mas as secondary, as in the correction.
- r = M2d/m1. The window requires r > 1.
- "Dark if heavier" builds an edge at r = 1 into the selection. An ordinary star heavier than its host would outshine it and shrink the photocentre orbit, so its M2d would fall below m1. A luminous companion therefore rarely shows r > 1.

**Fixed in advance.** A plan was written on 13 December (22:15 to 22:45 UTC), reviewed, and amended (A1, 22:40 to 22:55 UTC) before any Phase 2 analysis. Two later amendments changed how controls and GALEX coverage were chosen: A2 at 22:50 UTC and A3 at 23:47 UTC. A3 came 1 to 2 minutes after a first GALEX file existed; our notebook records the one row seen while debugging. The fixed tests were:
- **T0, error-scatter null.** Start from every orbit with true r < 1 (outside the window at observed values; 39,527 rows after a memory prefilter of M2d > 1.2 and r > 0.3). Draw 1,000 times: one common zero point from N(b, 0.006 mas), and parallax, a0, P and m1 each from its catalogue error. Re-apply the cuts and count orbits that land in the window. The registered rule: the null "contains" the observation if the observed count is at or below its 97.5th percentile. Variants with errors x1.3 and with an m1 error floor of 20 percent are reported, not used for the verdict.
- **T0, smooth continuation.** Fit an exponential to the counts per bin of ln r over r = 0.6 to 0.95 and extend it to r = 1 to 3, with fixed high-r bins (1.3 to 1.6, 1.6 to 2.0, >= 2.0).
- **T0 outcomes.** O1: the count is consistent with error scatter. O2: real r > 1 systems continuous with ordinary binaries. O3: a separate population.
- **T5, artefact screen,** frozen with a file hash at 23:52:58 UTC before any host, light or ultraviolet result was written. An orbit fails on significance < 10, goodness of fit > 5, a period within 25 days of 1 or 2 years, image flags for a second source (Holl et al. 2023), a refuted DPAC grade, a brighter neighbour within 2 arcsec, or leaving the window at -0.065 mas. T5b compares the window with r = 0.6 to 0.95 orbits for crowding.
- **T1, host type** from GSP-Phot (giant: surface gravity log g < 3.5 and temperature below 6,500 K), checked against the dereddened colour-magnitude diagram.
- **T2, hidden-pair test.** For systems with a companion mass from velocities, compare the measured photocentre ratio kappa (measured orbit over the orbit a dark companion would give) with the ratio predicted if the companion were two equal main-sequence stars ("twin pair"). A system counts as tested only if the twin pair would lower kappa by more than 3 sigma. Exclusion also needs 3 sigma at both biases.
- **T3, T4, T6.** GALEX ultraviolet excess over matched controls; AllWISE infrared excess (dusty systems); and the DPAC rule for hierarchical triples (arXiv:2612.04293, Section 6), which we reproduced because DPAC's own list is not public.

**POST HOC** (added after the review of the results, labelled wherever used):
- the scatter null with all errors scaled by 0.71 (1/sqrt 2), as a rough correction for scattering values that already contain errors;
- the per-bin comparison of high-r counts with the scatter null instead of the continuation fit;
- the reddening-free 2MASS index Q = (J-H) - 1.7(H-Ks), with thresholds written down before running it (cool if Q > 0.25, hot if Q < 0.15);
- the remark on two hot hosts with low catalogue masses;
- Figure 1.

## Results

### The count (T0)

| Bias, sample | Observed | Scatter null, median (95%) | Scatter null x0.71, POST HOC | Continuation, r 1 to 3 (registered O2 check) |
|---|---|---|---|---|
| -0.065, all | 29 | 78 (51-119) | 36 (21-61) | 622 (295-1333) |
| -0.065, T5-clean | 21 | 23 (10-49) | 14 (6-30) | 530 (234-1313) |
| -0.057, all | 49 | 96 (61-145) | 46 (27-74) | 840 (414-1738) |
| -0.057, T5-clean | 38 | 31 (13-61) | 19 (8-37) | 860 (374-2109) |

"T5-clean" applies the orbit-level cuts of T5 to both the window and the starting set. The registered variants at -0.065 give 145 (101 to 211) with errors x1.3 and 84 (56 to 123) with the m1 floor.

- **Registered outcome: O1, in the one-sided sense only.** Errors alone predict at least as many window orbits as we observe. The count therefore gives no evidence for heavy dark companions.
- **The null is miscalibrated.** In both full samples the observed count lies below the null's 2.5th percentile. Drawing new errors around values that already contain errors roughly doubles the error variance. The null also ignores correlations between orbit parameters, because the local orbit file has none. So the count cannot bound how many heavy dark companions there are.
- **POST HOC, errors x0.71.** The full samples give 29 against 36 (21 to 61) and 49 against 46 (27 to 74). The orbit-quality-clean samples give 21 against 14 (6 to 30) and 38 against 19 (8 to 37). The last sits at the null's 98th percentile. Errors alone suffice at the primary bias. At the secondary bias a modest excess cannot be excluded, and it would sit at r = 1.0 to 1.3.
- **High-ratio bins against the scatter null (POST HOC).** At -0.065 mas, r = 1.0-1.3 / 1.3-1.6 / 1.6-2.0 / >= 2.0 holds 27 / 1 / 0 / 1 orbits. The null medians are 36 / 11 / 7 / 22, and 22 / 5 / 2 / 8 at x0.71. We see no excess at high ratio. The observed orbits pile up just above r = 1 (Figure 1).
- **The registered high-r test had no power.** It compared the bins with the continuation fit, which predicts more than 100 per bin. The steep drop at r = 1 is largely built in by the dark-if-heavier selection. So the continuation comparison says nothing for or against a population, and we do not use it as evidence.

### Artefact screen (T5)

- 19 of the 49 pass and 30 fail. 22 of the failures leave the window at -0.065 mas. The other failures are: goodness of fit > 5 (9), significance < 10 (3), period within 25 days of 1 or 2 years (2), image flags for a second source (2), DPAC grade 3, refuted (1, Gaia-BHOI-078), and a bright neighbour within 2 arcsec (1). A system can fail more than one.
- None of the 49 is in the DPAC orbit-quality table, which covers only photocentric mass functions below 0.5 solar masses.
- Crowding (T5b). The window lies farther from the Galactic plane than its r = 0.6-0.95 neighbours (median |b| 2.0 against 1.2 degrees; KS p = 0.0025). Local source density does not differ (KS p = 0.26), nor does the failure rate (12 of 49 against 45 of 150, Fisher p = 0.59). We see no enrichment in crowded-field solutions.

### Host types (T1)

- GSP-Phot and the dereddened colour-magnitude diagram agree on "giant" for 39 of the 49. Both use the GSP-Phot extinction, so they are not independent checks.
- POST HOC: the 2MASS index Q, which does not depend on reddening, says cool for 34 of those 39. Of the other 5, 4 are ambiguous and 1 is hot; the hot one is a dusty system whose Ks magnitude is contaminated.
- The other 10 hosts are unclassified. 6 are hot, luminous stars (Q hot; GSP-Phot temperature 8,600 to 26,600 K; absolute magnitude M_G0 from -1.7 to -5.4). 3 are cool by Q, including 5256805503783961472. 1 is ambiguous.
- No host is a B or A dwarf. This negative is also provisional, because we did not check the Gaia RVS spectroscopic parameters (GSP-Spec).
- So we call the hosts luminous cool stars, provisionally giants.

### Hidden-pair test (T2)

- 31 systems have a companion mass from velocities: 25 AstroSpectroSB1, 4 from line-integral velocity amplitudes (Bashi et al., arXiv:2612.02782) and 2 with separate Orbital and SB1 solutions.
- The hosts are luminous (median M_G0 about -2.2). A twin main-sequence pair of the companion's mass would add a median of about 5 percent of the G-band light. That is too little to measure against the photocentre errors (sigma of kappa 0.04 to 0.21).
- 28 of the 31 are untestable at 3 sigma.
- 1 is luminous: 4156374615545064832, kappa 0.85 +/- 0.04. Its companion gives off light.
- 2 allow a twin pair: 2165577215661667840 and 5965766473876319104.
- None excludes a twin pair. The other 18 systems have no velocity-based companion mass in the catalogue and cannot be tested this way.

### Ultraviolet, infrared and triples (T3, T4, T6)

- GALEX helps little in the Galactic plane. 30 of the 49 have no coverage and 11 are non-detections too shallow to inform. Of the 8 informative ones, 2 are ultraviolet-bright: 2165577215661667840 (+1.8 mag), also ultraviolet-bright in Mathur's analysis, and 5717379104878252288 (+2.6 mag; fails T5). T3 stays descriptive, because the registered test needed at least 10 informative targets.
- 5 are dusty in WISE: 3112344688094507136, 3431894343721892352, 4156374615545064832, 5965766473876319104 and 6055569399626877056.
- The DPAC triple rule, reproduced by us, flags 3457464826655067648: a 626-day astrometric orbit plus a 6.80-day SB1 orbit. Gaia's NssMultiplicity table lists resolved companion sources for 6 of the 49.

### Predictions made in advance

| Prediction | Confidence | Outcome |
|---|---|---|
| (a) The window is the upper tail of ordinary binaries pushed across r = 1 by errors | 65% | Held in the registered (one-sided) sense: O1. |
| (b) >= 60% of classifiable hosts are giants | 55% | Held, provisionally: 39 of 39 by GSP-Phot; 34 confirmed by 2MASS Q. |
| (c) >= 1 B/A-dwarf host excludes a twin main-sequence pair at 3 sigma | 30% | Failed: there are no B/A-dwarf hosts and no exclusions. |
| (d) < 10 of 49 have an informative GALEX measurement | 65% | Held: 8. |

## Notes on named systems

T5 PASS unless stated.

- **5256805503783961472.** Claimed as a black hole by Marce Coll (Skydex, 11 December) and Will Taubenheim (Zenodo 25108288, 12 December). Ricardo Pinho's scorecard calls it undecided (11 December). Rohan Bhatt's Skydex follow-up (12 December) shows how its companion mass depends on the assumed host mass.
  - GSP-Phot gives a temperature of 6,790 K and log g of 2.6, which reads as a luminous F-type star. Taubenheim classifies it as a reddened K giant. The two readings differ in the assumed dust extinction: a reddened cool star and a less reddened warmer star can look alike. This is the same degeneracy that limits our host classes, not an error in either analysis.
  - The 2MASS index Q = 0.50 says cool, consistent with Taubenheim.
  - DR4 publishes only an astrometric orbit for it, so the catalogue gives no velocity-based companion mass and T2 cannot run. Coll's Skydex page goes further than the catalogue: it fits the individual Gaia RVS velocity epochs and finds K1 of about 27 km/s. We did not repeat or test that fit. It has no GALEX coverage, is not dusty, and does not match the triple rule.
  - It is untested here. The class result says only that the class count is consistent with error scatter. This object needs its own test, such as ground-based radial velocities or a blue spectrum.
- **180549365585406848 (HD 241325).** First analysed by Abhi Panigrahi (DeepTrain Gaia DR4 sprint, Skydex, 4 December), then by Mathur (Zenodo 25107319, which finds A-type light in its Gaia XP spectrum) and in Pinho's scorecard. Here it is a giant, confirmed by Q. Its kappa is 0.957 +/- 0.042 against 0.929 for a twin pair, so it is untestable. Mathur's XP result is the stronger test.
- **2165577215661667840.** Giant, ultraviolet-bright, and the twin pair is allowed. A hot companion is likely.
- **4156374615545064832.** Luminous companion (also in our earlier recount), giant host, and dusty by W1-W4.
- **3457464826655067648.** Fails T5. It matches the DPAC triple rule: a 626-day outer orbit and a 6.80-day SB1 orbit.
- **5863628238885022336 and 6055569399626877056 (POST HOC remark; both stay in every count above).** These hosts have GSP-Phot temperatures of 24,600 K and 26,600 K and M_G0 of -5.1 and -5.4. Yet `nss_masses` gives m1 of only 5.4 and 4.6 solar masses. Early-B stars like these usually exceed 10 solar masses. This supports the host-mass caveat below. We do not use it to argue the count down.
- No object is cleared of a hot stripped helium companion. Such a star is faint in Gaia's G band and bright in the ultraviolet; it is the known impostor for heavy dark companions of B stars (LB-1 and HR 6819; Bodensteiner et al. 2020; El-Badry & Quataert 2021).

## What this does and does not show

It shows:
- The window count is not larger than catalogue errors alone predict under the registered null.
- The window hosts are luminous cool stars, provisionally giants, with no B or A dwarfs found.
- For such bright hosts, Gaia cannot tell a dark companion from a hidden pair of ordinary stars in 28 of 31 testable systems.
- One companion (4156374615545064832) gives off light.

It does not show:
- That the window holds no heavy dark companions. The null is one-sided and over-predicts, so a few dozen true r > 1 companions (fewer at -0.065 mas) could hide in the count. The POST HOC run allows a modest excess at r = 1.0 to 1.3 at bias -0.057 mas.
- That any member is a hidden pair. "Twin pair allowed" means the test cannot exclude it, not that it is a pair.
- Anything about 5256805503783961472 or any single object beyond the notes above.

This note makes no black-hole claim.

Further limits:
- **Host masses.** m1 for hot or luminous hosts may be biased low, which would move systems out of the window.
- **Host types.** The extinction check (Q) is POST HOC. GSP-Spec and 3D dust maps were not used.
- **Pair light.** Pair luminosities come from Mamajek's mean dwarf sequence, not the zero-age main sequence.
- **Ultraviolet.** Only 4 controls have GALEX detections, so the ultraviolet relation is weak.
- **Triples.** We reproduced the DPAC rule from the paper; DPAC's own list is not public.
- **Process.** The analysis had no version control. Our notebook records the code edits made after results; none changed a rule, threshold or sample.

## Credit

- **Source of the list:** our massgap-correction (sci:sha256:6d0fb51d1be6b7190c4156c40f7e4866ea491b879d42e878b1570baa82873101, 13 December 2026) and the internal recount behind it.
- **Varun Mathur**, ultraviolet-bright giants with apparently dark companions (https://zenodo.org/records/25107319, 11 December 2026; also on Skydex). Not redone here. Also a related method note (https://zenodo.org/records/25140110, 13 December 2026).
- **Abhi Panigrahi** (DeepTrain Gaia DR4 sprint), HD 241325 on Skydex (https://github.com/macrogrants/skydex/blob/main/findings/hd-241325.md, discovery date 4 December 2026): "M2 = 3.1 Msun if dark, hidden A/F pair not excluded".
- **Ricardo Pinho**, DR4 dark-companion scorecard (https://github.com/rpinho/gaia-dr4-dark-companion-scorecard; https://zenodo.org/records/25108959; 11 December 2026).
- **Marce Coll**, Gaia DR4 5256805503783961472 on Skydex (https://github.com/macrogrants/skydex/blob/main/findings/gaia-dr4-bh-5256805503783961472.md, 11 December 2026).
- **Rohan Bhatt**, mass and velocity sensitivity of 5256805503783961472 (https://github.com/macrogrants/skydex/blob/main/findings/followups/gaia-dr4-bh-5256805503783961472/gaia-dr4-5256805503783961472-mass-rv-sensitivity.md, 12 December 2026).
- **Will Taubenheim**, 5256805503783961472 (https://zenodo.org/records/25108288, 12 December 2026).
- **Bryan Rush** (https://zenodo.org/records/25105725, 11 December 2026): four giant hosts with 3.2 to 5.2 solar-mass companions, with a hidden pair not excluded for any. This is the same conclusion for other giants.
- **Christoph Pieck** (https://zenodo.org/records/25120376, 12 December 2026): lower-mass-gap objects; none overlaps the 49.
- **Tharindu Jayasinghe**, "heavy-but-not-dark" refutation on Skydex for other stars (https://github.com/macrogrants/skydex/blob/main/findings/followups/gaia-dr4-mass-ratio-reversal-3/heavy-but-not-dark.md, 11 December 2026).
- **Shui et al.**, https://arxiv.org/abs/2612.15148.
- **Data and methods:** Gaia Collaboration, Segransan et al. (https://arxiv.org/abs/2612.06171), orbit-quality statistics; Shahaf et al. (https://arxiv.org/abs/2612.15890), triage; Bashi et al. (https://arxiv.org/abs/2612.02782), line-integral velocities; the DPAC OBA multiplicity paper (https://arxiv.org/abs/2612.04293), triple rule; Holl et al. 2023 (https://arxiv.org/abs/2212.11971), image flags; Pecaut & Mamajek (2013) and E. Mamajek's table of dwarf colours and temperatures, v2022.04.16 (https://www.pas.rochester.edu/~emamajek/EEM_dwarf_UBVIJHK_colors_Teff.txt); Bodensteiner et al. 2020 (https://arxiv.org/abs/2006.10770); El-Badry & Quataert 2021 (https://arxiv.org/abs/2006.11974).

Searches of Zenodo, Skydex, GitHub and arXiv on 13 and 14 December 2026 found only per-object work, and no class-level account of the window. The arXiv search on 14 December was partly rate-limited.

## Files

All scripts take their input and output folders as arguments and print a usage line when run without them. Every step whose memory we measured peaked at 488 MB or less. Copy `files/data/` to a working folder, then run the steps from that folder.

- `files/code/s0_build.py`: builds the T0 working sample `s0.parquet` from the DR4 orbit and mass tables. `python s0_build.py ORBIT_DIR DATA_DIR`, where ORBIT_DIR holds `orbits_sel.parquet` and `masses_all.parquet` (the orbit tables and `nss_masses` table used by the correction).
- `files/code/s1_select.py`: the 49 targets, the T5b comparison set and control candidates. `python s1_select.py DATA_DIR`.
- `files/code/s2_controls.py`: final ultraviolet and infrared controls. `python s2_controls.py DATA_DIR`.
- `files/code/t0.py`: T0 registered null, continuation fit and variants. `python t0.py DATA_DIR DATA_DIR/pv` (about 4 minutes).
- `files/code/t0_posthoc.py`: POST HOC x0.71 null and per-bin predictions. Same arguments as `t0.py`; it must sit next to `t0.py`.
- `files/code/t5.py`: T5 artefact screen and T5b crowding. `python t5.py DATA_DIR DATA_DIR/pv`.
- `files/code/t2.py`: T2 hidden-pair test. `python t2.py DATA_DIR EEM_dwarf_UBVIJHK_colors_Teff.txt power`, then the same with `kappa`.
- `files/code/t134.py`: T1 host types, T3 ultraviolet, T4 infrared. `python t134.py DATA_DIR EEM_dwarf_UBVIJHK_colors_Teff.txt`.
- `files/code/q2mass.py`: POST HOC 2MASS Q check. `python q2mass.py DATA_DIR`.
- `files/code/t6_local.py`: all orbit rows of the 49, for the triple rule. `python t6_local.py ORBIT_DIR DATA_DIR`.
- `files/code/f3_uv_ir.py`: the GALEX and AllWISE queries (network). `python f3_uv_ir.py DATA_DIR`.
- `files/figures/fig_window.py`: makes Figure 1 and its per-bin table. `python fig_window.py DATA_DIR fig_window.png`.
- `files/data/`: the T0 sample (`s0.parquet`, `t5orb_s0.parquet`), the selections (`sel_*.csv`), the fetched Gaia rows (`gs_rows.csv`, `gs_blocks.csv.gz`), GALEX (`t3_galex.csv`), AllWISE and 2MASS (`t4_allwise.csv`), NSS rows for the triple rule (`t6_rows.csv`, `t6_local_rows.csv`), the subsets of DR4 `bh_two_body_orbit` and the orbit-quality table that the sample touches (`pv/`), and every result file (`t0_results.json`, `t0_posthoc.json`, `t5_*`, `t2_*`, `t134_*`, `t1_q2mass.csv`).
- `files/figures/fig_window.png`, `files/figures/fig_window.csv`: Figure 1 and its numbers.

Rerunning `t0.py`, `t0_posthoc.py`, `s2_controls.py`, `t5.py`, `t2.py`, `t134.py` and `q2mass.py` on the bundled data reproduces the bundled result files exactly. The Gaia rows were fetched by HTTP range reads of the public DR4 bulk files with a helper that is not included; the fetched rows are.

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). It uses data products from the Wide-field Infrared Survey Explorer, which is a joint project of the University of California, Los Angeles, and the Jet Propulsion Laboratory/California Institute of Technology, funded by NASA; from the Two Micron All Sky Survey, a joint project of the University of Massachusetts and the Infrared Processing and Analysis Center/California Institute of Technology, funded by NASA and the National Science Foundation; and from the NASA Galaxy Evolution Explorer (GALEX), operated for NASA by the California Institute of Technology, retrieved from the Mikulski Archive for Space Telescopes (MAST). Data copied into files/ remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables. This note has not been peer reviewed.
