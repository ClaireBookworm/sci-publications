# Most checked "superflares" on Sun-like stars in the Gaia DR4 flare table fade too fast to be flares on those stars, and Gaia cannot test the once-per-century superflare rate

Written on 13 December 2026 with AI research agents (Claude Code). The analysis was done on 12 December 2026 from the public Gaia DR4 release of 2 December 2026.

## Summary

A superflare is a sudden brightening of a star that releases more than 10^33 erg, more energy than any flare recorded on the Sun. Using Kepler, Vasilyev et al. (2024) estimated that Sun-like stars have one above 10^34 erg about once per century. Gaia DR4 includes a flare table, `vari_flaring_star`, with 107,847 flares on 89,355 stars. This table cannot test the Vasilyev rate. Gaia measures each star only about 76 times in 5.5 years, so it catches only flares above about 10^35 erg. At those energies, the Vasilyev rate predicts at most 3.8 detections in our clean all-sky sample of about 4 million Sun-like stars (1.9 to 7.9 across model choices). We had required at least 10 before the test could say anything. Yet the table lists 77 of these stars with a significant flare of flare-like colour. Their light curves argue against flares on the stars themselves. Each event is one measurement 2 to 58 percent above normal. A flare that bright should still show hours later. In 12 of the 14 checked events that have another Gaia measurement 1.8 or 4.2 hours later, the star is already back to normal. That is 8 of 10 in a random sample of 20 events (90% interval 49 to 96 percent) and 4 of 4 among the 12 largest. A bright star seen by Gaia's second telescope does not explain them. The cause is unknown. Anyone using this table for flare rates of Sun-like stars should check light curves first.

## 1. Why it matters and who uses these entries

How often the Sun can superflare matters for the risk to power grids and satellites, and for how we read the activity of other Sun-like stars. Kepler-based rates at 10^35 erg differ by about a factor of 30 between studies (Vasilyev et al. 2024 against Okamoto et al. 2021), so an independent all-sky sample is attractive.

The DR4 flare table looks like such a sample. It is easy to query, it covers the whole sky, and it gives an amplitude and a colour change for each flare. People are likely to use it to count flares per star, to compare flare rates across star types, and to pick stars for follow-up. This note is about one use: counting superflares on Sun-like stars. For that use, the entries we checked mostly do not behave like flares on the listed star.

The table was built and described by the Gaia data processing consortium (DPAC) in Distefano et al. (arXiv:2612.02744, submitted 1 December 2026). That paper validates the table mainly against M-dwarf flares, with matches to TESS and K2. It does not discuss flare rates of Sun-like stars.

## 2. Data

- **Flares.** All 1,770 files of `vari_flaring_star` (107,847 flares on 89,355 stars), from the Gaia DR4 bulk download.
- **Star properties.** `gaia_source` columns (position, parallax, magnitudes, colour, `ruwe`, `ipd_frac_multi_peak`, `blended`, `astrometric_matched_transits`) for the flaring stars, from the ESA Gaia archive. Rotation periods from `vari_rotation_modulation`. Extinction A0 from the DR4 map `total_galactic_extinction_map_opt`.
- **Comparison sample.** 160 randomly chosen blocks of `gaia_source` (48.6 million rows, 2.43 percent of the 2.0 billion), so that the predicted count refers to the same kind of star the flares were found on.
- **Light curves.** DR4 epoch photometry (brightness at each transit in the G, BP and RP bands) for the 32 stars we checked by eye or by rule, read from the bulk files.
- **Scan law.** The DR4 commanded scan law, which gives where both telescopes pointed at each moment.

A few terms. A **transit** is one pass of a star across Gaia's camera; each transit gives one brightness measurement in each band. Gaia has two telescopes, each with its own **field of view**, pointing 106.5 degrees apart and imaging onto one shared camera. Because Gaia spins once every 6 hours, a star seen by one telescope is usually seen again by the other 1.78 hours later. G is Gaia's broad visible band; BP is its blue half and RP its red half.

**The clean Sun-like sample.** We kept stars that pass, in this order: DPAC's input selection; Galactic latitude above 25 degrees and A0 below 0.3 mag (little dust); dereddened colour (BP-RP)_0 from 0.60 to 1.10 and absolute magnitude M_G from 4 to 6 (roughly 5,000 to 6,500 K dwarfs), parallax signal-to-noise above 10 and G brighter than 16; `ruwe` below 1.25 (no sign of a close binary in the astrometry); `ipd_frac_multi_peak` at most 2 and `blended` = 0 (no visible close neighbour); and no rotation period below 20 days (not young). This leaves 97,799 stars in the comparison sample, about 4.03 million over the whole sky, with a median of 76 transits each.

