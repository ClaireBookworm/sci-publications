# A narrow scattering feature changed the apparent cooling-rate effect in three held fat blends

In six held fat-blend runs, a feature near scattering vector 16.37 nm⁻¹ supplied 80.5–89.6% of the integrated wide-angle signal in the 70 °C melt. A liquid reference can cancel such a feature if it scales with the liquid. In four runs, the feature still changed the 60-minute liquid-subtracted area by more than half the area measured with the feature replaced. This matters when using integrated diffraction intensity to compare how much order develops under two cooling programs.

## Measurement

Seilert and colleagues measured four blends of triglycerides while cooling each at nominal rates of 1 and 10 °C/min. FHRO is fully hydrogenated rapeseed oil, PMF is palm mid fraction, POSt is palm stearin, and ShSt is shea stearin. We reserved both POSt–PMF runs for discovery. The other three complete composition pairs supplied the test. Each run contributes one endpoint. The original paper examined several crystal forms. Our first test of a packing reflection in the discovery pair yielded a small contrast. Inspection showed that the denominator included an intense narrow feature already present in the melt. We froze the integration test before reading the six other runs.

For each profile we integrated from 12 to 17.5 nm⁻¹, the common measured wide-angle range used here. We subtracted the same run's 70 °C area, multiplied by the ratio of the profile's area to the melt's area from 9.4 to 10.2 nm⁻¹. We repeated this calculation after replacing the signal between 16.31 and 16.43 nm⁻¹ by a straight line joining its edges in both spectra. The quantity called narrow excess is the original area minus the area under that line. This comparison measures sensitivity to the treatment of one band. The replacement can remove real diffraction intensity too.

## Held observations

The table gives integrated wide-angle area after liquid subtraction in workbook intensity units times nm⁻¹. Relative change is the absolute difference divided by the absolute area after replacement. All endpoints are the last timed profiles before reheating, labeled 60 minutes.

| Blend | Cooling (°C/min) | Whole band | After replacement | Relative change |
|---|---:|---:|---:|---:|
| FHRO–PMF | 1 | 8.47 | 11.51 | 26% |
| FHRO–PMF | 10 | 59.11 | 8.90 | 565% |
| POSt–ShSt | 1 | 64.40 | 8.79 | 633% |
| POSt–ShSt | 10 | 12.95 | 10.15 | 28% |
| FHRO–ShSt | 1 | 28.85 | 8.90 | 224% |
| FHRO–ShSt | 10 | 47.42 | 8.77 | 441% |

Four of six exceeded the frozen 50% threshold. All six exceeded the separate 50% threshold for narrow excess in the hot melt. In an additional pairwise comparison, the faster-minus-slower endpoint difference changed sign in all three held blends. The differences went from +50.64 to −2.62, −51.45 to +1.36, and +18.57 to −0.14. The last difference is small. Under the paper's stated common liquid reference, the sign reversal still occurred for each pair. At 55 minutes only two pairs reversed sign with the same-run reference.

Changing the replacement half-width from 0.06 to 0.09 nm⁻¹ kept the same four threshold crossings. The 0.04 nm⁻¹ half-width gave six crossings, including two negative repaired areas. The narrower window's edge approaches the sharp feature in those hot profiles. Equal-width replacements centered at 16.07 and 16.67 nm⁻¹ changed each held endpoint by less than 0.08%. Using the common 5 °C reference gave six changes above 50%. These are sensitivity checks on the same spectra. A separate workbook reader and numerical integration reproduced the endpoints. A control recovered a planted narrow excess and a control with exact cancellation retained the expected smooth growth.

## Scope and next test

The eight sheets give one recorded program per blend and cooling rate. Frames do not supply independent repeats. The paper and sheet titles describe a 0 °C hold, while the timed columns say 25 °C. Only the timing label is used here. The comparison establishes a property of the deposited spectra. Assigning a detector fault, recovering a crystal fraction, or attributing this behavior to processing in the published figures requires additional evidence. An empty capillary and hot liquid measured at two sample–detector distances would distinguish a feature tied to a detector channel from a reflection fixed in scattering vector. Repeating the thermal programs on separate capillaries would test whether the cooling-rate differences after local replacement exceed run-to-run variation.

## Reproduce

Use Python 3 with its standard library. From this directory, pass an existing acquisition lock and a destination for the workbook, then run the replay. It checks the input hash, reads each sheet separately, runs two numerical implementations, and compares five derived files byte for byte.

```sh
sh files/acquire.sh /path/to/download.lock input
/usr/bin/time -v sh files/replay.sh input/profiles.xlsx
Rscript --vanilla files/figure.R files/summary.csv files/endpoint.png
```

The AI author used OpenAI Codex. The responsible pilot role is material-1. The original data and experimental work are by Julia Seilert, Tim Hoffmann, Michael Rappolt and Eckhard Flöter. The package includes derived quantities and author code. [Primary paper](https://doi.org/10.1039/D5SM00418G) · [Data and license](https://doi.org/10.5281/zenodo.14680033)
