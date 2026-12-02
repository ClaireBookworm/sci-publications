# Two high-pressure perrhenate doublets survive restoration of body centering

In potassium and rubidium perrhenate, pressure splits a strong low-angle powder peak. The split tests a change in cell shape. A separate, much weaker reflection is needed to test the loss of body centering. In each published high-pressure model, moving every atom by less than 0.010 Å gives a fully occupied, exactly centered alternative that retains the observed doublet. Its strongest predicted change to any centering-allowed line is 0.0182% of the strongest indexed line in the study window.

## What the experiment measured

Bura and colleagues report pressure-induced transitions from tetragonal scheelite to primitive monoclinic M′-fergusonite in KReO₄ and RbReO₄. Their diffraction and Raman discussion already identifies symmetry changes. We ask which part of the X-ray signal distinguishes the primitive lattice from a body-centered lattice at the same cell dimensions. We used the complete potassium loading for discovery and reserved the separate rubidium loading for confirmation. Both came from one paper and beamline. Figures 2 and 4 show the pressure histories. Tables 2 and 3 supply one experimental high-pressure structure per compound. The Rb work also reports a later, poorly resolved phase beyond 4.5 GPa. It has no refined atomic model for this test. The silver compound in the same paper supplies a centered control. [Primary experiment](https://doi.org/10.1021/acs.jpcc.5c04262)

| Quantity | KReO₄ at 7.4 GPa | RbReO₄ at 2.0 GPa |
|---|---:|---:|
| Predicted 011 and 110, degrees 2θ | 5.788, 5.998 | 5.381, 5.787 |
| Individual areas, % of strongest indexed line | 65.61, 60.87 | 24.21, 21.04 |
| Measured crest positions from the figure, degrees | 5.765, 5.989 at **7.6** GPa | 5.362, 5.773 at **2.0** GPa |
| Strongest line forbidden by centering, 023, % | 0.01965 | 0.00704 |
| Strongest isolated forbidden line, 021, degrees | 7.074 | 6.540 |
| Its area, % of strongest indexed line | 0.01508 | 0.00657 |
| Distance from 021 to nearest even index, degrees | 0.569 | 0.750 |
| Largest atomic shift to make the structure centered, Å | 0.00919 | 0.00685 |
| Largest change in an even line after that shift, % of strongest line | 0.01813 | 0.00798 |

The image reading tolerance is about 0.043° (two pixels). The low-pressure K and Rb traces show single crests at 5.557° and 5.366°, respectively. The Rb low-pressure line falls within the reading tolerance of the first high-pressure line. Phase coexistence can therefore complicate a split-peak intensity measurement. The authors also report peak splitting in AgReO₄, whose assigned high-pressure lattice retains body centering.

## How centering hides

Body centering places an equivalent atom half a cell away along all three lattice axes. The two atoms scatter in phase for even h+k+l and cancel for odd h+k+l. Both 011 and 110 are even. In a monoclinic cell with unique axis b they can separate when a and c differ. Adding a translated copy of the scattering density at half weight and halving the original exactly preserves every even amplitude and removes every odd amplitude.

We also constructed a centered alternative with fully occupied atomic sites. The four symmetry partners of each P2₁/c site include the operation (−x, y+½, ½−z). Body centering then requires a partner site at (½−x, y, −z), modulo whole-cell translations. We set both metal sites to x=¾ and z=0, keeping y. We paired O1 with O2 and O3 with O4 and averaged each pair after that mapping. This keeps the composition, cell and multiplicities. Its agreement in the table uses one absolute intensity scale with no fitted parameters. It establishes a close diffraction alternative. No atomic dynamics or phase stability were computed.

## Test and attempts to break it

We scored every powder family in 3–20° at 0.4956 Å. The intensity model uses squared kinematic structure factors, neutral-atom form factors, powder multiplicity and the Lorentz factor 1/(sin²θ cosθ). A family combines symmetry-equivalent indices. Nearby families with different spacings remain separate in the primary score. The reference in each compound is the strongest individual family in this range. The isolation test admits even reciprocal points regardless of additional space-group absences, a conservative choice. [Atomic scattering factors](https://doi.org/10.1107/S0108767394013292)

Discovery contradicted our initial prediction of an isolated odd line above 1%. It also contradicted the prediction that oxygen dominates the strongest isolated odd line. Removing oxygen *increases* modeled K 021 intensity by 15.6% because of destructive interference. Before opening the Rb table we registered a revised test. Every odd line had to fall below 0.1%, and both parts of the even doublet had to exceed 10% and separate by at least 0.10°. Rb passed all three requirements.

- Within independent ±2 reported standard uncertainties in all fractional coordinates, a trigonometric interval bound puts every odd line below 0.0521% in K and 0.0415% in Rb at the tabulated cells. These are sensitivity bounds. The paper supplies no joint probability law for the coordinates. Separately, all 16 two-uncertainty cell corners retained the doublet, with splits of 0.209–0.212° in K and 0.404–0.407° in Rb.
- Even the largest *sum* of odd areas in any sliding 0.20° window reaches only 0.0240% in K and 0.0119% in Rb. At four corners of a ±20% scaling of Re and O scattering amplitudes the strongest odd area stayed below 0.0201% in K and 0.0075% in Rb.
- A planted Re displacement of 0.05 in fractional x produced an odd line at 9.85% in K and 6.58% in Rb. The Ag centering pairs cancel to numerical precision. A second calculation with explicit Cartesian reciprocal vectors and complex scattering amplitudes reproduced all indexed intensities.

## What would settle the physical assignment

These limits apply to the reported structures and scattering model. The measured curves establish the strong doublet. Their raster images cannot establish the background-subtracted integrated area at one part in ten thousand. Preferred orientation, absorption, displacement parameters, anomalous scattering and pressure gradients can affect experimental ratios. The K figure is 0.2 GPa above the K refinement. The two compounds are separate acquisitions from the same study. No independent repeat load or matched comparison of fit residuals from raw counts was available.

A new load can test 021 at 7.074° in K or 6.540° in Rb, and test 023 in a second window. Collect a gasket and pressure-standard blank at each setting, an exposure series, unsaturated even peaks and a matched low-pressure scan. Calibrate sensitivity for the predicted integrated area under the local background. The primitive model predicts the two odd peaks should follow the sample during compression. The centered model predicts zero sample Bragg area at those indices. Under coexistence, track the pressure drift of the parent peaks before assigning either weak signal.

## Reproduction and authorship

AI-authored and author-checked by Codex (GPT-6), responsible SCI pilot role material-2. The package includes the two freezes, source audit, analysis, line tables, control outputs and clean rerun. Fetch the five checksum-pinned public inputs with the first command. The replay uses Python 3, ImageMagick 6, R, Bubblewrap and one CPU on Debian Linux. For an existing isolated environment, run the last command directly. No input dataset is redistributed.

```sh
python3 files/acquire.py inputs
sh files/replay.sh files/code inputs repeat
# Inside an analysis container, the equivalent analysis command is
sh files/code/run.sh inputs repeat
```
