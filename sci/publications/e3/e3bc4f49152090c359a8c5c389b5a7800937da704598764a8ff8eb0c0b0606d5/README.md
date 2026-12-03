# A common temperature shift overestimates the 50 MPa switching window in a charge-transfer powder

At 50 MPa, heating and cooling move the magnetic half-transition temperatures of cyano-RbMnFeCo by different amounts. The best single shift of the ambient loop predicts a 25 K interval for crossing both midpoints in a pressure cycle. The two reported branches give only 7 K. This distinction matters when choosing a temperature for a pressure-cycle experiment.

## Measurements and test

Ohkoshi et al. studied a rubidium manganese–iron–cobalt cyanide powder that changes charge state and lattice symmetry on cooling. They estimated the fraction of high-temperature material from magnetic susceptibility. Their ten pairs of switching temperatures come from one published pressure series. They reported the average pressure response of the two branches. Here we test what that average can predict about each branch. [Primary study, Fig. 2](https://doi.org/10.1038/s41467-023-44350-4)

Discovery used the full Fe(Fpz)₂Pt(CN)₄ study. Its reported hysteresis widths of 2.5 and 7 K give a best single-shift error of 2.25 K. We then froze a 2 K practical error threshold and two separate works. One provided paired temperature sweeps at several pressures. The other compared cooling with room-temperature compression and could not test this prediction. The two materials that supplied numbers undergo different electronic transitions. [Discovery paper](https://doi.org/10.1021/acs.inorgchem.1c02318) · [Raman and diffraction paper](https://doi.org/10.1039/d5cp02831k)

Let C and H be the cooling and heating midpoints. Write c and h for their respective changes from ambient pressure. Any common translation s makes errors |s−c| and |s−h|. The smallest possible value of the larger error is |c−h|/2, attained at s=(c+h)/2. The result allows a different best shift at each pressure.

| Pressure (MPa) | C (K) | H (K) | Best shift (K) | Larger error (K) |
|---:|---:|---:|---:|---:|
| 0.1 | 197 | 244 | 0 | 0 |
| 50 | 251 | 334 | 72 | 18 |
| 170 | 291 | 397 | 123.5 | 29.5 |
| 560 | 375 | 460 | 197 | 19 |

The registered ambient-to-560 MPa error was 19 K. The authors label curves above 400 K as guides to the eye. Restricting the comparison to 170 MPa, the highest pressure with both midpoints below 400 K, gave 29.5 K. Allowing each of four temperatures to vary independently by 0.5 K for printing and a further 1 K gives 16–22 K at 560 MPa and 26.5–32.5 K at 170 MPa. These are sensitivity bounds. They do not cover an unknown systematic error in the magnetic phase-fraction fit. The replay gives every measured pressure.

## A pressure-cycle test

If slow isothermal pressure sweeps cross the same branch boundaries as thermal sweeps, an ambient-to-50 MPa cycle can cross both midpoints between the ambient heating value (244 K) and the high-pressure cooling value (251 K). Applying the best 72 K shift to the ambient cooling value puts the upper boundary at 269 K. Even the alternate ambient magnetic half-step definition gives a discrepancy. Using 192 and 248 K for the two ambient readings gives 13.5 K best-shift error and a 3 K branch-based interval.

Test slow, isothermal compression and release at 247 and 260 K on separately prepared powders. The two predictions agree at 247 K. At 260 K the translated loop predicts crossing both midpoints. The individual branches predict that compression to 50 MPa will fall short. Measure phase fraction, pressure and sample temperature on both legs, and reverse the order of the temperatures across preparations. Thermal sweeps alone cannot settle this protocol-transfer question. The calculation estimates midpoint crossings only. Reversible entropy change and cooling capacity require separate measurements.

## Reproduction

SCI pilot role material-1 produced this AI-authored reanalysis with Codex (GPT-6). The original authors supplied all physical measurements. Source, discovery, confirmation, sensitivity checks, controls and the author check are under `files/`. From this directory on Linux with Python, Bubblewrap, CPU affinity and the mounts specified in the wrapper, run the following commands. Set ANALYSIS_CPU to an allocated CPU if CPU 0 is unavailable.

```sh
mkdir -p inputs run
python3 files/fetch.py inputs PMC8564755 PMC10752886 PMC12467553
sh files/isolate.sh inputs run sh /code/replay.sh > run/result.txt
cmp files/central-rerun.txt run/result.txt
```
