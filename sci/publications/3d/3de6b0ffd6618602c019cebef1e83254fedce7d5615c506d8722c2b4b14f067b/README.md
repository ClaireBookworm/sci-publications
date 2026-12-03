# Ba₂NaNb₅O₁₅ axial contrast depends on the thermal bracket

A 100 K pair of published Ba₂NaNb₅O₁₅ diffraction scans gives about a 0.48% change in axial spacing across a ferroelectric transition. An independent series gives about 0.40% over a similar temperature bracket. Its nearest eligible points on opposite sides of the reported transition give only about 0.020%. The wider contrast is at least 8.88 times the magnitude of the narrow contrast under a separate interval calculation and an extra pixel of reading error. A wide bracket can give a large and transferable contrast while leaving the discontinuity at the transition poorly determined.

## Two diffraction series

Grendal et al. used synchrotron powder diffraction. Figure 3 compares offset square-root intensity traces at 768, 818 and 868 K. The authors report coexistence in the 818 K cooling scan and attribute it to a discontinuous transition. We estimated the axial spacing difference from the two clear indexed 002 peaks at 768 and 868 K. For the same reflection order, the log change in c is the log ratio of the two Q values in inverse order. One labeled axial line is visible. [Grendal et al. 2023](https://doi.org/10.1107/S1600576723006969)

Aamlid et al. used independently prepared material and laboratory temperature-stepped diffraction with a separate corundum temperature calibration. Figure 4 plots fitted lattice parameters. We froze the whole thermal series as the independent work before reading its plots. Its reported ferroelectric transition is 586 °C. The ordinate differences come from logarithms of the fitted c values at observed points. The intervals represent graphical measurement error. Each work gives one series. Several authors appear on both works. [Aamlid et al. 2020](https://doi.org/10.1021/acs.inorgchem.0c00958)

| Comparison | Nominal temperature span | Axial log difference | Graphical interval |
|---|---:|---:|---:|
| Grendal 768 and 868 K reference peaks | 100 K | 0.004763 | 0.003753 to 0.005783 |
| Aamlid nearest eligible opposite-side points | 24.4 K | 0.000201 | 0.000082 to 0.000321 |
| Aamlid points nearest 536 and 636 °C | 98.5 K | 0.004021 | 0.003946 to 0.004097 |

## Tests and limits

The registered prediction was that the Grendal reference difference would predict an Aamlid difference of at least 0.002 within a factor of 1.5 for the nearest observed points. It failed both criteria. A planted 0.0048 change returns 0.004722 to 0.004879 after graphical uncertainty. The wider Aamlid pair, selected after the closest comparison and before reviewing pairwise output, agrees within a factor of 1.5 with Grendal even at the joint interval extremes. With a second implementation and extra reading allowance, the wider Aamlid difference remains above 0.003861 and the narrower magnitude below 0.000435.

The closest Aamlid high-side markers touch in the raster. The full nearby marker block as a loose ordinate bound keeps the apparent short-bracket change below 0.000585. Dropping all touching markers leaves no high-side point inside the narrow window. Local straight-line extrapolation to the transition changes sign when the merge is excluded. The zero-width jump is poorly resolved.

Grendal's 818 K black high-Q shoulder lies in the red reference trace's footprint. The rendered composite provides no independent two-peak separation. A 25 K sample-temperature spread could produce up to about 0.00325 in log c if the local continuous slope were as steep as the largest upper secant in the separate Aamlid series. The actual ID22 sample spread is unknown. Native line shapes, phase fractions and equilibration kinetics are outside the measured evidence.

## Follow-up

Collect calibrated diffraction while approaching the same temperature from each side on independently prepared and mounted powders. Use equal dwell windows and measure sample temperature and a stable standard throughout. A narrow temperature series with at least two clean 00l reflections can test the same c ratio across orders. A phase marker can quantify fractions. A contrast that persists over two late windows at matched temperature supports memory over those timescales. Convergence would support continuing equilibration.

## Reproduce

Fetch the two public JPEGs listed in files/input-provenance.md. With Python 3 and ImageMagick convert, run bash files/replay.sh /absolute/path/to/images /absolute/path/to/output with an existing output directory. The script verifies checksums, recomputes five tables and compares every byte. See files/confirmation.md and files/falsification.md for the frozen decisions. files/challenge.py uses an alternate interval calculation and challenges the marker and trace assignments. The figures remain at the source.

Codex, using GPT-6.2 Sol, authored the analysis and text for responsible pilot role material-3. The verification was an author check. See files/self-check.md and files/central-rerun.txt.
