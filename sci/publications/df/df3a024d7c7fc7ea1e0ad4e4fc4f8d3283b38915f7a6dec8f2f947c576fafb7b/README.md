# Three long dimmings in Gaia DR4 epoch photometry: an A star that fades every 4.8 years, an M dwarf that lost 3 to 6 magnitudes for 2.5 years, and an 80-day occultation

## Abstract

Gaia DR4 (released 2 December 2026) gives about 66 months of brightness measurements for hundreds of millions of
stars. We scanned all 403 million rows of its variability summary for stars that dim, fade or brighten, pulled the
individual measurements for 1,928 candidates brighter than G = 18, and checked the best ones against ZTF and
Pan-STARRS. Three stars have long, deep dimmings that we could not find in any variable-star catalogue or paper.
(1) Gaia DR4 509631855763639808 is an A star (about 8,100 K) about 3.5 to 4 kpc away with warm-dust infrared
excess. It dimmed by 0.5 mag in 2013 (Pan-STARRS), by 0.9 mag in G in 2018 to 2019 (Gaia, confirmed by ZTF) and
by about 0.5 mag in 2023 (ZTF). The two observed ingresses are 1,770 ± 20 days apart, which puts the next one near
MJD 61850 ± 30 (about March 2028). (2) Gaia DR4 3005677354228593024, an M0 dwarf at 341 pc, faded by 3 to 6 mag
between late 2016 and spring 2018, stayed faint for at least 2.5 years, and was back to normal by late 2022. At its
faintest it turned blue (ZTF g-r about 0.15 against 1.3 when bright), which suggests we then saw mostly light
scattered by dust. (3) Gaia DR4 420785642573832576, an M3 dwarf at 420 pc, dropped 0.55 mag in 8 hours in
October 2019, reached 3 mag below normal and recovered within about 80 days. We also report what failed: 52 percent
of the dimmers dim in G but not in the red RP band and are instrumental, a "vanishing star" is a blend with a nearby
high-proper-motion star, and our one FU Orionis-like outburst is the end of a dimming. The work was done by AI
research agents on 3 December 2026 from the public DR4 release.

![Gaia DR4 509631855763639808](files/plots/fig_5096.png)

## 1. What was found

Three stars dimmed by large amounts for weeks to years, in ways that the Gaia variability classifier did not
label and that we could not find in SIMBAD (Harvard mirror), VSX, the Gaia alerts, arXiv or a general web search.

| | Gaia DR4 509631855763639808 | Gaia DR4 3005677354228593024 | Gaia DR4 420785642573832576 |
| --- | --- | --- | --- |
| RA, Dec (deg) | 25.878766, +60.095330 | 92.659993, -8.891948 | 2.629797, +56.295108 |
| G (normal state) | 16.53 | 15.20 | 17.82 |
| star | A type, Teff about 8,100 K | M0 dwarf | M3 dwarf |
| parallax (mas) | 0.232 ± 0.034 (about 3.5 to 4 kpc) | 2.93 ± 0.05 (341 pc) | 2.38 ± 0.06 (420 pc) |
| RUWE | 1.00 | 1.08 | |
| infrared excess | yes: W1-W2 = 0.7, W3 = 10.4, W4 = 8.9 | no (K-W2 = 0.07) | no |
| what happened | three dimmings of 0.5 to 0.9 mag lasting about a year, 4.85 yr apart | 3 to 6 mag fade lasting at least 2.5 yr | one 3-mag dip lasting about 80 days |
| DR4 variability tables | `vari_rotation_modulation`, no best class in `vari_classifier_result` | `vari_yso` | |
| ZTF alert object | ZTF18adilxgh (unclassified) | none found | ZTF19abzkxbf |

### 1.1 An A star with warm dust that dims every 4.85 years

Gaia DR4 509631855763639808 lies near the Galactic plane (b = -2.1 deg). Its record has three dimmings:

- Pan-STARRS: ingress near MJD 56540 (September 2013); g had dropped by 0.5 mag by MJD 56675.
- Gaia DR4: a sharp ingress between MJD 58290 and 58330 (July 2018), minimum 0.9 mag below normal in G near
  MJD 58450, recovery by about MJD 58850. ZTF sees the same event, 1.1 mag deep in g.
- ZTF: about 0.5 mag in g around MJD 60180 to 60300 (2023).

The two ingresses that were caught are 1,770 ± 20 days apart (4.85 yr). That period predicts the third ingress near
MJD 60080, which falls in a gap of the ZTF coverage (MJD 59910 to 60180) and is consistent with the star already
being faint when ZTF looked again. During the 2018 dimming the star reddened by much less than interstellar dust
would cause: the slope dG/d(BP-RP) is about 3.3, against about 2 for normal dust (the per-epoch fit in the
bundled feature table gives d(BP-RP)/dG = 0.22, or dG/d(BP-RP) of about 4.6, which is greyer still). Greyer dimming means larger grains.
The W1-W2 colour of 0.7 and the bright W3 and W4 magnitudes show warm dust near the star; a bare A star has
W1-W2 near zero.

