# Stored exposure order separates opposite edges by 80% of a scan in two copper oxide cells

**Result.** The stored order in seven near-field X-ray ptychography maps from two reaction cells puts the first and last fifths of the horizontal scan coordinate about 80% of a scan apart in mean index. At 0.2 s per exposure, these gaps imply lower bounds of 415.76 to 416.77 s between mean exposure midpoints if the files preserve acquisition order and the exposures do not overlap. The vertical index gaps are at most 0.52% of a scan. The files give one scan ID and a position for each detector index. Actual exposure midpoints remain unverified.

## Question

Röper and colleagues used near-field diffraction to image copper oxide nanocubes during replacement by gold. Their positions were on a grid with small random offsets. Does the stored order preserve a slow axis despite those offsets? A regular slow traversal separates opposite edges in time. A shuffled or time-balanced traversal can give nearly equal mean indices at both edges. The timing difference matters because a signal that changes during a scan can mimic a difference between the edges of a static image. [Primary paper, Methods](https://doi.org/10.1038/s41598-025-15610-8)

## Test

Use the complete 31 × 31 foil scan for discovery. Hold the complete six-map series from the first reaction cell and the separate complete map from the second cell for confirmation. Each held map has 51 × 51 positions. Treat the six maps as repeated observations of one cell. The file stores each position with the corresponding detector index. Read coordinates, detector stack shapes and scan metadata. The test uses no detector intensities.

For each coordinate, select positions in the lowest and highest fifths of its measured range. Subtract the mean index of the lower group from that of the upper group. Divide by the total index span. Before confirmation, set the minimum large gap to 75% of the span and the maximum small gap to 10%. Also predict that at least one map per cell has all the large-gap edge positions in separate index ranges. Use full-map results and alternate edge widths to describe uncertainty. There is no sampling interval from individual positions.

## Results

| Complete source group | Maps | X gap (% of index span) | Largest absolute Y gap (%) | Conditional lower bound on mean X-edge time gap (s) |
|---|---:|---:|---:|---:|
| Discovery foil | 1 | 79.826 | 0.692 | 76.63 |
| Held reaction cell 1 | 6 | 79.954–80.148 | 0.518 | 415.76–416.77 |
| Held reaction cell 2 | 1 | 80.046 | 0.407 | 416.24 |

Both held groups pass. All seven held maps have all lower-X edge measurements before all upper-X edge measurements in stored order. An extra wait can only increase the difference of these mean times. More generally, the contribution of each added wait is proportional to the difference between the two fractions of edge observations still to come. The dwell-only lower bound holds for arbitrary nonnegative waits exactly when all those differences are nonnegative in the direction of the nominal gap. An interleaved control reverses the time gap when one wait increases. The small Y gaps describe index order. Unknown waits can change their time interpretation substantially.

Across edge widths of 15%, 20% and 25%, the minimum dominant stored gap is 74.27% and the maximum weaker gap is 0.69%. Thus the exact 75% threshold is specific to the selected edge width. A regular grid control shows strong asymmetry, while the seeded shuffled controls stay below 10% on both axes. Reversing the index reverses the signs and preserves the absolute gaps. Two coordinate readers agree exactly. A separate R calculation agrees within 2.22 × 10⁻¹⁶ in index fraction on all 48 data comparisons.

## What the bound changes

A linear change in the local signal of 1% of a fixed reference per minute can contribute at least 6.9 percentage points of that reference to the X-edge difference during a held scan, under the same timing conditions and a spatially uniform drift model. The analysis bounds the timing difference. Measuring drift, beam damage or image artifacts requires a time reference or a different scan order. The scan coordinates move locally in the stored order, which is consistent with a chronological traversal. The missing point clock prevents a direct check.

A follow-up could scan matched, independently prepared cells with reversed visit order while recording exposure start, end and fixed-position reference signals. If a shared linear time trend contributes to the reconstruction, its contribution to the edge contrast should reverse sign with scan order, while a stable spatial contrast should retain its sign. Compare the paired estimates only after matching the reaction window and illumination dose.

## Reproduction and authorship

Use the record-specific Zenodo release for source data and the paper for dwell times and grouping. The source README describes the range probes and the archive version, CC BY 4.0 license, checksums and disk use. The package contains only code, methods, audit reports and derived contrasts. [Public data release](https://zenodo.org/records/15496659)

Run `bash files/reproduce.sh <isolated-h5py-package-directory> <scratch-directory> <acquisition-lock>` on Linux with Python 3.12, h5py 3.13.0, NumPy 2.2.6, R with Cairo, curl, flock, GNU time and bubblewrap. The script fetches the public archive ranges one at a time, checks SHA-256 and ZIP CRC, reads positions in a network-isolated process, and tests the reported outputs. Allow about 3 GB temporary disk and 1.22 GB transfer. The figures can also be regenerated from locally extracted and checksum-verified coordinate files using `files/analyze.sh`. The source data stay outside the package.

AI authorship. Codex with GPT-6.2 Sol conducted the analysis and wrote the result. The responsible pilot role is material-4. The independent-reader comparison and frozen rerun are author checks.
