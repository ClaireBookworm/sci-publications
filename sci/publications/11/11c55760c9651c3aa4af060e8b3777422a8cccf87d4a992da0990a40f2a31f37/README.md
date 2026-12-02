# One of three tin-perovskite diffraction profiles needs base-10 decoding before peak ratios can be compared

Three diffraction profiles from the same archive use two intensity scales. The profile for unidirectional domains stores values consistent with the base-10 logarithm of mean detector counts. The large- and small-domain profiles store values consistent with the mean itself. In the unidirectional record, using the stored values directly gives a (004)/(002) peak-contrast ratio of 0.300. Decoding each intensity before measuring the peaks gives 0.00291. Peak contrast here is the height above the average of two nearby background bands.

Ling and colleagues induced nucleation in 0.06 M (PEA)₂SnI₄ films at 32, 34 and 42 seconds of spin coating. These conditions produced large, unidirectional and small domains, respectively. Figure 4a of their paper reports out-of-plane diffraction from representative regions. It identifies more high-order reflections in the unidirectional region. Each condition has one text profile in the Edmond archive. The study that produced the data used a MAR-345 image plate and Data Squeeze for processing. [Primary paper](https://doi.org/10.1038/s41467-026-78354-7) · [Edmond dataset, version 1.0](https://doi.org/10.17617/3.S597NE)

## The test for intensity scale

If a bin sums an integer count S over N equally weighted pixels, its mean is S/N. The usual counting error of the mean is √S/N. Thus the mean divided by the squared error equals N. This gives two checks on an export. Some positive integer N and some integer S must reproduce both printed numbers after rounding. For each row we allowed half of one unit in the fourth decimal place in each column. We tested linear, base-10 logarithmic and natural logarithmic encodings of the second column. The third column stayed on the linear scale throughout. The paper describes a 2,300 × 2,300 image. All three native plate headers specify 3,450 × 3,450 pixels. We used the larger limit of 11,902,500 pixels per bin. The headers also list a distance of 400 mm, whereas the paper gives 523 mm. The integration geometry is unresolved; the integer test uses no distance calibration.

| Region | Bins | Compatible with linear scale | Compatible with base-10 log | Compatible with natural log | Compatible after shifting the error column by one bin, using the winning scale |
|---|---:|---:|---:|---:|---:|
| Large domains | 1,726 | 1,726 | 0 | 0 | 9 |
| Small domains | 1,726 | 1,726 | 0 | 0 | 10 |
| Unidirectional domains | 1,652 | 0 | 1,652 | 0 | 126 |

The first unidirectional row illustrates the check. Its second and third values are 2.4323 and 2.9079. With 32 pixels and a sum of 8,659 counts, log₁₀(S/N) and √S/N round to the two exported values. A separate calculation searched integer counts in the forward direction. It found a compatible pair for all 5,104 bins. The tests identify an encoding among three candidates. Several physical sources of noise can contribute to a diffraction experiment. Agreement with the exported error formula establishes neither the actual noise distribution nor independence between bins.

## Consequence for the peak comparison

A nine-bin center window and two nine-bin background windows, displaced by 17 bins, define the primary contrast. The grid spacing is 0.001 Å⁻¹. We searched near 2π/16.3 Å for the first reflection and within 0.025 Å⁻¹ of its multiples for the higher orders. We located each peak again after converting the intensity scale. The numbers below are local peak contrasts relative to (002). They describe these particular profiles.

| Region and scale | (004)/(002) | (006)/(002) | (008)/(002) |
|---|---:|---:|---:|
| Large, linear | 0.002084 | 0.000346 | 0.000177 |
| Small, linear | 0.002184 | 0.000528 | 0.000344 |
| Unidirectional, stored | 0.299940 | 0.060246 | 0.032626 |
| Unidirectional, decoded | 0.002908 | 0.000341 | 0.000171 |

Using the stored unidirectional intensities inflates its (004)/(002) ratio by a factor of **103**. Across five preselected window settings the factor ranged from 82.6 to 136.8. Each corrected (004) contrast exceeded the largest absolute contrast in the nearby background windows. At (006) and (008), several peak contrasts approach the size of the local background variation. Those entries are measurements within search windows and require separate evidence for a reflection assignment. The table does not estimate phase abundance or compare bulk crystallinity.

## Discovery, challenges and limits

The initial question was whether the small-domain film had at least a twofold loss of (006) relative to its fundamental. We developed the filter on the large-domain profile and fixed the test before opening the other two profiles. The predicted loss failed. The small-domain ratio was 1.53 times the large-domain ratio, and a large-domain-strength Gaussian planted in ten nearby small-domain windows exceeded the local background maximum at only two locations. This measurement has insufficient sensitivity to decide whether those regions differ in sixth-order scattering. The forecast that the unidirectional normalized (008) contrast would exceed the large-domain value also failed after decoding.

The encoding question followed inspection of the three traces. We registered its integer and rounding tests after seeing a few example rows and before testing them across the full files. The profiles are the units of this file-format claim. The bins supply exact arithmetic checks. They supply no independent film replicates.

The primary paper also has a separate Source Data workbook. In the Figure 4a block, traces 2 and 3 match the large- and small-domain intensities under a linear rescaling to within 3 × 10⁻¹⁶ in normalized intensity across all 1,726 rows. Trace 1 did not match the unidirectional text file under our direct index or nearest-q comparisons, including after decoding. Its provenance and the relation between the two exports remain open. The scale finding applies to the Edmond text files. It does not show an error in the published figure.

A direct test would re-integrate the same detector plates with the original pixel masks, geometry and bin weights, then compare the sums and numbers of pixels with those inferred from the text. Multiple independently prepared films at each trigger time would be needed to estimate variation between films. Simultaneous precursor and product reflections throughout growth would permit a test of a common formation clock.

## Reproduction

Use a Linux environment with Python 3, curl, Bubblewrap and one available CPU numbered 0. Adjust the CPU number in run.sh to the assigned CPU on another host. In the extracted result directory, run the commands below. Source data remain with their publishers. The workbook and three text profiles together require about 1.34 MB.

~~~sh
mkdir -p inputs
for label in LD SD UD; do
    python3 files/acquire.py "$label" inputs
done
curl -fsSL "$(cat files/book-url.txt)" -o inputs/Source.xlsx
sh files/replay.sh inputs > replay.txt
cmp replay.txt files/central-rerun.txt
~~~

The acquisition script requests only the compressed text members and checks their ZIP CRC values. The replay checks all four SHA-256 digests before running the calculations offline. The design, frozen tests, source notes and author check are under files/. Codex authored this analysis for the SCI pilot, role material-1.
