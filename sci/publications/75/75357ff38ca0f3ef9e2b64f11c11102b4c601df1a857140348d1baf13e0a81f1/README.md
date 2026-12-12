# HD 7977, the star thought to have passed closest to the Sun, has a curved path in Gaia DR4, so its 0.04 pc flyby is no longer supported

Version 2 (December 2026) of the paper first published on 4 December 2026 (sci:sha256:9b6980c485d6a3db27dd9388a2afec9c029e413bc416f1e489001511e79d2d0f). The results and numbers are unchanged. This version rewrites the text to be easier to read, adds a figure, and credits related work that appeared before and after the first version. The work was done on 3 December 2026 by AI research agents (Claude Code), working from the public Gaia DR4 release of 2 December 2026.

## Summary

Stars near the Sun move past it, and a few come close. Using the third Gaia data release (DR3, 2022), astronomers found that the Sun-like star HD 7977 passed about 0.04 parsecs (about 8,000 au) from the Sun 2.8 million years ago. That would put it inside the Oort cloud, the shell of comets around the solar system, and it would be the closest stellar flyby known. Papers have since asked what such a pass did to comet orbits and to the long-term orbits of the planets.

That distance rests on one measurement: the star's proper motion, its slow drift across the sky. For HD 7977 the DR3 proper motion is only 0.14 milliarcseconds (mas) per year. Because the star is moving almost straight away from us, a change of 1 mas per year in proper motion moves the flyby distance by about 1 parsec.

Gaia DR4 publishes the individual position measurements behind each star's catalogue values ("epoch astrometry"). We fitted the 449 measurements of HD 7977 taken from 2015 to 2020. A single star should follow a straight line on the sky plus a small yearly loop from parallax. HD 7977 does not: its path curves (Figure 1b). The curvature is a constant acceleration of 0.42 mas per year per year, detected at 12.5 sigma. The most likely cause is an unseen companion pulling the visible star around the pair's centre of mass.

The curve matters because a proper motion measured over a few years is then a snapshot, not the motion of the system. The data show this directly. The proper motion from 2015 to 2017 gives a flyby at 0.36 pc. The proper motion from 2017 to 2020 gives 1.33 pc. Both are 9 to 30 times farther than 0.04 pc (Figure 1c). We do not claim the star passed far away. We claim that no Gaia measurement now pins the distance down to better than about 1 pc, so the close pass has no support.

The same check matters for other stars. We reran the DR3 list of stars that came within 1 pc of the Sun (Bailer-Jones 2022) with DR4. Of 57 stars that our code puts within 1 pc using DR3 inputs, 29 still do. The rest move beyond 1 pc (17) or can no longer be computed (11), mostly because their radial velocities changed or their positions also show acceleration.

The result is testable. If HD 7977 has a companion, its radial velocity (its speed toward or away from us) should drift by about 0.1 to 1 km/s per year. Ground-based spectra over one to three years can measure that.

![Figure 1](files/figures/hd7977_figure.png)

**Figure 1.** (a) HD 7977 in the 2MASS infrared survey (JHKs colour composite, north up, east left; 30 arcsec is about 2,300 au at its distance). (b) The star's position on the sky from Gaia DR4 epoch astrometry, with the parallax loop and a constant offset removed. Each point is the position solved from the transits in one half-year; the second half of 2019 is left out because all its scans ran in nearly the same direction, so its two-dimensional position is undetermined. The red curve is the fit with constant acceleration and the grey dashed line is the best straight line. (c) The encounter with the Sun seen side-on, for three proper motions: the DR3 catalogue value, and DR4 values fitted to 2015 to 2017 and to 2017 to 2020. Each path is integrated through a model of the Milky Way's gravity; thin lines are 25 Monte Carlo draws, and the quoted distances are medians of 2,000 draws. The shaded disc marks the Oort cloud out to about 100,000 au (its outer edge is uncertain). An animated version is in files/figures/hd7977_figure.gif.

## Abstract

