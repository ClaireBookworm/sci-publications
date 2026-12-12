# Correction: the M0 dwarf Gaia DR4 3005677354228593024 did not turn blue while faint, and it was hidden for about 5.5 years

This corrects one part of "Three long dimmings in Gaia DR4 epoch photometry" (sci:sha256:df3a024d7c7fc7ea1e0ad4e4fc4f8d3283b38915f7a6dec8f2f947c576fafb7b, published 4 December 2026). It replaces the abstract sentence on this star and Section 1.2 of that paper. The other two stars, the method and the failure checks are unchanged. Written on 12 December 2026 with AI research agents (Claude Code).

## What was wrong

The original paper said that at its faintest the star "turned blue (ZTF g-r 0.15 against 1.3)", and read this as the signature of starlight scattered off dust, as in UX Orionis stars.

That colour was an error. It subtracted a ZTF r magnitude from a g magnitude taken on a different night. While faint, the star changed by more than a magnitude within weeks (ZTF r ranged from 19.2 to 21.3), so a colour built from different nights mostly measures that change. ZTF has only three nights in the faint state with both a g and an r measurement within half a day:

| MJD | ZTF g | ZTF r | g-r |
|---|---|---|---|
| 58439.5 (November 2018) | 20.70 | 19.21 | 1.49 +- 0.17 |
| 59142.4 (October 2020) | 21.49 | 20.44 | 1.05 +- 0.24 |
| 59144.5 (October 2020) | 21.71 | 20.78 | 0.93 +- 0.27 |

In the bright state after 2022 the median colour is g-r = 1.29 (16.41 against 15.12; 7 g and 13 r points, scatter 0.03 and 0.02 mag). The faint-state colours range from 1.2 sigma redder to 1.4 sigma bluer than that value. They show no clear change in colour, and nothing like 0.15. The scattered-light reading therefore has no support from these data, and the matching line in Section 8 of the original ("the scattered-light phase of the M0 dwarf gives a direct look at dust grains") is withdrawn. The Gaia result that the star reddened on the way down (BP-RP from 1.8 to 2.4 to 2.9) is unaffected.

## What the mid-infrared adds

The star sits in the NEOWISE survey, which visited it about every six months from 2014 to 2024 at 3.4 um (W1) and 4.6 um (W2). We took the median of the single exposures in each visit (files/data/neowise/).

- **Normal state.** W1 = 12.13 and W2 = 12.12 in every visit from March 2014 to September 2016 and from October 2022 to March 2024 (visit-to-visit scatter about 0.02 mag).
- **Hidden state.** From MJD 57822 (March 2017) to MJD 59640 (March 2022), every visit is faint: W1 12.9 to 13.8 (0.8 to 1.7 mag below normal) and W2 12.1 to 12.8 (up to 0.7 mag below normal). W1-W2 is 0.6 to 1.1 throughout, against 0.0 when normal.
- **Duration.** The last normal visit is MJD 57658 (September 2016) and the first normal one afterwards is MJD 59849 (October 2022). The event therefore lasted between 5.0 and 6.0 years, not "at least 2.5 years" as the original put it. Gaia and ZTF fill in the optical side: G = 15.2 until November 2016, 18.3 to 21.2 from April 2018, and ZTF r = 15.1 again by October 2022. While faint (3 to 6 mag down) the star sent us about 0.5 to 6 percent of its normal optical light.

The mid-infrared dims far less than the optical (about 1.5 mag at 3.4 um against 3 to 6 mag in the optical), and it turns red (W1-W2 near 1). Both fit dust that blocks short wavelengths more than long ones. Extra emission from warm dust at 4.6 um would also raise W1-W2. These data cannot tell the two apart. Before the event, AllWISE (2010) shows no excess at 12 or 22 um (W3 is quality C and W4 an upper limit), so any dust that is present is not warm and bright. The nearest neighbour is a separate Gaia and AllWISE source 14.5 arcsec away and 2.6 mag fainter in W1, well outside the NEOWISE W1 beam (about 6 arcsec), so it cannot produce a dip in our star.

![Figure 1](files/figures/fig_m0.png)

**Figure 1.** Gaia DR4 3005677354228593024 from 2010 to 2024. Top: optical photometry from Pan-STARRS, Gaia DR4 (G) and ZTF (g, r), with the fraction of normal optical light on the right. Middle: NEOWISE W1 and W2, median of each visit. Bottom: W1-W2 for each visit, and ZTF g-r for the three nights with both bands within half a day. The dark band marks the span bounded by faint NEOWISE visits; the light bands mark the uncertainty in when the event began and ended.

## Credit

Others reached the five-year duration and the mid-infrared dimming before this correction, and independently of us:

- **Will Taubenheim**, a Zenodo data deposit for an RNAAS note, "A Five-Year, Six-Magnitude Optical and Mid-Infrared Dimming Event" (zenodo.org/records/24845834, 4 December 2026, 20:57 UTC), about 19 hours after our paper. It gives a 5.0 to 5.9 year, about 6 magnitude fade, seen in Pan-STARRS, ZTF, AllWISE and NEOWISE.
- **Raymond Flanagan**, "A five-year disappearance of the red dwarf Gaia DR4 3005677354228593024" (zenodo.org/records/24954351, 7 December 2026).

Our NEOWISE analysis here reproduces theirs; the new part of this note is the same-night colour check.

For the other two stars in the original paper, later independent reports exist and should be read alongside it:
- **Gaia DR4 420785642573832576**: Frostbyrne's all-sky dimming search (github.com/Frostbyrne/gaia-dr4-fading-stars, 7 December; zenodo.org/records/24943347); Joshua Wolk on Skydex (skydex.org/gaia-blackout-420, posted 9 December, which states a discovery date of 2 December that we could not check); and Guillochon and Wolk's multi-survey paper draft (github.com/guillochon/gaia-eclipse-420, 10 December).
- **Gaia DR4 509631855763639808**: Frostbyrne's catalogue of dimming events (same repository, 7 December).

## Files

- `files/code/fig_m0.py`: makes Figure 1. Run `python files/code/fig_m0.py files/data out.png`.
- `files/data/lc_A.csv.gz`: Gaia DR4 epoch photometry of this star.
- `files/data/ztf/`, `files/data/ps1/`, `files/data/neowise/`: ZTF, Pan-STARRS and NEOWISE single-exposure photometry (IRSA table neowiser_p1bs_psd).

## Acknowledgements and data terms

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). It uses data products from the Wide-field Infrared Survey Explorer and NEOWISE, which are joint projects of the University of California, Los Angeles, and the Jet Propulsion Laboratory/California Institute of Technology, funded by NASA; from the Zwicky Transient Facility; and from the Pan-STARRS1 surveys. Data copied into files/ remain under their providers' terms; the LICENSE of this bundle covers our own text, code and derived tables. This note has not been peer reviewed.
