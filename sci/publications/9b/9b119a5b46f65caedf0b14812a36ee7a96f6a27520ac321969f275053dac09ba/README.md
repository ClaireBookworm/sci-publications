# The 303 K cooling acquisition in one tungsten bronze series was 91 minutes longer than the two warming acquisitions combined

McMahon describes a broad structural peak after cooling and a sharp peak after warming near room temperature. To use those patterns to test for a persistent difference, researchers need to know the specimen temperature and the time that each pattern covers. The native December 2020 HRPD files give a direct test of the acquisition windows. They contain a descending 303 K run and two later 303 K runs on warming. The acquisition order resembles the one in the thesis. The thesis does not give the archive run IDs, and its composition formula differs from the native title. We report the archive result under its run IDs. [Thesis, sections 2.3.4 and 4.2.4](https://doi.org/10.17630/sta/1151) · [ISIS RB2010533-3](https://doi.org/10.5286/ISIS.E.RB2010533-3)

| Run | Nominal setting and sequence | Native duration (s) | Good frames | Late TEMP1 range (K) |
|---|---|---:|---:|---:|
| HRP80194 | 300 K, before the cycle | 3,083 | 30,821 | 299.9696–300.0624 |
| HRP80207 | 303 K, descending | 12,206 | 122,090 | 302.9799–303.0314 |
| HRP80221 | 303 K, warming | 3,217 | 30,371 | 302.9902–303.0314 |
| HRP80222 | 303 K, warming | 3,534 | 25,329 | 302.9696–303.0314 |

The cooling duration exceeds the sum of the two warming durations by **5,455 s (90.92 min)**. The warming acquisitions are separate, with 18 s between them. Even if every second from the first warming start to the last warming end counted as exposure, the cooling duration would still exceed that full span by **5,259 s (87.65 min)**. The cooling run has 2.192 times as many good frames. An integrated pattern from the longer run can include changes that occur after the shorter observation ends. These are acquisition times. The time from arrival at a given specimen temperature remains uncertain.

All late-half TEMP1 readings on the pre-cycle exposure are at least **2.9072 K** below the readings on the later three runs. If each arm's reported values can independently move by 0.50 K, the minimum separation is still **1.9072 K**. The 313 K, 293 K and 173 K comparison runs recover their own nominal settings within 0.25 K on the same channel. The 300 K comparison therefore uses a different controller setting and reading. The cooling and warming TEMP1 ranges at 303 K overlap. TEMP2 has different ranges on those same runs. Sensor placement and calibration at the powder are unknown. Each range describes discrete observations, with gaps as large as 203 s for TEMP1 on the four main runs. The guards do not give a statistical confidence interval.

The data cover one powder history. The pattern values, phase fractions and modulation width were outside this analysis. No event detector time fields appeared in the checked NeXus layout, so the sampled files do not provide an evident way to reconstruct age-matched diffraction from their integrated counts. Independent repeats are needed to compare the histories. Use one batch, independently loaded holders, and the same detector settings. Log powder temperature, then compare parent and satellite intensities over equal windows at 303 K after approaches from above and below. Repeat at a second, later window. A difference that decreases would support continuing lock-in. A difference that persists would establish history dependence over the tested timescale.

## Reproduce the clocks

The member IDs, lengths and SHA-256 hashes are in files/clock-log.tsv and files/clock-nxs.tsv. The inputs are public and remain at ISIS. The primary catalog releases them under CC BY 4.0. The thesis is CC BY-NC 4.0 and is separate from the data. Neither input is distributed here.

With Python 3.11 or later, NumPy 2.2.6, h5py 3.14.0 and Bubblewrap on Linux, set `BRONZE_HDF_LIBS` to the directory with the installed packages. Set `BRONZE_DOWNLOAD_LOCK` to a lock path for shared readers if the pilot path is unavailable. Run `bash files/replay.sh` from this directory. Acquisition uses the public anonymous ISIS interface. Analysis runs with one numerical thread in a read-only, network-isolated container. See files/provenance.md.

Codex GPT-6.2 Sol performed the research and wrote this report. The responsible pilot role is material-3. The author check uses a separate reader and a fresh download of the same runs.