**What counts as a significant flare (Tier 1).** The DPAC G amplitude is at least 5 times its error, the blueing (BP brightening more than RP) is at least 3 times its error, the G change is under 0.5 mag, and the BP/G and RP/G amplitude ratios match a hot (7,000 to 12,000 K) flare on a G star. Tier 2 relaxes the two signal-to-noise limits to 4 and 2. Only 12.9 percent of all 107,847 DPAC flares pass the Tier-1 signal-to-noise limits; the median blueing signal-to-noise of the whole table is 1.45.

## 3. Checks run: fixed in advance and after the fact

We wrote down a plan before opening the data, then amended it as noted below. The times are in the source logs.

**Fixed before any count of Sun-like flares.**
- The sample cuts above, written after downloading the flare table but before counting any Sun-like flares.
- The prediction model: Vasilyev's measured rate above 10^35 erg (3.9 x 10^-4 per star per year) extended with their power law, a 9,000 K flare spectrum, the Davenport et al. (2014) flare shape, and flare durations that grow with energy as in Maehara et al. (2015). The detection rule mirrors the Tier cuts, using DPAC's own amplitude errors. It assumes DPAC finds every flare that passes, so every predicted number is a ceiling.
- A power rule: the test can reject or confirm the Vasilyev rate only if it predicts at least 10 detections.
- Two diagnostics for any excess: flare times should not cluster (compared with M-dwarf flares), and the rate should not rise with `ruwe`.

Two caveats on this ordering. The Tier cuts were chosen after we had seen the significance distribution of all 107,847 flares, though not any Sun-like count. The final decision rules were added in the same step that first ran the count, so we cannot show from file times that they came first.

**After the count (post hoc).**
- Light curves of the 11 largest events, and a comparison with the rate Kepler measured on the same kind of star.

**Fixed after the post hoc check but before running these follow-up tests.**
- A random 20 of the 66 events not yet checked, chosen by a fixed random seed before any was looked at, with a fixed rule for "flare-inconsistent" (below).
- The other-field-of-view test, with fixed brightness and distance limits and control transits.
- A comparison of event rates in stars that cannot superflare (hot blue stars, quasars) with Sun-like stars, a test for simultaneous jumps in other stars, and a bound on flares from unseen M-dwarf companions.

**The flare-inconsistent rule.** For each event we find the next transit 1.5 to 2.0 hours or 4.0 to 4.5 hours later. We compute the brightening a flare would still show there, using the most lenient model: the flare peaks exactly at the observed transit, and its energy is the smallest that can produce the observed brightening. We call the event flare-inconsistent if the observed brightening at the later transit is below one third of that prediction.

## 4. Results

**Predicted against observed.** Number of clean Sun-like stars with at least one detected flare, whole sky.

| | Tier 1 | Tier 2 |
|---|---|---|
| Predicted, Vasilyev et al. 2024 (a ceiling) | 3.8 (sampling range 2.8 to 4.8; model range 1.9 to 7.9) | 6.4 |
| Predicted, Okamoto et al. 2021 | 0.07 to 0.12 | 0.13 to 0.20 |
| Observed in the DPAC table | 77 (79 flares) | 152 |

The model range covers a flare duration twice as short or long, flare temperatures of 7,000 and 12,000 K, and the uncertainty in Vasilyev's power-law slope. The highest value, 7.9, comes from the shallowest slope. Every value is below the 10 that the power rule required, so Gaia cannot test the once-per-century rate.

How the counts fall with each cut (stars with any DPAC flare / with a Tier-1 flare): DPAC input 65,917 / 7,253; low dust 10,310 / 1,381; Sun-like 2,431 / 149; binary cut 1,949 / 116; neighbour cut 1,807 / 110; young cut 1,388 / 77. No cut brings the count near the prediction.

Read literally, our pre-set rule calls 77 against 3.8 a real excess over the Vasilyev rate: both diagnostics pass (KS test of flare times against M-dwarf flare times, p = 0.12; no rise of the rate with `ruwe`). We report that verdict and explain below why we do not believe it.

The 77 stars look ordinary. Their median G is 14.9 and median (BP-RP)_0 is 0.92. They sit on the main sequence, not above it as unresolved binaries would. 4 percent have a rotation period, the same as the comparison sample. 10 have SIMBAD entries, none listed as variable, binary or young. They are not concentrated toward the ecliptic, so passing asteroids are an unlikely cause. If the events were real flares, the smallest energies consistent with them have a median of 7 x 10^35 erg.

**Light-curve checks.**

| check | 12 largest events | random 20 of the other 66 |
|---|---|---|
| jump seen in the Gaia light curve | 12 of 12 | 18 of 20 |
| have a later transit 1.5-2.0 h or 4.0-4.5 h after | 4 | 10 |
| flare-inconsistent at that transit | 4 of 4 | 8 of 10 (90% interval 0.49 to 0.96) |
| "grey" (RP rises almost as much as G, RP/G > 0.9) | 4 of 12 | 2 of 20 |

