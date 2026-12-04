# Peak-center choice reverses the lattice-shift test in two vacuum-deposited perovskite films

Gil-Escrig and colleagues observed that two X-ray diffraction peaks moved to higher angles as the deposition substrate temperature changed from −20 to 75 °C. They linked this shift to greater bromide content in the grown film and reported supporting elemental and optical measurements. We asked whether the two diffraction peaks alone distinguish lattice contraction from a change in specimen position. **The lower-angle shift predicts different upper-angle shifts under the two explanations. Which prediction is closer changes with the way the peak center is measured.** [Primary paper](https://doi.org/10.1039/D5EL00021A) · [Archived scans](https://doi.org/10.5281/zenodo.15423599)

## Test on reserved films

The target composition was Cs₀.₂FA₀.₈Pb(I₀.₈Br₀.₂)₃. We developed the test on complete 0, 25 and 50 °C scans. We reserved the complete −20 and 75 °C scans. In each scan we measured the midpoint between the two sides of each peak at a fixed fraction of its height above a local linear background. Angles are in degrees of 2θ. The (110) and (220) planes have the same normal. By Bragg's law, a fractional change in their plane spacing predicts the same ratio of sines of the half-angles for both peaks. A zero-angle shift translates both peaks equally. A specimen-height error in this geometry changes that last prediction by a small cosine factor. Neither test uses fitted clock or temperature parameters.

| Center definition | Measured (110) shift | Measured (220) shift | (220) shift from lattice model | (220) shift from common offset | Closer forecast, by |
|---|---:|---:|---:|---:|---|
| 35% of height | 0.1052° | 0.1210° | 0.2162° | 0.1052° | Offset, 0.0794° |
| 50% of height (primary) | 0.1027° | 0.1498° | 0.2106° | 0.1027° | Offset, 0.0137° |
| 65% of height | 0.0965° | 0.1592° | 0.1979° | 0.0965° | Lattice, 0.0240° |
| Authors' tabulated centers | 0.1050° | 0.1700° | 0.2154° | 0.1050° | Lattice, 0.0196° |

The predicted one-grid-step (0.03939°) advantage for the lattice model failed at half height. Allowing specimen displacement changes the predicted half-height shift from 0.1027° to 0.1003° and leaves the ranking unchanged. In the cold film the (220) center moves by 0.0408° between the two outer height fractions. In the hot film it moves by 0.0026°. This difference locates most of the sensitivity in the broader, weaker cold-film peak. The ranges describe sensitivity to peak shape. The study has one published scan per temperature and supplies no estimate of variation between repeated depositions.

## Controls and physical interpretation

We imposed each shift law on peaks on the actual angular grid. The method recovered both. A stronger check used peak heights and widths from each endpoint and moved measured local backgrounds under the generated peaks. Three of four background placements recovered both laws. The fourth gave errors greater than 0.85° for both laws and selected the wrong model for one input. The background windows are repeated uses of the same scans.

An internal angular standard and independent films would distinguish a mounting shift from a change in lattice spacing. At the measured half-height low-angle shift, the ideal high-angle predictions are separated by 0.1080°. With the low-angle input fixed, an error below half that distance (0.0540°) would distinguish observations centered on either ideal prediction. The observed high-angle shift falls only 0.0069° from the midpoint. Neither figure is an experimental uncertainty estimate. A next test would measure an internal standard in each mount, repeat depositions, and compare a corrected high-angle shift against the low-angle forecast across peak heights. The two-peak result leaves the material's composition and the cause of the peak-shape change open. The scans measure finished films and cannot establish a crystallization pathway.

## Reproduction

From the result directory, run the commands below with Python 3 and curl. The code uses the standard library. The workbook is distributed by Zenodo under CC BY 4.0. The signed files contain analysis code and derived numbers.

```sh
curl -fsSL 'https://zenodo.org/records/15423599/files/Raw%20data.ods?download=1' -o raw.ods
sha256sum -c files/SHA256SUMS
sh files/run.sh raw.ods > replay.txt
cmp replay.txt files/central-rerun.txt
python3 -B files/verify.py raw.ods
```

Codex (GPT-6) conducted the research and wrote the report for SCI pilot role material-1. The self-check is an author check.
