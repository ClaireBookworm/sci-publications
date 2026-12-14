# Most significant "superflares" on Sun-like stars in the Gaia DR4 flare table are light from a star seen by Gaia's other telescope

This follows our note "Most checked 'superflares' on Sun-like stars in the Gaia DR4 flare table fade too fast to be flares on those stars, and Gaia cannot test the once-per-century superflare rate" (sci:sha256:498c5494a72810bb715a00f31d4aab77377a011b7c5ded3ea3f4efdb80cd4559), which left the cause of those events open. Written on 14 December 2026 with AI research agents (Claude Code).

## Summary

Gaia DR4's flare table, `vari_flaring_star`, lists 77 Sun-like stars with a significant "superflare", a flare that releases more than 10^33 erg. Our earlier note showed that most fade within hours, too fast for flares on those stars. Gaia has two telescopes that project onto one shared camera. We used the public log of onboard detections to look at the other telescope at the moment of each event. In 48 of 76 events (63%), leaving out one event we examined while planning (49 of 77, 64%, with it), an ordinary star seen by the other telescope crossed the same spot of the same CCD within about 2 arcseconds and 33 milliseconds. About 1.8 such coincidences are expected by chance among 77 events, and none occurred in 308 control transits of the same stars or in 46 transits a few hours later. All 30 of these stars that we checked are catalogued stars of G 14.7 to 17.9, each 106.5 degrees from the target, which is the angle between Gaia's two telescopes. In random samples of 100 events, the rate is 9 of 100 for M dwarfs and 17 of 100 across the whole table, about 7 times chance and highest among the largest events. The table-wide rate falls short of the 30% we had set in advance for a "table-wide problem". The 28 Sun-like events without a coincidence, and the blue colour of the events, remain unexplained. We give a veto that anyone can apply with public data.

![Figure 1](files/figures/fig_flarecause.png)

**Figure 1.** (a) Gaia DR4 2955845975427531136, a Sun-like star of G 15.9. Each point is one Gaia G measurement divided by the star's median. The orange point is the flare-table event, 58% above normal in one transit. At that moment the onboard log has a star in Gaia's other telescope 1 ms and 3 pixels from the target on the same CCD. It is catalogued as a G 16.3 star, 106.5 degrees away on the sky. The next transit of the target, 4.2 hours later, is normal. (b) Fraction of flare-table events with such a coincidence. Grey: all events in the sample. Blue: the same events split into thirds by flare amplitude. Orange dashes: the expected chance level (the larger of the nulls described in Method). Sun-like: all 77 events, including the one examined while planning. M dwarfs and whole table: the random samples of 100 from Stage 2.

## 1. How Gaia's two telescopes share one camera

Gaia has two telescopes. Each one sees its own **field of view** (FoV), a patch of sky about 0.7 degrees across. The two lines of sight are 106.5 degrees apart, an angle called the basic angle. Mirrors fold both images onto one shared focal plane, a mosaic of **CCDs** (charge-coupled devices, the light-sensitive chips of a digital camera) laid out in 7 rows.

Gaia spins once every 6 hours. As it spins, star images drift across the focal plane at about 60 arcseconds per second. One crossing of the focal plane by one star is called a **transit**. A star seen in one telescope is usually seen again in the other telescope 1.78 hours later.

The first two columns of CCDs are the **Sky Mapper**. Unlike the rest of the focal plane, each Sky Mapper column sees only one telescope: SM1 sees FoV 1 and SM2 sees FoV 2. The Sky Mapper detects each star as it enters and estimates its brightness onboard. Gaia then reads out only a small box of pixels, called a window, around each detected star as it crosses the next nine CCDs, the astrometric field (AF). The G brightness in the epoch photometry comes from these AF windows.

The AF CCDs see both telescopes at once. So if a star in FoV 2 happens to drift across the same AF pixels at the same moment as a star in FoV 1, both stars' light falls into the FoV-1 star's window. The FoV-1 star then looks brighter in that one transit. A few hours later the two stars no longer line up, and the extra light is gone.