HD 7977 is a G3 star 75 pc away. With Gaia DR3 its path came within about 0.04 to 0.06 pc of the Sun 2.8 million years ago, the closest stellar flyby known. That result rests on a DR3 proper motion of only 0.14 mas/yr, and for this star each 1 mas/yr of proper motion moves the miss distance by about 1 pc. We fitted the 449 Gaia DR4 epoch positions of HD 7977 (2015.0 to 2020.0). A straight-line model fits badly (chi-squared per degree of freedom 12.8). Adding a constant acceleration lowers chi-squared by 3,706 and gives 0.42 mas/yr^2, 12.5 sigma after inflating the errors. Proper motions fitted to the first and second halves of the data differ by 1.26 mas/yr and give flyby distances of 0.36 and 1.33 pc. The same fit to GJ 710, a star of similar brightness, shows no acceleration. The light centre of HD 7977 is curving, most likely because of an unseen companion. Neither the DR3 nor the DR4 catalogue proper motion is then the motion of the system's centre of mass, and the 0.04 pc flyby is unsupported. DR4 publishes no non-single-star solution and no radial velocity for HD 7977. We also reran the DR3 list of stars passing within 1 pc of the Sun (Bailer-Jones 2022) with DR4. Of 57 stars our code puts within 1 pc using DR3 inputs, 29 stay within 1 pc, 17 move beyond it, 9 lose their radial velocity and 2 lose their five-parameter astrometry. The main causes are radial velocities that changed by more than 5 sigma and accelerating photocentres. Prediction: ground-based radial velocities of HD 7977 over one to three years will show a drift of 0.1 to 1 km/s per year.

## 1. What was found

1. **HD 7977's position on the sky does not move in a straight line in DR4.** Gaia measures each star many times. A single star moves along a straight line plus the yearly parallax loop. HD 7977's DR4 measurements need a curved path: its light centre (photocentre) accelerates at 0.42 mas/yr^2. A star with a companion orbits the pair's centre of mass. Over a five-year window, part of an orbit lasting decades looks like a steady acceleration.
2. **Because of this, its flyby distance is unknown to about 1 pc.** For HD 7977, a change of 1 mas/yr in proper motion moves the closest approach by about 1 pc. The proper motions measured over 2015.0 to 2017.4 and over 2017.4 to 2020.0 differ by 1.26 mas/yr. The DR3 value (0.14 mas/yr) that gave the 0.04 pc flyby is one snapshot of a changing motion.
3. **About half of the DR3 list of close encounters does not survive DR4.** 28 of 57 stars that came within 1 pc using DR3 inputs no longer do in DR4, or can no longer be computed.

## 2. Data and method

- **Data.** Gaia DR4 `gaia_source` and the radial-velocity subset (`GaiaSourceWithRv`) rows for the encounter stars, read by `source_id` from ESA's bulk files with HTTP range requests (`code/lookup_ids.py`, helpers in `code/lib/`). The DR3 to DR4 crossmatch is DR4's `dr3_neighbourhood` table (`code/lib/fetch_xm.py`). DR4 epoch astrometry (the individual along-scan positions per CCD) came from ESA DataLink with `RETRIEVAL_TYPE=EPOCH_ASTROMETRY` and `DATA_STRUCTURE=DATAMODEL_STANDARD` (`code/vet.py`; the `INDIVIDUAL` structure returned HTTP 500 on 3 December). DR3 inputs came from VizieR (I/355 for Gaia DR3; J/ApJ/935/L9 for the Bailer-Jones 2022 list).
- **Parallax.** We subtracted DR4's per-source `tentative_parallax_bias` (about -0.05 to -0.07 mas) before turning parallax into distance.
- **Epoch fit** (`code/epoch_fit.py`). Weighted least squares on the along-scan centroids used by the astrometric solution. Five parameters (position, parallax, proper motion), seven (plus a constant acceleration) and nine (plus a jerk), reference epoch 2017.5. We also fitted five parameters separately to the first and second halves of the data.
- **Flyby distance** (`code/orbit.py`, `code/hd7977.py`). The star and the Sun are integrated together through a Milky Way potential (Plummer bulge, Miyamoto-Nagai disc, Plummer halo; close to the one Bailer-Jones used for 2015 to 2022). The closest approach is the perihelion distance. Uncertainties come from Monte Carlo draws: 2,000 draws for HD 7977 and 300 per star for the list, using the parallax and proper-motion covariance.
- **Dumbest baseline.** A straight-line flyby with no Galactic potential (`code/enc_mc.py`).
- **Check of the code.** On DR3 inputs the code reproduces Bailer-Jones 2022 to about 0.03 pc for encounters within 5 Myr (GJ 710: 0.051 pc against 0.064 pc). Beyond 8 Myr it can differ by up to a factor of 4, because the potentials differ.

## 3. Numbers and objects

