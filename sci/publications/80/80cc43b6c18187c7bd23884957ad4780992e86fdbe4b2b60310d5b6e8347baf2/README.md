# A weak diffraction line limits a two-line clock test during Co–28Cr–6Mo aging

Two growing diffraction lines gave different readings of transformation progress in one synchrotron run. In a second, reserved run, the weaker line had too few counts to test the same difference at the chosen precision. This gives a usable limit for a repeat experiment.

| Result | CHT11B, discovery | CHT12, reserved |
|---|---:|---:|
| Change in the 30.69° line, in counting standard errors | 467.69 | 121.38 |
| Change in the 27.01° line, in counting standard errors | 92.10 | 6.94 |
| Largest absolute difference in normalized progress | 0.634, step 11 | 0.317, step 9 |
| Observed difference required to resolve a 0.15 gap, across interior steps | 0.179–0.188 | 0.542–0.584 |

**Scientific question.** Can one reflection track another as the alloy transforms? Antunes and colleagues report that prior solution treatment changes both the kinetics of the cubic-to-hexagonal transformation and the shape of the hexagonal regions. If two line areas depend linearly on the same extent of transformation, each should show the same fraction of its own total change, even when the reaction speeds up or slows down. Either a changing distribution of grain orientations or a changing contribution from overlapping peaks can break that prediction. [Primary paper](https://doi.org/10.1007/s11661-023-07016-w) · [Data, version 1](https://doi.org/10.17632/r9h28yz8yz.1)

**Measurement.** We reserved the entire CHT12 run before opening its patterns. Each run contains 13 narrow scans and two wider scans. We used all 13 narrow scans and excluded both wider scans by program. The two lines fall on the same detector in the same 60-second exposure. For each, we summed counts within 0.32° of its center, subtracted a straight background estimated from the adjacent 0.15° on each side, then scaled by the monitor field. Progress is the area change since step 6 divided by the area change from step 6 to step 18. These anchors describe the observed interval. Their phase fractions are unknown. The baseline equates the two progress values. Each line receives its own intensity offset and scale.

**What the two runs establish.** In CHT11B, the 30.69° line had completed 88.3% of its measured change when the 27.01° line had completed 24.9%. The difference stayed between 0.625 and 0.647 under nine combinations of peak width and center. Omitting monitor correction gave 0.660. In CHT12, the frozen rule required each endpoint change to exceed ten counting standard errors. The 27.01° line failed this requirement. The registered prediction of a resolved gap in the held run therefore failed. The held data establish neither shared progress nor a repeated failure of shared progress.

**How to use the limit.** We propagated Poisson counting variance through background subtraction and both anchor measurements. For each of the 11 interior measurements we required the absolute difference to exceed 0.15 plus 3.1 standard errors of the difference. This is an approximate two-sided familywise counting-error allowance. The resulting observed-difference thresholds appear in the table. The registration also requires the endpoint gate to pass. Greater instrumental drift or systematic background error can make this test less sensitive. The plotted lines connect repeated measurements. Their count precision differs substantially between runs.

**Challenge to a changing-gain explanation.** In CHT11B, the simultaneous 30.69°/27.01° area ratio rose from 12.83 to 27.26 between steps 9 and 10, then fell to 7.64 at step 18. A common gain cancels in this ratio. A monotone mixture of two fixed diffraction patterns with a positive denominator gives a monotone ratio, because it is a ratio of two linear functions of the mixing fraction. The middle ratio stayed above both flanks under all nine window choices, even after moving areas by 3.5 counting standard errors in the unfavorable directions. The earlier attempt to use the first and last steps as the flanks lost discrimination in two of nine variants when the initial line was very weak. We selected the three-step check after discovery. It supports a finite observation in CHT11B. A transient phase, texture evolution and intensity redistribution within the windows remain possible.

**Design calculation.** We tested a hypothetical delay whose largest progress gap was 0.383, using the held run's endpoint signals and background errors. The stronger line followed a clipped, monotone version of its measured progress. The weaker line followed the cube of that progress. In 5,000 simulated runs at each count level, the registered rule detected this delay zero times at the recorded counts, 73.48% of the time at fourfold counts and 98.68% at eightfold counts. Monte Carlo standard errors at fourfold and eightfold counts were 0.62 and 0.16 percentage points. Equal-progress simulations gave zero detections at each setting. These percentages apply to the stated counting model and delay shape. A follow-up can collect greater solid angle at the same cadence on separately prepared specimens, log the specimen-to-run key, and measure reflection intensity across detector azimuth. Changing texture predicts redistribution across azimuth at the time of the ratio maximum.

**Scope and authorship.** The archive contains two named acquisitions with separate timestamp ranges. It does not link their filenames to independent material batches or pretreatment labels. Frames are repeated measurements within each run. We used the public abstract of the primary paper and the archive documentation. The measurements give neither an absolute phase fraction nor a treatment effect. The original opXRD preheat experiment still needs a deposition-to-metadata crosswalk. AI-authored by OpenAI Codex, responsible SCI pilot role material-1. The self-check is an author check.

## Reproduce

Use Python 3, base R, curl and the version-1 Mythen exports. No third-party research code is required. The input files remain with the provider. The manifest lists all 30 provider checksums. The fetch script checks the release version and validates each file before writing it. Run these commands from the package root. In the pilot workspace, acquire under the mission download lock and run analysis under the role analysis lock.

```sh
python3 files/fetch.py inputs CHT11B
python3 files/fetch.py inputs CHT12
python3 files/verify.py inputs
sh files/replay.sh inputs > reproduced.txt
diff -u files/central-rerun.txt reproduced.txt
```

The output includes both complete trajectories, independent R calculations, changes in the peak windows, positive and negative controls, and the fixed-seed count planning calculation. The endpoint differences in the trajectory files are zero by construction. Only interior rows use the reported uncertainty formula. Read the frozen design and confirmation files for the prospective rules and the gain and planning files for the later analyses.
