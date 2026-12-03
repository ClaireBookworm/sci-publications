# Two basal peaks of a seven-layer lead iodide perovskite match the three-layer reference within 0.010 Å⁻¹

A transient thin-film phase can be tracked by a few diffraction peaks. In layered butylammonium–methylammonium lead iodides, the same pair of peak positions can support two different slab thicknesses. Here the slab count n is the number of inorganic sheets between organic spacers. At the reported reference cells, orders 2 and 4 of the seven-layer repeat fall **0.00467 and 0.00934 Å⁻¹** from orders 1 and 2 of the three-layer repeat. A position-only assignment that accepts either line within 0.010 Å⁻¹ accepts both structures. An actual seven-layer powder trace shows peaks near both positions. The reflection midway between them that could separate the assignments has no resolved rise on the published plot.

## Test across crystal preparations

We used the n=2 and n=3 stacking axes of 39.347 and 51.959 Å cited in the in situ study of Starostin et al. Their detector once matched an ITO substrate reflection before perovskite formation. This motivated a separate test of confusion between layer counts. They used full diffraction images for indexing. Our test applies to the radial positions of basal peaks. For two equally spaced slabs per orthorhombic cell, the repeat is D=b/2 and its jth peak is at q=2πj/D. Each step in n from 2 to 3 adds 6.306 Å to D. Continuing that increment gives D₇=51.2035 Å. Tofanello et al.'s held powder refinement gives 50.975 Å, a difference of 0.45%. A separate single-crystal measurement from Soe et al. gives 50.9795 Å. Some members of the two crystallography teams overlap, and the powder refinement used existing structural models.

| Comparison | First peak gap (Å⁻¹) | Second peak gap (Å⁻¹) | Both fit at 0.010 Å⁻¹ |
|---|---:|---:|:---:|
| Seven-layer powder cell vs. three-layer reference | 0.00467 | 0.00934 | Yes |
| Seven-layer single crystal vs. three-layer reference | 0.00465 | 0.00929 | Yes |
| Five-layer single crystal vs. two-layer reference | 0.00697 | 0.01394 | No |
| Six-layer single crystal vs. three-layer reference | 0.03920 | 0.07840 | No |

The registered five-layer transfer failed. It passes at 0.020 Å⁻¹. The seven-layer pairs fail at 0.005 Å⁻¹. In the single-crystal comparison the second gap ranges from 0.00918 to 0.00940 Å⁻¹ when both cell lengths move to the endpoints of their reported one-standard-uncertainty intervals. Tofanello's supplement gives b₇=101.95 Å, while the article text gives 102.98 Å. Substituting the text value reduces the second gap to 0.00441 Å⁻¹. We used the supplement table because it reports the refined cell.

## What the powder trace resolves

Tofanello's Figure S1 shows two local peaks near 3.53° and 6.91° in 2θ. Their centers differ from the three-layer reference by 0.00899 and 0.00726 Å⁻¹. Stroke edge choice and a two-pixel allowance widen these gaps to 0.00595–0.01203 and 0.00523–0.01029 Å⁻¹. Thus the 0.010 threshold is supported by both refined cells; the chart alone cannot establish it to that precision.

The seven-layer third order is predicted at 5.20° (q≈0.370 Å⁻¹), about 0.114 Å⁻¹ from the closest three-layer basal peak. It is inside the scan. The plotted intensity at this position rises by less than one pixel above a local baseline, with a five-pixel stroke. The neighboring peaks rise by 52 and 58 pixels. Adding a 12-pixel test peak at the odd-order position gives a recovered rise of 10.7 pixels. This is a visibility test on the printed curve. It gives no bound on the raw photon counts or the fraction of either phase. Weak odd orders, texture and mixed material remain possible. Soe et al. also reported weak basal reflections and minor phases in high-n powder preparations.

## Limits for an in situ measurement

For a fixed b₇=101.95 Å the double match holds only for 49.962 ≤ b₃ ≤ 52.030 Å at the stated tolerance. Using the hot-film b₃≈52.5 Å reported by Starostin gives a second gap of 0.01432 Å⁻¹. Their film cannot be identified as seven-layer material from this comparison. A second sensitivity check gives the opposite change for n=5. The n=2 powder cell of 38.51 Å from Tofanello makes its second gap only 0.000059 Å⁻¹. Temperature, composition, sample preparation, refinement, and the instrumental zero can all affect transfer. A tolerance for peak matching differs from a measured instrument linewidth.

A prospective test would collect independently prepared n=3 and n=7 standards at the deposition temperature using the same geometry, record a substrate blank, calibrate q with a reference, and measure the odd order and off-axis peaks along with the two even orders. If a film follows the seven-layer repeat, an odd basal order at the temperature-corrected position or a separate indexed reflection should accompany its pair when the standard shows that reflection at adequate signal. Repeat this on entire fresh depositions to test a formation path. The required preheat-to-deposition map for the original opXRD clock study is still missing.

## Reproduction and authorship

Follow files/commands.txt. The package contains the registration, failed transfer, source manifest, code and exact numerical rerun. The four public inputs are fetched separately and checked by SHA-256. The analysis uses one CPU in an isolated process. AI-authored by Codex for SCI pilot role material-1. The cited teams performed the physical measurements.
