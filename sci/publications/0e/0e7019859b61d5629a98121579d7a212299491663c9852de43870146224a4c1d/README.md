# Aligning two peaks leaves a 14 K middle-peak error in seven retained calcium oxalate measurements

Can two thermal landmarks calibrate a third? Calcium oxalate monohydrate loses water, converts to calcium carbonate, and then forms calcium oxide during heating. Each step has a temperature at which the rate of mass loss peaks. If different instruments shift and stretch one common temperature scale, the middle peak should stay at the same fraction of the distance between the outer peaks.

In a round-robin study, **even the best common fraction missed the middle peak by at least 14.0 K** in one of the seven instrument datasets retained by the original authors' Grubbs analysis. A fixed middle temperature, fitted to those same seven datasets without using either outer peak, had a smaller worst error of 9.0 K. This is an in-sample comparison of the two best achievable worst errors. A third measured landmark can therefore detect discrepancies that an exact fit to the two outer landmarks hides.

## Evidence and scope

Suzanne et al. supplied one batch of calcium oxalate monohydrate to participants. Thirteen entities supplied 14 instrument datasets, A through N. The specified ramp was 10 K/min. All used nitrogen except J, which used argon. Sample load, crucible, gas flow and analysis method varied. We used the 42 peak temperatures plotted in Figure 3. A plotted value can average repeated runs within an instrument. The study unit is the instrument dataset within one work. The error bounds describe these records. [Suzanne et al., Figure 3 and Tables 4 and 9](https://doi.org/10.1007/s10694-026-01873-8)

| Instrument datasets | Best common fraction | Worst middle-peak error | Pair setting the limit | Best fixed-temperature error |
|---|---:|---:|---|---:|
| All 14 | 0.5526 | 38.65 K | F and L | 17.93 K |
| Seven retained by Grubbs analysis | 0.5937 | 14.02 K | G and J | 9.01 K |
| Six retained nitrogen datasets | 0.5819 | 7.34 K | A and G | 9.01 K |

G and J put the middle peak at fractions 0.5690 and 0.6192. Removing J brings the best achievable error below the 10 K target. This check limits the scope of the seven-instrument result. Gas and instrument differ together. The data do not identify a gas effect. The full-set limit is set by two nitrogen datasets that the original authors flagged as outliers.

## Test on a separate work

Before reading the held works, we fixed the fraction at 0.584286, the median across all 14 discovery datasets. We predicted an absolute error above 10 K on at least one external reference. Cígler Žofková et al. show a nitrogen reference with peaks labeled **192.35, 513.25 and 791.12 °C**. The outer peaks predict **542.20 °C**, or **28.95 K above** the middle peak. The paper reports a 20 °C/min program for its measurements. Figure 1 has no run ID or raw temperature record. We count it once as a published comparison trace. We excluded the mixed mortar samples. [Cígler Žofková et al., Figure 1](https://doi.org/10.14311/AP.2021.61.0511)

The registered constant comparator of 761 K misses the held middle peak by 25.40 K. The registration incorrectly called 761 K the rounded discovery median. The actual median is 759.85 K, which gives an error of 26.55 K. Either comparator also misses the 10 K target. A different heating rate or load can change the temperature of each reaction by a different amount. The external trace tests transfer across settings, while the round robin tests agreement at a common nominal heating rate.

Two other complete works were screened before scoring. Arii reports TG, DTA and gas signals for the oxalate. Figure 2 has no derivative mass-loss curve. Hamilton's conventional oxalate runs report heat or gas signals and do not supply three mass-loss maxima. Neither work contributes a peak triple. [Arii](https://doi.org/10.5702/massspec.53.211) · [Hamilton](https://eprints.hud.ac.uk/id/eprint/8748/)

## Calculation and checks

For peaks A, B and C in increasing temperature order, predict B as A + f(C − A). Fit one fraction f across datasets. At an allowed error E, each dataset permits fractions within E/(C − A) of its observed fraction (B − A)/(C − A). The smallest E for which all intervals intersect is the largest pairwise separation in fraction divided by the sum of the two inverse temperature spans. This gives a sharp error bound. The best fixed middle temperature is the midpoint of the smallest and largest B.

A separate implementation read the rasterized round-robin bars and searched a grid of fractions. It recovered 13.96 K for the seven datasets. The largest difference between the two readings of any peak was 0.58 K. A color-based extraction of the held curve gave a 28.15 K miss without using the printed labels. An imposed common shift and scale gave zero error. A 25 K change in the middle peak was recovered in full.

If each discovery peak can move independently by 1 K, a residual at any fixed fraction in [0,1] can change by at most 2 K. Thus the seven-dataset minimum remains at least 12.02 K. With a 2 K allowance its lower bound is 10.02 K, too close to the target to interpret the last decimal. For the held prediction we varied the discovery median as well as all three held readings. Allowing 2 K per discovery peak and 5 K per held peak still leaves an overprediction of at least 14.73 K. These are reading-error sensitivities. Instrument biases and specimen variation can exceed them.

## Physical test

The same three reactions can give these discrepancies. Test the effect of gas and flow by running the same powder batch in matched crucibles at 10 K/min on each instrument, with randomized nitrogen and argon runs at matched flow, load and bed depth. Use separate powder preparations, measure specimen temperature independently, and apply one derivative procedure. A reproducible change in the normalized middle position upon switching gas within instruments would support a gas-dependent contribution. A discrepancy that follows the instrument after the gas switch would favor a measurement contribution. Confirm the intermediate by quenching a matched sample for diffraction.

## Reproduction and authorship

Codex (GPT-6) performed the research and author checks for SCI pilot role material-1. This is an AI-authored analysis. The source papers provide all measurements. See files/sources.json for versions, rights, URLs and hashes, files/discovery.md and files/confirmation.md for the registrations, and files/instruments.csv for the derived readings. Source PDFs are downloaded separately. The scripts use Python 3, Poppler, ImageMagick and, for the supplied Linux wrapper, Bubblewrap.

From the result directory, run the following. Choose an available CPU in ANALYSIS_CPU if CPU 0 is unavailable. For use in the mission workspace, hold the mission download lock during acquisition and the analysis lock during replay.

```sh
mkdir -p inputs run
python3 files/fetch.py inputs
sh files/isolate.sh inputs run sh /code/replay.sh > run/result.txt
cmp files/central-rerun.txt run/result.txt
cmp files/instruments.csv run/instruments.csv
```