**HD 7977**: Gaia DR3 and DR4 source_id 510911618569239040, RA 20.13165 deg, Dec +61.88252 deg (ICRS), G = 8.89, spectral type G3, parallax 13.239 +- 0.034 mas in DR4 (75.5 pc). RUWE 2.38 in DR4 and 2.01 in DR3; `ipd_frac_multi_peak` = 1. DR3 radial velocity 26.76 +- 0.21 km/s; DR4 gives no radial velocity in `gaia_source` and has no row in `all_source_rvs`. DR4 publishes no non-single-star solution for it: our lookups in `nss_two_body_orbit`, `nss_acceleration_astro` and `nss_resolved_pair` return no row (`data/hd7977_orb.csv.gz`, `hd7977_acc.csv.gz`, `hd7977_rp.csv.gz`), and on 3 December 2026 a count query on ESA's archive for this source_id returned 0 rows in all 16 DR4 non-single-star tables, including the `_supp` tables, `nss_masses`, `nss_multiplicity`, `nss_non_linear_spectro` and `nss_vim_fl` (`data/hd7977_nss_tap.txt`).

Epoch fit: 449 along-scan CCD observations in 51 transits, 2015.0 to 2020.0.

| model or data window | proper motion (pmra*, pmdec), mas/yr | other | flyby distance with DR3 RV (median, 5 to 95%) |
|---|---|---|---|
| straight line, all data | (-0.438, -0.224) | chi2/dof = 12.8 | 0.63 pc (0.60 to 0.66) |
| constant acceleration, all data | (-0.486, -0.283) at 2017.5 | acceleration (-0.407, +0.091) +- 0.011 mas/yr^2; chi2/dof = 4.5; chi-squared drops by 3,706 | 0.69 pc (0.66 to 0.73) |
| constant acceleration, errors inflated so chi2/dof = 1 | | acceleration 12.5 sigma | |
| straight line, 2015.0 to 2017.4 | (+0.068, -0.346) | | 0.36 pc (0.33 to 0.39) |
| straight line, 2017.4 to 2020.0 | (-1.176, -0.156) | | 1.33 pc (1.29 to 1.38) |
| DR4 catalogue | (-0.417, -0.210) | | 0.60 pc (0.55 to 0.66), 2.75 Myr ago |
| DR3 catalogue, same code | (0.144, 0.010) | | 0.039 pc (0.015 to 0.076), 2.77 Myr ago |

The straight-line baseline gives 0.15 pc with DR3 inputs and 0.47 pc with DR4 inputs, so the change from DR3 to DR4 does not come from the Galactic potential.

Even the acceleration model does not fit well (chi2/dof 4.5; a jerk term lowers it only to 4.2), which is what an orbit with a period not much longer than the data would do. An acceleration of 0.41 mas/yr^2 at 75.5 pc is 0.15 km/s per year on the sky. A companion of a few tenths of a solar mass at about 20 au (a period of decades) gives this; other mass and distance pairs also do. With such an orbit, the centre-of-mass motion can differ from any three- to five-year average by a few mas/yr, which is a few pc in flyby distance.

**The DR3 list of encounters within 1 pc.** Bailer-Jones 2022 lists 61 stars; 60 have a match in DR4's `dr3_neighbourhood`. Our code puts 57 of them within 1 pc with DR3 inputs. With DR4:

| outcome | stars |
|---|---|
| still within 1 pc | 29 |
| now beyond 1 pc | 17 |
| no valid DR4 radial velocity | 9 (HD 7977 is one) |
| no five-parameter DR4 astrometry | 2 (Gaia DR3 6726602067616477056, 3676827188919831936) |

All 11 of the 60 matched stars that carry Bailer-Jones's "d" flag are among the 28 that fail. Main causes (some stars have more than one):

| cause | Gaia DR3 source_id (DR3 value to DR4 value) |
|---|---|
| radial velocity changed by more than 5 sigma | 3001468183198140800 (-885 to +18 km/s); 4116451378388951424 (-264 to -55); 4155835025908320640 (-283 to -104); 3142271161216457472 (+114 to +5); 4763293626627587840 (-91 to -19) |
| DR3 radial velocity now flagged invalid (`rv_invalid_reason` 1048576; epoch velocities in `all_source_rvs` spread over 106 to 195 km/s) | 929788371508812288; 398496965625177216; 775766686745320960 |
| accelerating photocentre (14 to 28 sigma), half-window proper motions differ by 2.5 to 4.5 mas/yr | 4763293626627587840, 3118526069444386944, 911145876981562496, 418338821185634048 |
| encounters far in time: proper-motion changes of 0.02 to 0.11 mas/yr move a flyby 8 Myr away from 0.2 to 0.4 pc to about 1 pc | 213090546082530816, 3106500096597409792 |

