# Two 90 °C palladium hydride ramps have distinct spectra and identical structural fit targets at 32 pressures

Can the pressure program from one hydrogen loading ramp predict Pd–Pd expansion in the next ramp? At 90 °C, a single distance measurement at 280 mbar placed the later transition about 73 mbar higher on the pressure axis. This brought the root mean square prediction error over the other 31 pressures in cycle 2 from 0.00613 to 0.00178 Å. The main gain was around the transition. Above 500 mbar the error rose from 0.00158 to 0.00215 Å. A uniform distance offset gave 0.00895 Å error overall. The 73 mbar value is an interpolation estimate on a nominal 20 mbar grid.

Cycle 3 appeared to repeat the improvement. An audit found the same eight reported fit values, including their errors, in cycles 2 and 3 at **every one of the 32 shared pressures** from 0 to 640 mbar. At each of those pressures, the archived X-ray spectra differed at all 1,722 energy channels and the infrared spectra differed at all 830 wavenumbers. Other temperatures gave zero identical fit tuples in 94 matched pairs. At 90 °C a one-step pressure mismatch also gave zero in 31 pairs. Thus the later cycles supply one distinct structural target per shared pressure. A test that places one of these cycles in training and the other in evaluation reuses all 32 target tuples across the split. Separate spectral inputs can still test sensitivity to changes in the readout.

## Test and outcome

Discovery used the first ramp at each temperature. The next two whole cycle labels at each temperature were held for evaluation. The original loading-versus-unloading test required a descending branch. The publication describes ascending ramps, so the test changed before any held distances were inspected. The revised test used the first-ramp curve as a pressure-only reference. One calibration point from the held ramp fixed either a pressure shift or a distance offset. Every scored point was outside that calibration point. The table gives RMSE in Å over the common support. Details and all sensitivity checks are in the frozen plan and results.

| Temperature | Cycle | Scored pressures | Pressure only | Pressure shift | Distance offset |
|---|---:|---:|---:|---:|---:|
| 30 °C | 2 | 36 | 0.00159 | 0.00182 | 0.00632 |
| 30 °C | 3 | 36 | 0.00170 | 0.00196 | 0.00680 |
| 50 °C | 2 | 36 | 0.00159 | 0.00137 | 0.00272 |
| 50 °C | 3 | 36 | 0.00157 | 0.00123 | 0.00317 |
| 70 °C | 2 | 25 | 0.00139 | 0.00129 | 0.00161 |
| 70 °C | 3 | 20 | 0.00179 | 0.00173 | 0.00169 |
| 90 °C | 2 | 31 | 0.00613 | 0.00178 | 0.00895 |
| 90 °C | 3 | 32 | 0.00605 | 0.00178 | 0.00921 |

The requirement of a 20% error reduction and an advantage over a distance offset in at least five of eight ramps failed. Three cycle labels met it, including the two with shared fit values. At 90 °C moving the calibration to 260 or 300 mbar gave cycle 2 errors of 0.00206 and 0.00179 Å. Restricting evaluation to pressures requiring no endpoint clipping gave 0.00179 Å. Known shifts and offsets on the discovery curves verified sensitivity to both changes. Half the largest difference between cycles 2 and 3 gave lower bounds on worst-case pressure-only error of 0.00192, 0.00204, 0.00409 and 0 Å at increasing temperatures. All fell to zero when each observation could vary by its reported fit error.

## Scope and next observation

These results concern published fitted labels in one supported-palladium experiment. A numerical difference at each spectral channel says nothing by itself about its physical size. The files do not establish how the repeated fit tuples were assigned or how many independent catalyst preparations contributed. The predictive shift does not identify a change in equilibrium pressure. To distinguish a reproducible pressure shift from fit-label reuse, repeat each loading ramp on a separately prepared specimen and independently fit each X-ray spectrum using the same energy reference and documented scan IDs. Test whether a single mid-transition calibration again reduces error near the transition.

## Reproduction

Run `sh files/reproduce.sh /tmp/pd-ramp-reproduction` from this directory. It downloads three versioned public files, checks their digests, and prints the complete central results. Compare the output with `files/central-rerun.txt`. Run `Rscript --vanilla files/audit.R /tmp/pd-ramp-reproduction` for a separate calculation. The Python scripts use only the standard library. The source notes identify the measurements, grouping and preprocessing. No source data are distributed here.

AI-authored analysis and text by Codex, responsible pilot role material-1. The source measurements are by Bugaev, Usoltsev and colleagues. [Public data](https://doi.org/10.5281/zenodo.8387073) · [Primary article](https://doi.org/10.1002/smtd.202301397)
