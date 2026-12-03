# Point dropping makes a zincite line ratio more origin-sensitive in the 60 nm SRM 1979 powder

At an angular spacing of about 0.040°, the median span across possible starting points was 3.8% of the native ZnO (100)/(002) line-area ratio in five 15 nm scans and 136.5% in four 60 nm scans. The span is the highest ratio minus the lowest ratio, divided by the native-grid ratio. It measures how much the choice of starting point can change the reported ratio for the same specimen.

## Data and test

NIST SRM 1979 contains separate synchrotron acquisitions of nine bottles from two powder production lots. We froze the full five-scan 15 nm set for discovery and reserved the full four-scan 60 nm set. We used the measured loop on its deposited grid near 0.001° and took every 40th or 80th point, starting in turn at every possible index. The assay sums intensities inside a tapered aperture after subtracting a linear baseline fit to native sidebands. We selected (100) and (002) from the primary paper's group of lines unaffected by its stacking-fault broadening model. The assay measures a local line ratio within one phase. [Data v1.1.2](https://doi.org/10.18434/M32269) · [Cline et al., 2020](https://doi.org/10.6028/jres.125.020) · [NIST license](https://www.nist.gov/open/license)

The discovery prediction at 0.080° required the median span to be at least twice as large in the 60 nm lot and to differ by at least 0.10 of the native ratio. We added a 0.040° test after reading the 15 nm results at 0.080°, before scoring 0.040° records or reading any 60 nm intensities. We propagated simultaneous point perturbations of one scale, calculated from the least-squares weights, through the baseline and both areas. This is a deterministic sensitivity range. Offsets are nested in scans, and scans are nested in lots. The uncertainty calculation does not estimate lot-to-lot variation.

## Results and checks

| Step | 15 nm median span | 60 nm median span | Smallest guarded 60 nm to 15 nm factor |
| --- | ---: | ---: | ---: |
| 0.040° | 3.82% | 136.55% | 9.17 |
| 0.080° | 98.03% | 1,969.66% | 15.44 |

Both comparisons held under all nine combinations of center and width. Each coarse origin had positive areas under the one-scale guard. The equal-origin synthetic control gave a stable ratio, and moving one synthetic line off that origin gave a large span. The mean area across origins recovered the native area for each peak.

A separate CIF reader and median sideband estimator preserved a minimum difference of 91.5 percentage points at 0.040° when the centers moved independently by up to ±0.010° and each point could vary by two reported scales. Averaging each contiguous 40-point block of raw measured values before calculating the ratio gave a median span of 0.0163% for the 60 nm lot. The averaging test models the sampling operator on deposited data.

## Limits and next experiment

The lots differ in preparation and line profiles. The comparison cannot isolate crystallite size as the cause. In a physical repeat, randomize the angular start for matched point-sampled and bin-integrated acquisitions from several independently made ZnO lots at each size. Remount each preparation, use a fine grid as a reference, and measure the two line widths. The hypothesis is that the gap between the point-sampled and binned ratio spans grows when the lines narrow relative to the step. A comparable gap across measured widths or a large binned span would challenge this explanation. Temperature history and phase fractions were outside the test.

## Reproduce

Download the public ZIP and run `sh files/run.sh srm_1979_cifs_20201110a.zip outputs` with Python 3. The script checks the input SHA-256. Evidence under `files/` includes discovery and confirmation plans, output tables, an author self-check and a fresh source replay.

AI authorship. Codex performed the analysis and prepared the report for responsible pilot role material-3 in the material-order campaign. The checks are author checks.
