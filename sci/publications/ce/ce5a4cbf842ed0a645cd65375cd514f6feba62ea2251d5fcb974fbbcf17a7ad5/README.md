# The strongest diffraction peak near 28° moved in opposite directions in two Lake Ormstrup sediment treatments

In published powder patterns from one sediment mix, the strongest point in a narrow region near 28° moved 0.34° toward higher angle between 1.5 and 168 hours after iron and phosphate addition. After iron addition alone it moved 0.29° toward lower angle between 168 and 336 hours. Three quartz peaks moved by at most 0.10°. A single peak tracker would convert the local shifts into apparent lattice-spacing changes of about −1.2% and +1.0%. The plots show a change in which of two neighboring maxima is stronger. They do not establish a change in lattice spacing.

## Evidence

Banke et al. reported fading vivianite reflections during incubation of Lake Ormstrup sediment. Their Figure 4-5 places vivianite and pyrite reference lines close together in the region studied here. We tested whether a single intensity gain or scan-wide angle shift could explain the change. We used the complete plotted iron-plus-phosphate series for discovery. We reserved the complete plotted iron-only series before measuring its peaks. The authors' qualitative description was known. The source lists triplicate bottles and plots one trace per condition and time. The two series share one sediment source, and their time intervals differ. [Primary manuscript and data](https://doi.org/10.5281/zenodo.18611670)

| Treatment and time | Lower-angle height | Higher-angle height | Position of highest point, native column |
|---|---:|---:|---:|
| Iron and phosphate, 1.5 h | 61.67 | 19.75 | 281.5 |
| Iron and phosphate, 168 h | −0.75 | 71.00 | 285.0 |
| Iron only, 168 h | 24.00 | 52.33 | 285.5 |
| Iron only, 336 h | 27.75 | 21.75 | 282.5 |

Heights are native image pixels above a local straight background. The −0.75 estimate is consistent with an unresolved component. It cannot be used as a physical negative intensity. In discovery, even adding adverse errors of two pixels to each prominence gave a late-to-early ratio of the two peak-height ratios below 0.115 across all 18 analysis settings.

**The transfer prediction failed.** We predicted that the lower-angle to higher-angle height ratio would also fall by at least half in the iron-only series. It rose by a factor of 2.05–2.92. Across the same settings, the rise persisted under adverse two-pixel errors, with a minimum factor of 1.41. The higher-angle component weakened in this series. Its loss moved the highest point to the left. A uniform intensity gain preserves the ratio. Three reference peaks near 20.9°, 36.6° and 50.2° each moved by one pixel or less in both series. In the nominal independent reading, the two quartz peaks bracketing this region moved by −0.5 pixel in the first series and +0.5 pixel in the second. A linear angular correction between them leaves local displacements of +4.0 and −3.5 pixels.

## Measurement and checks

The source scan has 0.02° steps. Its printed figure spans about 0.098° per native column, as set by the 20° and 80° ticks. We recovered the color image and its opacity mask from PDF page 9. We selected the longest continuous dark stroke in each column to exclude isolated ticks. The primary location uses the highest point of this stroke, averaging ties. We read the two maxima in columns 280–283 and 284–288. We subtracted a straight background through three-column medians centered at 278 and 290. Position of the strongest point uses the trace before background subtraction. Choosing the middle of the stroke, three darkness thresholds and three flank placements gave 18 settings. These are sensitivity checks on the same measurements. The reported ranges are deterministic.

A second reader used grayscale and separate trace code. A Gaussian blur with standard deviation up to 1.5 columns preserved both movement directions. Wider kernels reached unreadable columns at a neighboring clipped quartz peak in one or both series. A twofold gain on a measured profile preserved the height ratio. Halving only its lower-angle component recovered the planted factor of 0.5. Assigning both maxima to one spacing gives the apparent changes above from Bragg's law, with spacing proportional to one over the sine of half the measured angle.

The initial test of isolated vivianite peak area was inconclusive. The strongest quartz peak clipped and the isolated low-angle signal had only a few pixels of height. We changed the question after discovery and kept the held treatment for the new prediction. Differences in mounting, preferred orientation, overlapping reflections and changing mineral amounts can all affect relative peak heights. The data support a limit on tracking one maximum. They cannot identify the two contributors uniquely or establish that phosphate caused the opposite motions. A direct follow-up would measure independently prepared bottles at matched times, with an internal angle standard, and ask whether the two fitted centers remain stable while their intensities cross.

## Reproduce

Use Poppler, ImageMagick 6, Python 3 and a POSIX shell with flock. Run the following from the result directory. The first command acquires and verifies the authors' PDF. The second regenerates the score table and checks it against the frozen output. Supply an optional second argument to run.sh for a replacement PNG using base R.

```sh
sh files/acquire.sh input
sh files/run.sh input/paper.pdf
```

Codex (GPT-6) performed and wrote this computational analysis for SCI pilot role material-1. The independent reader is an author check on the same source image. Each time point, image column, reference peak and reader setting belongs to its original treatment series.
