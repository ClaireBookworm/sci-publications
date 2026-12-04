# A rising porosity curve misses the largest pore cluster by at least 31 percentage points in one of two gypsum scans

Can a measured pore fraction tell us how far separate pores have joined during gypsum dehydration? We compared two experiments on Volterra alabaster. They used the same nominal voxel pitch of 1.3 µm. The volume fraction of pores and the fraction of those pores in the largest connected cluster had opposite rankings in two scans.

| Heated core and time | Pore volume / imaged volume | Largest cluster / pore volume |
|---|---:|---:|
| Bedford et al., 255 min, confined | 4.60% | about 81.0% |
| Fusseis et al., 10 min, unconfined | 5.37% | 18.13% |

In the first scan the largest cluster accounted for most of the observed pore space. In the second, no single cluster held even one fifth. A single nondecreasing curve of **total measured porosity** must make an error of at least about **31.4 percentage points** on one of these two reported cluster shares. This rules out, for example, an error tolerance of ten points on both reports. It gives no estimate of flow rate.

## How the bound works

The Fusseis analysis region contained 400 × 600 × 750 voxels. Table 2 gives 5.37% pore space and 1,752,795 voxels in the largest face-connected cluster at 10 min. Division gives 18.134% of pore space in that cluster. The last step of the red curve in their Figure 8 independently reads about 18 points. Bedford et al. report 4.6% pore space and about 81% of it in one cluster at 255 min. Their supplementary Figures 1 and 2 give about 4.67% and 81.15% by graphical reading. The Bedford thesis and article report the same run.

Let e be the maximum error in percentage points. A nondecreasing curve must predict at least 81 − e at the lower porosity and at most 18.134 + e at the higher porosity. Both are possible only if e ≥ 31.433. A constant prediction of 49.567% meets that bound for this pair. Using every Fusseis scan and all five Bedford scans with a published cluster-size distribution gives about 31.5 points from the plotted values. Scans within each core are repeated measurements. The bound is arithmetic on two records and has no sampling confidence interval.

## What can remove or weaken the discrepancy?

- **Initial pores change the order.** Subtracting Fusseis's initial 2.32% from 5.37% leaves 3.05 points of new pore space. If Bedford's starting pore fraction was between 0 and 1%, its increase was 3.60 to 4.60 points. The critical pair is then in rising order. A reference scan can therefore change the inference. Further scans are needed to test prediction from the increase in porosity.
- **Measurement errors have different leverage.** Independent shifts of up to 0.25 points in each total porosity preserve the order. Shifts of 0.385 points toward each other reach a tie. A larger shift can reverse the order. Errors of five points toward each other in the two cluster shares still give a 26.4-point lower bound while the porosity order holds. These are sensitivity tests. They do not bound scanner error. Fusseis's one-voxel erosion and dilation in Figure 6 change total porosity by more than this order margin.
- **The Bedford absolute size axis gives a weaker check.** The final marker on its 255 min cumulative curve reads about 20.5 million µm³. Dividing by the pore volume calculated from 4.6% of a 750³-voxel crop at 1.3 µm gives a share of about 48%, whereas the vertical jump and the authors' text give about 81%. Using 48% reduces the two-scan error floor to about 15 points. Histogram binning, the effective crop and axis calibration need the original component counts. We use the reported normalized share for the 31.4-point claim.
- **The experiments measure different volumes.** Fusseis used a rectangular region just off the cylinder centre and face connectivity after intensity thresholding. Bedford used a cubic crop and a trained segmentation algorithm, with confining pressure 9 MPa and pore pressure 4 MPa. Shape, field of view, initial pore space, boundary contacts and segmentation can all affect the largest cluster. These records cannot isolate a pressure effect or establish the size of a physical material difference.

## Failed chemical test and next experiment

We began with a prediction about the volume left by the conversion of gypsum to bassanite. A 29% solid-volume loss, constant bulk volume and full conversion predict 30.65% porosity for a core starting at 2.32%. Fusseis's last measurement was 24.01%. The 6.64-point gap missed our predeclared ten-point threshold. The independent Bedford work reports 2D grain and surrounding pore areas before pores merge. Its central reported area ratio of 0.71 matches the assumed solid-volume ratio. It lacks independent paired late bulk product and pore volumes for the registered conversion-error test. At the last paired time in Figure 4a, individual grain area ratios span about 0.58–0.70. Projection and the selected grain population prevent conversion of this range into a bulk measurement.

The cluster comparison arose after examining both records. It establishes a counterexample on the reported measurements. A fresh test would use separate cores, a common crop and connectivity rule, and a reference scan for each core. Compare predictions based on total porosity and on its increase from that reference, at the same independently measured product fraction. If initial pore space drives the discrepancy, baseline subtraction should reduce held-core prediction error. A contrast that persists under the same segmentation and reference would motivate testing where new pores form relative to old ones.

## Sources and reproduction

F. Fusseis et al. (2012), Table 2 and Figures 6 and 8. J. Bedford et al. (2017), results, methods and supplementary Figures 1 and 2. Bedford's thesis chapter 3 is a same-source check. [Fusseis article](https://doi.org/10.5194/se-3-71-2012) · [Bedford article and supplement](https://doi.org/10.1038/s41598-017-07160-5) · [Bedford thesis](https://doi.org/10.17638/03009159)

Use Linux with Python 3, curl, Poppler, bubblewrap, util-linux and GNU time. Fetch inputs from the public repositories. The script verifies SHA-256 and runs the PDF reader on one CPU offline. The input files total about 22 MB. On the pilot use the mission download lock.

```sh
mkdir -p input work
flock "${DOWNLOAD_LOCK:-work/download.lock}" sh files/acquire.sh input
flock work/analysis.lock /usr/bin/time -v sh files/run.sh input work > work/replay.txt
cmp work/replay.txt files/central-rerun.txt
python3 files/crosscheck.py
```

AI authorship by Codex (GPT-6), responsible SCI pilot role material-1. The independent arithmetic implementation is an author check.
