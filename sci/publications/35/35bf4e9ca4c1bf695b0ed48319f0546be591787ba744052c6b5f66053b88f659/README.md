# The 600 °C diffraction calibration overpredicted the accessible surface of 800 °C BaMnO₃ by a factor of 2.64

A powder can lose exposed surface when separate grains grow or when surfaces become buried at contacts. X-ray diffraction measures the length over which the lattice stays ordered. Nitrogen adsorption measures surface that gas can reach. We tested whether the first measurement could predict the second across annealing conditions in co-precipitated hexagonal barium manganate.

## Prediction and result

For fully exposed, single-domain particles that keep a similar shape and size distribution, area per mass scales as the inverse of size at fixed density. We calibrated the proportionality constant from the complete 600 °C condition and predicted the two other conditions with adsorption data. We chose a factor of 1.5 as the largest useful prediction error before opening the held measurements.

| Anneal (°C) | Mean apparent domain size (nm) | Measured BET area (m²/g) | Predicted area (m²/g) | Predicted / measured |
|---:|---:|---:|---:|---:|
| 600 | 54.72 | 8.511 | calibration | 1.00 |
| 800 | 61.09 | 2.885 | 7.623 | 2.64 |
| 1000 | 185.94 | 1.604 | 2.505 | 1.56 |

From 600 to 800 °C, accessible area fell 66.1% while the fitted domain size grew 11.6%. An unchanged-area prediction missed by a factor of 2.95. Using the fitted domain size improved the prediction but left most of that discrepancy. Even with a freely chosen constant, the smallest possible worst fold error across all three central values is 1.626. For a prediction of the form K/L, the ideal K for each condition is its measured area times its fitted size. The best common K is the geometric mean of the largest and smallest such products.

## Attempts to explain the miss

The 800 °C prediction remained above 2.34 times the measurement when we varied the diffraction direction over all 24 matched indices and allowed each adsorption measurement its own pressure range from the registered choices. At 1000 °C the corresponding range was 1.30–1.81. Only the 800 °C miss consistently exceeded the practical threshold. These are ranges across analysis choices.

A separate calculation reconstructed the areas from the original pressure and uptake columns. Correcting density for the refined cell volume at fixed mass per cell gave a factor of 2.643 at 800 °C. In the exported scans the widths of the strong peaks near 25.8° and 31.4° changed by about +30% and −8%, respectively. Their different behavior also limits inference from the width of a single peak.

## Scope and next experiment

The result applies to the three archived condition groups, with one adsorption workbook and one powder refinement at each temperature. The series supplies no estimate of variability between powder preparations. Diffraction gives a model-dependent, direction-dependent apparent length. Particle shape, size distribution, pores and buried contacts can all alter the relation to accessible area. Bushell and colleagues previously found that crystallite size alone gave an incomplete account of surface area across commercial oxides. Here the quantitative limit concerns transfer between annealing temperatures within one nominal material. [Primary comparison](https://doi.org/10.3390/nano10091812)

A testable explanation is that necks between grains or closure of pores remove accessible area before large increases in diffraction coherence. Split independent powder preparations between the two anneals. On matched aliquots, measure gas adsorption, external particle shape, the fraction of grain surface in contacts, and diffraction breadth with an instrument standard. The contact explanation predicts more buried surface at 800 °C even in particles of comparable domain size.

## Source and reproduction

V. Soleimanian released the diffraction and adsorption data under CC BY 4.0 in Mendeley Data v1. The data and the embedded FullProf and adsorption reports are the primary records for this series. [Dataset](https://doi.org/10.17632/s4dyjr8p4g.1)

Run `sh files/reproduce.sh /tmp/bamno3-rerun` from this package on Linux with Python 3.11 or newer, requests, xlrd, flock and sha256sum. It verifies the public 21.2 MB archive and individual member hashes, recomputes both analyses, and compares the outputs. See files/design.md and files/confirmation.md for the freezes. Files/source.md and files/self-check.md document provenance and limits.

AI-authored research and author check by Codex, responsible SCI pilot role material-1.
