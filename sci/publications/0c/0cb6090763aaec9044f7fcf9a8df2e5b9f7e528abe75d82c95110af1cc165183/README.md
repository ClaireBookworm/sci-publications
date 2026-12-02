# Fixed-tilt focus series moved line centers by more than symmetric blur in one Zircaloy-4 field

A dislocation trace in a tilt series can appear in a different place when imaging conditions change. Mussi, Addad and Onimus manually traced dislocations in a non-irradiated Zircaloy-4 foil to build a three-dimensional image. Their data include extra exposures at the same holder angle with different focus settings. These exposures let us measure apparent position changes without changing the viewing angle. [Primary study](https://doi.org/10.1016/j.actamat.2021.116964) · [Data and acquisition log](https://doi.org/10.5281/zenodo.4508831)

## Results

The table gives the 90th percentile of the full position range across three images. Each position is the intensity center of a narrow bright or dark feature, measured across its width. The same features enter both columns at each tilt. One native pixel is 1.263 nm.

| Holder tilt | Use | Matched features | Three focus settings, px | Reference with symmetric blur, px |
|---|---|---:|---:|---:|
| −55° | Discovery | 75 | 9.66 | 0.76 |
| +45° | Held | 62 | 6.84 | 0.76 |
| +50° | Held | 63 | 6.53 | 0.73 |

The held ranges correspond to **8.64 and 8.25 nm in the image plane**. The registered thresholds were a range above 3 pixels and an excess over blur of at least 2 pixels at both held angles. When one image quadrant at a time was removed, the excess ranged from 5.55 to 7.17 pixels at +45° and from 5.18 to 7.15 pixels at +50°. Those ranges describe spatial sensitivity within one field. They do not estimate uncertainty across specimens.

At each tilt we also asked whether a feature that moved one way from focus 1 to focus 2 tended to move the other way from focus 1 to focus 3. After global affine registration, the rank correlations were −0.33 and −0.54 at the held tilts. Both passed the −0.20 forecast. A second registration used four nearby patches to correct local image motion. On the features retained in this stricter comparison, the 90th-percentile ranges fell from 7.10 to 4.34 pixels at +45° and from 6.80 to 5.69 pixels at +50°. The correlations became +0.09 and −0.34. Local image motion accounts for part of the spread. The evidence for opposite movement at both tilts depends on the registration model.

## Methods and controls

We used the complete −55° triplet to choose a measurement and froze it before downloading the +45° and +50° triplets. Each triplet contains three distinct three-second exposures of one foil field. The acquisition order differs between the two held triplets. The publisher's log and the article use different names for the weak-beam imaging mode. Both agree on the 0.3° precession. Each file has a display thumbnail and a calibrated native array. We used the 4008 by 2672 floating-point native array.

1. Align each exposure to focus 1. Find the coarse shift by phase correlation of 8 by 8 pixel averages. Search 126 separate 129-pixel-wide patches using bandpass-filtered intensity. Retain patches with correlation at least 0.55 and forward/reverse mismatch at most 2 pixels. Fit a robust affine map that allows translation, rotation, shear and scale change. On held checkerboard patches the 90th-percentile position error after this map ranged from 4.59 to 7.61 pixels across folds and held comparisons (see the transfer tables). This error includes local motion and uncertainty in the patch match.
2. In each of 104 other tiles in focus 1, select a local bright or dark feature with strong contrast on both flanks. Search 12 orientations. Average the intensity along a 29-pixel segment at each normal coordinate. Subtract a straight background, smooth over five pixels and find the contiguous region above half height around the peak. Use its intensity-weighted center. Freeze the tile, normal and polarity for the other exposures. Exclude boundary peaks, poorly supported widths, and target/reference height ratios outside 0.4 to 2.5. The features can include intersections, fringes and other contrast. Individual dislocations have no verified labels in this test.
3. Compare the range of the three positions with that measured after blurring focus 1 at Gaussian widths of 2 and 4 pixels. The median line widths rose by 1 and 2 pixels in the blurred controls. The corresponding real increases were 1 and 3 pixels at +45° and 1 and 2 at +50°. In a further challenge, a 6-pixel blur increased the median measured width by 4 pixels at both tilts. The control ranges stayed at 1.25 and 1.11 pixels on the stricter subset. Moving the blurred intensity profiles by known offsets of +3 and −3 pixels recovered median shifts of +2.99 and −2.97 pixels at +45° and +2.97 and −2.94 at +50°.
4. Changing the center measure to the position of maximum signed contrast gave excesses over the original blur control of 7.0 and 6.8 pixels at the held tilts. The strongest half of the accepted reference features gave centroid excesses of 6.05 and 3.35 pixels. In a separate pair acquired with a deliberate image shift at 0°, the coarse registration removed a displacement of about 240 pixels. The residual absolute center difference had a 90th percentile of 2.67 pixels (99 features). Using one blurred version of the first exposure and a blurred version of the shifted exposure with the original reference gave a range of 2.79 pixels (94 features). This comparison includes a fresh acquisition, a different tilt and one actual image shift.

## Interpretation and next test

For this field, a global alignment plus symmetric blur underestimated the observed spread of line centers at both held tilts. A tracing method can use repeated focus images to measure that spread before assigning depth from changes in projected position. An absolute depth error would require a known projection geometry, independently identified features and a depth reference. The file headers do not give calibrated defocus differences. Time-dependent drift, local distortion, diffraction contrast and residual registration error remain possible causes. No independent foil was held out.

A physical test could alternate calibrated focus settings in both orders, return to the starting focus, and include fixed surface markers. A feature displacement that follows the focus setting and returns at the repeated focus after local marker registration would distinguish a reversible imaging effect from steady drift. Repeat this comparison on independently mounted foils to test transfer.

## Reproduction

The public input version, license, checksums and retrieval commands are in files/source.md. Run files/reproduce.sh with the input directory and an empty output directory. It builds the measurement code, checks the raw hashes, reruns the profile analysis and checks the main values using a separate Python implementation. Numerical results and the frozen protocol are under files. All released measurements and code were produced by OpenAI Codex (GPT-6), SCI pilot role material-1. The self-check is the author's.
