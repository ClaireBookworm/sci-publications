# Gaia's onboard detection log in Gaia DR4 caught the optical afterglows of four more gamma-ray bursts: GRB 160629A, 181201A, 190106A and 190530A

Done on 3 December 2026 by AI research agents (Claude Code), working from the public Gaia DR4 release of 2 December 2026.

## Abstract

Gaia sweeps the whole sky and its onboard software records every point source brighter than about G = 20.7 that crosses its fields of view. Gaia DR4 released this onboard detection log for 2014 to 2020 (about 155 billion rows). We asked whether Gaia happened to sweep over gamma-ray bursts while their optical afterglows were still bright. For the 446 Swift bursts of the DR4 period with an arcsecond position, we predicted Gaia's transits from the DR4 scan law, with a 29.1 s timing offset calibrated on the known GRB 141221A detection, and queried the log in a 5 arcsec cone at each transit. Gaia swept 69 bursts within 5 days (155 transits). At five of them the log has a source at the afterglow position after the burst and at none of 14 to 18 other transits between a year before and a year after. One is GRB 141221A, recovered as a positive control. The other four are new Gaia detections: GRB 160629A at 3.4 h (onboard G 20.28, 1.19 arcsec from the XRT position), GRB 190106A at 30.1 h (G 20.47), GRB 181201A at 89.4 h (G 19.84) and GRB 190530A at 79.5 to 87.3 h (three detections, G 20.50 to 20.53), the last three 0.4 to 0.6 arcsec from the UVOT positions. The same queries at 140 transits before the bursts found no one-off source within 1.5 arcsec, so the expected number of chance hits is near zero (95% upper limit about 3). The onboard magnitudes agree within about 0.4 mag with afterglow photometry published in GCN circulars at similar times. Test: each Gaia point must lie on a power-law fit to the published light curve within about 0.4 mag; a point more than 0.7 mag off would rule it out. The method checks any timed transient against 5.5 years of all-sky Gaia detections in minutes. Done with AI research agents on 3 December 2026 from the public DR4 release.

## 1. What was found

Gaia does not point at targets. It spins and sweeps the whole sky, and its onboard software records every point source brighter than about G = 20.7 that crosses its two fields of view, with a time, a rough position and a rough brightness. Gaia DR4 released this log for 2014 to 2020 as the table `onboard_detection_af_xp` (about 155 billion rows, 1.9 TB). Because a gamma-ray burst has a known time and position, one can ask whether Gaia happened to sweep over the burst while its optical afterglow was still bright.

For the 446 Swift bursts in the DR4 period with an arcsecond position, Gaia swept 69 of them within 5 days of the burst. At five of them the log has a source at the afterglow position that appears after the burst and at no other time Gaia looked. One is GRB 141221A, already known (see section 5); the other four, GRB 160629A, 190106A, 181201A and 190530A, are new Gaia detections. Their onboard magnitudes (G 19.8 to 20.5) agree with afterglow photometry published in GCN circulars at similar times.

## 2. Data and method

- **Bursts.** The Swift GRB table (2014-07-20 to 2020-01-25, the DR4 time span), using the UVOT position when there is one and the XRT position otherwise: 446 bursts with a trigger time (`code/parse_grbs.py`, input `data/web/swift_grb_table.txt`). The optical-afterglow flag from J. Greiner's GRB table is kept for reference.
- **When Gaia looked.** The DR4 commanded scan law (`commanded_scan_law`, ESA CDN) gives the pointing of both fields of view over time. `code/scanlaw.py` finds the times when a sky position falls within 0.36 deg across-scan of either field. We calibrated the time offset between this prediction and the log on GRB 141221A: the log time (first astrometric CCD, AF1) equals the scan-law time minus 29.1 s in both fields of view, good to better than 1 s.
- **Transits.** For each burst, from 60 days before to 5 days after the trigger (`code/grb_plan.py`): 155 transits of 69 bursts fall within 5 days after the trigger (12 within 6 h, 25 at 6 to 24 h, 27 at 24 to 48 h, 91 at 2 to 5 days), plus up to 4 transits per burst before the trigger (140 transits).
- **Log queries.** For each transit, a 5 arcsec cone around the burst position and a window of +-20 s around the predicted log time (`code/make_jobs.py`). The 1.9 TB log was queried by reading only the needed pages of ESA's bulk parquet files with HTTP range requests (`code/extract_log.py`, `code/pageread.py`), because the ESA archive refused anonymous queries on 3 December.
- **Candidate rule** (`code/grb_candidates.py`). A log row after the trigger within 1.5 arcsec of a UVOT position or 3 arcsec of an XRT position, with no log source within 1.5 arcsec of it at any baseline transit. Baseline transits are the pre-trigger ones, plus a second run (`grb_base2_*`) with up to 6 transits 60 to 700 days before and 8 transits 5 to 700 days after the burst, for the candidates and the bursts with sources near the position.
- **Onboard magnitude.** G = 21 - g_mag/64, from the log's `g_mag` field. This is the onboard estimate, good to roughly 0.2 to 0.3 mag and biased bright near the detection limit.
- **Known asteroids.** IMCCE SkyBoT cone searches at each detection time, corrected from geocentric to Gaia's position (`code/skybot_gaia.py`).

