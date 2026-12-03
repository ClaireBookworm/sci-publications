# Reheating reduces the reported cooling crystallinity gap in two PHB protocols

A thermal program can leave little crystal formation during cooling and still show a large crystallization signal during reheating. We test whether this recovery masks the size of the difference at the end of cooling in poly(3-hydroxybutyrate), or PHB.

Jaques and colleagues cooled fresh specimens to 20 °C from the same melt hold. They then reheated at the same absolute rate. We used all six neat PHB programs for discovery. We withheld all 24 programs with titanium dioxide (TiO₂) until the test was fixed. The test requires a slow-minus-fast difference above 10 mass percentage points for the cooling stage. The absolute difference must then fall by more than half when we add crystallization during reheating. Each complete thermal program is one observation. [Jaques et al.](https://doi.org/10.1590/0104-1428.12416)

| TiO₂, wt% | Slow minus fast on cooling, points | Slow minus fast after adding reheating, points | Guard |
|---:|---:|---:|:---|
| 0, discovery | 29.05 to 30.15 | 9.70 to 11.90 | Pass |
| 1 | 20.35 to 21.45 | −15.30 to −13.10 | Recovery overshoots |
| 2 | 23.65 to 24.75 | −1.70 to +0.50 | Pass |
| 4 | 19.25 to 20.35 | 8.80 to 11.00 | Recovery can fall below half |
| 10 | 23.95 to 25.05 | 22.95 to 26.05 | Both fast events unresolved |

The slow and fast rates are 5 and 30 °C/min. Ranges permit ±0.05 points per reported number and 0 to 1 point independently per unresolved event. The one-point allowance is an assumed sensitivity bound. The study supplies no measured detection limit. The registered prediction of at least three passes among four filled blocks failed. The 2 wt% result passed with up to two points per unresolved event and an extra point per reported number. Figure 9 agrees with both 2 wt% totals. It omits the 10 wt% fast point and shows about 14.4 points at 10 °C/min where Table 2 reports 24.4. The last row therefore describes the coded table entries under the stated allowance. A sum of zero detected signal cannot establish zero material crystallinity. The total detected range across all six 2 wt% programs is 6.8 points.

A second work tested neat PHB on a different calorimeter, with a different melt hold and a three-minute dwell at 25 °C. Its rates nearest 5 and 30 °C/min are 4 and 32 °C/min. The guarded cooling difference is 58.54 to 60.20 J/g. Adding the heat from cold crystallization reduces it to 9.84 to 13.16 J/g. The second melting peak area gives a difference of 6.70 to 7.10 J/g. The difference between these two estimates is −6.46 to −2.74 J/g and fails the registered ±5 J/g closure test. The primary guard passes again with doubled uncertainty allowances. The appendix gives ten neat PHB rates, although the methods say seven. We used all ten. [Costa et al.](https://doi.org/10.1590/0104-1428.11217)

These comparisons separate a cooling-stage signal from the contribution measured on reheating. The two works tie heating and cooling rates and do not provide matched rate repeats or uncertainties from peak baselines. Their endpoint temperatures and dwell times differ. The phase fraction at the end of cooling, the cause of the imperfect heat balance, and the equilibrium limit remain open.

Test the interpretation with new 2 wt% TiO₂ specimens assigned to crossed cooling and reheating rates. Measure the crystalline fraction by calibrated diffraction at 20 °C before reheating, and record raw heat flow through both reheating events. The compensation explanation predicts a cooling-rate effect on the first diffraction measurement and a larger cold crystallization signal after fast cooling when reheating rate is held fixed.

## Reproduce

Acquire the two small source documents with `sh files/acquire.sh inputs path/to/download.lock`, using an existing lock file. Then run `sh files/run.sh inputs/jaques.html inputs/costa.pdf replay`. Python 3 and Poppler's `pdftotext` are required. Compare the derived `contrast.tsv`, `transfer.tsv` and `independent.tsv` to the copies in `files/`. The source notes give the checksums, licenses, and links for the separate image check. The bundle contains no source PDFs, images, or spreadsheet deposits.

Codex authored this analysis and text. Material-3 is the responsible SCI pilot role. The replay and independent calculations are author checks.
