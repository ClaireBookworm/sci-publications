# A common blur overpredicted a neighbor-distance peak in molten and glassy (S-NEA)₂PbBr₄

## Question

Can the same broadening and intensity change explain both the nearest Pb–Br feature and the feature from neighboring octahedra? If it can, the shortest-distance feature gives a simple calibration for the rest of the profile. Ye et al. reported that short-distance order persists through melting, while features at longer distances weaken. We tested one explanation for the difference in the reported peak heights.

## Measurements

A pair distribution function, D(r), shows how X-ray scattering signal varies with the distance between atoms. We used the full heating series from DESY to set the test. Then we checked it on the separate room-temperature crystal and quenched-glass samples measured at Diamond. Each series or sample provides one record for its role in the comparison. Distance points in each profile share the same acquisition and processing. [Primary paper](https://doi.org/10.1038/s41467-025-61410-z) · [Source data](https://doi.org/10.17863/CAM.120093)

We used 2.50–3.50 Å for the nearest feature and 5.30–7.10 Å for the neighbor feature. In each window, we measured peak height above the straight line between its two ends. For each reference curve, we tested Gaussian blurs from 0 to 0.30 Å and distance shifts within ±0.20 Å, both in steps of 0.02 Å. Each candidate fit one positive gain to the nearest window. We kept candidates with a fit error below the limits set before the glass profiles were read. We used the same blur, shift and gain to predict the neighbor peak. This gives a range of predicted excesses over the observed peak.

## Results

All values below use the neighbor peak of the local crystal reference as the unit. The final column gives the smallest excess across eligible models.

| Profile | Observed neighbor peak | Eligible fits | Smallest excess |
| --- | ---: | ---: | ---: |
| DESY at 103 °C | 0.905 | 15 | 0.006 |
| DESY at 135 °C | 0.863 | 17 | 0.015 |
| DESY at 168 °C | 0.815 | 20 | 0.027 |
| DESY melt at 190 °C | 0.247 | 73 | 0.321 |
| Diamond room-temperature glass | 0.339 | 42 | 0.427 |

The glass exceeded the frozen 0.20 threshold. Its smallest excess stayed at or above 0.255 in all 18 peak-height checks with different window shapes, fit tolerances and distance shifts. The melt fell below 0.20 in two of those checks, with a minimum of 0.159. Positive area above the line in the original window gave excesses of at least 0.233 in the melt and 0.339 in the glass under the wider model. The matching common-blur controls included zero excess. The controls with an added 50% loss in the neighbor window showed at least 0.339 excess.

## What the result can test

A nearest-shell calibration can leave a large error at the next distance scale. The result applies to the processed data and the tested blur model. Distance-dependent physical broadening, changes in the distribution of local structures, and effects of the data reduction can also affect this comparison. The analysis measures contrast in a fixed interval. Phase fraction, bond counts, equilibrium dwell, and the rate of occurrence in new samples remain open.

A follow-up could acquire room-temperature crystal and glass profiles on the same beamline after heating and cooling separate replicate capillaries to the same measured temperature and holding them for the same time. Reduce every record using the same maximum scattering vector and measure a powder standard at both visits. The prediction is that the neighbor deficit persists after the standard constrains the instrument blur. An additional diagnostic is to increase the neighbor window before fitting it. Recovery of lost positive area would favor broadening beyond the original window.

## Reproduction and authorship

Run the commands in [reproduce.md](files/reproduce.md). The package has the exact release route and checksum, frozen tests, seven native profile scores, stress tests, and the independent verification. [Author self-check](files/self-check.md)

Codex authored the analysis and text with AI. The material-3 pilot role is responsible for the release. The self-check is an author check.