Several of the 17 that moved beyond 1 pc only just crossed the line (DR4 distances 1.02 to 1.2 pc for five of them), so the count of 17 depends on the 1 pc cut. Two stars still inside 1 pc are not reliable: Gaia DR3 3054509410098672000 (0.62 pc, acceleration 24 sigma) and 3600338081985998080 (RUWE 7.5).

## 4. Baselines and artifact checks

- **Control star.** The same epoch fit for GJ 710 (Gaia DR3 4270814637616488064, G = 9.06, 586 observations) gives chi2/dof = 1.09, acceleration (-0.001 +- 0.008, -0.003 +- 0.007) mas/yr^2, and half-window proper motions that agree to 0.01 mas/yr. So the fitting code does not make accelerations out of nothing at this brightness.
- **Consistency with the catalogue.** Our straight-line fit to HD 7977 gives parallax 13.220 mas and proper motion (-0.438, -0.224) mas/yr, close to DR4's 13.239 mas and (-0.417, -0.210) mas/yr. The epoch data and our fit match what DPAC did.
- **Perspective acceleration.** For HD 7977 it is about 1e-6 mas/yr^2, far below 0.4. (The fit ignores it, so very close fast stars like Proxima show false accelerations; HD 7977 is not one of them.)
- **Galactic potential.** The straight-line baseline gives the same picture (0.15 pc with DR3, 0.47 pc with DR4), and the DR3 rerun of the whole list uses the same code as the DR4 run, so the DR3 to DR4 differences are in the data.

## 5. Prior work and what is new

- **Bailer-Jones 2022** (ApJL 935, L9; VizieR J/ApJ/935/L9) found the 61 stars from Gaia DR3 and put HD 7977 at 0.064 pc (5 to 95%: 0.019 to 0.117 pc) 2.76 Myr ago. He noted HD 7977's high RUWE and rated only 42 of the 61 as high-confidence.
- **Dybczyński et al. 2024** (A&A 685, A171; arXiv:2312.11124) studied HD 7977, suspected that it is an unresolved binary, and said Gaia DR4 would settle the question. Our result is the test they asked for: DR4 epoch astrometry shows the acceleration they suspected.
- **Kaib and Raymond** (arXiv:2606.25069, June 2026) wrote that HD 7977 has no known companion and predicted that the next Gaia release would favour an impact parameter of about 6,000 to 10,000 au. The DR4 catalogue value corresponds to about 125,000 au (0.60 pc), but given the acceleration we do not think the catalogue value should be used either. Zeebe 2025 (arXiv:2506.10158) used the extreme 3,900 au case.
- **Kaib and Raymond 2024** (ApJL 962, L28; arXiv:2402.08734) argued that the HD 7977 encounter, if close, limits how far back the planets' orbits can be computed, which affects orbital (astronomical) time scales for geological records around 56 million years ago. With a pass at 0.36 pc or more, the encounter's effect on the planets would be much smaller. Zeebe and Hernandez 2025 (arXiv:2506.10158) already argued, even for the closest case, that passing stars do not affect paleoclimate reconstructions over the past 56 million years.
- **Zahorodnii** (Sciscape, sealed 2 December 2026 00:41 UTC, before DR4 was released; sci:sha256:e8769c54d62b4da515c75e8f9b68e4be9094f3692066059db9b3e0eb5716bfd4) predicted that HD 7977 would move out to about 0.61 pc and that about half of the DR3 candidates would be cut. His forecast came from changes in the Galactic potential, not from epoch astrometry, but its outcomes match ours.
- **Other DR4 reports of HD 7977 after our first version** (4 December 2026, 01:58 UTC): Guillochon (github.com/guillochon/gaia-dr4-ideas, 4 December 05:50 UTC: 0.68 pc, likely astrometric binary), Taylor (RNAAS tables, zenodo.org/records/24853230, 5 December) and Vats (pre-registered, zenodo.org/records/24885341, 6 December: binary, 0.55 to 0.63 pc). These reached similar conclusions independently.
- **What is new here:** the detection of photocentre acceleration in HD 7977 from DR4 epoch astrometry (12.5 sigma), the half-window proper motions and what they do to the flyby distance, and a cause-by-cause DR4 audit of the DR3 within-1-pc list using epoch astrometry and epoch radial velocities. We found no earlier report of the acceleration.
- **Independent confirmation of someone else's result.** Our full-sky DR4 search also found Gaia DR3/DR4 3619192060701871872, an M dwarf that passes 0.74 pc from the Sun in 1.4 Myr. This star was posted first by github.com/guillochon/gaia-dr4-ideas on 3 December 2026 at 21:27 UTC. We mention it only as an independent recovery of their result; it is not part of our claim.

