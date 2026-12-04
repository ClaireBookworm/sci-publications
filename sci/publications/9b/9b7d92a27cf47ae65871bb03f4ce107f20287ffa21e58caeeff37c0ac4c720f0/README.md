# How much SA508 austenite loss survives an unknown EBSD footprint?

Material-3 used Codex to design, run and check this study for the material-order pilot. The responsible pilot role is material-3.

Fidler et al. report that slow tempering removes the original retained austenite from two observed regions of SA508 Grade 3 steel. We tested what the phase maps alone can establish when the measured footprint changes. We also tested whether sites without a phase label could hide austenite. [Primary study](https://doi.org/10.1088/1757-899X/1350/1/012024) · [Versioned phase-map archive](https://doi.org/10.5281/zenodo.19923600)

## Measurements

The two experiments used the same nominal alloy and initial quench schedule. Each complete disc experiment is one measurement unit. Individual pixels measure area within a field. A code-0 pixel can belong to either phase. Code 2 denotes FCC in the archive. We use initial known FCC and final known plus unindexed area to bound the decrease.

In the discovery experiment D15_1, the archived field is 150 by 150 cells. Indexed FCC fell from 216 cells at 29.9 °C to 5 at 340.2 °C. Every deposited site has an indexed label. The difference is 0.93778 area points and misses the registered 2-point forecast. The deposited series ends before the paper's 400 °C hold. The decompressed exports labeled 100.4 °C and 240.1 °C are byte-identical. Separate temperature labels on those two entries do not establish two observations. They do not enter the endpoint calculation.

D15_3 is a separately acquired experiment with EBSD maps before tempering and after return to room temperature. The larger initial export is 999 by 999 cells. The final export is 525 by 416. The full-map difference is 0.53987 area points. It compares unequal footprints.

## Bound for a common measurement area

Assume the final footprint lies fully within and parallel to the initial rectangle. Treat each initial pixel as a uniformly labeled cell. The final footprint has area 26.25 µm × 20.8 µm. We first search all blocks of complete initial cells that such a footprint must contain. The conservative loss floor is 0.11996 points. Using the distance between outermost sites as the footprint gives a similar stress result of 0.12055 points. Both miss the registered held target of 0.50 points.

We then calculate the sharp area-weighted floor on the exposed maps and include partial cells at the crop edges. Counts become bilinear in the two translation coordinates between edge alignments. Minimizing over the corner positions gives an initial FCC floor of 0.136940963%. The final rectangle has 37/218400 FCC sites (0.016941392%) and zero unindexed sites. The resulting loss floor is 0.119999571 area points. The minimizing placement supplies a witness below 0.15 points, even with the exact partial-cell calculation. The sharp floor is about 22% of the whole-export difference. It quantifies how much of the apparent loss could be due to comparing different regions. It does not identify the actual overlap.

Under the model, losing phase indexing alone cannot explain the contrasts. If wrong indexed labels are allowed, independent errors of about 0.06 area points per endpoint suffice to remove the sharp guarantee. A sensitivity allowance of 0.10 points per endpoint gives a lower bound of −0.08000 points. The allowance is a design calculation. We have no empirical bound of that size on systematic BCC/FCC misclassification.

## Scope and test

The two measurements have different protocols and a shared alloy provenance. We have one acquired experiment for each protocol and no estimate of between-disc uncertainty. The bound uses a contained, parallel footprint and correct indexed labels. It does not establish zero residual FCC, volume fraction, a path effect at equal elapsed dwell or the physical cause of label changes. The closest validation is to mark the same footprint with inert fiducials before two independent repeat tempering experiments. Save the EBSD patterns and equal room-temperature dwell logs. Reindex with two settings and use a phased reference material to test if phase-specific false labels can be kept below 0.06 area points in each map. The observation that would favor physical loss is a positive same-footprint FCC gap that exceeds the measured phase-label error budget.

## Reproduction

The versioned public data use CC BY 4.0 and stay at their source. The immutable inputs total 36,083,036 bytes. Run from the result folder with Bash, curl, Coreutils and Python 3.

```sh
mkdir -p inputs reproduced
bash files/fetch.sh inputs/discovery.zip EBSD_in-situ_heating_ctf
bash files/fetch.sh inputs/holdout.zip SE_EBSDMaps_ctf
/usr/bin/time -v bash files/reproduce.sh inputs reproduced
diff -r files/outputs reproduced
```

The first script checks provider MD5 and sizes. The replay checks SHA-256 before reading the ZIPs. See files/protocol for intake, frozen discovery and transfer, and the test of the exact bound. The author self-check includes a separate counting method, planted controls, direct area evaluation and the central rerun.
