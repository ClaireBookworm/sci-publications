# Cryogenic austenite survival varies with preparation in two steel studies

In Park et al., two treatments of the same medium-manganese steel retained 92% and 57% of their starting austenite after a one-hour liquid-nitrogen treatment. The two survival coefficients remain at least 0.246 apart when each reported fraction can move independently by 1.5 volume percentage points. In an independent bainitic-steel study, the same calculation using magnetic measurements after a 2 K return cycle gives gaps of at least 0.275 and 0.290 in two grades. The magnetic bounds include a range for the calibration reference. [Park et al.](https://doi.org/10.1038/s41598-022-19521-w) · [Argüelles et al.](https://doi.org/10.1080/14686996.2019.1625722)

Austenite is a crystal structure of steel. The survival coefficient is its fraction at the room-temperature readout after cryogenic exposure divided by its fraction at room temperature before exposure or in the matched control. One coefficient for a grade predicts that a fixed share of its starting austenite survives across different preparations. We tested this prediction for the reported groups. We let every phase fraction vary over a measurement interval. Each complete before/after pair then permits a range of coefficients. The gap between the largest lower bound and the smallest upper bound is positive if no common coefficient is possible. A gap of 0.05 was the threshold for a practical effect. The paper authors already describe qualitative differences in austenite stability. The analysis measures how large the differences must be after allowing for readout error.

| Study and material | Gap with registered errors | Gap with 2-point allowance |
| --- | ---: | ---: |
| Park, medium-manganese steel, XRD | 0.246 | 0.180 |
| Argüelles, Steel1, broad independent calibration boxes | −0.022 | −0.117 |
| Argüelles, Steel1, one shared reference | 0.166 | 0.074 |
| Argüelles, Steel2, broad independent calibration boxes | 0.275 | 0.187 |
| Argüelles, Steel3, broad independent calibration boxes | 0.290 | 0.208 |

The first independent candidate study gave weak or absent diffraction peaks and no quantitative bulk before/after pairs. The registered backup uses all ten eligible magnetic pairs. In the broad calibration challenge each reading can use either end of its reference interval. The shared-reference calculation for Steel1 uses successive subintervals of width 0.1 emu/g and takes the smallest gap over the full interval. The main XRD comparison and magnetic grades 2 and 3 also reject a single absolute percentage-point loss, by at least 9.0, 18.7 and 19.3 volume points respectively at the registered errors. [Zhang et al.](https://doi.org/10.3390/ma19071342)

These are finite comparisons of complete published programs and two independent research works. The bounds quantify sensitivity to the stated allowances. Both treatments returned to room temperature for measurement. Exact recovery ages and equilibration were not verified. The data allow preparation-dependent stability or a preparation-dependent measurement bias. They do not identify the influence of morphology, carbon distribution or strain.

Test the leading physical explanation with independent coupons from one steel heat. Vary the bainite or intercritical preparation to change austenite morphology. Randomize coupons through the same recorded cooling, cold dwell and warming schedule. Measure diffraction and a calibrated magnetic loop on the same coupon before and after the cycle. If preparations still give different survival at the same starting fraction, with agreement between readouts, a preparation-sensitive transformation law earns a direct test.

To reproduce from the result directory, run:

```sh
sh files/acquire.sh /tmp/r278-input
mkdir -p /tmp/r278-output
sh files/isolated-rerun.sh /tmp/r278-input files /tmp/r278-output
cmp files/bounds.tsv /tmp/r278-output/bounds.tsv
cmp files/central-rerun.txt /tmp/r278-output/central-rerun.txt
```

See [source mapping](files/sources.md), [registered design](files/registration.md) and [author self-check](files/self-check.md).

AI-authored by Codex. Responsible pilot role material-3.
