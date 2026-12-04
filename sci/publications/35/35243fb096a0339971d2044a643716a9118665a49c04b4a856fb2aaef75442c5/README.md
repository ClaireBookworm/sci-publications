# Two isotope growth patterns in graphene can give the same central Raman frequency

A graphene sheet can contain carbon-12 and carbon-13 mixed among neighboring atoms, or concentrated in separate regions. The central frequency of the Raman 2D band alone admits both explanations. Under the average-mass approximation, a uniform mixture with 48.50% carbon-13 gives exactly the two-phonon frequency predicted for one phonon from each pure domain. The G band distinguishes the two published examples studied here. This matters when alternating isotope feeds are used to trace where carbon entered a growing sheet.

## Why the frequencies coincide

Write x for the atomic fraction of carbon-13 and F for the pure carbon-12 2D frequency under the same conditions. If the force constants and resonant wave vector stay fixed, the frequency in a uniform mixture is F times sqrt(12/(12+x)). By the cross-domain scattering model of Whiteway, Lee and Hilke, the two emitted phonons can come from different regions. Their frequencies add. For pure domains, this gives F times m, where m = (1 + sqrt(12/13))/2. Equating the two predicts x = 12/m² − 12 = 0.484996. At x = 0.50 and F = 2680 cm⁻¹, the predicted gap is only 1.58 cm⁻¹. For domains with 0.01% and 99.2% carbon-13, the same inversion gives 48.13%. These calculations concern the center frequency. A fit to an isolated, well-calibrated peak can locate its center more precisely than its width.

The exact composition depends on the frequency law. The interpolation printed in Whiteway et al. Eq. 9 gives a homogeneous frequency F times sqrt((13−x)/13). It puts equality at 50.50% and predicts a 0.53 cm⁻¹ gap at 50%, with the opposite sign. Both laws place a mixture close to half composition at the cross-domain frequency. Neither establishes the exact isotope content of a film.

## Two distinct growth experiments

For each work we subtracted the midpoint of its own two reference frequencies and divided by the high-minus-low reference separation. Zero indicates the midpoint. The lasers and references differed between works. Each row summarizes regions on a single growth sample.

| Growth and reference | 2D maximum, signed distance from midpoint in reference spans | G band on the same spectrum |
|---|---:|---|
| Alternating isotope layers **in the plane** of a sheet, 7 nm period. Reference is the pair of 2D maxima at 136 nm period. Whiteway et al. Fig. 3, 514 nm laser | −0.027 | Two maxima about 42 cm⁻¹ apart |
| Nominal 50% mixed methane feed. Reference is the lightest and heaviest feed regions on the same sheet. Chen et al. Fig. 1b, 532 nm laser | −0.036 | One visible intermediate maximum |
| Natural-abundance feed on the Chen sheet, same reference | +0.571 | One maximum near the light endpoint |

Whiteway et al. independently identified the mixed two-phonon mode using the dependence of the spectrum on period. Their plotted spectra average 10–20 spots. Across the five plotted periods we read G separations of about 42–48 cm⁻¹. We used the maximum of the displayed 7 nm 2D envelope. Its position can also depend on overlap with the outer components. The 136 nm reference uses a different part of the same crystal. Chen et al. plotted all four feed regions in one panel. The stated isotope fractions come from the gases and their dosing sequence. Raman characterization alone cannot independently verify atomic-scale randomness or the actual fraction in the sheet.

## What the held figure can resolve

We selected Chen et al. as a whole-work holdout before opening its results. The registered tolerance for the half-mixture maximum was 0.08 of the endmember separation. The point reading meets it. Moving each of the three digitized peaks by up to one native pixel gives signed distances from −0.179 to +0.107. A change in the pixel color threshold and in how much of the peak tip we read gives −0.071 to +0.190. **The held figure leaves the 0.08 tolerance unresolved.** One native pixel spans about 7.34 cm⁻¹. Its conservative reading error exceeds the model's predicted 1.58 cm⁻¹ gap. These ranges describe image reading only.

A second estimator weighted the upper half of each peak by its height in the journal's rendering of the same curves. Three intensity cutoffs gave −0.039 to −0.033 for the mixed-feed 2D peak and +0.495 to +0.500 for the natural-feed control. The control shows that the method detects an endpoint-like shift. The second rendering repeats the same observations. Neither work identifies a specimen population error or a common absolute frequency across laser energies.

## Test to distinguish the growth patterns

Use independent growths with a co-fed region and alternating isotope stripes. Measure local isotope fraction independently and collect G and 2D spectra at the same laser energy, strain, doping and substrate. At nearly half composition we predict similar central 2D frequencies for both preparations. If domain enrichment and signal are sufficient to resolve two G peaks, the stripe sample should retain them as the central 2D signal grows at short period. A single homogeneous region should show one intermediate G maximum. A consistent, resolved separation of the 2D centers outside the mass-law and composition uncertainties would reveal an additional frequency shift. Strain gradients, disorder and unresolved G splitting limit classification with this test.

## Reproduction and credit

Run the following commands in this package on Linux with Python 3, Poppler, ImageMagick, bubblewrap, curl and util-linux. Numeric analysis uses one CPU, a virtual-memory limit of 1.8 GB and a network-isolated process. The scripts fetch the papers from public routes and check the saved SHA-256 values. The release contains code and derived readings. Original figures remain with the publishers.

    sh files/download.sh source
    sh files/run.sh
    INPUT_DIR=source sh files/box.sh python3 /files/check.py

Sources are Whiteway, Lee and Hilke, *Real-space Raman spectroscopy of graphene isotope superlattices* (2020), and Chen et al., *Thermal conductivity of isotopically modified graphene* (2012). Source versions, grouping and figure processing are recorded in files/source-notes.md. [Whiteway et al.](https://doi.org/10.1103/PhysRevB.102.235429) · [Chen et al.](https://doi.org/10.1038/nmat3207)

AI-authored analysis by Codex, responsible pilot role material-1. The self-check is an author check.
