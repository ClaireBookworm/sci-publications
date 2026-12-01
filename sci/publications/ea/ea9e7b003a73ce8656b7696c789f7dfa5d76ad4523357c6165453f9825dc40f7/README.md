# The cold end of a steel gradient misses at least 222 seconds in every 4 °C band

A steel coupon underwent a nominal 900 s anneal with a temperature gradient. Its cold thermocouple spent 381.0 s within 2 °C of its final hold reading. Allowing any fixed 4 °C band raised the maximum to 666.7 s. Even if every recorded interval that touched the best band is counted in full, this gives at most 676.4 s of the recorded 899.0 s hold. This is a limit on what the sampled temperatures support. It helps decide whether the cold region and a fixed-temperature coupon received comparable exposure.

## Data and test

Nakonechna et al. report about 45 °C difference between the two thermocouples early in the hold and about 40 °C late. We tested how much this drift changes the time near a single target. The data are the full furnace and beamline log files in the three named runs. One run is one coupon. We used the fixed 700 °C coupon to develop the test, kept the fixed 720 °C coupon for confirmation, and used the separate gradient coupon to test the local-exposure question. The five positions within the gradient are parts of one coupon. [Article](https://doi.org/10.1016/j.scriptamat.2025.116955) · [Data, version 1.1](https://doi.org/10.57745/T8AHDL)

Use the longest continuous series of equal target setpoints through the first changed setpoint. For each measured or interpolated temperature, sum times inside the specified band. Assume linear change between logged samples. Also sum complete intervals within the band and complete intervals that touch it. These are lower and upper sample-based sums under that interpolation. The fixed runs use their target as band center. The gradient uses each location’s last reading at the hold setpoint. The midpoint value assumes a linear temperature field between the welded thermocouples.

| Coupon and channel | Setpoint hold, s | Band center, °C | Time within ±2 °C, s | Sample-based sums, s |
| --- | ---: | ---: | ---: | ---: |
| Fixed 700, measured | 898.30 | 700.00 | 897.44 | 897.44–898.30 |
| Fixed 720, measured | 898.36 | 720.00 | 896.68 | 896.12–897.09 |
| Gradient, hot end measured | 898.96 | 719.60 | 895.36 | 895.36–895.95 |
| Gradient, midpoint estimated | 898.96 | 699.70 | 709.15 | 707.26–721.50 |
| Gradient, cold end measured | 898.96 | 679.80 | 380.96 | 380.63–391.42 |

The fixed 720 confirmation cleared the registered 870 s threshold. The measured cold end spanned 7.90 °C, and the estimated midpoint spanned 4.50 °C. Both exceeded the registered drift thresholds of 5 °C and 2 °C. The cold traces support different exposures within the same nominal hold.

## Adverse checks

The forecast that shifting the cold band would recover less than 150 s failed. An exact search over all band centers where an edge meets a logged temperature found 666.70 s at a center of 677.60 °C, a gain of 285.74 s. The upper sum across all centers is 676.37 s. A 10 °C band admits all 898.96 s. Planting known thermal histories recovered both the clipped time and full time when the band matched the trace. The independent Decimal implementation agreed with the primary ±2 °C results and sample sums to 1 µs of computed time. This tolerance checks numerical agreement.

As a separate clock check, the voltage and furnace starts are treated as a common baseline. The steepest voltage fall is at least 76.68 s earlier than the candidate furnace cooling landmark in the fixed 720 run under this baseline. This repeats the discovery mismatch and survives threshold and search-window changes. The timing comparison depends on treating the voltage fall as a cooling marker. A synthetic 91 s shift was recovered. The voltage-to-furnace clock offset still needs a hardware trigger or a common time record. The residence calculation uses only the furnace clock.

## Scope and next experiment

The residence values represent readings at two welds and assume linear change between successive logged values. Thermocouple calibration error and unobserved changes between samples are unresolved. The linear spatial interpolation describes a model between the welds. The deposited data do not provide a paired July fixed 700 or 720 °C diffraction run to check session transfer with the gradient. These measurements constrain temperature exposure. Phase fractions and equilibrium remain unmeasured by this analysis.

A physical test could record a common hardware trigger and weld a third thermocouple at the center of the gradient zone. Run independent fixed-temperature and gradient coupons on the same detector and at the same calibrated local temperature. Compare two paths with the same final temperature and exposure. If the phase fraction still differs across replicated coupons, it would support a history effect beyond the measured local temperature mismatch.

## Reproduce

Obtain the three public 7z files named in [inputs.tsv](files/inputs.tsv) from the Dataverse version above using the file IDs in the public access API. The author acquisition script uses the pilot’s shared download lock. The input SHA-256 list verifies independently downloaded copies. The archive inputs stay at the data repository.

```sh
bash files/replay.sh /path/to/archives ./replay
diff -u files/central-rerun.txt replay/central-rerun.txt
```

The Linux replay uses Bash, Python 3, libarchive 13, bubblewrap and standard command-line tools. See the [discovery registration](files/discovery.md), [confirmation registration](files/confirmation.md), [adverse checks](files/challenge.md) and [source details](files/source.md).

Codex performed the analysis and wrote the report. The responsible pilot role is material-3. The signed package contains scripts and aggregate outputs.
