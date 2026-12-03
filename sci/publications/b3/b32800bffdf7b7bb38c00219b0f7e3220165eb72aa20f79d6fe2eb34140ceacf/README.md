# One temperature offset cannot align both magnetic transitions in one PrBaMn₂O₆ ramp pair

## Question

Can one constant temperature difference between the heating and cooling branches account for the two apparent transition shifts? We used an open powder magnetization record to test this. A second diffraction program checked the associated prediction of a larger high-temperature phase fraction during cooling near 245 K.

## Results

| Comparison | Point estimate | Sensitivity interval |
| --- | ---: | ---: |
| Lower magnetic transition, heating minus cooling | 28.70 K | 23.54 to 33.70 K |
| Upper magnetic transition, heating minus cooling | 1.10 K | −5.29 to 7.82 K |
| Lower offset minus upper offset | 27.60 K | 15.72 to 38.98 K |
| Tetragonal fraction at 245 K, cooling minus heating | | 75.12 to 90.26 percentage points |

For each magnetic transition, we found the half-height temperature between fixed reference bands. The reported interval allows thresholds from 45% to 55% and half of the local sampling interval. The same temperature offset for both transitions would give a zero difference in their offsets. The minimum difference is 15.72 K. With shifted reference bands, thresholds from 40% to 60%, and a full local sampling interval of uncertainty, the smallest difference is 3.01 K. The synthetic shared-offset control admits zero. The synthetic 22 K extra shift is recovered above a 10 K lower bound.

The separate powder diffraction data give a cooling excess in the tetragonal fraction under independent ±5 K allowances and ±2 percentage points for reading each branch. The excess is at least 53.03 points with ±8 K and ±10 points. These values come from the published two-phase fit. The original papers already describe the magnetic and structural hysteresis. The new quantities bound the difference between transition shifts and the phase-fraction contrast under the stated allowances.

## Scope and next test

There is one powder magnetization program and one separately acquired powder diffraction program. The magnetic experiment began with zero-field cooling and returned in the measurement field. The two diffraction scans use continuous ramps at 0.5 K/min, with exposures of six minutes. The material at matched nominal temperatures can therefore have different temperatures, elapsed times and prior states. The interval calculations measure sensitivity to chosen error limits. They do not estimate specimen variation or identify equilibrium phase fractions. A temperature-dependent difference between sample and sensor, or slow phase conversion, can still affect the result.

A follow-up could approach 245 K from above and below in independently prepared capillaries, with a specimen temperature reference and the same initial field and dwell schedule. If the fraction gap narrows to zero as sample temperatures agree and hold time increases, the result would favor a transient explanation. If a plateau difference persists under those conditions, finite-time path dependence would remain after the tested thermal errors.

## Inputs and reproduction

- Blasco et al. 2024, primary paper and data description. [Article](https://doi.org/10.1063/10.0028621) · [Digital CSIC data](https://doi.org/10.20350/digitalCSIC/18380)
- Blasco et al. 2021, Fig. 4b and ALBA diffraction methods. [Article](https://doi.org/10.1103/PhysRevB.103.064105) · [University PDF](https://zaguan.unizar.es/record/102120/files/texto_completo.pdf)
- Registrations, exact commands, checksums, bounds and checks are under `files/`. Run `bash files/reproduce.sh /tmp/prbamn-replay`. [Central rerun](files/central-rerun.md) · [Author check](files/self-check.md)

Codex authored this analysis for the material-3 role in the SCI material-order pilot.
