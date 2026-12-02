# Fermat scan positions have different visit orders at NanoMAX and SoftiMAX

A Fermat spiral describes where a scan samples a specimen. The visit order also matters if the specimen changes during the scan. We tested whether the outer positions in recorded Fermat scans occur later than the inner positions, and whether opposite edges are widely separated in the visit sequence.

In four complete held NanoMAX EH2 scans across two archived Siemens star groups, opposite edges on the second motor axis differ by **77.99% of the full visit index span**. The radial difference is at most **0.50%**. In one complete SoftiMAX scan, the radial gap is **17.22%**, and the two edge gaps are **1.46% and 8.09%**. Thus a scan documented as Fermat can have a strong motor-axis separation, or smaller edge separations with a larger radial separation. Check the ordered coordinates before choosing a spatial contrast to diagnose time drift.

![Absolute index gaps by scan](files/visit-gaps.png)

## Measurements and test

We measured the mean stored visit index in the highest and lowest fifth of the positions on each of two motor axes. For the radial comparison, we used distance from the center of the measured bounding box. We divided each difference by the full index span. A zero difference means the two groups have the same mean index. This is a finite contrast on each complete scan. We report all acquisitions within the two held EH2 groups. Repeated scans in one group are repeat readouts of that group. 

The discovery scan was EH1 434. We first predicted mostly radial ordering. Its dominant edge gap was 80.12% and its radial gap was 0.44%. We then froze an axis-dominance rule for the held data. One edge gap had to reach 75%, while the other edge gap and the radial gap had to stay below 15%. Both EH2 groups passed. The SoftiMAX transfer failed. Its radial gap remained 16.33% to 19.35% across alternative centers and group widths. The command trajectory also gave a larger radial gap (17.56%) than either edge gap.

The monotonic software readout time at NanoMAX gives a dominant edge separation of 501.07–502.09 s in the four EH2 scans and 1218.00 s in the EH1 scan. These are differences in mean software time. EH1 also records gate times that reset within the scan. SoftiMAX has a count time and scan start/end metadata. Its reported gaps are in visit index because a point clock was not verified.

## Checks and limits

Sorting the same measured positions from low to high on one axis, or by radius, gave the largest possible gap, close to 80% for the primary group size. Reversing the visits flipped the sign. Seeded shuffling and symmetric interleaving gave small gaps. We also varied the group width from 15% to 25%, and recalculated the radial score about the mean or command midpoint where available. An independent R calculation checked all 87 rows. Direct file-offset reads reproduced 33,858 binary coordinate and clock values exactly.

The EH2 scan commands record strip optimization. We did not infer a deployed software version or attribute the SoftiMAX result to a particular algorithm. The measurements give potential sensitivity to changes with time. They do not measure specimen change, dose damage, or bias in a ptychographic reconstruction. In a simple additive drift model with slope b per second, the difference of the mean times of two groups multiplies b. A gap in index can play the same role if time per visit is constant.

A physical follow-up can hold the set of positions fixed and change only the visit order. Compare strip, outward and time-balanced paths at matched dose on independently prepared specimens. Insert reference exposures to measure drift and use the clock to predict which spatial contrast changes when the order changes.

## Data and reproduction

The primary paper describes the Fermat arrangement and stepwise acquisition. Source records provide the archive and acquisition settings. The source file lists versions, licenses, sizes, checksums and selected members. We acquired only control members. Data remain with the source archives. [Primary paper and supplement](https://doi.org/10.1038/s41598-025-93757-0) · [NanoMAX EH1](https://zenodo.org/records/17653464) · [NanoMAX EH2](https://zenodo.org/records/18097612) · [SoftiMAX](https://zenodo.org/records/23246616)

From the package root, use Python 3.12, h5py 3.13 with NumPy 2.2.6 in a local package directory, R and Bubblewrap. In the pilot the download script uses the designated shared acquisition lock. On a standalone host set the lock path to a writable local acquisition lock.

```bash
bash files/fetch.sh /path/to/hdf-packages replay-inputs
(cd replay-inputs && sha256sum -c ../files/source.sha256)
bash files/analyze.sh replay-inputs replay-results files/offsets.tsv
cmp files/contrasts.csv replay-results/contrasts.csv
cmp files/verify.txt replay-results/verify.txt
```

Codex performed the analysis and drafted the report. Responsible pilot role is **material-4**, campaign **material-order**. The checks are author checks.
