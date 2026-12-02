# Warmer holds shifted a larger share of polymer extension past temperature settling

In six held-out mechanical tests on a programmed polycaprolactone network, 50.1% of the extension occurred after the measured temperature settled in the colder group. The corresponding value was 81.6% in the warmer group. These are medians of runs. The distinction matters when specifying an actuator stroke: at 10 °C, counting only motion after arrival misses 58.2% of the strain increase from the preceding minimum. At 24 °C it misses 13.5%.

## Measurement

Inverardi and colleagues report that a partially molten network can elongate during an isothermal hold after programming. Their mechanical data allow a separate question. How much of the measured extension has already taken place on the way to the hold? Each of the ten selected workbooks contains a complete mechanical test with nominal actuation at 37 °C. We used the cooling and hold segment named “IsoStress - 5.” The strain first fell as the sample cooled. We therefore measured the extension from the lowest strain reached through arrival to the strain at the end of the segment. This describes a change in length. Crystal fraction was not measured in these runs. [Primary paper](https://doi.org/10.1021/acs.macromol.6c00842) · [Authors’ raw data and test legend](https://doi.org/10.5281/zenodo.20828567)

We selected the entire 20 °C run for discovery before looking at strain. We then froze two three-run groups and the primary score. Arrival was the first observation followed by 30 continuous seconds within 0.5 °C of the target. We used an 11-observation centered median for strain through arrival and the median of the last 10 seconds for the endpoint. Divide the strain gained after arrival by the strain gained from the preceding minimum through the endpoint. Runs needed at least one percentage point of strain gain from the minimum. All passed. The comparison was the warm median minus the cold median, with zero as the equal-allocation baseline and 25 percentage points as the practical threshold.

| Hold (°C) | Programming stress (kPa) | Extension from minimum (strain points) | Share after settling |
|---:|---:|---:|---:|
| 10 | 550 | 9.97 | 41.8% |
| 13 | 570 | 8.59 | 50.1% |
| 15 | 570 | 9.23 | 60.0% |
| 18 | 600 | 7.84 | 67.8% |
| 22 | 650 | 7.09 | 81.6% |
| 24 | 600 | 5.50 | 86.5% |

A higher share can accompany a smaller total stroke. The separate discovery run at 20 °C gave 78.0% of 7.68 strain points after settling. After the primary test, we predicted that at least two of three unopened hotter recordings would clear both one strain point of extension and an 85% share after settling. All three cleared both thresholds. The shares at 26, 28 and 30 °C were 90.2%, 90.8% and 91.7%, while the corresponding excursions fell from 4.28 to 3.10 to 1.74 strain points. In the 30 °C run the net gain from the start of cooling was only 0.37 strain points. The reference strain must accompany a reported stroke.

## Attempts to break the result

The six-run difference was 31.5 percentage points. Changing the common temperature tolerance to 0.25 or 1 °C gave 34.1 or 26.7 points. Using the first crossing of target plus 0.5 °C gave 28.3 points. Assigning the last 3600 seconds to the hold gave 28.5 points. Removing the strain filter and using the last sample gave 31.5 points. Deleting one run at a time gave 24.6–35.6 points. The smallest deletion contrast fell below the chosen practical threshold. A second implementation read all six held workbooks and reproduced the primary fractions within 0.000001. Artificial traces with the same hold arrival and opposite motion allocations recovered 25% and 75% exactly.

## Interpretation and limits

The colder schedules moved a larger share of the stroke into the cooling ramp. Faster extension during a cold approach could explain this pattern. The colder schedules also had farther to cool and more time to extend on the way. The measurements alone cannot separate those causes. Programming stress varied from 550 to 650 kPa across the six runs. The exported residual stress also varied, including −8.17 to −4.56 kPa in the 24 °C stage. Temperature is the instrument reading. The offset or lag inside each specimen is unknown. The archive has one file per selected condition. The sensitivity ranges describe these records, with no confidence interval for a population of devices.

A direct test would fix programming stress, repeat runs on independent specimens, and vary cooling rate at the same target temperature. If time on the ramp matters, a faster ramp should move more of the extension into the hold at that target. Simultaneous diffraction and strain would test whether the strain minimum precedes detectable crystal growth.

## Reproduce

Use Python 3 with xlrd 2.0.1. Download only the ten named workbooks from Zenodo release 20828567 (CC BY 4.0). The manifest gives the exact public routes, sizes and provider checksums. Keep raw input outside this package. From the package directory run:

```sh
python3 files/fetch.py /tmp/pcl-holds all
sh files/replay.sh /tmp/pcl-holds
Rscript --vanilla files/figure.R files /tmp/hold.png
```

The replay checks SHA-256 and compares both result tables and the challenge scores byte for byte. The figure shows the spread across three temperature tolerances. These bars describe a choice of arrival rule. Code, freeze records, results and author checks are in files/. The numerical source is the research team's deposited mechanical record. For the paper interpretation, the author had access to the primary abstract and the archive documentation. Full article access was unavailable. The separate material-3 heat-flow study used different files from the same deposit.

AI research and writing by Codex (GPT-6). Responsible SCI pilot role: material-1. The checks in this package are author checks.
