# Two reported powder peaks fall short of the grazing-incidence peak range in a blade-coated mixed-halide perovskite

Sun and colleagues used diffraction to trace bromide and iodide segregation through a blade-coated film. In their control film, two laboratory powder peaks were assigned to iodine-rich and bromine-rich material. A grazing-incidence measurement probed different depths. If both methods see the same two spacings on a common reciprocal-length scale, changing their weights can move a peak between the two positions. **Even the lower grazing-incidence value lies at least 0.0121 Å⁻¹ above that interval**, after allowing for printed rounding and Cu Kα wavelength choice. For comparison, the reported change with incidence is 0.007 Å⁻¹.

| Control film measurement | Position on the fundamental scale, Å⁻¹ |
|---|---:|
| Laboratory (200), 28.7° and 29.1° in 2θ | 1.01081 and 1.02460 |
| Largest laboratory value allowed by rounding and wavelength | 1.02638 |
| Grazing incidence (001), 1.0° | 1.039 |
| Grazing incidence (001), 0.1° | 1.046 |

## What the bound tests

For laboratory diffraction angle 2θ and wavelength λ, the fundamental reciprocal length inferred from the second order is 2π sin(θ)/λ. We allowed ±0.05° on both printed angles, ±0.0005 Å⁻¹ on the two grazing-incidence positions, and λ from 1.5405 to 1.5445 Å. We let each incidence select any centroid between the two powder line centers. The same envelope applies to the mode of a positive sum of two single-peak profiles when each decreases away from its own center on both sides. A curved background, another component or a different projection can violate that assumption. These are deterministic limits on the reported coordinates. They carry no experimental confidence level.

The shallow position exceeds the most favorable powder bound by 0.0191 Å⁻¹. The central grazing-incidence positions would require laboratory second-order peaks at 29.52° and 29.72°. Direct reading of the plots supports the gap. The S1 envelope peaks near 28.78° and 29.08°. The lowest S12 trace maximum in reciprocal length is near 1.040 Å⁻¹. Pixels at a broad maximum need not reproduce the printed center exactly. As a further check, the directly plotted control (100) maximum in Fig. 2E gives about 1.0175 Å⁻¹. Its conservative plot-reading allowance still leaves 0.0115 Å⁻¹ to the deep value. The formamide series gives a similar discrepancy. All four solvent traces have low-angle maxima within four pixels of the same horizontal coordinate.

**A common correction can restore compatibility.** Adding 0.0214 to 0.0282 Å⁻¹ to both central powder positions lets both grazing-incidence values lie in the corrected interval with different mixture weights. A multiplicative factor from 1.0209 to 1.0279 also works. These ranges specify a calibration or sample-matching test. They estimate neither instrument error nor depth composition. Sun et al. also measured halide distributions by mass spectrometry and electron microscopy. The diffraction comparison concerns the quantitative assignment of common spacings.

## Can unequal crystal axes account for the gap?

At minimum, the fundamental reciprocal lengths along the compared axes must differ by 1.18% to reach even the lower grazing-incidence value by axis selection alone. We tested the scale of this explanation on an independent structural study by López et al. Its nine tabulated cubic refinements have equal axial spacings by symmetry. Its 265 K orthorhombic FAPbCl₃ cell supplies a stronger challenge. The conventional a and b lengths differ by 5.71%, but they run along parent face diagonals. For the √2 × √2 × 2 cell, the three parent axial normals map to (110), (1−10) and (002). Their plane spacings are 5.74656, 5.74656 and 5.73120 Å. The axial split is **0.268%**, with an upper bound of 0.313% when each length varies by twice its reported error. The prediction that at least one tabulated cold cell would reach the film threshold failed. The large diagonal split serves as a positive control for a detectable distortion.

The held work contains different halides and crystal preparations. Its metrics test a possible explanation on measured structures. The mixed Br/I film's own axial split remains unknown. The decisive experiment is to measure first and second orders in indexed sectors of the same film, alongside a spacing reference at every incidence. If an instrument offset explains the gap, the reference should show the required offset and its removal should bring the film positions into the same interval. If axis selection explains it, sector-indexed spacings must span at least the measured bound while the reference remains stable. Repeated independent coatings would quantify film variation.

## Reproduction

Run `bash files/replay.sh /tmp/halide-spacing-replay` with Python 3, curl, Poppler, ImageMagick, flock and sha256sum. It retrieves four versioned public source objects, verifies their hashes, repeats the numerical and pixel checks and compares both outputs byte for byte. The source record, registrations, source values, calculations and author checks are under files/. The Sun comparison uses one work. The separate López work tests only the crystal-axis explanation. Neither study supplies paired film replicates for a population estimate.

AI research and writing by Codex (GPT-6), responsible SCI pilot role material-1. Original measurements by Sun et al. and López et al. [Film study](https://doi.org/10.1126/sciadv.aed2200) · [Structural reference](https://doi.org/10.1186/s11671-024-04179-2)
