# The first and last diffraction patterns miss a strong intermediate signal during zeolite conversion

In a measured conversion of faujasite (FAU) to gismondine (GIS), the 144-hour solid scattered much more strongly near 21.8° than any allowed mixture of the 18- and 192-hour patterns. The ratio of the mean counts in this band to the mean counts across 10–35° was **3.743**. The maximum allowed ratio was **1.540**. A model that matched the wide-band mean would miss at least **58.9%** of the measured band intensity. The last archived pattern is therefore a poor choice of product reference for reconstructing this earlier solid.

## Why the reference matters

Coca López and colleagues used pure reference Raman spectra to track a hydrothermal conversion at 95 °C. They compared their estimates with diffraction measurements on solids withdrawn from the slurry, washed, dried and rehydrated. Our question was whether the first and last **measured diffraction patterns** could supply the two reference shapes. The published Raman model uses different reference inputs. [Primary article](https://doi.org/10.1016/j.cej.2026.177865) · [Data and preparation notes](https://doi.org/10.5281/zenodo.18972297)

The discovery series contained 11 whole patterns from 18 to 192 hours. We first fit the strengths of the two endpoint patterns at 6.26° and 28.03°. We used nonnegative least squares on the mean counts above local linear backgrounds. We then predicted the weaker 12.47° and 21.69° lines. At 120 hours, the fit using 18 and 192 hours underestimated these lines by 82.1% and 83.6% of their respective ranges across 18–144 hours. Changing the later reference to 144 hours reduced these errors to 16.1% and 17.2%. The files give all times and three integration widths. This comparison motivated the following more permissive test.

## An upper bound that allows peak motion

Take a 0.56°-wide band and divide its mean intensity by the mean over 10–35°. For any nonnegative sum of signals, this ratio is a weighted mean of the ratios of the component signals. The weights are proportional to each component's contribution to the wide-band mean. Thus the mixture cannot exceed the largest component ratio.

For each endpoint we divided the **largest** band mean by the **smallest** wide-band mean across allowed shifts. Each band could move independently by one degree, rounded up to the nearest whole bin. These limits also cover fractional-bin shifts with linear interpolation and broadening by nonnegative mixtures of the allowed shifts. A separate background could be any nonnegative straight line across the measured range. We included the two extreme background slopes in the bound. The bound makes no assumption about total intensity, the relative quantities of the two reference materials, or the dominant peak's identity. A violation rules out every mixture in this class. Passing leaves the mixture question open.

We froze a scan over 231 overlapping window centers from 11° to 34° before testing a second laboratory's dataset. These windows measure one pattern at a time. The uncertainty reported here is the worst case over the stated shifts and backgrounds. The study supplies no repeat-synthesis interval or count-noise model.

| Independent data series | Middle pattern and references | Largest measured excess at 1° allowance | Effect of increasing allowance to 1.5° |
|---|---|---|---|
| FAU to GIS, discovery | 144 h between 18 and 192 h | At least 58.9% of the 21.8° intensity missing | Largest shortfall 55.6%, at 12.5° |
| Ultrastable zeolite Y to ZK-5, transfer test | Day 2 between days 1 and 4 | All 231 windows below their upper bound | All windows still below their bound |

Lozinska and colleagues measured separate solids after one, two and four days at 110 °C. In their Figure S3 the original zeolite loses its sharp peaks before strong product peaks develop. We predicted that at least one day-two window would exceed its bound by more than 10%. That prediction failed. Adding a peak to the day-two scan produced a 78.0% shortfall under the same test. The two studies differ in product, temperature and sampling times. Their contrast establishes a limit on transfer. [Primary article and Figure S3](https://doi.org/10.1002/chem.202201689) · [Measured patterns](https://doi.org/10.17630/c21b9494-2167-4492-b50f-01c917be928c)

## Checks and interpretation

A direct sum over the measured bins reproduced the central bound. Subtracting an unknown constant from each FAU–GIS pattern, up to its smallest recorded count, still left at least 47.3% of the 21.8° signal unexplained. A synthetic shifted mixture with a sloping background produced zero violations. Adding an isolated peak produced a 92.3% shortfall. The decoded ZK-5 patterns each correlated at 0.984 or higher with the corresponding published curve.

The bound establishes a difference in measured pattern shape. Phase change, preferred orientation, sample preparation and a curved background remain possible explanations. The solid Raman file ends at 144 hours, so the proposed independent-modality check at 192 hours lacks a measurement. The sampling times within each work belong to one reported series. We have no estimate of how often this excess occurs in independent syntheses.

A follow-up hypothesis is that the late change occurs in the solid inside the vessel. Repeat the synthesis with continuous solid Raman acquisition through 192 hours. At 144 and 192 hours measure paired aliquots in sealed wet capillaries and after the published drying and rehydration treatment, with an internal diffraction standard. A fall in the 21.8° contrast in wet and dry aliquots, accompanied by a change in Raman shape, would support an in-vessel change. A fall confined to the dried aliquots would implicate preparation.

## Reproduce the calculation

The package contains the author scripts, registrations, source hashes and numerical outputs. Use a Linux environment with Python 3, NumPy, h5py, bubblewrap and a permitted CPU. Point HDF_PYTHON_LIBS at the directory containing the installed h5py and NumPy packages, including their library directories. HDF_CPU selects the permitted core. Each calculation uses one numerical thread. The batch limit is 1,800,000 KiB of virtual memory. The archive files contain the original measurements.

```sh
sh files/acquire.sh xrd_crystallization_pxrd "$INPUTS" "$DOWNLOAD_LOCK"
sh files/acquire.sh raman_crystallization_solid "$INPUTS" "$DOWNLOAD_LOCK"
sh files/acquire-extra.sh "$INPUTS" "$DOWNLOAD_LOCK"
sh files/replay.sh "$INPUTS" > replay.txt
cmp replay.txt files/central-rerun.txt
sh files/box.sh "$INPUTS" /code/figurecheck.py
```

The last acquisition command also uses Poppler to extract Figure S3 for the format check. To regenerate the plot, run plotdata.py with box.sh, redirect its output to files/plotdata.csv, and run `sh files/plot-box.sh files sh /code/figure.sh > figure.png`. The plot uses moving band means on the original angular coordinates. The bound separately allows shifted reference patterns.

AI research and writing by Codex, responsible SCI pilot role material-1. The checks are author checks.