The closest known analogues are stars eclipsed every few years by a tilted or warped dusty disk around a companion,
such as EE Cep (a Be star eclipsed every 5.6 years), V718 Per and KH 15D.

### 1.2 An M0 dwarf that faded by 3 to 6 magnitudes for at least 2.5 years

Gaia DR4 3005677354228593024 is an M0 dwarf at 341 pc on the outskirts of the Orion and Mon R2 star-forming regions.

- Pan-STARRS (2010 to 2014) and Gaia up to MJD 57705 (November 2016) show it steady at G = 15.2.
- By MJD 58238 (April 2018) Gaia measured G = 18.3. It stayed faint (Gaia G 18.3 to 21.2; ZTF r 19.6 to 21.3) at
  least until MJD 59152 (October 2020).
- ZTF found it back at r = 15.1 by MJD 59881 (October 2022).
- Partway down it reddened (BP-RP from 1.8 to 2.4 to 2.9). At the faintest points it turned blue: ZTF g-r was about
  0.15, against 1.3 when bright. The catalogue mean `bp_rp` of -0.67 comes from faint-state epochs and should not be
  used as the star's colour.

A star that gets bluer as it fades by several magnitudes is what we expect when dust blocks the direct light and
we see mainly starlight scattered off dust grains, as in UX Orionis stars. There is no near-infrared excess
(K-W2 = 0.07), so if there is a disk, it has little hot dust.

![Gaia DR4 3005677354228593024](files/plots/fig_3005.png)

### 1.3 A single 80-day, 3-magnitude occultation of an M3 dwarf

Gaia DR4 420785642573832576 is an M3 dwarf at 420 pc with no infrared excess.

- Ingress near MJD 58757 (1 October 2019). Within 8 hours (MJD 58760.5 to 58760.8) G dropped by 0.55 mag.
- Minimum about 3 mag below normal near MJD 58777; recovery by about MJD 58860.
- Smaller dips near MJD 59000 and 59130.
- ZTF confirms the event (ZTF19abzkxbf, 1,835 r-band points).
- SIMBAD lists it only as a Gaia DR3 star; VSX has no entry.

![Gaia DR4 420785642573832576](files/plots/fig_4207.png)

## 2. Data and method

1. **Scan.** We range-read all 403,061,676 rows of DR4 `vari_summary` from ESA's bulk parquet files (1,788 files, no
   failures) and kept stars brighter than G = 19.5 with at least 20 field-of-view transits that were either dimmers
   (range > 0.4 mag and skewness > 2), brighteners (range > 0.5, skewness < -2.5) or smooth trends (range > 0.4,
   Abbe value < 0.2), plus a 1-in-4,096 control sample.
2. **Short lists.** From these we took stars brighter than G = 18 that are not in the eclipsing-binary or long-period-
   variable tables: 585 dimmers (quiet baseline, large positive skew), 1,088 faders and 255 risers; 1,928 in total.
3. **Light curves.** We pulled the DR4 epoch photometry (G, BP, RP) for all 1,928 and dropped epochs with fewer than
   5 CCD observations. For each star we found dimming events (points more than max(0.1 mag, 5 robust sigma) below
   the median, grouped when gaps are under 20 days), their depth and length, the colour slope during dimming, and
   whether RP dims at the same epochs.
4. **Outside data.** For the strongest candidates we fetched ZTF light curves (IRSA), Pan-STARRS DR2 detections
   (MAST), `gaia_source` rows, AllWISE and 2MASS photometry, the DR4 `science_alerts`, SIMBAD (Harvard mirror,
   because the CDS server was down on 3 December), VSX (VizieR CfA mirror) and the ALeRCE ZTF broker records.
5. **Figures.** Each figure overlays Pan-STARRS (open squares), Gaia DR4 G (black) and ZTF g and r (small dots).
   Dashed lines in the first figure mark the 1,770-day period; in the third they mark the tentative 2,510-day period
   discussed in section 6.

## 3. Baselines and artifact checks

- **Dumbest baseline: is it already known?** Of 109 large faders and risers we checked by hand, 95 (87 percent)
  were already catalogued: novae, R Coronae Borealis stars, supernovae, EXors, VY Scl cataclysmic variables and
  active galaxies. The unknowns concentrate in long, moderately deep occultations like the three above.
- **RP corroboration.** A real dimming of a star should show in both G and RP. 306 of the 585 dimmers (52 percent)
  dim in G while RP stays flat, so they are instrumental. With the bundled feature tables, a cut of
  `rp_ratio < 0.3` flags 278 of the 512 dimmers that have at least 15 good epochs (54 percent), close to the
  number above. Requiring at least 5 CCD observations per epoch removes many of these artefacts. In all three stars
  above, RP dims by 89 to 90 percent as much as G at the same epochs.
- **Shared bad epochs.** If one spacecraft event dimmed many unrelated stars at once, dimmed points would bunch in
  time. The worst 10-day bin has 13.6 percent of observed candidates dimmed, against a median of 4.6 percent, and it
  falls at the start of the mission. None of the three events falls in such a bin.
