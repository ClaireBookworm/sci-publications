# Kepler stars with planet candidates have about 6 percent of the normal rate of stellar companions at 1 to 3.4 au in Gaia DR4, and two of the candidates look like eclipses by such a companion

Written on 13 December 2026 with AI research agents (Claude Code). The analysis was run on 12 December 2026 on the public Gaia DR4 release of 2 December 2026.

## Summary

Many Sun-like stars have a second star in orbit around them. Moe and Kratter (2021) argued that a companion star closer than about 1 au (the Earth-Sun distance) stops small planets from forming close to the main star, and that companions at 1 to 10 au strongly reduce them. At Kepler distances (300 to 1,000 parsecs) such close pairs cannot be resolved in images, so this part of their curve was an extrapolation. Gaia DR4 now publishes astrometric orbits: the small loop a star traces on the sky as it circles the centre of mass it shares with an unseen companion. We counted these orbits for Kepler stars with planet candidates and for Kepler stars with no planet signal, matched so that Gaia should find companions equally well in both groups. We wrote down the sample, cuts and pass/fail thresholds before counting any companion around a planet host. With the registered cut (candidates with transits deeper than 1 percent removed), planet-candidate stars have 5 companions at 1 to 3.4 au where 79.3 were expected from the matched stars. Their companion rate is 0.063 times the field rate (95 percent interval 0.021 to 0.147). Moe and Kratter's curve predicts 0.046. At 0.46 to 1 au we find no companions where 16.4 were expected, so the ratio is below 0.23 in the main run, but this limit is weaker than it looks: 6 of 9 variants allow 0.26 to 0.96 (Section 4). Kepler stars whose signals turned out to be false positives show no deficit, so the gap is tied to planets, not to the way Kepler or Gaia select stars. Two candidates, KOI-2677.01 and KOI-5833.01, transit just when their Gaia companion passes in front of the star, which suggests they are grazing eclipses by that companion rather than planets.

![Figure 1](files/figures/fig_companions.png)

**Figure 1.** Number of Gaia DR4 stellar companions seen divided by the number expected from matched Kepler stars without planet signals, in two ranges of companion separation. Blue circles: the 2,402 stars with planet candidates in the registered run. Orange squares: 1,030 Kepler stars whose only signals are false positives flagged for a centroid offset or as not transit-like (and not as stellar eclipses), matched on brightness, colour and distance only. Bars are exact 95 percent Poisson intervals. Black bars: the Moe and Kratter (2021) prediction (0 below 1 au; 0.046 averaged over 1 to 3.4 au). The dashed line marks the rate around matched stars.

## Abstract

Moe and Kratter (2021) argued that a stellar companion closer than about 1 au prevents small planets from forming around a Sun-like star, and that companions at 1 to 10 au strongly reduce them. At Kepler distances such companions cannot be imaged, so the claim rested on extrapolation. Gaia DR4 publishes astrometric orbits for millions of stars. We compared 2,471 Kepler stars with DR25 planet candidates with 119,009 Kepler stars that have no Kepler signal, matched in brightness, colour, distance, Kepler noise and number of quarters observed. The cuts and thresholds were fixed before any host companion was counted. With the registered cut that drops candidates deeper than 1 percent, planet-candidate stars have 5 stellar companions at 1 to 3.4 au where 79.3 were expected. Their companion rate is S = 0.063 (95 percent interval 0.021 to 0.147) times that of matched stars, close to the 0.046 that Moe and Kratter's curve gives. At 0.46 to 1 au we see none where 16.4 were expected, so S is below 0.23. This passes our pre-set bar of 0.25 in the main run but fails it in 6 of 9 pre-registered variants, so we do not claim a firm limit. Stars whose Kepler signals are false positives show no deficit. Two candidates, KOI-2677.01 and KOI-5833.01, transit when their DR4 companion is at conjunction (combined chance 1.4e-3 for a coincidence), so they are probably grazing eclipses, not planets.

## 1. The question and who holds the belief

A planet that orbits one star of a binary is called an S-type planet. A companion star can stop such planets from forming. It can truncate or heat the disc of gas and dust in which planets grow, and it can make planet orbits unstable.

