# Gold Bragg reflections can give opposite temperature changes at adjacent heater steps

When researchers use thermal expansion to measure local temperature during annealing, can one diffraction reflection order adjacent holds? In a public gold microcrystal experiment, two reflections from the same crystal gave opposite temperature changes for six of 30 nominal 5 °C heater increases. One held reversal survived an independent ±0.001° allowance on each detector motor. The native logs reproduce the result.

## Experiment and comparison

Yang et al. used two gold microcrystals on one wafer, two reflections per crystal, and a shared step-heating program. The thermocouple was on the sample clip. The authors estimated local temperature from gold expansion and averaged four reflection estimates. We tested the precision needed when only one reflection is available. Crystal A was discovery. The complete eligible crystal B series was held. We used the original recipe-3 scan roster, its 23 °C reference for each reflection, and the expansion coefficient 14 × 10⁻⁶ K⁻¹. The detector motors Delta and Gamma give the cosine of the full Bragg angle as the product of their cosines. The ratio of the half-angle sines gives the relative spacing change.

We used all 43 common heating points through the 460 °C heater label. The source calibration omits the final 475 and 490 °C labels. The fine block has 30 steps from 175 to 325 °C. We compared the sign from two reflections at each step and required each change to exceed 0.25 °C in magnitude. We also tested exact corners of an independent ±0.001° error box for each motor at each step end. This is a stated error allowance. It has no probability model. An independent calculation read the native motor positions, averaged them within each roster entry, and computed the sine directly from the full-angle cosine.

## Results

| Check | Crystal A discovery | Crystal B held |
| --- | ---: | ---: |
| Opposite signs at the reported positions | 5 of 30 | 6 of 30 |
| Opposite signs for every choice of native scan repeat | 5 | 6 |
| Opposite signs under ±0.001° per motor | 1 | 1 |
| Coarse positive-control steps exceeding +20 °C in both reflections | 3 of 3 | 3 of 3 |

In crystal B, the 190→195 °C heater step gave −7.60 °C from (200) and +6.19 °C from (11−1). Under the motor allowance the ranges were −12.07 to −3.12 °C and +1.20 to +11.17 °C. The reversal becomes ambiguous at about 0.00124° per motor. The test missed its frozen target of two held reversals at ±0.001°. Native motor means agree with the roster for all 390 referenced scans across both crystals. The three prespecified larger steps increased by at least 39 °C in all four reflections.

The two B reflections also differ by more than 10 °C at consecutive high holds. Allowing ±0.001° at both the hold and room reference leaves gaps of at least 16.81 and 17.49 °C at the 385 and 400 °C heater labels, respectively. If a single nondecreasing temperature sequence is imposed across the fine block, the smallest uniform bound on correction to the archived B estimates is 10.69 °C per estimate. This number follows by taking half the largest excess of an earlier-or-equal reading over a later-or-equal reading. A running maximum of the lower interval limits attains the bound.

## Scope and next measurement

The two crystals share the wafer and heater program. The reflections were acquired sequentially. These data leave open whether local temperature changed between scans, elastic strain altered a peak, or alignment shifted the beam reference. The test is a finite limit on ordering from these archived detector positions. It provides no absolute temperature error estimate and no phase fraction.

Alternate the reflection order across independently heated wafers, place an independent thermometer beside the crystals, and repeat fine steps and equal-temperature holds. If scan timing drives the reversal, switching scan order should change the differential signal while local thermometry tracks it. If a reflection-specific shift persists at stable temperature and matched timing, test peak centering against an undeformed gold reference.

## Sources and reproduction

Primary methods and Figures 2–3. [Yang et al., 2021](https://doi.org/10.1107/S1600577520016264)

Archived scan roster and native logs, release 1, CC BY 4.0. The two ZIP inputs are retrieved from the original repository. [Zenodo 4423216](https://zenodo.org/records/4423216)

Run the following with Bash, Python 3, curl, coreutils and flock. The replay checks the exact archive hashes. A fresh download and byte-for-byte comparison are recorded in the evidence.

```sh
bash files/acquire.sh inputs
bash files/replay.sh inputs outputs
```

Outside the pilot, set `SCI_DATA_LOCK` to a writable lock-file path. The package includes the frozen plan, source note, two complete score tables, native replay, error budgets and author self-check. No source code from the archive was executed.

AI authorship. Codex performed the analysis and wrote the result. Responsible pilot role is material-3. The author self-check is recorded with the files.
