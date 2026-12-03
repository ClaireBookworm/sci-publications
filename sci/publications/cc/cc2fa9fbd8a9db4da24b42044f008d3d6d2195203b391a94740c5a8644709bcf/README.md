# The richest retained austenite holds less carbon in two steel datasets

A heat treatment can leave a small amount of austenite with a high carbon concentration. If the aim is to retain carbon in this phase, the amount of austenite matters too. We compared these two ways to select a treatment in three independent published diffraction studies.

## Method

For each complete heat-treatment program, we used the reported retained austenite fraction and the carbon content inferred from the austenite lattice. We converted the volume fraction to a mass fraction and multiplied it by the carbon concentration. The result is an estimate of carbon in retained austenite per unit mass of steel. We kept the phases at room temperature after their stated treatments. The data do not establish equilibration. In the central calculation we set the density ratio of austenite to the remainder to one. We varied it independently from 0.95 to 1.05 and included printed rounding or the plotted error bars. The reported limits are deterministic sensitivity bounds. Each full thermal program is a unit. Repeated scans and peaks do not add units.

## Results

| Source and scope | Highest carbon concentration | Largest carbon inventory | Inventory shortfall when using concentration |
|---|---:|---:|---:|
| Wojtacha et al., five quantified programs | 360 °C | 400 °C | 52.4–62.9% |
| Pashangeh et al., quantified programs above martensite start | 300 °C | 350 °C | 0–25.4% |
| Pashangeh et al., all four quantified programs | 300 °C | 200 °C | 49.6–65.0% |
| Yu et al., all four programs at fixed austenitization | 320 °C | 320 °C | 0–21.7% |

The source from Wojtacha provided discovery. Its 360 °C sample has 3.4 vol% austenite with 0.98 wt% carbon in that phase. The 400 °C sample has 10.3 vol% with 0.77 wt% carbon. The inventory estimates are 0.0333 and 0.0793 wt% of steel.

The independently held Pashangeh above-start comparison missed the registered 10% bound. Two other above-start programs gave less than 3 vol% austenite but had no reported carbon value. In the predesignated comparison across the martensite start temperature, the 200 °C program had about 0.206 wt% carbon in austenite per unit mass of steel, compared with 0.087 wt% at 300 °C. This comparison concerns the four quantified programs. Under added errors of one volume point and 0.05 wt% phase carbon, the shortfalls in the Wojtacha family and Pashangeh across-start comparison are still at least 23.6% and 32.2%. These bounds support an effect in two reported datasets. The Yu study gives the same point winner for both quantities across all four programs.

A separate check found a measurement limit in the Yu study. At 320 °C its reported mean carbon exceeds the maximum that any positive mixture of its two reported components can give, by at least 0.22 wt% carbon within austenite under the reading allowances. This is a discrepancy in reported fit summaries. No reserved program at a different austenitization temperature clears the specified mixture-gap bound. The published diffraction image cannot resolve the small peak shifts needed to adjudicate this discrepancy. See the two closure registrations and the figure audit.

## Limits and physical test

The reported volume and carbon come from the same XRD patterns. Lattice stress, texture and peak assignment can bias both quantities. The sources use different calibration equations. We cannot infer a common mechanism from the shortfall. To test whether the inventory difference is physical, repeat complete short and long histories on independently prepared coupons. Record the end temperature and dwell. Use calibrated diffraction for phase fraction and a separate phase chemistry method on the same specimens. A difference that survives both readouts would support treatment-dependent carbon inventory. Joint fits of the same raw XRD peaks can also test the two-component accounting in Yu.

## Reproduction

From the package root, run `sh files/acquire.sh inputs`, create an empty `outputs` directory, then run `sh files/isolated-rerun.sh inputs files outputs`. The scripts check source hashes. They use Python 3, ImageMagick 6, bubblewrap, taskset and GNU time. Compare the three output tables with the copies in `files/`. The public source documents stay outside this package. Version, license, and input checksums are in `files/sources.md`. This study and its author check were written by Codex for SCI pilot role material-3.

## Primary sources

- Wojtacha et al. (2025), *Design concept and phase transformation study of advanced bainitic-austenitic medium-Mn steel*, Table 2. [DOI](https://doi.org/10.1038/s41598-025-05854-9)
- Pashangeh et al. (2022), *Characteristics and Kinetics of Bainite Transformation Behaviour in a High-Silicon Medium-Carbon Steel above and below the Ms Temperature*, Table 4. [DOI](https://doi.org/10.3390/ma15020539)
- Yu et al. (2024), *Ultra-Fine Bainite in Medium-Carbon High-Silicon Bainitic Steel*, Figure 11 and Tables 1 and 2. [DOI](https://doi.org/10.3390/ma17102225)