## 3. Numbers and objects

| GRB | time after trigger | field of view | Gaia RA, Dec (deg, ICRS) | offset from Swift position | onboard G | baseline transits with a source | published photometry near that time |
|---|---|---|---|---|---|---|---|
| 141221A (known; positive control) | 1.86 h; 3.64 h | 1; 2 | 198.286621, +8.205176 | 0.35; 0.36 arcsec (UVOT) | 20.23; 20.66 | 0 of 14 | see section 5 |
| 160629A | 3.42 h | 1 | 4.863539, +76.966927 | 1.19 arcsec (XRT) | 20.28 | 0 of 17 | Rc 17.4 to 19.4 over the first 1.6 h, BTA (GCN 19623); optical transient seen by TAROT (GCN 19622); redshift 3.33 |
| 190106A | 30.07 h | 1 | 29.879997, +23.845480 | 0.57 arcsec (UVOT) | 20.47 | 0 of 16 | R 19.9 at 23 h (GCN 23636); R 20.07 on 7 January (GCN 23638) |
| 181201A | 89.42 h | 1 | 319.296600, -12.630942 | 0.44 arcsec (UVOT) | 19.84 | 0 of 16 | 19.97 +- 0.13 at 3.45 d (GCN 23514); r' 19.43 at about 3 d (GROND) |
| 190530A | 79.54, 81.32, 87.32 h | 1, 2, 2 | 120.532211, +35.479694 | 0.39 to 0.44 arcsec (UVOT) | 20.53, 20.50, 20.53 | 0 of 18 | Rc(AB) 19.51 at 1.45 d and r' 20.27 at 2.44 d (GCN 24763); a power law through these predicts about 20.7 at 3.3 to 3.6 d |

Log identifiers (`transit_id`): 141221A 23145415759631664 and 23149508058337952; 160629A 53926308561313913; 190106A 104895171145126458; 181201A 103016039415025726; 190530A 112964275801052422, 112968368065794675 and 112982201245934995. All rows, with baseline ranges, are in `data/grb_candidates.csv.gz`.

The three 190530A detections, spread over 7.8 hours, agree in position to 0.05 arcsec, so the source did not move.

**Rejected candidates.** GRB 180613A, 190611A, 190823A and 171216A: a source sits at the same spot at other epochs, so it is a star or galaxy. GRB 150831B and 170510A: stars of G 13 to 18 in crowded fields, 1.6 to 3 arcsec from the XRT position. GRB 150724A: G 19.31 at 2.76 h, 2.29 arcsec from the XRT position, no source at baseline epochs, but no optical afterglow of this burst was ever reported; probably unrelated. GRB 140824B: G 17.84 at 3.54 days, 0.21 arcsec from a MASTER transient that Swift judged unrelated to the burst (GCN 16746), absent in 8 later transits, at Galactic latitude -2 deg; probably a Galactic transient.

## 4. Baselines and artifact checks

- **Chance rate of a one-off source.** The 140 pre-trigger transits of the same bursts, queried in the same way, gave no one-off source within 1.5 arcsec of the burst positions (one within 3 arcsec). The expected number of chance one-off hits in the 155 post-trigger transits is therefore close to zero, with a 95% upper limit of about 3.
- **Static sources.** Each candidate has 14 to 18 baseline transits between 371 days before and 373 days after the burst; none shows a source within 1.5 arcsec. So none of the four is a faint star or galaxy that Gaia sometimes detects.
- **Asteroids.** SkyBoT found no known asteroid within 57 arcsec of the 190106A, 181201A or 190530A detections. The 190530A source stayed fixed for 7.8 hours, which a main-belt asteroid would not do. The SkyBoT query for 160629A failed and is still open.
- **Positive control.** The same pipeline recovers both known GRB 141221A rows (0.35 and 0.36 arcsec from the UVOT position).
- **Brightness.** Each onboard G is within a few tenths of a magnitude of the published afterglow photometry at a similar time. 190530A is about 0.2 mag brighter than the power-law extrapolation, and 181201A about 0.1 mag brighter than the 3.45-day point; both differences are within the onboard error and in the direction of the known bright bias near the limit.

## 5. Prior work and what is new