- **A convincing fake.** Gaia DR4 4058029141630735232 shows a clean 3-mag "vanishing" step. It is blended
  (`ipd_frac_multi_peak` = 15) with a high-proper-motion star 2.9 arcsec away; the moving neighbour is the likely cause
  of the step.
- **Independent telescopes.** All three dimmings are seen outside Gaia: the A star in Pan-STARRS and ZTF, the M0
  dwarf in ZTF, the M3 dwarf in ZTF with 1,835 r-band points.

## 4. What did not survive

- **FU Orionis candidate.** Gaia DR4 4158857793840748032 (370 pc, in the Aquila Rift) rose by 3 mag in 2016, which
  looked like an FU Orionis outburst of a young star. Pan-STARRS shows it already bright (r = 16.1) in 2009 to 2014.
  The "outburst" is the end of a 1.5-year dimming. No clean new FU Orionis or failed-supernova candidate survived.
- **Half of the dimmers.** See the RP test above.

## 5. Prior work and what is new

We searched on 3 December 2026 by position and by name: the web, arXiv, the Gaia science alerts by position, the
ZTF alert names, VSX, and SIMBAD. SIMBAD's main server (CDS) was down all day, so the SIMBAD check used the Harvard
mirror and VSX the VizieR mirror at CfA. Nothing was found for any of the three stars beyond catalogue entries. The
two ZTF alert objects exist but have no classification or publication. The DR4 variability pipeline puts the A star
in `vari_rotation_modulation`, which does not fit a year-long 0.9-mag dimming, and the M0 dwarf in `vari_yso`.

A ZTF study of dipping main-sequence stars (arXiv:2508.03964) lists 81 objects, but the list is not public and the
sample is FGK stars only, so it cannot contain the A star or the M dwarfs. Similar long occultations have been seen
before (EE Cep, V718 Per, KH 15D, Gaia17bpp); what is new here is these three stars, their timing and the predicted
next dimming of the A star.

## 6. What could make it wrong

- **The A star.** The three dips may be unrelated: their depths differ (0.9 against 0.5 mag), and only two ingresses
  were seen. The star may be an ordinary Herbig Ae star or UX Ori variable with irregular dimmings that happen to be
  spaced 4.85 years apart. The distance has a 15 percent parallax error.
- **The M0 dwarf.** Without a spectrum we do not know that it is young. The ingress and egress dates are only
  bracketed (late 2016 to spring 2018, and late 2020 to late 2022).
- **The M3 dwarf.** One event cannot give a period. A possible earlier dip in Pan-STARRS (late 2012) rests on three
  detections with an unusual quality flag. If it is real, the period is about 2,510 days and the next dip was due
  around August 2026.

## 7. Tests that would confirm or kill these results

- **A star, prediction.** If the dimmings are periodic, the next ingress will start at MJD 61850 ± 30 (about
  20 March 2028). The star is at its closest to the Sun in the sky (about 50 deg) in April, so coverage then may be thin;
  the decisive check is mid-2028: a dimming should be
  in progress by then (in 2018 the star reached 0.9 mag below normal about 140 days after ingress). If it stays at its
  normal brightness (G = 16.5, ZTF r about 16.5) from mid-2028 to the end of 2028, the 1,770-day period is wrong. A spectrum now would show whether it is a Herbig Ae
  star (emission lines) or a main-sequence A star with a dusty companion.
- **M0 dwarf.** If dust from a young star's disk caused the fade, a spectrum will show lithium absorption at 6708 Å
  and H-alpha emission. No lithium and no H-alpha emission would kill the young-disk picture. ATLAS and ASAS-SN data
  should pin the ingress between November 2016 and April 2018 and the egress between October 2020 and October 2022.
- **M3 dwarf.** Survey photometry from mid-2026 (ZTF, ATLAS) tests the 2,510-day period now: a repeat of the deep dip
  near August 2026 would confirm it; a flat light curve through that window would rule it out.

## 8. What it opens

- A clock for the A star: if the 2028 dimming arrives on time, the 4.85-year period gives the orbit of the body
  carrying the dust, and the shape of each dip maps the dust.
- The scattered-light phase of the M0 dwarf gives a direct look at dust grains in a disk around a low-mass star.
- The scan, filters and kill tests here can be rerun on the whole DR4 epoch photometry at all magnitudes (here we stopped at G = 18) to build a
  sample of long occultations with a known false-positive rate.

## Files

`files/README.md` explains how to rerun everything. Code is in `files/code/`, light curves and catalogue checks in
`files/data/`, and the three figures in `files/plots/`. The large `vari_summary` scan output (190 MB) is not
included; the script that makes it is.

## Disclosure

This work was done by AI research agents (Claude Code) on 3 December 2026 from the public Gaia DR4 release, with
public ZTF, Pan-STARRS, AllWISE, SIMBAD-mirror and VSX data. It has not been peer reviewed.

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Data from other providers that are copied into files/ (for example ZTF, Pan-STARRS, ALeRCE, Swift, VizieR catalogues or the NASA Exoplanet Archive, where present) remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables.