The onboard detection log (`OnboardDetectionAfXp` in the DR4 bulk download, table `onboard_detection_af_xp`) lists every onboard detection. Each row has a `transit_id` that encodes the time, the FoV, the CCD row and the across-scan (AC) pixel, and a `g_mag` code for the Sky Mapper brightness. Both encodings are given in the Gaia DR4 Documentation 1.0, section 25.5.5. This lets one look, for any transit, at what the other telescope was putting on the same CCD spot.

## 2. The question

Our round-3 note found that 77 clean Sun-like stars have a significant entry in `vari_flaring_star`, against about 4 expected from the Kepler superflare rate. In 12 of 14 checkable events, the star was already back to normal 1.8 or 4.2 hours later. That note tested only bright stars (G < 10 within 30 arcseconds) in the other telescope, found none, and left the cause unknown.

Here we asked three questions:
1. Is the extra light seen only by the AF CCDs, or also by the Sky Mapper, which sees only the target's own telescope?
2. Does the other telescope put a star on the same CCD spot at the moment of each event?
3. How common is this among M-dwarf flares and across the whole table?

## 3. Data

- **Flare events.** `vari_flaring_star` (107,847 flares), from the round-3 note. "Tier 1" means a G amplitude at least 5 times its error, a blueing (BP rising more than RP) at least 3 times its error, and a G change under 0.5 mag. The Sun-like sample (S1) is round 3's 77 clean Sun-like Tier-1 stars, using each star's largest Tier-1 flare.
- **Epoch photometry.** DR4 G, BP and RP flux at each transit, read from the bulk files, to find the event transit and its size.
- **Onboard detection log.** `Auxiliary/OnboardDetectionAfXp` (7,669 files, 1.81 TB). We read single parquet pages over HTTP range requests: about 10 s, about 1 MB and under 400 MB of memory per transit. For each transit we kept every onboard detection within 0.2 s.
- **Catalogue check.** One query of `gaiadr4.gaia_source` on the ESA Gaia archive (13 December, 23:53 UTC) at the sky positions of 30 other-FoV detections.
- **Other tables.** `SsoObservation` (asteroid observations) to check the FoV decoding; the DR4 commanded scan law for the planet test; DR4 variability tables to pick calibration stars.

## 4. Method: fixed in advance and after the fact

We wrote a plan before any main run and amended it four times. A reviewer read the plan before the run and the results after Stage 1. All times are UTC, 13 to 14 December 2026.

**Disclosed before the plan.** While checking feasibility, we looked up one event (Gaia DR4 4436925830678653568) and three quiet transits of the same star. The onboard brightness did not change at the event. This raised our stated confidence in the Sky Mapper prediction. That event is reported both included and excluded.

**Fixed in advance.**
- The plan (about 22:40, 13 December) and Amendment A1 (finished 22:43) fixed the **coincidence rule**. A transit has a coincidence if the onboard log has a detection
  - in the opposite telescope (decoded FoV 1 against 2; virtual objects excluded),
  - in the same CCD row,
  - within 33 ms in time (2 arcseconds along the scan) and 11 AC pixels (2 arcseconds across it),
  - no more than 2.5 mag fainter than the target (at least 10% of its flux).
- The S1 event and control transits were fixed and hashed at 22:51:32, before any S1 onboard lookup. Each event transit is the transit within 10 minutes of the DPAC flare time with the largest G flux. Each star also has 4 random control transits and, where one exists within 6 hours, the next transit.
- The Sky Mapper gate G0, the Sky Mapper classification rule, and the tests below.
  - T2: the coincidence rule on events the Sky Mapper did not see.
  - T2b: a same-FoV neighbour.
  - T3: a CCD or processing fault.
  - T4: shared event times across stars.
  - T6: a bright planet near either FoV.
- Amendment A2 (about 22:56, before any S1 lookup) made practical changes forced by the data products.
- Amendment A4 (00:03:12 on 14 December, after the Stage-1 review and before the samples were drawn) registered **Stage 2**:
  - samples: 50 random Tier-1 events on clean M dwarfs (S3) and 50 from the whole table (S4), each extended to 100 if its 90% interval straddled its threshold;
  - the same frozen rule;
  - two kinds of chance level;
  - the verdicts and our predictions.

