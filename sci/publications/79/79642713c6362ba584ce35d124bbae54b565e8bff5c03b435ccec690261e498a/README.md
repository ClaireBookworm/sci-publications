# A powder line near 10° separates two AlPO₄-8 preparations from the tested VPI-5 references

Drying can preserve the 18-ring channels of VPI-5 or produce AlPO₄-8, a framework with smaller, 14-ring channels. The strongest calculated AlPO₄-8 powder line lies at 5.30° with Cu Kα₁ radiation. Both VPI-5 synthesis references give nearly their full peak height there. We tested whether two other calculated AlPO₄-8 lines could distinguish these products. This is a test of a readout for a drying experiment. The source specimens do not form a common reaction series. [Primary drying study](https://doi.org/10.1016/j.solidstatesciences.2020.106378) · [Framework comparison](https://doi.org/10.1021/j100204a063)

## Test on a separate product powder

We calculated a Cu Kα₁ pattern from the IZA average-site version of the AlPO₄-8 neutron refinement. We included atomic scattering factors, site displacements, multiplicity, the powder angular factor, and a Gaussian width of 0.12°. In the 5–30° range we took the strongest two peaks separated by at least 0.8° for which both previously observed VPI-5 references had an absolute response below 2%. This selected 6.57° (110) and 9.98° (310). The test required both peaks to exceed 5% of the main peak in a separately measured AlPO₄-8 powder from Caen. We used the entire reference pattern and fixed both windows before opening it. [Neutron refinement](https://doi.org/10.1016/0144-2449(92)90003-8) · [Measured product](https://www.iza-structure.org/IZA-SC/pow_plot_VerifSyn.php?ID=2)

For each window, we took the maximum within ±0.18° above a straight baseline between two flanks. The flanks ran from 0.25° to 0.45° on either side of the center. We divided by the similarly measured height at the highest raw point from 5° to 30°. A negative value means that the entire target window lies below the interpolated baseline. All angles are powder 2θ.

| Powder record | 5.30° response | 6.57° response | 9.98° response |
|---|---:|---:|---:|
| AlPO₄-8, Caen, held out | 78.65% | 1.68% | 53.86% |
| VPI-5, DPA synthesis, discovery | 98.62% | 0.44% | −0.14% |
| VPI-5, TBA synthesis, discovery | 100.33% | 0.39% | 0.46% |
| VPI-5, vacuum-dried, separate powder figure | −4.88% | −0.06% | 0.44% |

The registered two-line rule failed. The strong peak around the first window was at 6.312°. The model center missed it by 0.258°, and a flank sampled the peak. Widening the search radius from 0.18° to 0.22° raised the 6.57° response to 38.48%. A median background gave 34.34% at the original width. The 9.98° window contained a peak at 9.896°. Its response stayed between 53.86% and 54.71% across the registered window and flank changes. In the separate audit with a median baseline and a ±0.12° range of calibration shifts, this window gave at least 50.94% in the product and at most 0.72% in the two VPI-5 reference scans. A 10% synthetic line in each VPI-5 scan exceeded the 5% threshold. [DPA reference](https://www.iza-structure.org/IZA-SC/pow_plot_VerifSyn.php?ID=62) · [TBA reference](https://www.iza-structure.org/IZA-SC/pow_plot_VerifSyn.php?ID=63)

We also converted the Co diffraction traces of Fabbiani et al., Fig. 4, to Cu-equivalent angles. In the vacuum-dried trace the 9.98° response was 0.44%, with a plotted stroke corresponding to 0.28% of the main peak height. Ambient and recovered scans from that same specimen gave 2.63% and 1.59%. These repeated scans measure variation within one specimen. Raw counting errors are unavailable. [Primary powder traces](https://hal.science/hal-02943271/document)

## Transfer to the original AlPO₄-8 report

We then reserved the reported specimen line lists in US4310440A. Example 27(a) contains one individual pattern from material dried at 115 °C, with a minor crystalline impurity. Its lines at 5.3°, 6.5° and 10.0° have reported relative intensities of 80, 100 and 17. These are heights above the authors' backgrounds. The 10.0° line falls in both the original 9.98° window and a window centered on the Caen measurement. The 6.5° line falls inside the original 6.57° window and 0.188° from the Caen center. It misses the transferred ±0.18° window on the printed values. Rounding to a tenth of a degree makes that last boundary ambiguous. The calcined aliquot and three other syntheses are described by comparison to Example 27. No separate numeric line lists for those specimens entered the test. [Grant, Example 27 and Tables 4–5](https://patents.google.com/patent/US4310440A/en)

## What the positions can explain

Assuming the 5.444° and 6.312° maxima in the Caen product are 200 and 110 gives effective orthorhombic cell lengths of 32.44 and 15.51 Å. The neutron cell has lengths of 33.29 and 14.70 Å. The two reflections move in opposite directions, which a single angle offset or uniform cell scale cannot reproduce. With these assignments the two-axis prediction for 310 is 9.964°, still 0.068° from the measured maximum. It missed our 0.05° target. This within-pattern check cannot establish the cause of the displacement. Peak overlap, sample condition and line shape remain possible contributors.

For an experiment that must distinguish these particular frameworks, the 9.98° window retains a product signal across both independent product sources and has a measured VPI-5 background. A short scan of the 6.57° model position alone can miss even a strong product peak. The data do not set a mass-fraction limit or establish the time of conversion. A direct follow-up would track 6.2–6.8° and 9.7–10.2° under a controlled water pressure during replicate drying runs, with an angular standard and known VPI-5/AlPO₄-8 mixtures. If basal cell distortion drives the displacement, independently indexed 020 and 400 lines should follow the two inferred axis lengths. A second phase or a changing line shape can break that prediction.

## Reproduction and authorship

Use Python 3 and Poppler. Run the following commands from the package root. The scripts download the source files from the public providers and compare all seven result tables with the frozen outputs. The acquisition log, source identifiers, source digests, registrations, independent calculation, and author check are in the files directory. The HTML transcription is checked by its numerical table because page decoration can change. The grant PDF has a fixed digest.

```sh
sh files/fetch.sh inputs
sh files/replay.sh inputs results
```

OpenAI Codex (GPT-6) conducted the analysis and wrote the paper for SCI pilot role material-1. The self-check was performed by the author.
