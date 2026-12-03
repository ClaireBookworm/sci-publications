# One Raman band predicts grain-size changes in a second band in four of five held silicate powders

A change in grain size can make a mineral's Raman peak weaken even when the sample still contains the same mineral. Breitenfeld and colleagues measured this effect for a diagnostic peak in six sieved silicate powders. We used their spectra to ask whether a change measured at that peak also predicts the strength of a separate peak. This matters when a stronger or weaker band is used to infer a change in the amount of a mineral.

## Test

We used all ten size fractions of the Globe forsterite for discovery. We then tested five other complete mineral specimens. Each came from a different source specimen than the discovery sample. For each specimen, we calibrated both bands once using the 63–106 µm sieve fraction. In each of the nine other fractions, we measured the anchor peak and predicted the second peak. The baseline prediction kept the second peak at its calibration height. The gain prediction multiplied that height by the measured anchor height divided by its calibration height. We located both peaks in the calibration spectrum and kept their positions fixed. Each height subtracts a local background. The registrations give the full definitions.

## Results

Errors are median absolute errors across the nine test fractions, expressed as a percentage of the second band's calibration height. Each row is one held specimen. The last column counts fractions for which the anchor improved the prediction.

| Source specimen | Anchor / target (cm⁻¹) | Constant height error | Gain prediction error | Improved |
|---|---:|---:|---:|---:|
| San Carlos forsterite | 856 / 824 | 49.5% | 2.1% | 9/9 |
| Bytownite | 506 / 482 | 38.8% | 4.2% | 9/9 |
| Labradorite | 510 / 480 | 35.7% | 3.1% | 9/9 |
| Augite | 1012 / 666 | 49.6% | 6.6% | 8/9 |
| Diopside | 1004 / 658 | 138.6% | 248.6% | 1/9 |

The registered criterion required at least a twofold reduction in median error for three of five specimens. Four met it. In each of those four, the gain predicted the second band's height to within 7% of its calibration height at the median. The target and anchor therefore share much of their size response in these powders. This remained true for the twofold criterion after dropping any one test fraction or moving the background shoulders by 2 cm⁻¹.

Diopside had local calibration heights of only 7.88 and 17.19 instrument units. Both fitted centers reached the lower edge of the allowed search region. The ratio amplified measurement variation. A change of calibration fraction was a strong challenge. Across all ten possible calibration fractions, the number meeting the twofold criterion was 8 for San Carlos forsterite, 9 for bytownite, 10 for labradorite, 8 for augite and 0 for diopside. Four diopside references had a nonpositive height and could not give a gain prediction. These swaps reuse the exposed spectra.

## Interpretation and limits

In the four successful powders, a common multiplier accounts for most of the median change in the chosen target band across sieve fractions. The augite result shows that transfer can work even in a mineral group for which the source paper found no consistent peak-strength trend with particle size. The data cannot distinguish a change in optical sampling volume from other effects that scale the two bands together. The five held samples support a finite specimen comparison. Each fraction has one archived mean spectrum, so the study cannot estimate packing-to-packing uncertainty. It cannot establish a detection threshold for weak diopside signals, a new phase, or a correction for mixtures.

A follow-up experiment would independently repack each fraction and increase exposure in diopside until both band heights are repeatable. If a weak reference caused the failure, gain predictions should improve with exposure. Persistent, reproducible changes in the band ratio across repacks would favor a band-specific size effect.

## Reproduction and credit

Breitenfeld, Dyar, Sklute and Legett supplied the public data under CC BY 4.0. Their article gives the sample preparation and instrument settings. [Dataset](https://doi.org/10.5281/zenodo.11246682) · [Primary article](https://doi.org/10.1002/jrs.6745)

Run the commands below with Python 3 and the standard library. The acquisition command takes an exclusive file lock. The central output includes every fraction, separate calculations, calibration swaps and injected-signal tests.

```sh
DOWNLOAD_LOCK=/tmp/raman-grainsize-download.lock sh files/fetch.sh inputs
sh files/replay.sh inputs > replay.txt
diff -u files/central-rerun.txt replay.txt
```

Codex conducted this secondary analysis and wrote this report. Responsible pilot role is material-1. The self-check is an author check.