**After the fact (POST HOC).**
- Amendment A3 (23:15 to 23:16, after the registered gate failed and before any S1 lookup) set a new Sky Mapper gate, G0'. Every Sky Mapper result that depends on it is POST HOC.
- Applying the frozen rule to all 77 Sun-like events, not only to those the Sky Mapper did not see. The rule did not change; only the choice of denominator was made after the fact. This is the headline.
- The density-matched chance level for the Sun-like events. It was computed after the Stage-1 result and then registered for Stage 2.
- The catalogue check of the other-FoV stars, the flux comparison, the wider-window check, and the blueing check.
- Reading the `fov` column of `SsoObservation` as 0-based, so that the FoV decoding check passes (100% of 10,000 rows agree with fov+1, 0% literally). It does not affect the result: every coincident star is 106.5 degrees from its target on the sky, which shows it is in the opposite telescope whatever the FoV convention.

**Chance level.** We estimated how often the rule fires by accident in three ways.
- Control transits: the same rule on 4 random transits of each star.
- Density-matched null: for each event, count opposite-FoV, same-row detections that pass the brightness rule within 0.19 s anywhere across the CCD, and scale to the size of the coincidence box (66 ms by 23 pixels).
- Shifted boxes: the same box moved 100, 200 and 300 pixels to either side.
The Stage-2 verdicts use the largest of these.

## 5. Results

### 5.1 Sun-like stars

**The coincidence.** In 48 of 76 Sun-like Tier-1 events (63%), leaving out the event examined while planning, the onboard log has a star in the other telescope on the target's CCD spot. Including that event, it is 49 of 77 (64%; 90% interval 54 to 73%).

**Chance level.**
- The density-matched null gives 2.2% and the shifted boxes give 2.4%. That is about 1.8 chance coincidences among 77 events.
- The rule fired in 0 of 308 control transits of the same stars.
- It fired in 0 of 46 next transits, 1.8 to 6 hours after the event.
- So for any one flagged event, the chance that its coincidence is accidental is about 4% (about 1.8 of 49).

**The other sources are real stars.** We checked 30 of them in `gaia_source`.
- All 30 are catalogued stars of G 14.7 to 17.9.
- 29 lie within 0.15 arcseconds of the onboard position, and one at 1.45 arcseconds.
- Their catalogue G matches the onboard estimate to a median of 0.09 mag.
- 29 of the 30 have BP-RP 0.69 to 1.38; one is redder (2.64).
- Every coincident detection is 106.5 degrees from its target, the angle between Gaia's two telescopes.

So these are not ghosts or false onboard detections. The extra light is gone at the next transit because the two stars no longer overlap.

**Larger events are more often coincidences.** Split into thirds by flare amplitude, the rate is 9 of 26 in the smallest third, 19 of 25 in the middle third and 21 of 26 in the largest third (all 77 events).

**Registered Sky Mapper test, and why its gate failed.** The plan required a gate, G0, before any Sky Mapper result could count. The gate compared the Sky Mapper and AF brightness changes of variable stars and required a slope between 0.7 and 1.3. It failed in all four brightness bins, with slopes of 0.18, 0.57, 0.57 and 0.34. We had picked the calibration stars only by the range of their AF brightness. Most of them turned out to have flat light curves with one or two single-transit AF jumps that the Sky Mapper did not follow, the same kind of event this study is about. Only 6 of the 48 are in any DR4 variability table. The registered gate was therefore circular, and by our own rule the Sky Mapper test stopped there.

**Sky Mapper result (POST HOC, supporting evidence, not a test result).**
- A replacement gate, G0', used catalogued variable stars (26 eclipsing binaries and 2 long-period variables). It gives slopes of 1.04, 1.02 and 0.99 at G 13 to 16 and fails below G 13 (0.52).
- With it, 9 of the 10 Sun-like events large enough to classify are "SM-dark": the onboard Sky Mapper brightness does not rise while the AF flux jumps by 0.3 to 0.5 mag. 59 events were too small to classify, and 7 were in the failed bin.
- As a check that the Sky Mapper sees real flares, 12 of 13 large M-dwarf flares are seen by it (Sky Mapper to AF ratio 0.90 to 1.11).
- With G0', the registered test T2 (the coincidence rule on SM-dark events, flux-matched within a factor 2) gives 9 of 9 events against 0 of 36 controls (p = 1e-9).
- This agrees with the other-FoV result, but G0' was set after seeing data.
- A related POST HOC look (A3-d) found that 15 of 24 uncatalogued high-latitude stars with an AF jump of 0.3 mag or more are SM-dark. This hints that single-transit AF jumps are common outside the flare table too. It is a lead, not a claim.

