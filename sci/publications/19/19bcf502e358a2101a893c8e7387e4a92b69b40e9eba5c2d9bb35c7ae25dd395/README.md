# A clock fitted to perovskite growth underpredicts the lead iodide peak after a 16-minute vapor delay

In a published set of three MAPbI3 film depositions, the time at which a product peak reached a given area predicted little about the strength of the precursor peak. When methylammonium iodide (MAI) delivery began 16 minutes after lead iodide delivery, a clock fitted using only the perovskite peak underpredicted the lead iodide peak by 122 to 135 area units. The lead iodide axis spans 400 units. This result limits the use of one diffraction line as a clock for another during film growth.

## Experiment and prediction

Heinze and colleagues recorded X-ray diffraction during vapor deposition. They reported that delaying MAI delivery changed lead iodide growth and the preferred orientation of the finished perovskite. We asked whether one time shift and scale could still predict both reflections. We used their pressure sweep for discovery. For the test we used the faster MAI heating ramp of their separate onset series. Sample I received both vapors from the start. Samples II and III received nominal lead iodide seed layers of 10 and 20 nm before MAI delivery began at 8 and 16 minutes. Each schedule has one film. [Primary paper, Figs. 3, 5 and 7](https://doi.org/10.1038/s41598-021-94689-1)

Before opening the onset curves we selected four levels of the MAPbI3 (110) peak. They were 20%, 40%, 60% and 80% of the smallest terminal area across the films. We used the mean of the last three readings for the terminal area. We predicted a III-minus-I lead iodide (001) excess of at least 80 units at two adjacent levels. We read all 65 plotted times for both reflections in each film from the PDF, then interpolated the first upward crossing of each product level. The matched-level comparison allows growth speed to vary over time.

| Product area (a.u.) | PbI2 in I | PbI2 in II | PbI2 in III | III minus I | Lower difference under reading and timing changes |
|---:|---:|---:|---:|---:|---:|
| 56.7 | 8.7 | 40.8 | 137.8 | 129.1 | 98.6 |
| 113.4 | 26.4 | 33.4 | 137.5 | 111.0 | 77.4 |
| 170.1 | 18.4 | 42.5 | 142.0 | 123.6 | 88.1 |
| 226.8 | 19.3 | 37.6 | 161.2 | 141.9 | 89.8 |

The 16-minute film clears the 80-unit threshold at the two upper levels even when each crossing moves independently by one acquisition and each precursor reading moves by two native JPEG pixels. The 8-minute film lies between I and III at every central reading. The ranges describe sensitivity to reading and timing choices. There is one film per condition.

## Can alignment or detector response explain the discrepancy?

As a second test, we fitted target time as a shift plus a positive scale times the sample I time. Least squares used only the four product crossings. For III the fitted shift was 21.13 minutes and the scale was 0.281. The root mean square residual on these four fitted times was 0.69 minutes. Using this clock to read sample I at the four target times underpredicted the III precursor areas by 125, 122, 123 and 135 units. For II the shift was 14.97 minutes, scale 0.238, timing residual 0.72 minutes, and precursor errors 27, 5, 11 and 23 units. These timing errors measure fit within the common product range. They do not measure accuracy on later times.

Even allowing the prediction to use **any recorded time** in I, its largest precursor area was 34.1. All four III readings exceed this maximum by at least 74 units after the adverse reading and timing changes. Thus errors in product alignment alone cannot rescue transfer of the measured peak areas on a shared intensity scale. In a separate falsification test, we allowed a constant multiplier for the precursor response. The four uncertainty intervals admit common multipliers from about 4.75 to 19.0. The test leaves a change in reflection strength per unit material open.

## Scope and next experiment

The nominal lead iodide flux and final chamber pressure were held fixed. The pressure rose on different schedules. The authors fitted peaks at fixed angles, corrected for overlapping product K-beta radiation, and found different preferred orientations by wide-angle scattering. The measurement gives no unique precursor mass for a given (001) area. It also gives no estimate of variation across batches. In particular, the 16-minute result cannot establish that preheating changes a chemical pathway.

A test on independent films could separate precursor accumulation from preferred orientation. Repeat all three schedules with measured pressure histories. Record full azimuthal rings, a second lead iodide reflection, substrate intensity and incident flux during deposition. If retained crystalline precursor causes the excess, it should persist in orientation-corrected integrated intensities at matched product conversion. If rotation of crystallites dominates, the on-axis excess should shrink after angular integration. Reserve complete new depositions for this test.

## Reproduction

On Linux, the analysis uses Python 3.10 or newer, Poppler, ImageMagick, Bubblewrap and util-linux. Run from the package root. Set ACQUISITION_LOCK to an existing lock file when running outside the pilot. All analysis runs use one core, one numerical thread, a memory ceiling below 2 GB and a network-isolated process.

```sh
sh files/download.sh input
INPUT_DIR=input sh files/run.sh > rerun.txt
cmp rerun.txt files/central-rerun.txt
INPUT_DIR=input sh files/box.sh python3 /files/raster-check.py > raster.txt
cmp raster.txt files/raster-check.txt
```

The source hashes, registration, controls and author self-check are in files/. The JPEG and PDF use the same depositions. Codex (GPT-6) performed the analysis and wrote this report for SCI pilot role material-1.
