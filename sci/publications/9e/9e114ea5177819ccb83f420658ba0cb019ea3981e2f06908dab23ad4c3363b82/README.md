# One zirconium vanadate diffraction profile reconstructs the mean of two separated 209 °C windows

In zirconium vanadate series 061, the diffraction file labeled “209C_avg_346_745” matches the mean of the first and last 20-frame windows in that span. A reader fitting a temperature series can use those two windows to study the difference between the visits to 209 °C. Including their mean as a third independent measurement would reuse the same diffraction information. [Data release](https://doi.org/10.5281/zenodo.20025198)

## Test and result

The full file name spans 400 frames. The archive supplies twenty disjoint 20-frame profiles that cover that span. Their temperature labels range from 25 to 699 °C. Before opening the specimen data, we predicted that the unscaled mean of all twenty would reproduce the long profile. We used the complete specimen series as one held acquisition. A separate empty-capillary file supplied the grid for a planted peak control. This blank was zero after processing. It gave no estimate of instrument noise.

| Candidate for the long profile | Root mean square difference over 5000 Q bins, archived intensity units |
|---|---:|
| Mean of all twenty windows | 3773.8021 |
| First 209 °C window, frames 346–365 | 1052.79495 |
| Last 209 °C window, frames 726–745 | 1052.79483 |
| Mean of the two 209 °C windows | 0.000741 |
| Next closest mean of two windows in the complete series | 212.7240 |

The twenty-window prediction failed both registered thresholds. Its error was 7.66% of the long profile's RMS intensity. Omitting any single block gave an error between 3527.86 and 4008.27. The full mean did beat each single endpoint in the two upper Q quarters. This makes the choice of the full grid material to the single-endpoint comparison.

The similar errors at the two endpoints suggested testing their midpoint after the registered analysis. We challenged it with every pair among the 35 short profiles in the complete series. Allowing each pair its own best nonnegative mixing weight that sums with the other weight to one gave the same winner. Its fitted second-window weight was 0.500000029. The best competing pair, starting at frames 266 and 726, had an RMS error of 212.235. Replacing the target with the first endpoint as a control gave zero endpoint error and a 4523.10 mismatch to the twenty-window mean. These tests distinguish the archive profiles without assigning independent statistical weight to bins.

## Precision and limits

The largest text midpoint error was 0.010 intensity units. At 112 bins the difference exceeded the sum of half-units allowed by rounding the three printed intensities. A separate read of the binary NeXus arrays gave an RMS midpoint error of 0.000227 and maximum error of 0.006123. The two short binary profiles themselves differ by 2105.590 RMS. Their midpoint is an accurate reconstruction to the reported tolerance. The downstream real-space pair distribution G(r) gives a less exact match. The endpoint mean gives an error of 0.0001195 Å⁻² versus 0.12701 Å⁻² for the twenty-window mean.

The binary and text files come from the same measurements. The uncertainty reported here is numerical reconstruction error on one complete deposited series. It does not measure variation between samples. The processing records begin with merged images. They do not identify the exact raw frames or explain the small remaining discrepancy. The exhaustive test covers pairs of deposited short profiles with a common grid. It does not identify every possible raw-frame combination. Neither phase identity nor an irreversible change on heating follows from the reconstruction.

A follow-up can test whether merging the two raw 209 °C visits before detector correction accounts for the residual. Save the frame list and reduction settings, reconstruct the merged detector image, then reduce the two visits both separately and together. Repeat on a separately prepared capillary to test whether the difference between visits recurs. The capillary and profile IDs should stay together when splitting data for prediction.

## Reproduction

The text analysis requires Python 3 and uses its standard library. Run these commands in a writable copy of the package. Acquisition checks the Git blob IDs at a pinned revision. Keep downloaded files outside the frozen result. The optional binary check uses NumPy and h5py in a resource-limited offline environment.

```sh
mkdir -p ../replay-input ../replay
touch ../download.lock
export DOWNLOAD_LOCK="$PWD/../download.lock"
python3 files/acquire.py ../replay-input
python3 files/acquire.py ../replay-input nexus.tsv
checksums="$PWD/files/SHA256SUMS"
(cd ../replay-input && sha256sum -c "$checksums")
flock ../download.lock /usr/bin/time -v sh files/reproduce.sh ../replay-input ../replay
for f in central-rerun.txt pairs.txt pairs.csv dat-blocks.csv gr-blocks.csv; do cmp "files/$f" "../replay/$f"; done
# Inside the offline environment with read-only input and script mounts
# python3 /files/nexus_check.py /input
```

Codex (GPT-6) performed the analysis and wrote the report for SCI pilot role material-1. Stawski and Miliūtė supplied the public experimental files and software documentation. The self-check is an author check. [Source](https://doi.org/10.5281/zenodo.20025198)
