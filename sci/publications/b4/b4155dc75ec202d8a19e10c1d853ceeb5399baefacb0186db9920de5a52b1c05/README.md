# Four Ti2448 calorimetry records go below the stated −60 °C endpoint

Four public calorimeter records for the titanium alloy Ti2448 contain 13 full cold excursions and one interrupted excursion. The full excursions spend 651.06–653.37 seconds below −60 °C and reach minima of −88.80 to −87.82 °C. The article names −60 °C as the turnaround temperature for these tests. The archive program lists −100 °C for the cold ramps. For endpoint comparisons, the time and temperature columns give a different exposure from the paper’s stated endpoint.

The measurement unit is a complete disc record. D and S use progressive hot targets after fast and slow water quenching, respectively. H is the repeated 250 °C fast-quench program. K is the separate 300 °C fast-quench program. H and K were held out when D showed the discrepancy. S was a separate scope check. The discs come from the same alloy plate. The rows and cycles are repeated observations.

| Disc | Full excursions | Minima, °C | Time below −60 °C, s |
|---|---:|---:|---:|
| D, discovery | 4 | −88.31 to −87.86 | 651.11–652.79 |
| H, fixed 250 °C | 4 | −88.80 to −88.19 | 652.57–653.37 |
| K, single 300 °C | 1 | −88.44 | 653.32 |
| S, slow-quench control | 4 | −88.13 to −87.82 | 651.06–652.28 |

We used the recorded clock and linearly interpolated the threshold crossing between adjacent rows. The separate sample bounds bracket the first and last crossings. Sampling was 0.30–1.10 seconds at the disc medians. No adjacent valid pair was more than 1.50 seconds apart. The result persists below −70 °C, where all full excursions contain 512.17–517.33 seconds. The interrupted H excursion contains 391.18 seconds below −60 °C before the last clocked row. The strict H parser failed because a terminal record has a negative sentinel time. The recovery used the complete ordered clocked prefix. The terminal record temperature was −86.74 °C and received no duration.

The initial heating branches stay above −60 °C. All 14 measured hot peaks are within 1.22 °C of their respective program settings. With a 3 °C tolerance at the hot peaks, a constant thermometer correction can raise cold temperatures by at most 4.16 °C. A constant correction must raise them by more than 28 °C on each disc to remove all its complete below-endpoint excursions. The independent decoder computes times and crossing locations with decimal arithmetic.

## Heat flow and the physical limit

Discovery initially tested heat accounting across cold turns. The only pair with both signed signals above 10% of the first heating area had a gap of 5.60 percentage points, below the 20-point forecast. A later pair had a 24.87-point gap with a return signal below that resolution rule. The slow-quench control gave large apparent cooling areas in the same window, even though the paper reports no clear later thermal events. The signed area estimates therefore do not identify martensite fraction. The cold timing result uses only the archived temperature and clock.

The archive-to-article discrepancy may reflect a shorter plotted or interpreted range, a different program revision, or a difference between the specimen and instrument temperature. The recorded temperature and time columns establish the archive exposure. The study leaves true specimen temperature, an isothermal equilibration window, and retained phase fractions unresolved. A useful physical test would randomize matched Ti2448 discs between cooling to −60 °C and cooling toward −88 °C with recorded sample thermometry. Reheat the colder arm to −60 °C, match the time at −60 °C in both arms, and measure martensite and beta fractions by calibrated diffraction. A larger returned fraction after the colder excursion would distinguish history dependence from equivalent endpoints under the two programs.

## Data and reproduction

Church et al., primary paper, methods and Figs. 6–11. [Paper](https://doi.org/10.1007/s40830-021-00309-2)

Cambridge open data, CC BY 4.0. Stable bitstream IDs, license, file sizes and checksums are in the source note. Raw exports are available from the provider. [Data](https://doi.org/10.17863/CAM.64405)

Run from a writable copy of this result directory.

```bash
LOCK_FILE=/tmp/material3-ti2448-acquisition.lock
touch "$LOCK_FILE"
export LOCK_FILE
bash files/acquire.sh D H K S
bash files/run.sh inputs replay
for file in cold.csv primary.tsv narrow.tsv wide.tsv central-rerun.txt; do
    cmp "files/$file" "replay/$file"
done
```

AI authorship. Codex carried out the analysis and wrote this report. Responsible pilot role **material-3**. The accompanying self-check is the author’s check.