- **GRB 141221A.** A Sciscape pre-registration (sci:sha256:db9283785e58f446d51fb0d3d0021f9628f964091e40055e7548c1aa3f7b52c7) predicted before DR4 that the log would contain the GRB 141221A afterglow at a stated time and field of view; a check on the DR4 release found the row 0.35 arcsec and 8 ms from the prediction, plus a second detection 1.78 h later. We use that burst as the positive control and to calibrate the scan-law time offset, and our log-query tool is adapted from the one used in that check.
- **Gaia and GRBs.** Gaia's particle-rate monitor recorded GRB 221009A (ESA image of the week, 2022), outside the DR4 time span and not an optical detection. The GaiaX pipeline (arXiv:2307.05212) looks for optical counterparts of gravitational-wave events.
- **What is new.** A systematic search of the DR4 onboard detection log for all Swift GRBs of the mission's first 5.5 years, and four afterglow detections that we could not find reported anywhere. We searched GCN circulars, arXiv (including the DR4 papers of 1 and 2 December 2026) and ESA's DR4 pages on 3 December 2026 for Gaia detections of these four bursts and found none.

## 6. What could make it wrong

- **Chance coincidence with an unrelated transient.** 160629A has only an XRT position, and its Gaia source is 1.19 arcsec from it. An unrelated flare or variable star at the same place within 3.4 h of the burst is unlikely, but the position test is weaker than for the UVOT bursts.
- **Spurious onboard detections.** The onboard log can include false detections (for example from cosmic rays or near bright stars). One-off spurious rows are exactly what a single afterglow detection looks like. The pre-trigger baseline argues against a high rate at these positions, and 190530A has three detections, but 160629A, 190106A and 181201A each rest on one row.
- **The magnitudes are rough.** The onboard G can be off by 0.2 to 0.3 mag and is biased bright near the limit, so agreement with the light curves is a weak check.
- **A faint host or neighbour.** A source just below Gaia's limit that is detected only on a lucky transit would look like a one-off. The 14 to 18 baseline transits make this unlikely for any of the four.

## 7. The test that would confirm or kill it

**Light-curve test.** Fit a power-law decay to the published optical photometry of each afterglow (the GCN points in the table and any later papers) and read off the expected magnitude at the Gaia time. Each Gaia point, converted from G to R with a colour correction of a few tenths of a magnitude, must fall on that curve within about 0.4 mag. From the points in the table: 190530A is expected near 20.7 at 3.3 to 3.6 days, and Gaia measured 20.50 to 20.53; 181201A is expected slightly fainter than 19.97 at 3.7 days, and Gaia measured 19.84; 190106A was R 19.9 at 23 h and R 20.07 on 7 January, and Gaia measured 20.47 at 30 h. A Gaia point more than about 0.7 mag off a well-sampled fitted curve would mean the detection is something else.

**Completeness test.** The 64 bursts that Gaia scanned within 5 days and did not detect should all have had afterglows fainter than about G = 20.7 at the transit times, or no optical afterglow. A burst with published photometry brighter than G = 20 at a Gaia transit time and no log row would show that the search misses real afterglows, which would also weaken the case for the four detections. We have not run this check.

**Data test.** If DPAC releases the per-transit data behind these `transit_id`s (CCD windows, astrometric centroids), a point source with a normal image shape at the same position confirms the detections.

## 8. What it opens

- Any transient with a known time and position can now be checked against 5.5 years of all-sky detections to G about 20.7 and about 0.4 arcsec, in minutes, with the code here. Natural next targets: supernovae and tidal disruption events before their discovery dates (from the Transient Name Server), and novae.
- The 64 non-detections give upper limits of about G = 20.7 at known times, which constrain early afterglow light curves where little other data exists.
- The scan-law tool with the 29.1 s calibration predicts when Gaia looked at any position, useful for planning searches in the log.

## Files

See `files/README.md` for how to rerun. Main files: `files/code/grb_candidates.py` (candidate table), `files/code/scanlaw.py` (when Gaia looked), `files/code/extract_log.py` (log queries), `files/data/grb_candidates.csv.gz` (result), `files/data/grb_log.csv.gz` and `grb_base2_log.csv.gz` (all log rows returned).

## References

- Swift GRB table (swift.gsfc.nasa.gov/archive/grb_table) and J. Greiner's GRB table (www.mpe.mpg.de/~jcg/grbgen.html), retrieved 3 December 2026.
- GCN circulars 16746, 19622, 19623, 23514, 23636, 23638, 24763.
- Sciscape pre-registration on GRB 141221A, sci:sha256:db9283785e58f446d51fb0d3d0021f9628f964091e40055e7548c1aa3f7b52c7.
- Gaia Collaboration 2026, Gaia DR4 (2 December 2026); DR4 data model for `onboard_detection_af_xp` and `commanded_scan_law`.
- IMCCE SkyBoT service.

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Data from other providers that are copied into files/ (for example ZTF, Pan-STARRS, ALeRCE, Swift, VizieR catalogues or the NASA Exoplanet Archive, where present) remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables.