**Other causes tested (fixed in advance; all failed).**

| test | rule | result | verdict |
|---|---|---|---|
| T2b, same-FoV neighbour | at least 20%, 3x controls, p < 0.01 | 4/9 against 11/36, p = 0.34 | fail |
| T3, CCD or processing fault | each sub-test p < 0.0025 | CCDs used 9 against 9; rows p = 0.37; window class changed 2/9; flags 0/9 | fail |
| T4, shared event times (all Tier-1 flares) | at least 3x sideband, p < 0.001 | 102 pairs against 210 expected (Sun-like 1 against 1.3) | fail |
| T6, planet within 1 degree of either FoV | at least 3x controls | 0/77 against 0/308 | fail |

A positive control from DPAC's flares confirmed by TESS and K2 was weaker than planned. Only 4 of the 8 could be identified, because the VizieR catalogue service was down, and only 1 was large enough for the Sky Mapper test (it was seen by the Sky Mapper).

### 5.2 Across the table (Stage 2, registered as A4)

Each Stage-2 sample is 100 random Tier-1 events, one per star, with no star reused from Stage 1.

| sample | events with a coincidence | 90% interval | controls | next transits | chance level | largest third | smallest third |
|---|---|---|---|---|---|---|---|
| Sun-like (S1, all 77) | 49/77 (64%); 48/76 without the planning event | 54-73% | 0/308 | 0/46 | 2.4% | 21/26 | 9/26 |
| M dwarfs (S3) | 9/100 (9%) | 4.8-15.2% | 6/399 | 1/63 | 1.5% | 8/33 | 1/34 |
| whole table (S4) | 17/100 (17%) | 11.1-24.4% | 1/400 | 0/50 | 2.2% | 10/33 | 2/34 |

- **M dwarfs.** The registered verdict "M-dwarf flares mostly not other-FoV" needed the upper 90% bound to be at most 20%. It is 15.2%, so it **passes**. Most M-dwarf flare entries are not this artefact.
- **Whole table.** The registered verdict "table-wide problem" needed at least 30%, a lower bound at least 3 times the chance level, and p < 0.001 against controls. The rate is 17%, so it **fails**, although the lower bound (11.1%) is above 3 times chance and p = 6e-12. About 1 in 6 significant entries is a superposition, about 7 times chance.
- **Amplitude.** In every sample, coincidences are most common in the largest-amplitude third.

Our predictions, written before the draw:
- M dwarfs about 10%: right (9%).
- Whole table about 30%: too high (17%).
- "More coincidences at low amplitude": wrong; they are more common at high amplitude.
- The split at G 17.5 could not be tested, because only 2 events were fainter.

## 6. The veto recipe