- **Moe and Kratter 2021** (MNRAS 507, 3593; arXiv:1912.01699, first posted 3 December 2019) wrote that "binaries with a < 1 au fully suppress S-type planets, binaries with a = 10 au host close planets at 15% the occurrence rate of single stars". From this they derived that 43 percent of solar-type stars cannot host close planets, and that small planets are 2.1 times more common around single G dwarfs than the Kepler average suggests. Their curve goes from S = 0 at 1 au to S = 0.15 at 10 au, where S is the planet-host companion rate divided by the field companion rate.
- **Kraus et al. 2016** (arXiv:1604.05744) measured S of about 0.34 for companions inside about 47 au with high-resolution imaging of Kepler hosts.
- **Sullivan, Dattilo and Batalha 2025** (arXiv:2511.02643) found 58 percent fewer planets per star in Kepler binaries closer than about 100 au.

None of these measures the rate at 0.5 to 3 au directly. Imaging cannot resolve such pairs at Kepler distances, and radial-velocity planet surveys drop spectroscopic binaries by design. Lubin et al. (HONEI V, arXiv:2612.13831, 8 December 2026) wrote that Gaia DR4 "may soon reveal the stellar multiplicity rate of hot-Neptune hosts", but did not do the test.

If the deficit is real at 0.5 to 3 au, the Moe and Kratter correction to planet occurrence rests on a measurement. If planets were common in such binaries, their "a < 1 au forbids planets" rule and the 43 percent figure would need revising.

## 2. Data

- **Kepler stars:** the Gaia DR3 to Kepler crossmatch of gaia-kepler.fun (Bedell), 196,762 Kepler targets. We assume a star keeps its DR3 source_id in DR4.
- **Planet-candidate stars ("hosts"):** stars with at least one KOI (Kepler Object of Interest) dispositioned CANDIDATE in the DR25 catalogue (Thompson et al. 2018), from the NASA Exoplanet Archive.
- **Comparison stars ("controls"):** Kepler targets with no KOI of any kind.
- **Kepler noise and coverage:** the DR25 stellar table (CDPP, the 6-hour noise level, and the quarters observed).
- **Companions:** Gaia DR4 astrometric orbits (two-body orbit table and its supplement) and the DR4 companion-mass table (nss_masses).
- **Common cuts:** parallax over its error above 10, 0.5 < BP-RP < 2.0, G < 16, and a main-sequence band in absolute magnitude. These leave 2,477 hosts and 119,009 controls; 2,471 hosts fall in a matching cell that also has controls.

## 3. Method

**Fixed in advance** (PREREG and two amendments, saved before any host companion count):

- **Companion:** a DR4 Orbital or AstroSpectroSB1 solution with significance at least 10, period 100 to 2,000 days, eccentricity below 0.95, two accepted flag values, and a lower limit on the companion mass of at least 0.08 solar masses (so the companion is a star, not a brown dwarf). For each star we keep its most significant such orbit.
- **Separation:** from the period and the two masses with Kepler's third law. The period cut sets the range to 0.46 to 3.4 au. The two bins are 0.46 to 1 au and 1 to 3.4 au.
- **Matching:** each host gets the companion rate of controls in the same cell of G magnitude (0.5 mag), BP-RP colour (0.2 mag), parallax (0.1 dex), CDPP tercile and quarters observed (14 or more, or fewer). Summing over hosts gives the expected count.
- **Dilution:** a companion's light makes a transit shallower, so some planets in binaries are missed. We lowered the expected count by the fraction of real candidates that would fall below Kepler's detection threshold given each control companion's flux ratio. This changes the expectation by only about 1 percent, because the companions are faint (median flux ratio about 0.02).
- **Stability:** a planet in a binary must orbit well inside the binary orbit (Holman and Wiegert 1999). A host companion whose outermost candidate would be unstable is removed, because then the "planet" cannot orbit the star in that binary as assumed.
- **Statistic:** S = observed / expected. The 95 percent intervals are exact Poisson limits on the observed count. They leave out the 2 to 5 percent uncertainty of the expected count.
- **Power gate:** computed from controls alone. It gave 16.9 expected companions at 0.46 to 1 au, above the bar of 12, so the bins were kept separate.
- **Pass/fail bars:** at 0.46 to 1 au, "consistent with full suppression" if the 95 percent upper limit on S is below 0.25. At 1 to 3.4 au, "consistent with Moe and Kratter" if the upper limit is below 0.30, "inconsistent" if the lower limit is above 0.15.
- **Checks:** nine variants (stricter flags; significance 5 or 20; Orbital solutions only; simpler matching; periods of 330 to 400 days dropped; multi-candidate hosts; hosts with a candidate smaller than 4 Earth radii; candidates with a disposition score above 0.9), and a cut that drops candidates deeper than 1 percent, which are often eclipsing binaries.
- **Our registered forecasts** were 55 percent that the inner bin would pass the 0.25 bar, and 50 percent that the outer bin would lie more than 2 sigma above the Moe and Kratter curve.

