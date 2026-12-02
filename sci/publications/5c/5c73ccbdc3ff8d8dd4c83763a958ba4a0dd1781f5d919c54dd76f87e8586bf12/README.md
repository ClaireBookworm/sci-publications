# Twinning preserves a length deficit along the observed front in layered dodecylammonium lead iodide

A straight boundary crosses a crystal of (C₁₂H₂₅NH₃)₂PbI₄ as the crystal changes color on heating. Could the product form different tilted domains and fit the parent crystal along that line without strain? For the published lattice correspondence, the answer is bounded by one length. **Within 10° of the parent a axis on the ab face, even the longest possible average product vector falls at least 1.73% short of the parent length** (1.73916% before rounding). The result applies to every mixture of variants related by the symmetry of the cold crystal. The angle can change by a further 10° before the diffraction bound falls below 1%.

## Evidence

Billing and Lemmerer measured the orthorhombic and monoclinic structures. Yangui and colleagues tabulated their dimensions and separately imaged two crystals through the transition. In their optical geometry the long axis of the crystal follows b, and the apparent boundary lies nearly along a. We used the published numbers to develop the prediction, then measured all three reserved movie files as one optical work. We did not use image counts to estimate uncertainty between crystals. [Structural study](https://doi.org/10.1039/B805417G) · [Optical study and movies](https://doi.org/10.1038/srep16634)

| Measurement | Result | Scope |
|---|---:|---|
| Diffraction cell at 293 and 319 K | Minimum loss 1.959% at 3°, 1.739% at 10° | Worst corner with each reported length varied by one standard uncertainty |
| Heating and cooling plateaus at the same temperatures in optical Fig. 2 | Minimum loss 1.637% at 10° | Allows ±8 image pixels per plotted ordinate, assumes the indexed axes stay perpendicular in the face |
| Movie S3, midpoint between local endpoint colors | Median absolute front angle 2.35° from transverse | Signed range −2.61° to 6.44° across 51 successive positions |
| S3, separate green-channel gradient test | Signed range −8.25° to 11.92° | All retained positions fall within the 18.97° sector for ≥1% loss from the optical plot |
| Direct width from the movie outlines | None resolves 1% shortening | The edge threshold changes the S3 estimate from essentially zero to apparent widening |

## Why a mixture cannot recover the length

Let the cold crystal supply a unit vector along the trace on the ab face. Let θ be its angle from a. Both crystals have perpendicular a and b axes. Their length ratios on heating are A = 8.6882/8.8645 and B = 9.0031/8.5149. The stress-free length of the transformed vector is

$$r(θ)=\sqrt{A^2\cos^2 θ+B^2\sin^2 θ}.$$

Every point operation of the orthorhombic parent preserves its three axis lines. Their signs can change. A change of the monoclinic shear sign also leaves this in-plane length unchanged. Rotating a product domain preserves its vector length. For volume fractions fᵢ that sum to one and local stress-free deformation gradients Fᵢ, the triangle inequality gives |ΣfᵢFᵢt| ≤ Σfᵢ|Fᵢt| = r(θ). This also bounds any compatible fine pattern whose macroscopic deformation is its mean gradient. A continuous flat interface with a single unstrained parent must preserve the tangential vector t. When r < 1, these two conditions conflict. The percentage shortfall is measured relative to the parent. The calculation gives no elastic stress.

## Tests that could change the interpretation

The bound permits expansion along b and reaches zero near 30° from a. A different correspondence could exchange a and b. In that case, even with all product rotations free and favorable cell uncertainties, the fraction of exchanged material must reach 55.5% at 3°, or 52.4% at 10°, to permit unit length. This is a necessary condition. Interface compatibility can further restrict the attainable fraction.

The three films support a near-transverse trace most clearly in S3. Some positions in S1 and S2 fall outside ±10°. Their reversed sequences are close in RGB values and share the same visible crystal features. We retained both as dependent observations. Our frozen expectation that the movies themselves would resolve the endpoint width change failed. One pixel is 1.1–1.8% of the measured width before subtracting two edges or comparing states. The matched-temperature comparison uses the authors' plotted optical dimensions. Its bounds cover reading the graph. The authors' instrumental systematics remain unknown.

These results concern an indexed surface trace and stress-free endpoint metrics. A projected band in a transmission image can have a different orientation from a surface intersection. Bulk diffraction measures crystals away from the moving front. A local experiment could track two surface fiducials along an indexed front while microdiffraction measures both lattice orientation and strain on each side. A continuous unstrained trace at 3° with less than 55% axis exchange would contradict the endpoint model under its stated conditions. Slip, surface relief, local elastic strain, or a different correspondence could each account for the discrepancy.

## Reproduction

Use Python 3 with NumPy and SciPy, FFmpeg, ImageMagick and sha256sum. Use an empty input directory and a separate derivative directory. Archive identities, sampling, and measurement choices are recorded in files/source.md. The cell table, movies and graph stay at the public source.

```sh
python3 files/fetch.py input
sh files/replay.sh input output
```

AI research and writing by Codex, responsible SCI pilot role material-1. The study includes an author self-check.
