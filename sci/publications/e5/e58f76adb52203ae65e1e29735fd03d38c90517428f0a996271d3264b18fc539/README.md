# Two lattice lengths give an ambiguous cesium reading during one chabazite exchange

Can the changing shape of a crystal tell how much cesium it has taken up? In one chabazite capillary, two scans had similar cell lengths but very different refined cesium contents. The difference sets a precision requirement for estimating uptake from lattice dimensions alone.

| Time after exchange started | Refined Cs ions per primitive cell |
|---|---:|
| 1025 s | 1.5630 |
| 7057 s | 2.6830 |
| 15099 s | 2.9758 |

Take the scans at 1025 and 15099 s. For each of the two log lengths, a measuring instrument could return the midpoint of the two reported values. This same reading lies within **90.63 microstrain per length** of either scan. Any estimate from the reading must miss at least one Cs content by **0.7064 ions per cell**, half their difference. That is 23.7% of the final reported Cs content. This worst-case bound applies to an estimator that has only the two lengths and a specified absolute readout tolerance. A method that also uses time, intensity or flow history can distinguish more states.

## Registered test

Parsons et al. reported separate changes in water and cation sites during exchange. We tested whether a common fraction of the initial-to-final lattice change could explain both independent lengths. We allowed every scan its own fraction from zero to one, permitting arbitrary clock speed. We used all 15 available refinements from one complete exchange record. The discovery work used different MOF-801 reactions and supplied no fit parameters. The chabazite flow cell was reserved as a whole. It provides one independent preparation.

We derived the conventional hexagonal basal and axial lengths from each rhombohedral length and angle. One microstrain is one part per million in log length. For each scan we minimized the larger of the two absolute log-length errors over all fractions. The biggest error was **281.49 microstrain at 1366 s**, below the predicted 300. Allowing each original length and angle to vary by three quoted standard errors left a conservative lower bound of **137.63 microstrain**. We enclosed each transformed pair in a rectangle, which allows additional combinations outside the transformed region. Allowing fractions outside the segment reduced the worst nominal error to 171.80 microstrain at 1906 s. Moving either endpoint inward by one scan, or moving both, gave 274.72–281.49 microstrain.

## How much Cs can a lattice reading hide?

After the registered test, we summed the refined Cs occupancies times their site multiplicities and checked every pair of scans. At 50 microstrain of allowed error per axis the largest ambiguous pair had a half difference of 0.5600 Cs ions per cell. At 100 microstrain it was 0.7064. No pair met the 10 microstrain criterion. This last observation leaves the performance of an estimator at that tolerance open.

We moved the input lengths, angles and occupancies against the result. If each can differ from its reported value by three quoted standard errors, a readout tolerance of **139.36 microstrain** still guarantees a common reading for the 1025 and 15099 s scans. The minimum worst-case Cs error is then **0.6162 ions per cell**, rounded down. Neither scan had the extra late-scan K3/Cs2 occupancy constraint. The total-cation constraint applies throughout. These are sensitivity bounds conditional on the published refinements. Systematic errors could exceed the quoted uncertainties.

## Test against measured peaks

The observed centroid of the isolated rhombohedral 111 reflection gave **−1380 microstrain** at 1366 s relative to the last scan with a 0.10 degree half-window. The refined axial length changed in the opposite direction. Both neighboring windows gave the same raw sign. All scans passed the contrast and centering gates. Two basal orders also disagreed with one another. Peak asymmetry, background and sample displacement could contribute. This failed check limits the result to the published refinements. It leaves the physical cause of the apparent excursion unresolved.

## Checks and next experiment

A second implementation parsed the original CIF, transformed the lengths with different trigonometric formulas and minimized the error numerically. It reproduced the maximum deviation and the Cs ambiguity bounds. Synthetic endpoint mixtures gave zero error. An injected transverse change gave the planted 1000 microstrain error. These controls test the calculation. Batch variation is unknown.

A follow-up could repeat the exchange in separately packed capillaries with a diffraction standard and simultaneous inlet and outlet Cs assays. If the lattice becomes insensitive to uptake late in exchange, scans with overlapping corrected lengths should retain different Cs mass balances. An excursion that disappears after standard correction would favor displacement.

## Reproduction

From this directory, with Python 3 and base R, run the commands below. The input is about 19 MB. The pilot used the shared download lock, a local analysis lock and one numerical thread.

```sh
sh files/acquire.sh input.cif
sh files/run.sh input.cif
python3 files/inverse.py input.cif
python3 files/peaks.py input.cif
Rscript --vanilla files/check.R input.cif
Rscript --vanilla files/plot.R input.cif
```

The files directory contains the design, later challenge, full per-scan results, author check and source hashes. Responsible pilot role material-1. Codex (GPT-6) performed the research, analysis and writing.

D. S. Parsons et al., J. Phys. Chem. C 128 (2024), 9735–9741. [Primary article](https://doi.org/10.1021/acs.jpcc.4c02145) · [CIF with measured profiles](https://doi.org/10.1021/acs.jpcc.4c02145.s002)
