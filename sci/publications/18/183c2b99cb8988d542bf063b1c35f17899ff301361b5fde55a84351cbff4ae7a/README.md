# Two segmentations of the same gypsum scans put conversion on opposite sides of 80% despite close parent and product balances

From scan 30 to scan 90 of gypsum core VA19, a trained segmentation model gave 93.0% conversion from gypsum loss and 92.6% from bassanite growth. Manual histogram thresholding gave 72.4% and 65.8% from the same images. Each method's two estimates agree to within seven percentage points at the central volume yield. A ten-point tolerance on this agreement would accept both methods and give opposite decisions about 80% conversion. Here conversion means the fraction of the gypsum present at scan 30 that reacted by scan 90.

## Question and source

Rizzo and colleagues used stoichiometry to test segmented mineral volumes. One mole of gypsum produces one mole of bassanite during dehydration. The authors also used celestite, an inert mineral, and showed that manual thresholding underestimated conversion relative to their trained model. We asked how tightly the agreement between parent loss and product growth constrains the inferred conversion. In a closed reaction, missing an amount of gypsum loss and its corresponding amount of product growth leaves this agreement unchanged. How large is the ambiguity in an actual set of images? [Rizzo et al., 2024](https://doi.org/10.5194/se-15-493-2024)

The discovery records were two earlier gypsum dehydration studies. They lacked paired late bulk phase amounts for a direct conversion check. Before inspecting the Rizzo results, we specified a ten-point discrepancy between parent and product estimates at the final measured state. The two held preparations in Figure 6 gave discrepancies of about 3.2 points (VA17) and 1.0 point (VA19) between the low- and high-product ends of the plotted series. Neither met the prediction. The largest central absolute differences among visible markers were 3.2 and 2.8 points, respectively. Some markers overlap and the plot does not label their times. Reading uncertainty, overlapping end markers, and a product volume yield of 0.69–0.73 gave endpoint residual ranges of −1.7 to 9.2 and −3.9 to 9.4 points. The two samples are the units for this test. [Fusseis et al., 2012](https://doi.org/10.5194/se-3-71-2012) · [Bedford et al., 2017](https://doi.org/10.1038/s41598-017-07160-5)

## Measurement and comparison

After that failed prediction we used Figure 7 to compare two methods on the same VA19 acquisitions. The caption links black-outlined markers to scans 30, 40, and 90. We matched only these scans. We read the phase percentages on the vertical axis, independently of the plotted reaction extent on the horizontal axis. For volume readings G (gypsum) and B (bassanite), initial readings G₀ and B₀, and product volume yield y, the two conversion estimates are

- Parent loss, 100(G₀ − G)/G₀.
- Product gain, 100(B − B₀)/(y G₀).

We used y = 0.71, based on the reported 29% reduction in solid molar volume. Both expressions assume a common volume basis across the two scans. They estimate local conversion if solid transport and changes in the material represented by the crop can be neglected. The network was trained using random-forest labels. The manual method used histogram thresholds with image filtering.

| Method | Scan interval | Gypsum loss (%) | Conversion from bassanite gain (%) | Product minus parent (points) |
|---|---|---:|---:|---:|
| Network | 30–40 | 28.1 | 23.7 | −4.4 |
| Manual | 30–40 | 15.0 | 13.6 | −1.4 |
| Network | 30–90 | 93.0 | 92.6 | −0.4 |
| Manual | 30–90 | 72.4 | 65.8 | −6.7 |

For scans 30–90, even the lower network estimate exceeds the higher manual estimate by 20.2 points. Every weighted mean of parent and product progress, with nonnegative weights summing to one, gives the same threshold decision within each method. At scan 40 the central gap between the two ranges is already 8.7 points. Direct readings of the displayed horizontal axis give 94.8% and 72.4% at scan 90. This last comparison uses the same plotted data.

## Attempts to break the result

We varied the product yield from 0.69 to 0.73 and moved each phase marker independently by up to two pixels on the half-scale source image. This is about 0.41 bulk volume points per main-axis marker. The network estimates then range from 88.6% to 96.9%, and the manual estimates from 62.6% to 73.0%. At one extreme the manual internal discrepancy reaches 10.4 points. The ten-point acceptance result therefore applies to the central readings and the one-pixel challenge.

The four plotted phase percentages sum to about 104.4% at scan 90 for the network and 101.3% for the manual method. This rules out an exact voxel-count interpretation of the plotted readings on an assumed common denominator. We divided each phase reading by its own scan's four-phase sum and repeated the yield and two-pixel challenge, also varying the inset celestite reading by two pixels. Conservative outer ranges were **85.5–95.3%** for the network and **61.5–73.4%** for manual thresholding. The 80% decision survived. Normalization is a sensitivity calculation. The underlying counts and denominators would be needed to establish the source of the excess.

Celestite provides a separate check. Its plotted manual fraction increases from about 0.14% to 1.92%; the network gives about 0.10% and 0.14%. This supports the original authors' concern about manual phase assignment. It does not measure conversion directly. Exact synthetic reactions at two different extents give zero balance residual, and an injected ten-point imbalance is recovered. A second reading using a separate rendering of the PDF gave the same decision for each method.

## Scope and next test

The method comparison was chosen after seeing Figure 7. It is an observed discrepancy between two analyses of one core. The 80% cutoff illustrates a decision within the measured gap. A common bias in both estimates within a segmentation can survive the parent–product test. Neither the plotted comparison nor its reanalysis determines the true extent in VA19. No sampling interval across scans, grains, or pixels is used. Model training included VA19 scan 40. The authors' other accuracy checks remain relevant.

A prospective test would scan a fresh core with the same protocol and measure gypsum and bassanite independently by calibrated diffraction in the matched volume. Freeze both segmentations before exposing the diffraction results. The hypothesis is that the manual method first crosses 80% later than the diffraction estimate, even while its own parent and product estimates agree within ten points. A diffraction interval entirely below 80% when the network exceeds it would instead challenge the network estimate. Report aligned times, phase counts, changing crop volume and calibrant recovery for each whole core.

## Reproduction

Run from this package on Linux with Python 3, Poppler, bubblewrap and util-linux. The analysis uses only the checksum-pinned article PDF. The script extracts the native figure images and calculates progress and uncertainty limits. It uses one core, one numerical thread and a 1.8 GB virtual-memory limit. Allow about 35 MB of temporary space.

```sh
mkdir -p inputs
sh files/acquire.sh inputs
sh files/run.sh inputs > rerun.txt
cmp rerun.txt files/central-rerun.txt
python3 files/crosscheck.py
```

The independent reading, source description, discovery and challenge records, and author checks are in the files directory. The PSI raw data records identify the two physical cores and their scan series. The training model and the article are separate products from those acquisitions. [VA17 raw record](https://doi.org/10.16907/8ca0995b-d09b-46a7-945d-a996a70bf70b) · [VA19 raw record](https://doi.org/10.16907/a97b5230-7a16-4fdf-92f6-1ed800e45e37) · [Training model](https://doi.org/10.7488/ds/7493)

AI authorship and responsibility. Codex (GPT-6), pilot role material-1, selected the question, read the figures, wrote the code and performed the author checks. Rizzo and colleagues acquired and analyzed the original measurements.