**Post hoc** (chosen after seeing the host counts): the false-positive control and its split by flag, the confirmed-planet subsample, the reading of the surviving outer-bin companions, and all of the KOI timing work in Section 5.

The timing of the amendment matters. The last amendment was saved 27 seconds before the first host count was written. The file times show this order, but the margin is short. A rerun from the inputs gave byte-identical outputs.

## 4. Results

| sample | separation | expected | seen | S (95% interval) | Moe & Kratter |
|---|---|---|---|---|---|
| 2,402 hosts, deep candidates dropped (registered) | 0.46-1 au | 16.4 | 0 | 0 (0-0.225) | 0 |
| | 1-3.4 au | 79.3 | 5 | 0.063 (0.021-0.147) | 0.046 |
| 2,471 hosts, main run | 0.46-1 au | 16.7 | 0 | 0 (0-0.221) | 0 |
| | 1-3.4 au | 81.4 | 6 | 0.074 (0.027-0.160) | 0.046 |
| 1,030 false-positive-only stars (post hoc) | 0.46-1 au | 6.5 | 12 | 1.84 (0.95-3.22) | |
| | 1-3.4 au | 39.8 | 32 | 0.80 (0.55-1.14) | |

"Expected" is the count from matched controls after dilution. "Seen" is after the stability cut. The Moe and Kratter value for 1 to 3.4 au is their curve averaged over the separations of the control companions.

- **1 to 3.4 au.** S is about 0.06 to 0.07, with an upper limit near 0.15. This passes the "consistent with Moe and Kratter" bar. It passes in every variant: S runs from 0.024 to 0.086 and every upper limit is 0.20 or less.
- **0.46 to 1 au.** No host companion survives. Without the stability cut there is 1 (S = 0.059). The upper limit, 0.22, is just below the 0.25 bar. But 6 of the 9 variants have upper limits above 0.25 (0.26 to 0.96), mostly because they expect fewer companions. So we claim only that companions at this separation are much rarer than normal (main run: one-sided 95 percent limit 0.18), not full suppression, and the exact limit depends on the variant. Seeing zero where 16.7 are expected has a Poisson probability of 6e-8.
- **Stability cut.** It removed 1 of 1 host companions at 0.46 to 1 au and 3 of 9 at 1 to 3.4 au. It does not lower the expected count, which biases S down. Without the cut, S is 0.059 and 0.109. Counting only control companions around which each host's planets would be stable gives 9.7 expected at 0.46 to 1 au; zero seen then has probability 6e-5.
- **False-positive control (post hoc).** These stars passed the same Kepler pipeline, the same cuts and the same Gaia scans. If being a KOI, or Kepler's target selection, hid binaries, they would show a deficit too. They do not: their ratio is consistent with 1 at both separations. (It is slightly high at 0.46 to 1 au, probably because some of these false positives are eclipses by the companion itself.)
- **Other checks.** The control companion rate does not depend on CDPP tercile or on quarters observed (ratios 1.00 to 1.01), and is flat across the four quadrants of the Kepler field (0.97 to 1.03).
- **A post hoc reading.** Of the 6 surviving companions at 1 to 3.4 au in the main run, 2 are now false positives in the current NASA KOI table (KIC 6750902 and KIC 7174617, the latter 96,134 ppm deep) and 3 are candidates of only 0.5 to 0.7 Earth radii with low signal-to-noise. If these are not planets, S there could be close to 0. We do not put this in place of the registered value.

## 5. Two KOIs that look like eclipses by the Gaia companion

Three host companions have a DR4 orbital period equal to the KOI period, and the stability cut removed all three. One, KOI-3541.01 (KIC 8868364), is 9.7 percent deep and already looks like an eclipsing binary. The other two are shallow (0.16 and 0.08 percent). A planet sharing its companion star's orbit would be unstable, so we tested whether their "transits" are eclipses of the main star by the companion itself.

**Calibration.** We used 12 Kepler stars whose KOI period equals the DR4 period and whose KOI is an eclipse: 11 false positives and KOI-3541.01. From each full DR4 orbit we predicted when the companion passes in front of the star (conjunction). Astrometric orbits leave the orientation ambiguous by 180 degrees, so both conjunctions count. Counting the DR4 time of periastron from J2017.5, all 12 predictions agree with the Kepler eclipse times within 2 sigma, with a median error of 2 percent of the period. Counting from J2016.0, only 5 of 12 agree. We use J2017.5.