![Figure 1](files/figures/fig_followup.png)

**Figure 1.** (a) Gaia DR4 4436925830678653568, one of the largest events. Black points are single Gaia G measurements relative to the star's median, with errors; the event is at time 0. The blue curve is the most lenient flare model: a flare that peaks at the observed point, with the smallest energy that fits (1.9 x 10^37 erg, half-width 3.8 hours). The model predicts the star should be 21 percent brighter at the next transit, 1.78 hours later; it is at its normal level. (b) For all 14 checked events with a later transit, the brightening the lenient model predicts at that transit against the brightening observed. Events in the grey region are below one third of the prediction. Blue: the random 20 (10 with a later transit). Orange: the 12 largest (4 with a later transit).

The two random-sample events that are not flare-inconsistent cannot discriminate. One has so little energy that the model predicts only 0.4 percent at the later transit. The other is not confirmed in its light curve.

In the 11 largest events, each jump is 36 to 58 percent in G on a star that is otherwise steady, and the star shows no other 5-sigma brightening in 5.5 years of data. For flares above 2 x 10^36 erg, the Kepler energy-duration relation gives half-widths of 1.5 to 3 hours, so 15 to 25 percent should remain 1.78 hours later.

**Comparison with Kepler.** If all 77 were real, the implied rate above 10^35 erg would be about 8 x 10^-3 per star per year. That is 20 times the rate Vasilyev et al. measured with Kepler for the same kind of star (3.9 x 10^-4), from 56,450 stars watched almost continuously for 4 years.

**Other field of view.** 75 of the 77 events match a predicted transit in the scan law. For each, we found the sky point that the other telescope was imaging onto the same spot of the camera. None of the 75 has a star brighter than G = 10 within 30 arcsec of that point; neither do 75 control transits of the same stars. With a fainter limit (G < 13 within 10 arcsec), it is 0 of 75 events against 1 of 75 controls. A bright star in the other field of view is therefore not the cause. Fainter sources and other scan-angle effects were not tested.

**Tests that did not settle the cause.**
- *Stars that cannot superflare.* With the same event finder applied to 12 local epoch-photometry files, the event rate per transit at G 14 to 16 was 1 in 587,606 for Sun-like stars, 0 in 7,738 for hot blue stars and 0 in 2,174 for quasar candidates. These files are at high Galactic latitude and contain too few blue stars and quasars, so the test is inconclusive. Over all magnitudes the three rates are similar (1.4, 9.2 and 1.9 per million transits), but each rests on one event.
- *Simultaneous jumps.* 31 percent of 81 events had two or more other stars jumping within 5 seconds, against 24 percent at random times. The background of jumps is too high for this test to have power.
- *Unseen M-dwarf companions.* A short, large flare on a faint red dwarf next to the target could add a brief blue jump and be gone 1.8 hours later. Our local light curves had too few M-dwarf transits (39,855, with no large jumps) to bound this. It remains open.
- *Clustering in time.* The 77 event times compared with random Sun-like transit times give a KS p = 0.014. That is above our threshold of 0.01, but only just.

## 5. What this does and does not show

**It shows** that Gaia DR4 cannot test a once-per-century superflare rate for Sun-like stars. Even with perfect detection, the expected number of detections is about 4 (at most about 8), below the 10 needed. This holds for any DPAC completeness below 100 percent, because lower completeness only lowers the prediction.

**It shows** that, among the significant and flare-coloured entries for clean Sun-like stars, the events we could test mostly do not behave like flares on the listed star: 12 of 14 fade too fast. For the random sample this is 8 of 10. With 10 testable events, the true fraction among typical Tier-1 events could be as low as about one half or as high as nearly all (90% interval 0.49 to 0.96).

**It does not show** what the events are. Instrumental artefacts and short flares on unseen faint M dwarfs both remain possible. "Artefact" is not established.

**It does not show** anything about the table for other kinds of stars. We did not test M dwarfs, where DPAC did most of its validation.

**Limits.**
- Only 32 of the 77 events have been checked, and only 14 of those had a later transit in the right time window.
- The flare-inconsistent rule depends on the flare-duration scaling from Kepler. If Sun-like superflares at these energies were much shorter than Kepler implies, the test would lose its force. The most lenient choices were used to limit this.
- For the random 20, our light curves kept only transits with valid G, BP and RP, so a later transit missing BP or RP would have been missed. Some testable events may therefore have been counted as untestable, or tested at a later transit than the first one available.
- DPAC flare times differ from the matched scan-law transit times by a median of 4.7 minutes. We do not know why.
- Our own attempt to rebuild DPAC's detector recovered at most 39 percent of DPAC's flares, so we could not measure DPAC's completeness. We used an analytic detection rule instead, which is why the predictions are ceilings.

