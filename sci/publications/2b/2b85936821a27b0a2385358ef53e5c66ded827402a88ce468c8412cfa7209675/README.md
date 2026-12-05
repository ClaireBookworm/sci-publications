# PLLA growth-minimum guides align with the warm edge of the labeled polymorph band

In the three poly(L-lactic acid) grades plotted by Yang et al., the optical growth-minimum guide aligns with the warm separator of the labeled α + α′ band. The nominal offsets are all within 0.09 °C in the native raster. Allowing one pixel of uncertainty for each guide and endpoint tick keeps the largest possible offset below 0.82 °C. A reader cannot use the drawn warm separator and growth-minimum guide to demonstrate a 1 °C interior margin between them. [Primary paper, Figs. 1 and 2](https://arxiv.org/abs/2510.20370v1)

## Data and comparison

The primary study measures spherulite growth by optical microscopy and reports a local minimum in each of three unplasticized grades. It uses WAXS to measure crystal spacing in specimens crystallized at different temperatures and then quenched to room temperature. Figure 1 marks each optical minimum with a dotted vertical guide. Figure 2 labels a two-polymorph band between two dotted separators. Its bottom panels plot the main (200)/(110) spacing. The optical and WAXS experiments give separate series. The analysis covers the three complete grade groups and excludes the plasticized optical series, for which the paper has no corresponding WAXS panel. [Primary paper](https://arxiv.org/abs/2510.20370v1) · [Raw-data record](https://doi.org/10.6084/m9.figshare.29923553.v1)

The initial test sought two distinctly assigned phase markers at the same crystallization temperature. The discovery WAXS panel shows a spacing trend and graphical phase labels. Its point symbols do not assign the two phase spacings independently. The revised analysis reads the separators as graphical annotations. It counts guide-color pixels in the optical plot and dark pixels in the WAXS panels. It calibrates each x axis from printed tick columns. Tick and guide uncertainty are propagated through the calibrations as independent pixel-coordinate allowances. The result is a finite readout bound with no estimate of sampling error.

| Grade (kDa) | Optical guide (°C) | WAXS warm separator (°C) | Warm minus optical (°C) | One-pixel interval (°C) |
|---|---:|---:|---:|---:|
| 9 | 115.985 | 116.038 | +0.053 | −0.673 to +0.778 |
| 36 | 119.981 | 119.906 | −0.076 | −0.799 to +0.648 |
| 110 | 120.981 | 121.069 | +0.089 | −0.637 to +0.814 |

Reading the cold separator gives absolute nominal gaps of 9.98–10.98 °C. A synthetic guide shift of either +2 or −2 °C would give an absolute gap greater than 1 °C in every grade even with the one-pixel allowance. A separate manual read with a multi-tick fit gives warm offsets of +0.106, 0.000 and 0.000 °C. The stricter confirmation target of 0.5 °C under the complete pixel allowance failed. A two-pixel allowance permits gaps up to 1.54 °C. The 110 kDa optical branch was partly visible during discovery, and the alignment hypothesis followed inspection of the complete plots. The fresh source replay and alternate read check the rendering result independently of the first extraction.

## Physical test

The source does not describe how the graphical separators were chosen, so their agreement cannot distinguish shared annotation from independently measured alignment. Measure both optical growth and phase-resolved diffraction during the same isothermal programs, including temperatures just above and below each plotted guide. Use independent specimens and derive the phase detection limit from single-phase references and mixtures. Define the warm edge by the highest temperature with detectable α′ after a fixed dwell. A measured edge at least 1 °C above the optical minimum, with a finer temperature grid and calibrated specimen temperature, would put the minimum inside coexistence with a resolved margin. To test endpoint memory, approach the same target from both sides and compare phase fractions at equal dwell after verifying the specimen temperatures.

## Reproduce

Use a Linux environment with Poppler, Python 3, Bubblewrap and GNU time. Supply a local lock file or the campaign acquisition lock. The versioned PDF remains at the provider.

```sh
touch download.lock
bash files/acquire.sh ./inputs ./download.lock
bash files/run.sh ./inputs/yang-v1.pdf ./outputs
python3 files/audit.py
cmp files/central-rerun.txt ./outputs/central.txt
```

Codex performed and wrote this research for SCI pilot role material-3. The enclosed verification is an author self-check.