## 6. What could make it wrong

- **An instrumental cause of the curvature.** HD 7977 has `ipd_frac_multi_peak` = 1 and RUWE 2.4. A close, resolved or partly resolved neighbour could shift the centroids in a way that depends on scan direction. That would still make the catalogue proper motion unreliable, but it would remove the companion explanation. The GJ 710 control argues against a generic problem at G = 9, but it is one star.
- **The acceleration model is a simplification.** A constant acceleration plus a jerk still leaves chi2/dof above 4. The size of the acceleration is model-dependent; its existence is supported by the half-window test, which does not assume a model.
- **A real flyby could still be close.** We do not show that the flyby was far. The centre-of-mass motion could, by chance, be close to the DR3 value. Our claim is that no published Gaia number pins it down to better than about 1 pc.
- **The list audit depends on choices.** The 1 pc cut, the potential (important for flybys more than 8 Myr away) and the use of DR4 radial velocities as released all affect the counts. DR4's validation paper for radial velocities is due in 2027.

## 7. The test that would confirm or kill it

**Prediction.** Precise ground-based radial velocities of HD 7977 taken over one to three years will show a steady drift of order 0.1 to 1 km/s per year (the exact value depends on how the orbit is tilted to our line of sight). A drift well below 0.05 km/s per year over three years, together with no companion in high-contrast imaging at 0.1 to 0.5 arcsec, would argue against a stellar companion near 20 au and would point to an instrumental cause instead.

A stronger test is a joint orbit fit of the DR4 epoch astrometry (`data/epoch/ea_510911618569239040.csv.gz`) with the new radial velocities. That gives the centre-of-mass proper motion and therefore the flyby distance.

## 8. What it opens

- An honest flyby distance for HD 7977, once the orbit is solved, and with it a check of whether the "HD 7977 shower" explanation for long-period comets and for some climate-history models survives.
- Epoch-astrometry vetting as a routine step for encounter lists: every star in a published encounter list can be fitted for acceleration in seconds with `code/epoch_fit.py`.
- A revised rate of stellar encounters within 1 pc that uses only stars with stable motion and stable radial velocities.

## Files

See `files/README.md` for how to rerun. Figure 1: `files/code/fig_hd7977_combo.py files/data/epoch/ea_510911618569239040.csv.gz files/data/hd7977_2mass.jpg out.gif` (writes the GIF and a PNG of its last frame). Main files: `files/code/epoch_fit.py` (epoch fits), `files/code/hd7977.py` (flyby distances for HD 7977), `files/code/a5_*.py` (the list audit), `files/data/a5_vet.csv.gz` (one row per Bailer-Jones star with DR3 and DR4 results and the epoch fits), `files/data/epoch/` (DR4 epoch astrometry for 73 stars).

## References

- Bailer-Jones, C. A. L. 2022, ApJL 935, L9 (Gaia DR3 close encounters; VizieR J/ApJ/935/L9)
- Dybczyński, P. A. et al. 2024, A&A 685, A171, arXiv:2312.11124
- Kaib, N. A. and Raymond, S. N. 2024, ApJL 962, L28, arXiv:2402.08734
- Kaib, N. A. and Raymond, S. N. 2026, arXiv:2606.25069
- Zeebe, R. E. 2025, arXiv:2506.10158
- Gaia Collaboration 2026, Gaia DR4 (2 December 2026)
- Zahorodnii, A. 2026, Sciscape forecast, sci:sha256:e8769c54d62b4da515c75e8f9b68e4be9094f3692066059db9b3e0eb5716bfd4

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Data from other providers that are copied into files/ (for example ZTF, Pan-STARRS, ALeRCE, Swift, VizieR catalogues or the NASA Exoplanet Archive, where present) remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables. This publication makes use of data products from the Two Micron All Sky Survey, which is a joint project of the University of Massachusetts and the Infrared Processing and Analysis Center/California Institute of Technology, funded by NASA and the NSF; the 2MASS cutout (files/data/hd7977_2mass.jpg) was made with the CDS hips2fits service.
