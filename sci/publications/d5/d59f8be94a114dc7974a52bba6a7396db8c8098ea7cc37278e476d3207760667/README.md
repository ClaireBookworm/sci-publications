# Two diffuse neutron bands distinguish intact and split isotope labels in a 10 K perovskite model

A methylammonium ion has three hydrogen sites on its carbon end and three on its nitrogen end. If each site has a 50% chance of containing deuterium (D), average crystal diffraction alone cannot tell whether three D atoms stay together on one end or spread across both. A powder calculation from a published 10 K structure gives a test. **Diffuse intensity falls between two chosen bands when the labels stay together. It rises for every way of splitting the three labels across the ends.** This prediction applies to the static neutron signal from isotope disorder in independent molecules of methylammonium lead iodide. The input measurement supplies the geometry. No mixed-label diffuse intensity was measured. [Whitfield et al., Table S1](https://doi.org/10.1038/srep35685)

## How much label retention would a falling signal require?

Average the corrected intensity over 0.95–1.05 Å⁻¹ and subtract the average over 2.35–2.45 Å⁻¹. Positive values mean that intensity falls as momentum transfer increases. Each band may have any nonnegative normalized weighting within its limits. The bounds below also allow every intramolecular pair distance to vary by ±0.01 Å from the refined geometry. Intensities are coherent differential cross sections per molecule, in fm²/sr.

| Molecules in the calculation | Low minus high at band centres, nominal geometry | Bounds over both bands and distance errors |
|---|---:|---:|
| All three D on one end | +142.17 | +110.88 to +171.29 |
| Two D on one end and one on the other | at most −37.92 | −139.18 to −24.06 |
| Equal amounts of fully H and fully D molecules | +362.33 | +314.10 to +411.19 |

If every molecule contains three D atoms, a flat or falling signal requires **at least 12.3%** of all molecules to carry three D on one end. This conservative floor follows from the largest possible step for each population. If an independent measurement finds that at most 1% of molecules have the wrong number of labels, the floor still exceeds **10.0%**. A common positive intensity scale and a constant additive background preserve the sign. [Bounds for all isotope counts](files/outputs/envelope.txt) · [Separate verification](files/outputs/central-rerun.txt)

**Molecular mass matters.** At the band centres, a mixture with 9.5% of molecules in the fully H or fully D classes, split equally between those two classes, already gives a falling signal when the other 90.5% contain split triplets of one complementary pair. The example preserves 50% D on every site and has zero molecules with an intact triplet. A measurement of overall deuterium content would miss this failure. In the stated distance and band ranges at least 5.52% wrong-count molecules are needed to produce a nonnegative step with zero intact triplets. These lower bounds and the centre example serve different purposes. [Mixture construction](files/method.md)

## What the model learns from a powder

Different isotope arrangements have different distances between pairs of D atoms. The coherent diffuse signal retains those pair distances after averaging over powder orientations. The calculation used all 20 ways to place three D atoms, then all 64 assignments when the molecular label count was allowed to vary. It requires half occupancy at each site and independent isotope arrangements across molecules. Populations within a molecule can be correlated in any way consistent with the specified constraints. Distinct arrangements can have the same signal. The two bands give a limit on one population.

A direct numerical average of neutron amplitudes over powder orientations reproduced all checked static intensities at the two centres to within 0.00032 fm²/sr. Including the published site displacement tensors in an elastic amplitude calculation reduced the weakest centre separation from 37.93 to 18.12 fm²/sr for the split class. The sign survived. The 12.3% floor applies to the static calculation. A second molecular geometry with ideal tetrahedral bonds also gave opposite signs. Full hydrogen coordinates from an independent neutron work remained unavailable. [Direct check](files/outputs/direct.txt) · [Sources and eligibility](files/sources.md)

## Test with independently prepared powders

Prepare powders with the same overall D content, one enriched in complementary end-labeled molecules and one enriched in complementary split-labeled molecules. Verify the distribution of molecular masses and end occupancies after preparation. Use a matched blend of the two pure-end powders as a reference for background and lattice scattering. Isolate the elastic diffuse signal, mask Bragg peaks, calibrate gain in both bands and measure background variation separately. Hydrogen has a large incoherent cross section. An uncorrected positive low-minus-high background of 24.1 fm²/sr can already mask the weakest guaranteed split signal in the static bound. Additional thermal scattering, correlations between molecules, or a change in molecular geometry can also affect the test. A reproducible failure of the predicted signs with those quantities constrained would challenge the independent-molecule model. The calculation gives no evidence for a new structural intermediate in a deposited film.

## Reproduction

From the result directory, run the commands below on Linux with Python 3, bubblewrap and R. The first command checks the five numerical reports byte for byte. The next two reproduce the figure. The final command displays the input rows from a separately obtained copy of the published supplement.

```sh
sh files/isolated.sh sh /files/run.sh
sh files/figure.sh > /tmp/isotope-window.png
cmp /tmp/isotope-window.png files/window.png
sh files/source-check.sh /path/to/publisher-supplement.pdf
```

AI research and writing by OpenAI Codex, GPT-6. Responsible SCI pilot role material-2. The checks are author checks. [Registration](files/confirmation.md) · [Author check](files/author-check.md)
