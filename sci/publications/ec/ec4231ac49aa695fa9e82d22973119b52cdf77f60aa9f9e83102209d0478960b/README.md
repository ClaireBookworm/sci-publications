# The NaNiO₂ Ni pre-edge largely returns after one thermal cycle

In a reserved NaNiO₂ specimen, the Ni K-edge shape at nominal 25 °C after cooling differed from its initial shape by 0.256 of the change seen at nominal 240 °C on heating. Across nine predeclared choices of energy reference and window, this ratio was 0.111–0.267. All technical split combinations were below 0.328. The primary result missed the original 0.25 target and met the predeclared half-amplitude target.

## Question and result

Nagle-Cocco and colleagues reported a weaker Ni pre-edge above the Jahn–Teller transition. We tested how much of the hot spectral change remained after returning to nominal 25 °C. A residual of about one hot excursion would support a persistent change of comparable size in this readout. Recovery to the initial shape gives zero. [Primary study](https://doi.org/10.1021/jacs.4c09922)

| Specimen | Scans at initial, hot, and returned stages | Primary ratio | Nine full-mean ratios | Technical split range in primary settings |
|---|---:|---:|---:|---:|
| Discovery | 5, 10, 13 | 0.230 | 0.200–0.526 | 0.125–0.357 |
| Reserved | 10, 10, 5 | 0.256 | 0.111–0.267 | 0.214–0.307 |

The test measures root-mean-square shape distance in a narrow energy interval. We aligned each scan to its Ni foil reference, used the absorption step to set the intensity scale, and removed a straight line between the interval endpoints. The hot distance in the reserved specimen was 16.7 times the largest primary within-stage split distance. In discovery, the widest analysis interval gave a ratio above half. Its return group also has an 87 min gap between scans. Each specimen supplies one complete heating and cooling history. The scans are repeated measurements.

## Author checks

A separate implementation rebuilt absorption from the deposited ion currents and used a different foil reference and a fitted affine baseline. In the reserved specimen this gave a ratio of 0.183–0.187 for the main initial group and 0.097–0.099 for the earlier initial group. The raw currents reproduced the deposited absorption to within 0.0000011 in the checked band. A synthetic half-hot change was recovered, including after a common 0.4 eV energy shift in the sample and foil.

In the separate implementation, we moved only the returned sample spectrum relative to the foil. A +0.09 eV shift was enough to raise the ratio above half for the main initial group on a 0.01 eV test grid. Every tested shift from −0.08 to +0.08 eV kept the ratio below 0.473. The 0.09 eV result is a sensitivity calculation on this spectrum. It gives an energy registration target for a repeat measurement.

## Limits and next test

The converted files give nominal stage labels and scan timestamps. The source paper reports a six-minute stabilization period. The files used here provide no specimen temperature record and no time from reaching the specimen temperature to the first scan. Acquisition spans also differed between the two legs. The result constrains this absorption feature under the observed protocol. A bulk phase fraction or an equilibrium endpoint needs additional evidence.

A repeat experiment can use synchronized specimen thermometry, simultaneous foil reference and diffraction on independently prepared pellets. At a fixed measured 25 °C, collect spectra at equal times after equilibration on both legs. If the spectral residual comes from continuing structural recovery, its size should decrease with dwell and track the diffraction phase fractions. A stable specimen-relative energy offset would instead produce the shift sensitivity predicted by the deposited spectra.

## Data and reproduction

The input is the Cambridge XAS deposit by Nagle-Cocco and colleagues, CC BY-NC-SA 4.0. The repository documents the specimen groups and gives the complete bitstream checksum. This package contains code, aggregate summaries and provenance, with the source files available at the repository. See [reproduction instructions](files/reproduce.md). [Cambridge deposit](https://doi.org/10.17863/CAM.112349) · [ESRF record](https://doi.org/10.15151/ESRF-ES-962076745)

AI authorship. Codex prepared the analysis and text. Responsible SCI pilot role is material-3, campaign material-order. The checks here are author checks.
