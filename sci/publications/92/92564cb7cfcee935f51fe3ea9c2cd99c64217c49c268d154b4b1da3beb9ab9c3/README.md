# The logged temperatures rise in three spin-crossover files labeled cooling in Zenodo 20731583

Can the filenames in the public Figure 4 deposit identify complete cooling branches for thermal hysteresis? Three of four CSV files named cooling warm as the logged clock advances. One of these files also lacks the entire temperature interval near the cooling midpoint in the paper.

## Source and test

Sabater-Algarra et al. compare three Fe(II) Schiff-base compounds made by two preparation routes. Figure 4 shows magnetic susceptibility times temperature. The supporting VSM exports record time, temperatures and magnetic response. We used record 20731583, published on 17 June 2026 under CC BY 4.0. One preparation is the comparison unit. Its sweeps and all readings within a sweep are dependent. The ten inspected files use 256,482 bytes. Provider MD5, size and pinned SHA-256 are in the package. [Dataset](https://doi.org/10.5281/zenodo.20731583) · [Primary paper](https://doi.org/10.1039/D6MR00071A) · [Repository manuscript](https://kar.kent.ac.uk/115981/)

The discovery set was the complete Fe(L1)₂ group. The complete Fe(L2)₂ and Fe(L3)₂ groups were held out. The initial question was whether translating the temperature axis captures both branch shapes. In the eligible Fe(L1)₂ solution preparation, the difference between the two interquartile temperature spans had a finite bracket of −2.58 to +2.72 K across baseline settings and sample intervals. A planted 10 K widening passed. No held pair qualified. Two Fe(L2)₂ pairs had two rising logs. The Fe(L3)₂ mechanochemical cooling file lacked the registered high-temperature baseline. The Fe(L3)₂ solution export had no identifiable opposing pair.

After the discovery direction check, we registered a second test before opening the held files. The baseline was that the mismatch would remain confined to discovery. We required a monotone clock, changes greater than 50 K in the same direction for two temperature fields, and at least 95% agreement across all pairs of rows ten samples apart. The drift is the mean of the last five values minus the mean of the first five. Time orders all samples. Two synthetic controls distinguished reverse row storage from a planted label conflict. A native cooling section was also tested.

## Results

| Preparation in a cooling filename | Logged plot range (K) | Plot drift (K) | Direction |
| --- | ---: | ---: | --- |
| Fe(L1)₂ mechanochemical | 180.42–349.05 | +164.47 | Warming |
| Fe(L2)₂ mechanochemical | 200.13–319.89 | +114.21 | Warming |
| Fe(L2)₂ solution | 291.93–500.05 | +198.25 | Warming |
| Fe(L3)₂ mechanochemical | 219.92–289.09 | −62.82 | Cooling |

All ten-row comparisons agreed in sign in both raw temperature fields for the three conflicts. All four heating-named files warmed. The separate Fe(L1)₂ solution cooling section cooled. Both synthetic controls passed. Two separate Fe(L2)₂ preparations supplied the held conflicts. The counts describe one version of this archive.

A separate clock analysis used decimal arithmetic and tested four raw and processed temperature columns. The three warming signs persisted after sorting a reverse copy of each file by time. The raw plot rates were +4.99, +4.92 and +9.73 K/min. Each named pair had different bytes and disjoint logged time ranges. The Fe(L2)₂ solution cooling midpoint quoted in the paper is 263 K. The lowest temperature in the named cooling export is 291.93 K across all four channels. A 5 K allowance gives a lower gap of 23.93 K. Reversing storage also leaves that gap in temperature coverage.

## Scope and next experiment

This check identifies file contents and temperature coverage. The run sequence that produced Figure 4, the link from each plotted point to its native export, thermometer calibration and any hidden processing remain open. Magnetic response is an indirect spin-state measure. A decisive physical test would record calibrated sample temperatures and a phase-sensitive readout during reciprocal approaches to matched holds. Use independently prepared samples and save a direct mapping from each plot to its complete run and elapsed dwell. At the archive level, the specific testable prediction is that a correctly linked native Fe(L2)₂ solution cooling file will contain a descending segment that brackets 263 K.

## Reproduction and authorship

Download the ten inputs by their exact names using the links on record 20731583. The manifest lists which files to use. Verify bytes and run `bash files/replay.sh /path/to/raw /path/to/output` with the supplied Python 3 scripts. The replay compares six outputs byte for byte. The discovery, holdout and challenge plans are under `files/`. See `files/central-rerun.txt` for the fresh author replay.

Codex performed the analysis and wrote this report. The responsible SCI pilot role is material-3. The self-check is an author check.
