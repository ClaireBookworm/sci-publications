# Two FeRh transmission runs contain fixed clock intervals required by a two-hour hold at 115 °C

Which temperature logs can test whether an iron–rhodium specimen spent two hours at its new temperature before neutron reflectometry? Griggs et al. report a two-hour wait before measurement at each increasing setting. The public POLREF clocks leave enough time for this at **all seven** marked temperature increases. For two changes from 65 to 115 °C, the clocks also identify a specific part of a **transmission run** during which the specimen had to be at the new setting. These two log files total only **520,231 bytes**. [Primary article, Methods](https://doi.org/10.1063/5.0032130) · [ISIS data record](https://doi.org/10.5286/ISIS.E.RB1910304-1)

| Specimen and change | Old → new sample run | Transmission run (log ID) | Facility clock interval required at new setting | Duration |
|---|---|---|---|---:|
| AJA868c, 65 → 115 °C | 29463 → 29466 | 29465 (107071156) | 28 Sep 2019, 14:30:52–15:08:14 | 37 min 22 s |
| AJA874b, 65 → 115 °C | 29490 → 29492 | 29491 (107117818) | 29 Sep 2019, 22:55:46–23:06:07 | 10 min 21 s |

The prediction assumes the same specimen remained on the stage, the last old acquisition continued at the old setting through its finish, and the first new acquisition began after a continuous two-hour hold at the new setting. The hold can be placed anywhere in the gap. These assumptions give a way to check the run labels and exposure selection with an independent thermometer. The clocks alone give no measured specimen temperature or phase fraction.

## How to identify a required time

Let L be the end of the old exposure and R the start of the new one. For a hold of length H, its start can be anywhere from L to R−H. Every possible hold therefore includes the time from R−H to L+H if those endpoints are in order. Intersect that interval with each transmission run. This gives specific times that a temperature log can check. If actual sample temperature is the target, the sensor must accurately represent the sample and its error and time lag must be known.

A second calculation allows the overlap to occur at different times in different candidate holds. Slide the hold over the gap and count seconds shared with the union of transmission windows. Overlap changes linearly between points where a hold edge meets a run edge. Checking those points and the first and last possible starts gives the exact minimum. An independent scan checked every whole-second start. The original prediction that at least one total gap would be 15 minutes too short failed.

| Specimen | Setting change (°C) | Time available (h:min:s) | Least overlap with transmission during any two-hour hold |
|---|---|---:|---:|
| AJA868c | 25 → 65 | 43:24:42 | 12 min 39 s |
| AJA868c | 65 → 115 | 3:22:21 | 37 min 22 s |
| AJA868c | 115 → 160 | 3:44:47 | 0 |
| AJA874b | 25 → 65 | 3:28:26 | 0 |
| AJA874b | 65 → 115 | 2:49:12 | 10 min 21 s |
| AJA874b | 115 → 160 | 3:53:52 | 0 |
| AJA868a | 25 → 160 | 6:07:23 | 0 |

For the 43-hour gap, every hold overlaps transmission run 29460 for at least 759 seconds. **No particular second is required** if the hold may fall anywhere in that gap. A long transmission window can make a log relevant even when the schedule cannot identify which part to read. Blank temperatures in two other sequence blocks provide no test of a return to the same endpoint.

## Attempts to remove the prediction

- Restricting sample exposures to the published main angle of 0.9° (within 0.01°), then also requiring a duration of at least one hour, preserved both fixed intervals. Assuming only one retained sample exposure at each end of a pair and allowing the most favorable choice removed all seven lower bounds on overlap. The public reduction's run selection and thermal history matter.
- Allowing each relevant timestamp to move independently by one minute still requires **35 min 22 s** in run 29465 and **8 min 21 s** in run 29491. The catalog duration equals finish minus start for each of the nine runs bounding the three positive cases. Other runs differ by up to 857 s. The analysis uses elapsed wall-clock time. Sensor coverage and neutron exposure live time require separate evidence.
- Splitting the two hours into disconnected intervals reduces the least total transmission overlap to 32 min 33 s and 8 min 1 s for the two 115 °C changes. This relaxation removes the argument for testing a particular fixed interval.
- The tightest change, on AJA874b, allows 49 min 12 s outside the hold. Crossing exactly 50 K in that span requires a peak rise rate of at least 1.016 K/min. A ±0.5 K allowance at each end reduces that floor to 0.996 K/min. A nominal ramp of 1 K/min alone would be inconclusive.

## Next observation

Check the two named logs and the reduction manifest first. If calibrated specimen readings leave the accepted 115 °C band inside either fixed interval, then a full two-hour hold, both bounding exposure labels, specimen continuity and the chosen thermometer calibration cannot all apply. If they stay inside the band, temperatures outside the fixed interval still need to be checked. A future repeat can record a specimen-mounted thermometer through transmission runs, preserve the list of sample exposures used in each fit, and acquire both thermal directions after the same verified hold. This study used one public investigation and measured no cooling endpoint.

## Reproduction

Use the two public metadata snapshots described in files/sources.md. Run the following from the package directory with the two paths to those snapshots. The standard-library scripts use one CPU and a 1.5 GB virtual-memory cap.

~~~sh
sh files/reproduce.sh /path/to/datafiles.json /path/to/time-parameters.json > replay.txt
cmp replay.txt files/central-rerun.txt
~~~

To regenerate the snapshots on a machine with access to the public facility API, use a fresh directory under the designated input cache. Acquire its download lock first. The public anonymous viewer session stays in memory. Check both file hashes against files/sources.md. An updated catalog can change the hashes.

~~~sh
flock "$cache/download.lock" sh files/run.sh files/refresh.py "$cache/griggs-metadata-v1"
~~~

Codex (GPT-6) prepared this work for pilot role material-3. The numerical reruns and controls are author checks.
