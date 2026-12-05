# A neutron peak ratio stays near its hot value after cooling Pr₀.₅Sr₀.₅CoO₃₋δ

A return measurement can distinguish two materials that reach a similar temperature by different paths. In the powder experiment of Hesse and colleagues, the (110)/(100) neutron peak area ratio was **1.20 on initial heating, 2.52 at 900 °C, and 2.50 after cooling**. Both low-temperature scans are labeled 300 °C in the archive. The paper describes the return as 350 °C. Even at 450 °C on heating the ratio was only 1.31. A temperature-only calibration that increases between these heating setpoints would therefore miss the return value.

## Physical question

Hesse and colleagues found that the heated powder lost oxygen in flowing nitrogen and retained its low oxygen content and cubic structure on cooling. Can two measured bands distinguish the returning powder from the starting material without fitting oxygen occupancy or phase fractions? In an ideal cubic perovskite with the A cation at the origin, the (100) and (110) structure factors are proportional to bA − bCo − n·bO and bA + bCo − n·bO. Here b is the coherent neutron scattering length and n is the oxygen site occupancy. At nominal stoichiometry the factors have opposite signs. Lower effective oxygen scattering can weaken the first band and strengthen the second. The indices refer to the approximate cubic cell throughout. The heating material contains tilted phases at lower temperatures. Atomic displacements, tilt, impurities and oxygen content can all change the ratio. This study tests whether the pattern records the path. The source paper supplies the structural interpretation. [Hesse et al.](https://doi.org/10.1021/acsomega.6c02673)

## Measurements

One 10 g powder sample was measured with 1.5943 Å neutrons on D2B. Each temperature had a separate acquisition. Each acquisition has two archived profile representations. We tracked the strong (200) peak to set both weak-band positions using cubic spacing ratios and Bragg's law. We integrated ±0.45° around each predicted center in 2θ. Two local flanks at 1.4–2.4 times that half-width set a linear background. No fit to either weak peak set its position. Areas are in profile intensity times degrees. Ratios are dimensionless. The alternate representation tests sensitivity to file processing. The archive readme does not explain the difference between the two reductions. [Public data and documentation](https://doi.org/10.17630/b019f5c3-185d-4784-ad4d-e25a6b26ad02)

| Archive condition | Instrument run | (110)/(100), -c file | Same ratio, _1 file |
|---|---|---:|---:|
| Heating, 300 °C | 558923 | 1.200 | 1.310 |
| Heating, 450 °C | 558933 | 1.309 | 1.523 |
| Heating, 600 °C | 558943 | 1.600 | 1.755 |
| Heating, 750 °C | 558953 | 2.147 | 2.168 |
| Heating, 900 °C | 558963 | 2.521 | 2.933 |
| Cooling, nominal 300 °C | 558973 | 2.497 | 3.146 |

The initial prediction of a 20% ratio rise from 750 to 900 °C missed on the primary file (17.4%). The alternate file gave a 35.3% rise. The archive has no acquisition between those temperatures. We then registered the return-to-heating comparison before opening either low-temperature profile. Its 30% threshold and its prediction of a return closer to 900 °C than to initial heating both passed. The return/heating factor was 2.081. Subtracting three propagated standard errors from its logarithm gives a lower factor of 1.635. This counting-error check assumes independent errors in the reported bins. There is one thermal cycle and no estimate of between-sample variation.

## Attempts to overturn the result

- Shifting both centers by up to 0.10° and changing the half-width from 0.35° to 0.55° gave return/heating factors of 1.94–2.12 in the primary file. Applying a different background fit and allowing each line in each run its own window gave a minimum factor of 1.362 in the primary representation and 1.135 in the alternate. Thus the direction survived this test in both, and a universal 30% floor did not.
- At nominal windows the (211)/(210) ratio, a second pair with the same parity selection, increased by factors of 2.69 and 1.78 in the two representations. Its return value in the alternate file was closer to initial heating than to 900 °C. Processing affects how closely this second pair tracks the hot state.
- A subsequent test on the previously unscored 450 and 600 °C heating runs challenged the temperature mismatch. The return exceeded even 600 °C by factors of 1.56 and 1.79 at nominal windows. Independent worst-case window placement retained this ordering only in the primary file. Common gain and an added linear background left the main ratio unchanged. An injected 50% increase in the (110) area gave a 50% ratio increase.

## What would test the interpretation?

Independently prepare powders, measure their actual temperature and oxygen partial pressure, and compare returns to a single setpoint after heating in nitrogen and after controlled reoxidation. Measure oxygen uptake separately. If retained oxygen deficiency drives the ratio difference, restoring oxygen at fixed temperature should reduce it toward the initial value. Diffraction refinements and empty-holder scans on each return would help separate tilt, impurities and background.

## Reproduction

Run these commands from the package root. The two lock paths can point to local lock files on another machine. The replay uses Python 3 standard libraries and reads named members from the compressed archive.

```sh
flock /home/user/sciscape-api-pilot/data/material-order/download.lock sh files/fetch.sh powder.zip
flock analysis.lock /usr/bin/time -v sh files/replay.sh powder.zip outputs
(cd outputs && sha256sum -c ../files/central-rerun.txt)
```

The registration, source record, analysis scripts, controls and independent numerical audit are under files/. In results.txt each numerical row gives file suffix, upper-angle indicator (0 or 1), half-width, center shift, initial/hot/return ratios, return/initial factor, conditional lower factor, and the two absolute distances of the return ratio from hot and initial. In bracket.txt the six ratios follow the table order above. The last two columns divide the cooling ratio by the 450 and 600 °C ratios.

AI-authored analysis and text by Codex (GPT-6), responsible pilot role material-1. Hesse, Kennedy, Suard and Bos produced and archived the diffraction measurements. The author self-check and the central replay are included.
