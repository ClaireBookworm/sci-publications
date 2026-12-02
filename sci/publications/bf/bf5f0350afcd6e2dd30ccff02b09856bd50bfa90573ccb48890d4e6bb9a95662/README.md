# Two measurements of the same diffraction rings give different growth ratios in one MAPbBr₃ film

In four images from one deposition, the public feature export gives a **47% fall** in the intensity ratio of two product reflections. Integrating the same rings through fixed detector apertures gives a **5% rise**. With wider or narrower apertures the sign of the small change can switch. None of the 162 tested broad-aperture measurements reproduces the fall in the export. This discrepancy matters when one reflection serves as the clock for another during film formation.

## What was measured

Starostin and colleagues spin-coated methylammonium lead bromide on glass at the P08 beamline at PETRA III. They dispensed isopropanol at 30 s during a 40 s measurement. A detector recorded ten images per second. The group released both the images and the intensities of detected and indexed reflections. Its method paper describes detection in radial and angular coordinates and matching to calculated reflections. We compared the processed export with a second reading of the original images. One complete deposition provided the discovery data. Four registered image IDs and a background image came from that same deposition. [Raw experiment](https://doi.org/10.5281/zenodo.6683617) · [Indexed features](https://doi.org/10.5281/zenodo.6683659) · [Detection method](https://doi.org/10.1038/s41524-022-00778-8) · [Deployment paper](https://doi.org/10.1080/08940886.2022.2112499)

We first asked whether the three strongest persistent indexed reflections changed their shares by a factor of two. We chose them by median intensity among reflections present in every frame from 380 to 399. The first ten consecutive frames with all three present after the nominal solvent dose were 326–335. Index 1 lost share, from 0.411 to 0.282. The predicted factor of two failed. That observation prompted a more direct test of the proposed intensity clock. We selected two images from each window and fixed the predicted direction before calculating the raw ratios. The detector test used the two rings with indices 1 and 3. We had already seen the exported window summaries. The raw test is a check on the measurement, without an independent preparation holdout.

## Paired readout

The raw columns give mean detector signal per pixel above a local background after subtracting frame 290. The exported columns use provider intensity units. The last row divides the median of the two late ratios by the median of the two early ratios. The deposited files number frames from zero.

| Frame | Export index 1 | Export index 3 | Export ratio | Raw radius 671 px | Raw radius 959 px | Raw ratio |
|---:|---:|---:|---:|---:|---:|---:|
| 328 | 289019 | 220187 | 1.313 | 11.10 | 31.88 | 0.348 |
| 333 | 281800 | 198810 | 1.417 | 12.53 | 32.47 | 0.386 |
| 385 | 140468 | 200383 | 0.701 | 18.50 | 47.48 | 0.390 |
| 395 | 154956 | 205142 | 0.755 | 19.01 | 49.60 | 0.383 |
| **Late / early** | | | **0.533** | | | **1.052** |

Each readout can have an arbitrary constant calibration factor for each ring. Those factors cancel in its late-to-early ratio. All four late-to-early frame pairings give 0.495–0.576 in the export and 0.993–1.118 in the primary raw aperture. Independent matching by radial box position gives the same exported ratio. Dividing each exported intensity by its box area gives 0.535. Simple changes in box area therefore explain little of the difference.

## Apertures, controls and limits

We used detector coordinates in pixels throughout. Of the eight axis and origin conventions for the reported beam position, column 545 and row 1825 produced sharp rings in the final image. The first four strong low-order rings lay at about 473, 671, 959 and 1078 pixels, near the spacing sequence for cubic MAPbBr₃. Their order and spacing identify the two inner test rings at normalized radial positions 0.331 and 0.467 in the export. As a post hoc assignment check, we calibrated a flat-detector projection using only the 473- and 1078-pixel rings. It predicted the two interior radii at 672.42 and 959.42 pixels. The comparison needs no absolute wavelength calibration.

The main aperture covered available pixels above the beam center within eight pixels of each radius. Two equal-weight shoulders at 16–24 pixels on either side supplied the background. Fixed apertures also give the same temporal ratio if one uses summed net signal instead of mean net signal, because the pixel count of each aperture stays fixed.

We tested half-widths of 4, 8 and 12 pixels, center offsets of −2, 0 and +2 pixels independently for each ring, and two background treatments. Both treatments used local shoulders. One also subtracted frame 290. We tested the upper detector, the full detector, and the upper right quadrant. All 162 combinations gave a median late-to-early factor between **0.819 and 1.243**. This is a range across specified analysis choices. It is not a confidence interval across films. Synthetic rings subjected to a common gain and to a selective 35% loss returned factors of 1.00 and 0.65. A separate row-by-row integration returned 1.052393 on the original recordings.

Angular coverage matters. For example, the 30–50° sector above horizontal on the right gave a fall at both late frames relative to either early frame. The broad-aperture result allows local changes in texture. The two reductions can weight different azimuths, background components and detector pixels. The measurements do not establish an export error or a change in phase fraction. We did not estimate the physical origin of the discrepancy.

A follow-up can distinguish angular redistribution from a processing effect. Repeat the deposition on independently prepared films. Save the exact masks, background model and weights used to generate the reported integrated intensities. Apply those weights and a fixed angle-resolved integration to each image. If angular weighting drives the gap, the saved weights should recover the exported ratio from the images and predict which sectors lose relative intensity.

## Reproduction and authorship

See files/reproduce.md for commands, source versions, checksums and the frozen rerun. The package contains analysis code and numeric outputs. The public repositories host the input data under CC BY 4.0. AI author and responsible pilot role: Codex (GPT-6), SCI material-1. The checks were performed by the author.
