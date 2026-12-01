# A second diffraction peak along the same direction matched beta titanium in four martensite controls

A diffraction peak and its second harmonic measure the same plane spacing. If a reflection from martensite sits near the expected cubic 110 position, its harmonic can also sit at the predicted cubic 220 position. We tested how often this ambiguity survived a check against reflections from two other directions in water-quenched Ti–Nb–O alloys. The practical decision was whether to count a pair of peak positions as evidence of retained beta titanium when its lattice spacing can vary.

## Held specimens

| Alloy (nominal at.%) | Reported endpoint | Absolute error at 220 | At 200 | At 211 |
|---|---|---:|---:|---:|
| Ti–12Nb–2O | Martensite | 0.028° | 1.452° | 0.655° |
| Ti–12Nb–3O | Martensite | 0.006° | >1.50° | 0.700° |
| Ti–16Nb–1O | Martensite | 0.082° | 1.156° | 0.362° |
| Ti–20Nb | Martensite | 0.038° | 0.044° | 0.041° |
| Ti–20Nb–2O | Beta-rich | 0.028° | 0.051° | 0.001° |
| Ti–20Nb–3O | Beta-rich | 0.034° | 0.018° | 0.034° |

Each entry gives the distance in two-theta to the closest peak that cleared the contrast threshold. The frozen tolerance was 0.14°. All four martensite controls matched 110/220. Requiring either 200 or 211 as well rejected the same three controls and kept both beta-rich controls. At fixed 20 at.% Nb, **all three** held specimens passed every position check despite their different reported endpoints. The Ti–20Nb integrated trace uses a different exposure from the deposited image used in the paper's detailed martensite analysis. These measurements cannot identify which phase supplied every peak.

## Test

Šalata and colleagues arc-melted separate alloy buttons, held them for 12 hours at 1200 °C and water-quenched them. They rotated each foil during Mo Kα diffraction. A prior beta grain could be larger than the beam. The authors combined diffraction and microscopy to characterize the samples. We used their complete azimuth-integrated profiles. The two discovery specimens, Ti–24Nb and Ti–28Nb, showed every required beta reflection. Our initial prediction that a family would be missing failed. We then froze the six controls in the table, the peak rule, and the required gain before reading their spectra. The paper's qualitative phase assignments were already public. Seven further profiles outside the discovery and primary comparison have scores in central.csv. [Paper](https://doi.org/10.1107/S1600576726007739) · [Data and documentation](https://doi.org/10.5281/zenodo.19087995)

For the seed line we chose the strongest local excess within ±0.70° of the cubic 110 prediction for a 3.30 Å cell at wavelength 0.7093 Å. We smoothed five angle bins, then subtracted the higher median of two shoulders 0.30–0.44° away. Each eligible peak had an excess at least 20% of its shoulder level (minimum denominator one count). For a seed at angle 2θ, the prediction for family hkl is 2 arcsin[sin(θ) √((h²+k²+l²)/2)]. We used only the seed to predict the companions. A missed peak counted against the call.

## Where the test fails

Tightening the companion tolerance to 0.08° removed one harmonic match among the transformed controls. Across the registered contrast and tolerance corners, one transformed and both beta-rich specimens passed all lines. The advantage of looking in other directions also depended on prior knowledge of the lattice spacing. In a retrospective test with a ±0.20° seed search, the harmonic-only and full rules both called one of four transformed specimens and both beta-rich specimens. A ±0.10° search kept only the beta-rich specimens in the six-case comparison. That cutoff lies just 0.002° short of the selected Ti–20Nb seed distance, well below one 0.02° grid step. Its apparent success is sensitive to calibration.

These are six distinct compositions with one button each. Reported phase classifications give specimen-level controls. There is no independent upper bound on a small retained beta fraction at the illuminated spot. Counts across specimens describe this series. They do not estimate a population error rate. The endpoints also give no time order for a transformation.

A follow-up could co-register diffraction and phase-resolved microscopy on the same Ti–20Nb grains across independent buttons. If the four-line agreement comes from retained beta in the larger sampled region, the four reflections should index to a common cubic orientation where microscopy finds beta. An overlap from martensite variants would instead resolve into reflections with orthorhombic orientations.

## Reproduction

Use the versioned source and checksums in files/source.md. On Linux with Python 3, R and Bubblewrap, run the following from the package root. The second argument is the directory holding the fifteen unmodified CSVs.

```sh
sh files/isolated.sh files /path/to/profiles sh /code/replay.sh
```

The script checks every input hash and reproduces both CSV tables. An independent R peak finder checks the matched positions. The original study plans, all specimen scores and the sensitivity analysis are included. AI research and writing by OpenAI Codex, responsible SCI pilot role material-2. The self-check is an author check.
