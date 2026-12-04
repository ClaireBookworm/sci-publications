# Most of the 1,957 "New SSO" objects in Gaia DR4 are faint fixed stars linked into false tracks; the few real ones include 10 precoveries and 18 unknown objects

Draft, 3 December 2026. The analysis was done with AI research agents (Claude Code) on 3 December 2026, one day after
Gaia Data Release 4 (DR4), using only the public DR4 release and public identification services. Code and data are in
`files/`; `files/README.md` says how to rerun each step.

## Abstract

Gaia DR4 lists 1,957 Solar System objects of type 5, "New SSO": chains of detections that the pipeline linked into a
moving track and could not match to any known asteroid. ESA's DR4 Solar System story presents them as 1,957
unidentified asteroids. We find that most of them are probably faint stars that do not move. Three tests point the
same way. (1) Where they are and how they move: real asteroids stay near the ecliptic, the plane of the planets' orbits,
and move roughly along it. In 34,833 visits to 3,932 known asteroids from the same table, 59 percent of motions lie
within 20 degrees of the ecliptic direction and 1.4 percent of visits are more than 30 degrees from the ecliptic. For
the New SSOs the values are 20 percent (random directions give 22 percent) and 49 percent, and 60 percent of them
lie 10 to 20 degrees from the Galactic plane. (2) Track shape: for objects seen on 3 transits, a smooth curve
through the positions leaves a median scatter of 0.57 arcsec, against 0.055 arcsec for known asteroids. (3) A fixed
source at the same spot: in Gaia's onboard detection log, 53 of 100 randomly chosen New SSOs have a source at their
first position on another date, 2 to 200 days away. The chance rate at control points 25 arcsec away is 4.4 percent
per transit, against 35.7 percent observed. All 18 objects with a fixed source on every date tested have a star in
the DR4 source catalogue within 0.33 arcsec. Objects seen on 4 or more transits pass all three tests. SkyBoT, a
service that lists known asteroids at a given time and place, answered for 29 of them. 10 are precoveries of asteroids
designated in 2017 to 2025. 18 match nothing within 20 arcsec; we list them. Prediction: at least half of the 1,701
New SSOs with 1 or 2 transits have a DR4 catalogue star within 0.5 arcsec of their first detection.

## 1. What was found

