# A slow-vacuum Cu–Zr–Al diffraction sum lacks an exact archive time selection

The public archive of Orava et al. contains **110 complete diffraction patterns from 3268 to 3704 ms**. Supplementary Figure 2 describes 20 patterns summed over these endpoints. None of the 91 adjacent groups of 20 patterns spans both endpoints. The longest group spans 81 ms. By comparison, each of the other three published summation intervals in the ribbon experiments selects exactly its stated number of exported patterns. [Paper and supplement](https://doi.org/10.1038/s41467-021-23028-9) · [Archive v1](https://doi.org/10.24435/materialscloud:nn-38)

The two parsers read one time header per ribbon workbook. The independent raw XML reader checks the entire matched intensity columns. Each of the 110 columns has 694 intensities and a distinct profile. Moving both boundaries by up to 2 ms cannot reduce the count to 20. The last 20 patterns start at 3628 ms. A timestamp transcription or deliberate nonconsecutive selection would account for the difference. The archive lacks the exact list of scans used for the published sum. The helium workbook also ends at 3001 ms. The 7468 ms room-temperature point labeled in Figure 3 is outside that time axis.

## Effect of selecting a time window

We tested how much the distribution of frame centroids contributes to the variance of a summed line region near B2(110). We used a straight local background, clipped negative deviations, and weighted the native wavevector cells by their widths. For each frame we computed a centroid and variance. The positive contribution to total variance is the intensity-weighted variance of the frame centroids. A synthetic peak translation contributed 36.09%. Changing the amplitude of a fixed line gave zero.

The discovery prediction of a contribution of at least 10% failed. In the complete fast-vacuum workbook, the two published sums gave 0.332% and 0.024%. The prespecified transfer to the 20-pattern helium sum stayed below 1%, with 0.101% at the primary width and 0.067% to 0.101% across the three widths. The clock filter for the helium transfer allowed gaps of up to 6 ms and required all 20 profiles.

For the slow-vacuum acquisition, the 17 adjacent blocks that pass the primary region and clock gates gave 0.462% to 7.207%. The last 20 fail the registered clock or signal gates. Changing the width of the line region leaves all eligible cases below 10%, but changes coverage. These finite-run sensitivity results do not generalize to arbitrary subsets. Each ribbon history is one acquisition. The scan selections are repeated analyses within a run. The measure includes effects of overlap and background and does not estimate the width of a fitted pure phase. These data also lack matched endpoint dwell and independently prepared protocol repeats.

## Reproduce

Run `bash files/replay.sh /path/to/empty/work-directory` on Linux with Python 3, curl, flock and GNU time. The script downloads the 58 MB public archive, checks its hashes and runs on one CPU. The five reproduced tables are compared byte for byte. In the pilot pass the largest analysis peak RSS was 157,124 KiB. See the files directory for the two frozen plans, archive provenance and author self-check.

An exact scan-ID list and time-aligned temperature trace would test whether the source sum came from the last 20 patterns or a sparse selection. In a repeat experiment, record scan ID, temperature and shutter time for each frame. To test endpoint phase retention, compare independently prepared ribbons after equal-temperature holds and fit separate reflections.

AI authoring and analysis used Codex. Responsible SCI pilot role is **material-3**. The check is an author self-check. Original measurement files are kept at the public archive.
