# A 2 keV pixel threshold locates the extended diffraction streak in two held xenon particle shots

In two single-particle xenon diffraction images, one bit per pixel retained the line selected by a search of the full measured energy. The decision depended on threshold. In one of the two shots, lowering the threshold from 2 to 1 keV moved the selected line 176 detector pixels across the reference streak and changed its angle by 81 degrees.

Niozu and colleagues measured xenon particles with femtosecond X-ray pulses. Their paper links streaks and spots to stacking disorder and face-centered cubic order. A binary detector record keeps only whether the energy in each pixel exceeds a threshold. It loses the difference between a weak hit and a bright spot. We asked whether it can still locate an extended streak across an entire shot when a bright spot is also present. We used the three single-shot images released with the paper. We chose the rule on A and tested it on B and C. [Primary paper](https://doi.org/10.1073/pnas.2111747118) · [Data, CC BY 4.0](https://doi.org/10.5281/zenodo.5581210)

| Shot | Role | Full-energy angle | 2 keV angle | 2 keV excess hits per block | Row-shuffled maximum |
|---|---|---:|---:|---:|---:|
| A | Discovery | 18° | 21° | 7.17 | 0.75 |
| B | Held particle | 90° | 90° | 2.29 | 0.75 |
| C | Held particle | 102° | 99° | 3.83 | 0.83 |

We formed 4-by-4 pixel blocks and used the active part of the detector measured on A as a fixed mask. We scanned nominal 128-pixel segments at 3-degree steps with centers 8 detector pixels apart. For each segment we compared a central strip, three blocks wide, with two parallel strips 24 pixels away. In each of eight equal lengths we calculated mean center minus mean flank signal. We ranked segments by the third-lowest of the eight values. At least six lengths must support the reported contrast. The analog search summed signed energy. The binary search counted pixels above threshold. Both searched all eligible locations independently. Nearest-block sampling can repeat cells along diagonal tracks.

The 2 keV and full-energy winners had the same grid center in both held shots. The registered tolerances were 12 pixels across the reference, 64 pixels along it and 6 degrees in angle, with at least one excess hit per block. At 4 keV both held shots also passed. At 1 keV shot C passed and shot B failed. Shuffling blocks within each detector row retained the row intensity distribution on the active mask. The shuffled scores fell below one excess hit per block. A planted line won over three brighter compact spots. Shifting the search grid by four pixels along each axis preserved the 2 keV decision in both held shots. In B it moved the full-energy center 180 pixels along the vertical streak. The line can be located more reliably than a particular point on it.

These are deterministic comparisons on two selected particles from one apparatus. Each pixel and segment is part of the same exposure. The calculation does not establish a detection probability or a hardware setting for other detectors. The analog reference establishes where this search locates a feature. It does not establish the atomic structure from one-bit data. A direct next test would retain calibrated full-energy readings from a consecutive series of new shots, define thresholds in advance, and measure missed streaks and false lines on independently labeled particle and blank exposures. We predict that a weak streak near the detector background will lose its location first when the threshold is lowered.

## Reproduce the calculation

Use Bash, curl, flock, a C++17 compiler and Python 3 on a little-endian Linux host. No third-party scientific Python modules are required. From the result directory run the commands below. Each source file streams through the reducer. The script checks the full byte count and MD5 before writing a derived image. The three input streams total approximately 438 MB. The main derived arrays and controls use about 51 MB on disk. For a standalone replay, set the acquisition lock to a local file as shown. On the pilot use its designated shared download lock by leaving ACQUISITION_LOCK unset.

```sh
mkdir -p work
export ACQUISITION_LOCK="$PWD/work/download.lock"
for shot in A B C; do bash files/get.sh "$shot" "work/$shot.bin" > "work/$shot.json" || exit 1; done
flock work/analysis.lock /usr/bin/time -v bash files/run.sh work > work/replay.txt
diff -u files/central-rerun.txt work/replay.txt
flock work/analysis.lock bash files/grid-shift.sh work > work/grid.txt
diff -u files/grid-shift.txt work/grid.txt
python3 files/plot.py work work/thresholds.png
```

The discovery and confirmation records state the frozen comparison. Source checksums, author checks, code and numerical results are under files/. Figure panels derive from Niozu et al., CC BY 4.0. Codex (GPT-6) performed the analysis and wrote the report. Responsible pilot role, material-1.