The DR4 table `sso_source` has a column `type`; type 5 means "New SSO" (names `Gaia-DR4SSO-<id>`). There are 1,957
such objects. 720 were seen on 1 transit (one pass of a star image across Gaia's focal plane), 981 on 2, 185 on 3
and 71 on 4 to 40. Most of the objects with 1 to 3 transits do not behave like asteroids. Their positions and
directions of motion look like the sky distribution of stars, their tracks are not smooth, and the onboard log shows a
detection at the same position on other dates. For the 18 objects that show a fixed source on every date tested, the
DR4 star catalogue `gaia_source` has a star at that position. The leading explanation is that a faint fixed star near
Gaia's detection limit (G about 20 to 21) is detected on some scans and missed on others, and that the Solar System
pipeline links such one-off detections, possibly from different stars, into a track.

The objects with 4 or more transits are different: smooth tracks, no fixed source, no catalogue star. They look like
real asteroids, and a third of those we could check turn out to be asteroids discovered after Gaia saw them.

## 2. Data and method

All data are from the public DR4 release of 2 December 2026, read from the bulk files on the ESA content delivery
network (CDN) with HTTP range requests, plus one query to the ESA archive (TAP) on 3 December.

- Objects: `sso_source` rows with `type = 5` (1,957). Baseline: a random sample of 3,983 known asteroids
  (`type = 3`), of which 3,932 have at least one usable one-day visit. Observations of both from `sso_observation`.
- Sky position and motion (`code/type5_summary.py`, `code/type5_motion.py`, `code/control_motion.py`). A visit is a
  run of transits less than 0.5 days apart. For each visit we take the angle between the direction of motion and the
  ecliptic, the ecliptic latitude, the Galactic latitude, and the solar elongation (angle between the object and the
  Sun as seen from Gaia).
- Track test (`code/track_fit.py`). For each object with at least 3 transits within 3 days, a polynomial in time
  (linear for 3 points, quadratic for more) is fitted to RA and Dec, and the rms residual is recorded.
- Static-source test (`code/static_test_plan.py`, `code/extract_log.py`, `code/static_analyse.py`). For 100 New SSOs
  drawn at random, we took the position of the first detection and used the DR4 commanded scan law (the planned
  pointing of the satellite) to find when Gaia next scanned that fixed position, before and after, 2 to 200 days away.
  This gave 199 transits. We then searched the DR4 onboard detection log (`onboard_detection_af_xp`, 155 billion rows;
  every object the satellite detected onboard) for a detection within 1.5 arcsec of the position during each transit.
  As a chance baseline we searched the same transits at 8 control points 25 arcsec away.
- Catalogue cross-check: one ESA TAP query of `gaiadr4.gaia_source` around the 18 always-static positions and 15
  control New SSOs without a static hit (`data/tap_q1.adql`).
- Identification (`code/skybot_gaia.py`): SkyBoT (IMCCE) cone searches at the time of the first detection.
  SkyBoT returns geocentric positions even when asked for Gaia (observatory code 258), so the script moves each known
  object to Gaia's point of view using its distance and Gaia's position. On 15 known asteroids this matched all 15
  within 0.54 arcsec.

## 3. Numbers and objects

### 3.1 Sky position and motion, per visit

| per visit | known asteroids (34,833 visits) | New SSOs (1,165 visits) | random directions |
|---|---|---|---|
| motion within 20 degrees of the ecliptic direction | 59% | 20% | 22% |
| ecliptic latitude above 30 degrees (absolute) | 1.4% | 49% | |
| Galactic latitude 10 to 20 degrees (absolute) | 12.5% | 60% | |
| solar elongation below 50 degrees | 11% | 51% | |

Per object: none of the 1,957 lies within 5 degrees of the Galactic plane, where the star density is highest and Gaia
is crowded, and 1,238 lie at 10 to 20 degrees. 516 were first detected in one stretch of early 2017. The excess
shrinks with transit count. The fraction at Galactic latitude 10 to 20 degrees is 0.72, 0.65, 0.36 and 0.28 for 1, 2,
3 and 4 or more transits; the fraction at elongation below 50 degrees is 0.73, 0.59, 0.40 and 0.00.

### 3.2 Track scatter

| group | objects | median rms (arcsec) | rms above 1 arcsec |
|---|---|---|---|
| known asteroids, 3 or more transits | 587 | 0.055 | 0.2% |
| New SSOs, 3 transits | 185 | 0.57 | 31% |
| New SSOs, 4 or more transits | 71 | 0.038 | 0% |

### 3.3 Fixed source in the onboard log

- 199 transits of 100 random New SSOs: a detection within 1.5 arcsec in 35.7% of them. Chance rate at the control
  points: 4.4%.
- 53 of 100 objects show a fixed source on at least one other date; 18 on every date tested.
- By transit count of the object: 26 of 44 tested transits (objects with 1 transit), 23 of 44 (2), 4 of 8 (3),
  0 of 4 (4 or more).
- The fixed source has about the same onboard brightness as the "asteroid" (median G 20.25 against 20.38).
  Detection at this brightness is partial, so 53 of 100 is a lower limit.

### 3.4 DR4 catalogue stars at the always-static positions

All 18 always-static objects have a `gaia_source` star within 0.33 arcsec (median about 0.17), G 18.9 to 21.0. The
chance of a star brighter than G = 21 within 0.33 arcsec of a random point in these fields is about 0.5 percent.
At 9 of the 18 positions there are two catalogue entries 0.2 to 0.5 arcsec apart with similar G, that is a split or
duplicated star. Of the 15 control New SSOs with no static hit, 8 still have a catalogue star within 0.3 arcsec, fainter
(G 20.9 to 21.5). The two real tracks we checked, -4163570574 and -4161359286, have none. The per-object list is
`data/tap_q1_matched.csv`.

### 3.5 Identification of the objects with clean tracks

| transits | SkyBoT answered | known object within 2 arcsec | 2 to 20 arcsec | nothing within 20 arcsec |
|---|---|---|---|---|
| 4 or more | 29 of 32 queried | 10 | 1 | 18 |
| 3 | 4 of 8 | 0 | 1 | 3 |
| 1 or 2 | 12 of 20 | 0 | 1 | 11 |

Precoveries (Gaia detections of asteroids that were designated later). Distance from Gaia 0.8 to 1.7 au. Positions and
dates in `data/precoveries.csv`.

| sso_source source_id | object | separation (arcsec) | V (SkyBoT) | G (Gaia) |
|---|---|---|---|---|
| -4164808491 | (845130) 2017 RK177 | 0.56 | 19.9 | 19.9 |
| -4162238539 | (829119) 2005 YB100 | 0.44 | 20.3 | 20.4 |
| -4161359286 | 2017 MG42 | 0.41 | 21.0 | 20.6 |
| -4164112731 | 2018 VK203 | 0.50 | 20.5 | 20.5 |
| -4161583754 | 2017 DE183 | 0.21 | 20.5 | 20.5 |
| -4158757662 | 2019 UQ204 | 0.43 | 21.0 | 20.5 |
| -4160591242 | 2020 VN43 | 1.22 | 20.2 | 20.2 |
| -4156905489 | 2020 WA34 | 0.75 | 21.0 | 20.6 |
| -4158433719 | 2025 OP7 | 0.32 | 20.7 | 20.7 |
| -4161152721 | 2025 WQ43 | 0.60 | 19.8 | 19.8 |

Clean tracks with no known object within 20 arcsec (largest first; all 18 with first-detection time, position, G,
ecliptic latitude, elongation and track rms are in `data/unknown_clean_tracks.csv`):

| source_id | transits | first detection (UTC) | RA, Dec (deg) | G | ecliptic latitude (deg) |
|---|---|---|---|---|---|
| -4160252528 | 23 over 4.3 d | 2017-03-09 | 166.8966, -41.6350 | 20.27 | -42.6 |
| -4164632357 | 17 over 2.3 d | 2017-04-06 | 157.5103, +18.6935 | none | +8.6 |
| -4156053841 | 10 | 2018-07-26 | 353.6328, -39.8379 | 20.56 | -33.6 |
| -4159412197 | 9 | 2018-05-02 | 254.3968, +15.7019 | 20.66 | +38.1 |
| -4158277800 | 9 | 2019-05-30 | 296.9706, -41.6227 | 20.59 | -20.1 |
| -4157937106 | 7 | 2017-07-31 | 278.0689, -55.4248 | 20.64 | -32.1 |
| -4162462678 | 6 | 2019-04-09 | 189.0889, -52.1845 | 20.12 | -43.3 |

The other 11 have 4 to 7 transits. Also unknown, but not checked because SkyBoT did not answer: -4163570574, 40
transits over 5.8 days from 2017-09-30, RA 4.5119, Dec -41.5851, G 20.13, ecliptic latitude -39 degrees, track rms
0.13 arcsec, no catalogue star at its position. Most clean tracks lie at solar elongation 128 to 135 degrees, where
Gaia's scanning revisits the same patch of sky several times over a few days. 14 of the 18 lie more than 20 degrees from the
ecliptic, which would make them high-inclination asteroids if real.

## 4. Baselines and artifact checks

- Known asteroids from the same table, processed by the same scripts, are the baseline for every statistic in
  Sections 3.1 and 3.2. Random motion directions give 22 percent within 20 degrees of the ecliptic; New SSOs give 20.
- The static test has its own chance baseline: the same transits, 8 control points 25 arcsec away, same 1.5 arcsec
  radius (4.4 percent).
- The fixed-source rate drops with transit count (26/44, 23/44, 4/8, 0/4), and so do the Galactic-latitude and
  elongation excesses. A selection effect that affected all type 5 objects equally would not produce this trend.
- The search tools were checked on known cases: the scan-law timing reproduces the onboard-log detection of the
  GRB 141221A afterglow to better than 1 s, and the parallax-corrected SkyBoT match finds 15 of 15 known asteroids.

## 5. Prior work and what is new

- ESA's DR4 Solar System story (cosmos.esa.int, 2 December 2026) presents the type 5 objects as 1,957 unidentified
  asteroids. The DR4 data model describes type 5 only as "New SSO".
- The DR4 known-issues page (checked 3 December 2026) lists two Solar System issues: `sso_observation.phase_angle` is
  in radians, and (433) Eros appears twice. It says nothing about type 5 objects.
- The DPAC papers on DR4 Solar System objects are listed as expected in 2027. A search of arXiv (all DR4 papers of
  1 to 2 December 2026) and the web found no description of the type 5 population.
- New here: evidence that most type 5 objects are false linkages of fixed sources; a cheap test (onboard log at the
  same position on other dates) that separates them; the 10 precoveries; the list of 18 unknown clean tracks.

## 6. What could make it wrong

- The asteroid baseline is mostly main-belt asteroids. Near-Earth asteroids seen at small solar elongation can move in
  any direction and sit at high ecliptic latitude. They cannot, however, explain a catalogue star at the reported
  position or a detection at the same spot months later.
- The static test checks the first detection only, at 1 or 2 other dates per object. Some real asteroids happen to be
  detected on top of a faint star; the 4.4 percent chance rate measures how often that happens by accident.
- The linking mechanism is not established. Split or duplicated faint stars (9 of 18 always-static positions) are a
  candidate, and so are scan-to-scan position errors of faint stars. A different mechanism would not change the
  conclusion that these objects are fixed sources.
- The tests used a random sample of 100 objects (and 33 catalogue positions), not all 1,957. The fractions carry
  sampling errors of several percentage points.
- Two of the 18 unknown tracks, -4158277800 and -4160833562, were first seen 3 days apart and 0.29 degrees apart.
  They may be the same object, in which case the count of unknown objects is 17.
- The onboard G magnitudes come from a coarse onboard estimate, good to roughly 0.2 to 0.3 mag.

## 7. The test that would confirm or kill it

Query `gaiadr4.gaia_source` around the first-detection position of all 1,701 New SSOs with 1 or 2 transits.
Prediction: at least 50 percent have a catalogue star within 0.5 arcsec. If fewer than 20 percent do, the fixed-star
explanation is wrong for most of them. A second test needs no new query: restricting type 5 to objects with at least
4 transits should remove the excess at Galactic latitude 10 to 20 degrees and the static-source hits. For the 18
unknown clean tracks, an orbit fit from the DR4 positions should link several of them to detections in Pan-STARRS,
DES or SkyMapper images; a real asteroid will be there at the predicted place, a false track will not.

## 8. What it opens

- Anyone using DR4 type 5 objects for population studies (sizes, orbits, colours) should cut on transit count. With
  at least 4 transits the sample is small (71) and clean.
- A short, cleaned list of new Gaia asteroids (the 18 unknown tracks and the 10 precoveries) can go to the Minor
  Planet Center as observations.
- The static-source test (look for the same detection at the same place on another date) costs one onboard-log query
  per transit and can screen any single-epoch Gaia detection, for example candidate transients.

## 9. A null result in the same data: 1I/'Oumuamua is not in DR4

The first known interstellar object passed close to Earth in October 2017, inside the DR4 time span. Using a
Gaia-centred JPL Horizons ephemeris and the commanded scan law (`code/moving_transits.py`), it was brighter than
V = 21 (about Gaia's limit) only from about 13 to 23 October 2017, and inside Gaia's allowed range of solar
elongation (45 to 135 degrees) only until about 18 October. Gaia's field of view did not pass within 20 degrees of its
path between 10 and 22 October. The closest pass in the near-miss list is 5.3 degrees across the scan, on 9 October,
when it was V = 22.7. So DR4 cannot contain it, and nobody needs to search for it.

## Files

- `files/code/` scripts; `files/data/` inputs and outputs; `files/README.md` rerun steps.
- Main tables: `data/type5_summary.csv.gz`, `data/motion_compare.csv.gz`, `data/track_fit.csv.gz`,
  `data/static_t5_result.csv`, `data/tap_q1_matched.csv`, `data/skybot_new_merged.csv`, `data/precoveries.csv`,
  `data/unknown_clean_tracks.csv`, `data/oumuamua_nearmiss.csv`.

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Data from other providers that are copied into files/ (for example ZTF, Pan-STARRS, ALeRCE, Swift, VizieR catalogues or the NASA Exoplanet Archive, where present) remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables.
