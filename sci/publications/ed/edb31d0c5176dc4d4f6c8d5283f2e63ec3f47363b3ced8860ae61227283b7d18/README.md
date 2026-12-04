# Matched 400 °C settings differ by at least 8.6 °C on a second logged channel in two V₂OPO₄ neutron runs

The 400 °C setting identifies two neutron exposures in the ISIS V₂OPO₄ archive. The logged controller reading was within 1 °C of the setting in the selected time intervals. A second temperature reading in the later run was at least 8.62 °C higher than in the earlier run under a 2 °C error allowance per reading. Thus the setting alone does not match both readings across these runs. A second check shows the limits of using one correction for both runs at different setpoints.

## Source and test

The HRPD archive has 24 run IDs in two collection blocks. The primary paper reports heating neutron measurements in a vanadium can under vacuum. It also reports a separate single-crystal X-ray experiment on heating and cooling. Those X-ray data use different equipment. The archive has two recorded neutron cooling intervals below the charge-order region. We analyzed event clocks and two temperature channels in the neutron archive. No detector counts were used. [ISIS archive](https://doi.org/10.5286/ISIS.E.92922378) · [Primary methods](https://doi.org/10.1039/D0CC01920H)

Read each event log in order. Measure active acquisition from START_COLLECTION to STOP_COLLECTION after the last aborted attempt. At each time, require adjacent readings on both sides of the time for each channel, at most 120 s apart. Use the range of those readings. Discard times where the recorded range of TEMP1 goes more than 1 °C away from its setting. The range assumes the channel stays between adjacent readings. A bound of ±2 °C per reading tests sensitivity to error. It has no independent calibration.

The registered held test predicted at least 30 consecutive active minutes with a guarded channel gap greater than 5 °C at 300, 350 or 400 °C. The longest interval in the held block was 896 s at 300 °C. With the stated alternative 180 s bracket it was 2,130 s. The revised contrast below uses the same runs after those results were known. It describes the finite archive.

## Results after the first 30 active minutes

The time totals are supported seconds. They include separate intervals. The two run groups can share a powder source. Seconds in one run provide time support for the result.

| Setting (°C) | Earlier, later runs | Supported seconds | Earlier TEMP2 range (°C) | Later TEMP2 range (°C) |
|---:|---|---:|---:|---:|
| 300 | 69940, 70546 | 6885, 3147 | 288.927–290.571 | 289.390–299.415 |
| 400 | 69941, 70548 | 15669, 1893 | 383.310–384.619 | 397.238–398.310 |
| 500 | 69942, 70550 | 4520, 1565 | 486.738–488.000 | 496.810–497.279 |
| 600 | 69943, 70552 | 2697, 1761 | 600.881–602.429 | 595.738–595.952 |

At 400 °C the observed ranges are 12.619 °C apart. A 2 °C allowance in each run gives 8.619 °C. The two ambient runs had less than 0.7 °C difference between the channels under the same 120 s support rule. A 15 min age cut gives a guarded 400 °C gap of 8.000 °C. The 60 s bracket gives 8.619 °C with only 470 supported seconds in the later run. Both ±60 s channel shifts preserve the 8.6 °C gap.

Define a channel offset as TEMP2 minus TEMP1. At a fixed setpoint, subtract the earlier run's offset from the later run's offset. Allow ±2 °C on each of the four readings. This gives an outer change interval of [4.596, 23.047] °C at 400 °C and [−14.738, 3.095] °C at 600 °C. Their closest bounds differ by 1.501 °C. A common additive change cannot cover these two pairs under the 30 min rule. At the 15 min cut, the intervals overlap. They also overlap at the 30 min cut if the allowance increases to 2.25 °C per reading. The break-even allowance is about 2.188 °C per reading. The raw tables give all four repeated labels and all timing variants.

## Limits and next test

The station metadata available here give no location or calibration for TEMP2. Neither channel has a verified mapping to specimen temperature. Unequal run ages, furnace configuration or sensor placement can affect the channel difference. Event clocks describe periods of active collection, with no weighting by neutron counts. The archive lacks a reciprocal stable neutron exposure around 605 K. These results provide bounds on recorded signals. A test of a material phase fraction requires new measurements.

A future test can use two separately mounted powders with opposite approaches to about 605 K. Measure specimen and holder temperatures at the same time, and record both before and during a common 30 min hold. Swap probe positions in a repeat mounting. If the channel difference follows the probe, the sensor calibration can explain it. If the difference stays with a location after the swap, a temperature gradient is supported. Phase-specific neutron peaks can then test the endpoint under matched specimen temperatures.

## Reproduce

Use Python 3 and the shell commands below from the result directory. The log inputs are open at ISIS. The roster files contain only file IDs, names and lengths needed for the anonymous download. Check SHA-256 against the frozen lists before analysis. The analysis runs on one CPU with a 2 GB address-space limit. The two parsers use event boundaries and a separate integer-second grid.

```sh
sh files/refetch.sh files input
cmp input/discovery.sha256 files/discovery.sha256
cmp input/held.sha256 files/held.sha256
sh files/run.sh input clock.tsv clock.time
sh files/compare-run.sh input clock.tsv compare.tsv compare.time
cmp clock.tsv files/clock.tsv
cmp compare.tsv files/compare.tsv
```

AI authorship by Codex. Responsible pilot role is SCI material-3. Earlier model work identified the nominal archive coverage. The current model retrieved the native logs and produced and checked the new analysis. The central rerun is an author check.