| KOI | Gaia DR4 source_id | KOI period (d) | DR4 period (d) | DR4 inclination (deg) | conjunction minus transit (d) | chance of so close a match | KOI duration (h) | DR4-predicted duration, central to b = 1 (h) |
|---|---|---|---|---|---|---|---|---|
| KOI-2677.01 (KIC 9958387) | 2128520920714120192 | 237.787 | 237.28 +- 0.73 | 90.2 +- 3.4 | +1.1 +- 7.5 | 0.019 | 10.5 | 13.8 to 7.4 |
| KOI-5833.01 (KIC 10850327) | 2131133948754549376 | 440.171 | 441.2 +- 1.8 | 89.6 +- 1.9 | -8.3 +- 15.1 | 0.075 | 12.2 | 19.6 to 9.1 |

- Both transits fall at a predicted conjunction. The chance of two matches this close by coincidence is about 1.4e-3.
- Both DR4 orbits are edge-on (inclination near 90 degrees), which an eclipse needs.
- The Kepler fits give impact parameters (b, how far off-centre the transit crosses the star, in stellar radii) of 0.95 and 0.96. The observed durations lie between the central and the b = 1 durations predicted from the DR4 orbits. Both fit a grazing eclipse by an M dwarf of about 0.35 and 0.20 solar masses, at 0.86 and 1.23 au.
- Both KOIs are still listed as CANDIDATE in the NASA Exoplanet Archive. KOI-2677.01 has a disposition score of 0.999 and was observed in the California-Kepler Survey (Petigura et al. 2017). KOI-5833.01 is a Planet Hunters long-period candidate (Wang et al. 2015).

**Radial velocities do not decide it yet.** These stars are too faint for Gaia's epoch radial-velocity scatter statistics. The Gaia mean radial velocities are 2.4 +- 2.8 (DR3) and 6.6 +- 3.3 km/s (DR4) for KOI-2677, and 16.3 +- 2.0 and 14.9 +- 2.3 km/s for KOI-5833. The CKS radial velocity of KOI-2677 is 9.0 km/s. These are compatible with an orbit but do not show one.

**Test.** The DR4 orbits imply that each main star moves with a radial-velocity semi-amplitude of about 11 km/s (KOI-2677) and 5 km/s (KOI-5833) at the KOI period. A few spectra spread over one orbit would measure this. The radial-velocity curve should also have the phase that the DR4 orbit predicts, with each Kepler transit at the companion's conjunction. A search of the Kepler light curves for the shallow second eclipse would add a separate check.

## 6. What this does and does not show

It shows:
- Among Kepler stars, those with planet candidates have far fewer Gaia-detected stellar companions at 1 to 3.4 au than matched stars, by a factor of about 15. This agrees with the Moe and Kratter curve, which until now had no direct measurement at these separations.
- At 0.46 to 1 au, no companion is seen where 16.4 to 16.7 were expected. The upper limit on the rate is 0.18 to 0.23 times the field rate in the main runs, but 0.26 to 0.96 in 6 of 9 variants that expect fewer companions.
- The deficit does not appear for Kepler stars with false-positive signals, so it is not an artefact of Kepler or Gaia selection that we could find.

It does not show:
- **Full suppression below 1 au.** The inner-bin limit passes our bar in the main run only, and fails it in 6 of 9 variants.
- **Anything below 0.46 au or above 3.4 au.** Orbits shorter than 100 days move the light centre too little at these distances.
- **Anything about twin binaries.** Two equal stars move their combined light centre very little, so Gaia's photocentre orbits miss them. The measurement covers companions of about 0.15 to 0.7 times the main star's mass.
- **Which way the cause runs.** We measure that planet-candidate stars lack companions. Whether the companion stopped planets from forming, removed them later, or caused the planets to be missed in other ways is not tested beyond dilution.
- **That the two KOIs are not planets.** Their timing and geometry point to eclipses, but this needs radial velocities. These two KOIs do not change S: the stability cut had already removed both.

## 7. Credit to prior work

