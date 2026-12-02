# Hydrate onset moved by more than one scan in two powder diffraction contours

Changing the plotted peak threshold moved the first persistent detection of a hydrate reflection by **7.69 min in air** and **11.93 min in argon** for the two 4A n=1 powder specimens shown by Mohite and colleagues. Each specimen had a nominal full scan of 1.8 min. The threshold effect exceeded one scan across all tested extraction settings for both powders. A 5A film comparison gave 0.21 min, so a correction based on the powder values would give a poor account of that film. [Primary paper and figures](https://doi.org/10.1038/s41467-026-78054-2)

## Measurement

The paper uses the appearance order of degradation products to infer which regions of a phase diagram connect. It reports continuous diffraction sweeps from 2° to 20° at 10° per minute. This study asks how much the first visible time of one phase's marked reflection changes with the intensity cut. The full displayed 4A air-powder acquisition at 8 mL water in Figure 2f was the discovery case. The analysis transferred to films in Supplementary Figure S42, then to the separately recorded 4A argon powder in Figure S49b. The argon rule was recorded before opening its contour. Each specimen and displayed trajectory is one unit.

The assay maps picture colors to the closest row of the printed color bar. For each time row it subtracts the median of two nearby flank strips from the median at the marked reflection. It masks overlay symbols where they can affect these strips. The signal rise is the difference between the final and initial 10-minute medians. The three cuts are 10%, 20% and 30% of that rise above the initial median. A threshold crossing must persist through at least 1.8 min of displayed time. For transfer, the rise must also exceed a tenth of the palette range, with sufficient unmasked rows and a pre-crossing negative interval. The coordinates are from the timestamps on each printed axis. Reported onset numbers retain two decimals to identify the extracted rows.

## Results

| Displayed acquisition | At 10% (min) | At 20% (min) | At 30% (min) | Spread (min) | Spread across extraction checks (min) |
|---|---:|---:|---:|---:|---:|
| 4A powder in humid air | 10.63 | 15.80 | 18.32 | 7.69 | 5.59–7.69 |
| 4A powder in humid argon | 14.65 | 16.12 | 26.58 | 11.93 | 3.35–12.56 |
| 5A film in humid air | 5.35 | 5.56 | 5.56 | 0.21 | 0.00–0.21 |

The first transfer forecast required two eligible films and at least one spread above 3.6 min. Only the 5A film was eligible. The 4A film did not give a sufficient positive rise between bookends. The 6A, 7A and 8A film panels lack a marked transient hydrate. The planned 9A panel is absent. The fresh argon transfer met the 3.6 min primary criterion. Its narrow strip with 3.6 min persistence gave 3.35 min, below two nominal scans.

A planted color ramp with 4 min between crossings agreed with the specified crossing times within one picture row. A flat control gave no crossing. For both powders, fixed intensity cuts gave a spread above 7 min. For each of 108 possible grid starts at one-second increments, subsampling the contours at the nominal 1.8 min cadence and requiring two positive visits still gave separation above one scan in both powders. The ranges were 5.4–9.0 min in air and 10.8–16.2 min in argon. In the 5A film the range was 0–1.8 min. An independently coded interval check recovered the three main crossing times.

## Limits and physical test

The cuts define first detection in the plotted acquisition. The figures may smooth, interpolate or clip intensities. The original diffraction values and angle visit timestamps were unavailable. The two powder results are separate runs in different gases and give no estimate of a gas effect. The extraction ranges describe sensitivity within the shown records. Picture rows do not supply independent information about uncertainty across specimens. The assay gives no phase nucleation time and tests no ordering of two different phases. An order claimed from two peaks only a few scans apart should be tested across the cuts and with their individual visit times.

A follow-up experiment would record angle-dependent visit times and whole-pattern reference exposures on independent 4A powder specimens in each gas. Use a calibrated weak-peak injection or a stable standard to choose cuts by false-alarm rate before reading onset results. A hypothesis is that a threshold change at fixed angular cadence shifts the hydrate detection by more than 1.8 min even when a simultaneous detector removes the sweep offset. Simultaneous reference onsets within one scan across cuts would falsify that transfer.

## Reproduce

Download the publisher Figure 2 PNG and supplement PDF from [the source record](files/source.md). Run `bash files/replay.sh FIG2.png SUPPLEMENT.pdf OUTPUT_DIRECTORY` from the package directory. It uses Python 3, Poppler `pdfimages`, ImageMagick `convert` and the stated Linux resource controls. The script checks source hashes and compares the four summary reports. Use `MATERIAL4_CPU` to select one assigned CPU if CPU 0 is unavailable. The images are obtained from the publisher and are outside this package.

Codex generated the analysis and writing. The responsible SCI pilot role is **material-4**. The reproduction is an author check.