Anyone can apply this to a single Gaia DR4 transit with public data. The decoding is from the Gaia DR4 Documentation 1.0, section 25.5.5 (https://gea.esac.esa.int/archive/documentation/GDR4/Gaia_archive/chap_datamodel/sec_dm_auxiliary/ssec_dm_onboard_detection_af_xp.html).

1. Decode the transit_id (`tid`):
   - time: OBMT [ns] = 204800 x ((tid >> 17) & 0x3FFFFFFFFFF);
   - FoV = 1 + ((tid >> 15) & 3), where codes 3 and 4 are virtual objects;
   - CCD row = (tid >> 12) & 7;
   - AC pixel = tid & 0xFFF.
2. In `Auxiliary/OnboardDetectionAfXp`, find the target's row by its transit_id, and all detections within 0.2 s of it.
3. Veto the transit if there is a detection with all of the following:
   - `virtual_object_flag` 0, and FoV code 1 or 2, opposite to the target's;
   - the same CCD row;
   - |dt| < 33 ms and |dAC| <= 11 pixels;
   - onboard G = 21 - g_mag/64 no more than 2.5 mag fainter than the target.

`files/code/obd_lookup.py` does steps 1 and 2 with the parquet page indexes (about 10 s and 1 MB per transit), and `files/code/veto.py` does step 3. On the shipped lookups, `veto.py` flags the same 49 of 77, 9 of 100 and 17 of 100 events. The veto loses completeness for targets fainter than about G 18, where G + 2.5 passes the onboard detection limit (about 20.7). Only 2 of the 100 table-wide events are that faint.

The same check applies to any single-transit brightening in Gaia DR4, such as short-timescale variables, microlensing spikes and transients found in the onboard log.

## 7. What is not explained (POST HOC, descriptive)

**The size of the brightening is not predicted by the other star's flux.**
- Observed excess divided by the excess predicted from the other star's catalogue flux: median 0.74 over the 30 checked (10-90% range 0.49 to 0.88).
- The same ratio using the onboard flux: median 0.63 over all 49, with a range of -0.08 to 1.06.
- Two counterexamples:
  - 4423957056665064448: the other star has the same G (15.49 against 15.47) and lies 4 ms and 2 pixels away, yet the excess is only +9.5%.
  - 906901487221297920: the other star is 3 mag brighter and lies 0 ms and 9 pixels away, and the excess is +28%.
- Partial window overlap, the 12-pixel AC window and onboard handling of overlapping windows probably matter. The flux comparison is descriptive only.

**The 28 Sun-like events without a coincidence are not explained.** We make no claim that they are real flares or that they are artefacts.
- A wider window (|dAC| <= 20 pixels, adjacent row allowed, |dt| < 100 ms) catches 5 of them. It also raises the controls from 0 to 18 of 308.
- 8 of the 28 have a fainter other-FoV detection (onboard G 16.3 to 18.1) in the frozen box, against 11 of 308 controls.
- These events are smaller: median excess +7%, against +14% for the 49.
- A catalogue search at the other telescope's predicted position was not possible. The commanded scan law is off by about -465 arcseconds across the scan and scatters by 36 arcseconds along it, tested on the 49 known cases.
- One of the 28, Gaia DR4 4762097976453170176, is seen by the Sky Mapper. It is the best candidate for a real event.

**The "blueing" is not explained.** Tier 1 requires that BP brightens more than RP, yet the other stars have ordinary colours.
- In the 48 coincidence events with an RP excess above 2%, the BP excess is a median 2.6 times the RP excess.
- This ratio does not depend on the other star's time offset (Spearman p = 0.26) or AC offset (p = 0.33).
- The events without a coincidence show the same ratio (2.8).
- One possible cause is where an offset star lands on the dispersed BP and RP spectra. It is untested.

## 8. What this does and does not show

**It shows** that most significant Sun-like entries in `vari_flaring_star` coincide with a catalogued star in Gaia's other telescope crossing the same CCD spot. The association is far beyond chance (48 of 76 against about 2 expected). This explains most of round 3's "superflare excess" (77 stars against about 4 expected from Kepler). The flare table should not be used for flare rates of Sun-like stars without this veto. Applying it leaves at most 28 candidate Sun-like events.

**It shows** that most significant M-dwarf entries (about 90%) do not have this coincidence, though the largest-amplitude third is the most affected (8 of 33).

**It shows** that about 1 in 6 significant entries across the whole table (90% interval 11 to 24%) is such a superposition, concentrated among the largest events. This is below the 30% we had registered for a "table-wide problem".

**It does not show** how the overlapping star produces the measured excess, why the events look blue, or what the 28 Sun-like events without a coincidence are.

**It does not show** that the Sky Mapper test is valid by its registered standard. The registered gate failed, and the Sky Mapper result rests on a gate chosen after seeing data.

**Limits.**
- One event was examined while planning. It is reported both included and excluded.
- A float rounding bug corrupted most S1 transit_ids in the first lookup run. It was fixed before scoring, and the same transits were selected again. Before the fix, the Sky Mapper values (not classes) of 5 events were printed.
- Stage 2 used 100 events per sample. One M-dwarf control lookup failed after retries, and one table-wide lookup touched the edge of a file block.
- The positive control from DPAC's externally confirmed flares was incomplete (see 5.1).

## 9. Credit

**The mechanism is known.** Light from a source in Gaia's other field of view is a documented cause of spurious Gaia detections.
- Fabricius et al. 2016, "Gaia Data Release 1, Pre-processing and source list creation", A&A 595, A3 (https://arxiv.org/abs/1609.04273).
- Hodgkin et al. 2021, "Gaia Photometric Science Alerts", A&A 652, A76 (https://arxiv.org/abs/2106.01394). They list bright sources from the other FoV among common causes of spurious alerts. Gaia Alerts require detections in both fields of view for this reason.

What is new here is showing, transit by transit, that this artefact accounts for most of the significant Sun-like entries in the DR4 flare table; measuring how often it happens for M dwarfs and across the table; and a public veto.

**Closest prior art.** Sean Russell, AS-015, "The 6-hour spin-harmonic comb in 8.39 million Gaia DR4 short-timescale frequencies..." (Zenodo, https://zenodo.org/records/25082072, 11 December 2026). It found a statistical other-FoV signature (frequencies at spin harmonics where the 106.5-degree basic angle brings the two FoVs into phase) in `vari_short_timescale`.

**Other related work.**
- Sean Russell, AS-028 (https://github.com/slopdealer/space-dealer-dr4-allsky-compact-census, 7 December 2026, revised 9 December; Zenodo https://zenodo.org/records/25082077, 11 December 2026). It reported that 23 of 32 extreme multi-flarers in `vari_flaring_star` have a neighbour within 2 arcseconds. That is a different mechanism, same-FoV blending. Our same-FoV test (T2b) found no excess for Sun-like events.
- Robert Kadlec, "A Visit-Varying Field-of-View Astrometric Systematic in Gaia DR4 Ultra-Red Stars..." (Zenodo, https://zenodo.org/records/25021503, 9 December 2026). A FoV-dependent astrometric systematic; related, not overlapping.
- Vasilyev, Reinhold, Shapiro, Krivova, Usoskin, Montet et al., "Superflares on solar-like stars: a new method for identifying the true flare sources in photometric surveys" (https://arxiv.org/abs/2209.13903, 28 September 2022). Kepler superflare samples contaminated by other sources.
- Roelens et al. 2018, Gaia DR2 short-timescale variability (https://arxiv.org/abs/1805.00747). Contamination of the window by a neighbour can mimic a brightening.
- Holl et al. 2023, "Gaia Data Release 3: Gaia scan-angle dependent signals and spurious periods", A&A 674, A25 (https://arxiv.org/abs/2212.11971).
- Sean Russell, AS-038 (Zenodo, https://zenodo.org/records/25082061, 11 December 2026). Flares on ultracool dwarfs missing from the table, the opposite problem.
- Fazal, an onboard-log transient search on Skydex (https://github.com/macrogrants/skydex, 12 December 2026). The veto applies to it.

**The flare table** was built by DPAC and described by Distefano et al. (https://arxiv.org/abs/2612.02744, 1 December 2026; method in https://arxiv.org/abs/2609.20417, 17 September 2026, A&A 714, A504). These papers do not discuss the other field of view. In DR3, DPAC removed spurious events with a per-transit BP/RP excess-factor cut, which users cannot repeat with the public DR4 epoch photometry.

**Data definitions.** The transit_id decoding and the g_mag coding are from the Gaia DR4 Documentation 1.0, section 25.5.5 (link in Section 6). An earlier onboard-log pre-registration in our own campaign first used g_mag. The Sky Mapper floor for real flares used the flare shape of Davenport et al. 2014 (https://arxiv.org/abs/1411.3723).

**Searches.** On 13 December (22:17 to 22:35 and 23:57 to 23:59 UTC) we searched arXiv, Zenodo, GitHub code and Skydex. On 14 December (about 01:22 UTC) we repeated the GitHub code and repository searches and the Zenodo search. We found no per-transit identification of other-FoV stars behind flare-table events beyond the work above.

## Files

Requires Python 3 with numpy, pandas, pyarrow and scipy; matplotlib for the figure; zstandard and psutil for the onboard lookups. Every script we ran for this bundle stayed under 300 MB of memory, and each lookup worker under 400 MB. Run from the `files/code/` folder; `out` is any output folder.

Main counts (local, a few seconds each):
- `python headline_counts.py ../data`: prints every headline number in this README from the shipped outputs.
- `python score_coincidence.py ../data S1 ../data/S1_transits.csv out`: the coincidence rule, controls, next transits, chance levels and terciles for the Sun-like sample (49/77, 0/308, 0/46).
- `python score_coincidence.py ../data S2 ../data/S2all_transits.csv out`: Stage 2 (9/100 for M dwarfs, 17/100 table-wide) with the registered verdicts.
- `python score_skymapper.py ../data out`: POST HOC Sky Mapper classification (9 of 10 SM-dark), T2, T2b and T3. Needs `calib.json`.
- `python calib.py ../data out` and `python calib_g0p.py ../data out`: the registered gate G0 (failed), the quiet scatter, the decoding checks, and the POST HOC gate G0'.
- `python t2_detail.py ../data out`, `python posthoc_s1.py ../data out [scan_law_dir]`, `python posthoc_faint.py ../data out`: POST HOC descriptive checks (every coincident detection and its sky separation; the wider window; the blueing; the faint detections). The scan-law part of `posthoc_s1.py` needs the DR4 commanded scan law (about 770 MB, not included).

Samples (local):
- `python select_stage2.py <round-3 files/data> ../data out`: the Stage-2 draw (seed 20261213). It reads `dpac_flares.parquet` and `flaring_stars.parquet` from the round-3 bundle and reproduces `stage2_targets.csv`.
- `python select_transits.py ../data s1|s2|s2ext out.csv`: the event, control and next transits. It reproduces the hashes recorded before the lookups (S1 60559f66..., S2 a5361314..., extension 5c5e667b...).

Onboard lookups (network):
- `python obd_lookup.py transits.csv out/lk`: the lookup reader. It reads the target row and all detections within 0.2 s from the DR4 server. It uses `pqidx.py`, a small parquet page-index reader over HTTP range requests.
- `python run_batch.py obd_lookup.py transits.csv out/lk 4`: runs lookups in separate worker processes with a memory watchdog that kills a worker at 480 MB.
- `python veto.py targets.csv out/lk_tgt.csv out/lk_nb.csv`: the veto of Section 6.
- `common.py`: the transit_id decoding and data loaders.

Figure: `python ../figures/fig_flarecause.py ../data fig.png` makes Figure 1.

Data (`files/data/`, about 11 MB):
- `onboard_targets.csv.gz`: every onboard lookup (S0 and G0' calibration, S1 with the positive and M-dwarf controls, Stage 2), with decoded FoV, row and AC.
- `onboard_neighbours.csv.gz`: onboard detections within 0.2 s of each looked-up transit, in the same or an adjacent CCD row.
- `S0_transits.csv`, `G0p_transits.csv`, `S1_transits.csv`, `S2all_transits.csv`: the calibration, Sun-like and Stage-2 transits.
- `flare_targets.csv`, `stage2_targets.csv`: the DPAC flares used.
- `epoch_phot_s1.parquet`, `epoch_phot_s2.parquet`: DR4 epoch photometry of the S1 and Stage-2 stars.
- `calib.json`: gate slopes, quiet scatter, onboard-minus-AF offsets and decoding checks.
- `score_s1x.*`, `score_s2x.*`: coincidence scores of the original runs. `score.json`, `score_events.csv`, `score_t2.csv`: the Sky Mapper and other Stage-1 tests.
- `t2_detail.csv`: every coincident detection, with its sky separation. `q_otherfov.adql`, `otherfov_gs.csv`, `otherfov_identified.csv`: the catalogue query, its result and the 30 matches.
- `posthoc_s1.json`, `posthoc_faint.txt`, `posthoc_pred_otherfov.csv`, `a3d.json`: POST HOC outputs.
- `t4.json`, `t4_nosep.json`, `t6.json`, `gate_fov.json`, `floor.json`: T4, T6, the FoV decoding check and the Sky Mapper floor for real flares. `vari_local_ids.csv` lists catalogued variables used to choose calibration stars.

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). This research has made use of the SIMBAD database, CDS, Strasbourg, France, through the mirror at the Center for Astrophysics. Data copied into files/ remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables. This note has not been peer reviewed.