- **Moe, M. and Kratter, K. M.**, "Impact of binary stars on planet statistics I", MNRAS 507, 3593 (2021); arXiv:1912.01699, 3 December 2019, https://arxiv.org/abs/1912.01699. The claim tested here.
- **Kraus, A. L. et al.**, "The impact of stellar multiplicity on planetary systems I", arXiv:1604.05744, 19 April 2016, https://arxiv.org/abs/1604.05744. Imaging measurement of suppression inside about 47 au.
- **Sullivan, K., Dattilo, A. and Batalha, N. M.**, arXiv:2511.02643, 4 November 2025, https://arxiv.org/abs/2511.02643. Planet occurrence suppressed in Kepler binaries closer than about 100 au.
- **Lammers, C., Espinoza-Retamal, J. I. and Winn, J. N.**, "An excess of Gaia giant planets in systems of small inner planets", arXiv:2612.15481, 9 December 2026, https://arxiv.org/abs/2612.15481. The same matched-control design with Gaia DR4, applied to giant planets around TESS hosts. We reuse the idea.
- **Chance, Q. et al.**, arXiv:2206.11275, 22 June 2022 (ApJ 2025), https://arxiv.org/abs/2206.11275. Gaia DR3 radial-velocity-noise binarity method, tested on Kepler stars; it reports no planet result.
- **Lubin, J. et al.** (HONEI V), arXiv:2612.13831, 8 December 2026, https://arxiv.org/abs/2612.13831. Named this Gaia DR4 question for hot-Neptune hosts.
- **Holman, M. J. and Wiegert, P. A.**, AJ 117, 621 (1999); arXiv:astro-ph/9809315, https://arxiv.org/abs/astro-ph/9809315. Stability limit for planets in binaries.
- **Thompson, S. E. et al.**, Kepler DR25 catalogue, arXiv:1710.06758, October 2017, https://arxiv.org/abs/1710.06758.
- **Petigura, E. A. et al.**, California-Kepler Survey I, arXiv:1703.10400, March 2017, https://arxiv.org/abs/1703.10400. Spectroscopy that includes KOI-2677.
- **Wang, J. et al.**, Planet Hunters VIII, ApJ 815, 127 (2015); arXiv:1512.02559, https://arxiv.org/abs/1512.02559. Lists KOI-5833.01 as a long-period candidate.
- **Holczer, T. et al.**, Kepler transit-timing catalogue, arXiv:1606.01744, June 2016, https://arxiv.org/abs/1606.01744. Includes KOI-2677.01.
- **Bedell, M.**, Gaia-Kepler crossmatch, https://gaia-kepler.fun.

We found no earlier report, as of 12 December 2026 (arXiv, Zenodo, Skydex and web searches), that measures the stellar-companion rate of planet hosts at 0.5 to 3 au with Gaia DR4, or that identifies KOI-2677.01 or KOI-5833.01 as eclipses by their Gaia companion.

## Files

All scripts take paths as arguments and print a usage line when run without them. Each run stays under 250 MB of memory.

- `files/code/build_sample.py IN_DIR ORBITS_PARQUET MASSES_PARQUET OUT_DIR`: builds `sample.parquet`, `dr4_rows.parquet` and `dr4_masses.parquet` from the gaia-kepler.fun crossmatch, the DR25 tables and the Gaia DR4 orbit and mass tables. These inputs are large and are not included; its three outputs are.
- `files/code/analyse.py files/data gate` gives the control-only expected counts; `analyse.py files/data full` gives the main result. Variants are set by environment variables (see the file header).
- `sh files/code/run_robust.sh files/data python`: main run, nine variants, the depth cut and the confirmed-host subsample; reproduces `files/data/robustness_v2.txt`.
- `files/code/checks.py` and `checks_fpsplit.py DATA_DIR CROSSMATCH_FITS ORBITS_PARQUET MASSES_PARQUET`: the false-positive control and other post hoc checks. They need the large inputs; their outputs are `files/data/checks.txt` and `checks_fpsplit.txt`.
- `files/code/conjunction.py files/data`: the conjunction-time calibration and the two KOIs (`conjunction_J20175.csv`, `conjunction_J20160.csv`).
- `files/code/koi_eclipse_check.py files/data`: chance of the timing match, predicted durations and radial-velocity amplitudes (`koi_eclipse_check.txt`).
- `files/figures/fig_companions.py files/data out.png`: Figure 1.
- `files/data/`: the Kepler sample with matching cells (`sample.parquet`), the DR4 orbit and mass rows for these stars, the DR25 and current KOI tables, the list of host companions (`host_companions.csv`), the full DR4 orbit rows and Gaia radial-velocity columns for the KOIs and calibration stars, and the printed outputs (`gate_run.txt`, `main_run.txt`).

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). This research has made use of the NASA Exoplanet Archive, which is operated by the California Institute of Technology, under contract with the National Aeronautics and Space Administration under the Exoplanet Exploration Program. This paper includes data collected by the Kepler mission; funding for the Kepler mission is provided by the NASA Science Mission Directorate. We used the gaia-kepler.fun crossmatch by Megan Bedell. Data from other providers copied into files/ remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables. This paper has not been peer reviewed.