## 6. Advice for users of the table

- Do not compute flare rates for Sun-like stars from `vari_flaring_star` without checking the epoch photometry. On our numbers, a rate computed from the raw Tier-1 entries would be more than 10 times too high.
- Most entries in the table are weak. Only 12.9 percent have G signal-to-noise of 5 or more and blueing signal-to-noise of 3 or more. Cut on both before using an entry.
- For each entry, look at the next transit, usually 1.78 hours later (other telescope) or about 4.2 hours later. A large flare on a Sun-like star should still be visible there. If the star is back to normal, treat the entry as suspect.
- Watch for "grey" events, where RP rises almost as much as G. A hot flare should raise BP much more than RP.
- Keep in mind that a short flare on an unresolved faint neighbour can appear in the table under the brighter star's name.

## 7. Credit

- **The flare table** was built by DPAC and described by Distefano et al. (arXiv:2612.02744, submitted 1 December 2026, https://arxiv.org/abs/2612.02744). The DR3 version of the method is in Distefano et al. (arXiv:2609.20417, September 2026, https://arxiv.org/abs/2609.20417).
- **The once-per-century rate** is from Vasilyev, Reinhold, Shapiro et al., Science 386, 1301 (December 2024; https://arxiv.org/abs/2412.12265). We use their measured rate above 10^35 erg and their power law, and do not test their result.
- **The slow-rotator rate** is from Okamoto et al., ApJ 906, 72 (2021; https://arxiv.org/abs/2011.02117).
- **Contamination of epoch photometry** by bright sources and scan-angle effects was documented for DR3 by Holl et al., A&A 674, A25 (2023; https://arxiv.org/abs/2212.11971). Our events may be related, though the specific bright-star cause we tested is not supported.
- **Flare model**: Davenport et al. 2014 (ApJ 797, 122; https://arxiv.org/abs/1411.3723) for the flare shape; Maehara et al. 2015 (Earth, Planets and Space 67, 59; https://arxiv.org/abs/1504.00074) for the energy-duration scaling; Mucciarelli and Bellazzini 2020 for the colour-temperature relation.
- **Prior claims.** On 12 December 2026 we searched arXiv, Zenodo and Skydex for Gaia DR4 work on Sun-like superflare rates or on the reliability of this table. We found none. Distefano et al. do not cite Vasilyev et al. 2024, and give no flare rate for Sun-like stars.

## Files

Requires Python 3 with numpy (2.0 or later), pandas, pyarrow, scipy and matplotlib. Each script we ran stayed under 250 MB of memory. Run from the `files/` folder:

- `python code/cutflow.py data`: counts after each cut, giving 77 Tier-1 and 152 Tier-2 stars (a few seconds).
- `python code/predict.py data 1 --all`: the Vasilyev and Okamoto predictions, the model variants and the bootstrap (about 4 minutes). `python code/predict.py data 2` gives Tier 2.
- `python code/followup_check.py data [out.csv]`: the light-curve and later-transit check (8 of 10 and 4 of 4).
- `python code/otherfov_summary.py data`: the other-field-of-view counts (0 of 75 against 0 of 75).
- `python figures/fig_followup.py data out.png`: Figure 1.
- `code/otherfov_points.py` and `code/otherfov_bright.py`: how the other-field-of-view points and bright-star counts were made. They need the DR4 scan law (about 770 MB, not included) and network access to VizieR. Their output is in `data/results/`.
- `code/common.py`: sample cuts, Tier definitions and the flare model, shared by all scripts.

Data (`files/data/`, 16 MB):
- `dpac_flares.parquet`: all 107,847 DPAC flares (time and amplitudes in G, BP, RP and BP-RP, with errors).
- `flaring_stars.parquet`: `gaia_source` columns, A0 and rotation period for the 89,184 flaring stars that have a `gaia_source` row.
- `denominator_sample.parquet`, `denominator_row_groups.csv`: the comparison sample after all cuts except the young cut, and the row count of each sampled block.
- `flare_err_vs_G.csv`: median DPAC amplitude errors in 0.5 mag bins of G.
- `tier1_stars.csv`: the 77 Tier-1 stars, with their largest flare and lower-limit energy.
- `lightcurves_vetted.parquet`: DR4 epoch photometry of the 32 checked stars, as used.
- `results/`: outputs of the original runs (cut counts, predictions, light-curve checks, other-field-of-view points and counts, population rates and simultaneity).

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). This research has made use of the VizieR catalogue access tool and the SIMBAD database, CDS, Strasbourg, France, through the mirror at the Center for Astrophysics. Data copied into files/ remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables. This note has not been peer reviewed.
