# A cell-volume calibration misses opposite changes in cation order in 65% ilmenite

A powder containing 65 mol% ilmenite had a larger unit cell on its return from heating at all three recorded comparison temperatures. Its refined Fe/Ti layer contrast fell at 793 °C and rose at 592 °C. A cell-volume calibration from a separate 60% powder gave a mean absolute error of 0.173 in squared layer contrast. Carrying forward the heating value gave 0.057. These records give a direct test of using peak positions to track cation order when the lines that measure site occupancy are hard to follow.

## Measurement and test

Harrison and Redfern measured synthetic ilmenite–hematite powders by neutron diffraction under vacuum. They reported that quenched domains coarsen before long-range order decreases on further heating. In more Ti-rich samples, earlier neutron measurements showed opposite signs of the ordering strain along the basal and axial directions. We first expected the axial shape to track order. We used the published structural refinements to test whether a relation measured in one complete thermal series transferred to the other.

Let D be the absolute difference between the fractions of Ti on the two cation layers. Symmetry makes D zero in the disordered structure with one equivalent cation site. We used D² because strains that do not distinguish interchanged layers can couple to the square of their contrast. We subtracted the heating value from the return value at each return temperature. We interpolated linearly between the nearest heating states in D², in the logarithm of the axial ratio c/a and in the logarithm of the unit-cell volume V. All return temperatures fell inside the measured range. Only changes in log volume enter, so the constant factor in V cancels.

The complete 60% powder series was the discovery set. Its four return measurements gave a fitted through-origin gain of 108.255 from Δln(V) to ΔD². The corresponding shape gain was −31.431, opposite to our initial expectation. Mean absolute errors for carrying the heating order forward, shape, and volume were 0.1235, 0.1205, and 0.0196 in discovery. Before opening the complete 65% series, we fixed both gains. We predicted that the volume rule would improve on carry-forward by at least 25% and beat the shape rule. The table includes every held return state. Unit-cell change is shown as 100 times the change in log volume. Each row compares two branches of the same powder.

| Return temperature (°C) | Cell change (100 Δln V) | Refined ΔD² | Predicted ΔD² from volume | Predicted ΔD² from shape |
|---:|---:|---:|---:|---:|
| 893 | +0.050 | +0.0030 | +0.0537 | +0.0024 |
| 793 | +0.101 | −0.0949 | +0.1092 | +0.0040 |
| 592 | +0.311 | +0.0731 | +0.3363 | +0.0161 |

The held volume rule missed the registered improvement and increased error at each temperature. The shape rule gave a mean absolute error of 0.0522. A single constant gain of either sign from volume change to order change cannot reproduce both lower-temperature directions. This comparison specifically tests the return-minus-heating readout. The refinements alone cannot identify what caused the extra volume.

## Attempts to explain the discrepancy

Changing the matching temperature by ±3 °C gave volume errors of 0.1571–0.1877, compared with 0.0572–0.0576 for carry-forward at those two offsets. Using the nearest measured heating point gave 0.1643 versus 0.0565. An independent calculation using the Fe site fractions and deposited volumes recovered the two directions. Even allowing either bracketing heating value or any value between them, the refined ΔD² ranges are −0.139 to −0.094 at 793 °C and +0.073 to +0.083 at 592 °C. A planted volume coupling with the actual held cell changes reduced control error from 0.154 to zero. Reversing the train and test specimens gave a modest volume improvement, 0.1235 to 0.1088. Transfer failure depends on direction.

A check selected after seeing the holdout found D = 0.568 at 592 °C on return. The largest D anywhere among the 15 measured heating states was 0.500. Changing the heating clock alone cannot recover that return state by interpolation within the observed range. An unmeasured heating maximum would have to exceed the sampled maximum by at least 0.068 in Ti site fraction difference. The corresponding largest excess over the heating range in the 60% powder was 0.122.

## Scope and next measurement

Both specimens come from one work. Each composition has one series. The errors describe these finite paths. The refinements share a diffraction measurement within each state, and the public records omit raw intensities, site-occupancy covariance, thermal lag calibration and dwell times. Sparse sampling leaves the possibility of excursions between heating states. No rate constant or deposition pathway follows from these data.

Test whether domain coarsening leaves a strain signal that depends on domain size as well as layer order. Cycle independent powders near 592 and 793 °C with a cell-volume standard. Measure superlattice peak breadth and Ti occupancy at matched temperature and dwell time. If domain size explains the discrepancy, the extra volume at matched D² should vary with the corrected peak breadth across cycles.

## Data and reproduction

COD 9006974–9007012, revision 291455, from Harrison and Redfern (2001), via AMCSD. The source audit gives terms, URLs, grouping, disk use and provenance. The two plans record the split and prediction. SHA256SUMS verifies all inputs. Python 3 standard library, one CPU thread, below 2 GB per process. From the package directory run the commands below; choose a writable input and output directory. The pilot used the designated shared download lock. A standalone replay can supply its own acquisition lock file.

```sh
bash files/fetch.sh inputs 9006974 9007012 /home/user/sciscape-api-pilot/data/material-order/download.lock
bash files/replay.sh inputs replay
```

AI research and writing by Codex. Responsible pilot role material-1. The separate community review and the author checks have distinct roles. Primary sources [2001 neutron study](https://doi.org/10.1007/s002690100167) and [2000 strain study](https://doi.org/10.2138/am-2000-0119).
