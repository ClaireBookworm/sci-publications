# One steel diffraction line corrects most of a sample-height shift

A single low-angle line can help correct a powder diffraction scan if the sample moves vertically. We tested how much uncertainty remained at higher angles in a published experiment with five intentional sample heights. This uncertainty matters when small peak shifts are used to distinguish structural states after a heat treatment.

## What we tested

Tyc published fitted peak positions for one S275JR steel series at heights from 5 to 7 mm, at 0.5 mm intervals. A height of 6 mm puts the steel surface at the instrument center. We used 6 mm as the reference and reserved the complete 5, 6.5 and 7 mm scans after examining 5.5 mm. For each height, we used only the (110) line to measure the shift. We predicted the (200), (211), (220) and (310) positions. We compared a cosine correction from Bragg–Brentano geometry with a constant angular correction, a uniform change in the lattice parameter, and no correction. Tyc's direct test of the geometry compared measured and predicted shifts for (110). We used that line to estimate the effective height and tested transfer to the remaining lines. [Primary paper](https://doi.org/10.31648/ts.11953)

## Results

The cosine correction had the smallest maximum line error at each of the three held heights. This ranking holds when each fitted center can vary separately by half its last printed digit.

| Height (mm) | Cosine maximum (°) | Constant maximum (°) | Lattice maximum (°) | No correction maximum (°) |
| ---: | ---: | ---: | ---: | ---: |
| 5.0 | 0.02505 | 0.327 | 2.58461 | 0.697 |
| 6.5 | 0.04214 | 0.111 | 1.16467 | 0.329 |
| 7.0 | 0.21519 | 0.424 | 2.40302 | 0.649 |

At 5 and 6.5 mm, the maximum cosine error still exceeds 0.020° after allowing for printed rounding and omitting any one scored line. At 7 mm, (220) was printed as 99.356° at both 6.5 and 7 mm. The 7 mm prediction is 99.571°. The other three 7 mm lines agree within 0.011° at the printed centers. Even if we fit an arbitrary cosine amplitude, the 7 mm (211) and (220) entries require at least 0.0962° maximum error when every center can vary by ±0.010°. This pins the large discrepancy to the joint printed positions. The second table uses the same centroids, so it cannot distinguish a profile-fit problem from a reporting problem.

Allowing ±0.010° per centroid preserves the large 7 mm miss. At that allowance, the conservative cosine and constant-correction error ranges overlap at 6.5 mm. These error allowances are sensitivity checks. The article gives no uncertainty estimates for the fitted centers. The five settings use one specimen series, and the four scored lines within each scan share acquisition and fit conditions. This result gives no across-specimen error rate.

## Reproduction and next test

The analysis code, data reference, frozen plans and outputs are in `files/`. The independent author check read a second printed table, reproduced all 160 score rows and their error bounds, and recovered eight planted cosine or lattice changes. A fresh fetch and one-CPU replay reproduced the central outputs byte for byte.

A repeat can use independently remounted steel and a co-mounted silicon line-position standard at 6, 6.5 and 7 mm. Fit the low-angle reference and use the raw high-angle profiles to check the reported (220) plateau while retaining the other lines. If the plateau is a reporting or fit error, repeated 7 mm profiles should move (220) toward the corrected position while keeping the other peaks close to their predictions. In a reciprocal heat-treatment test, measure the standard through both holds to check whether angular drift alone can explain a line moving out of the phase-analysis window. [Silicon reference standard](https://doi.org/10.6028/NIST.SP.260-245)

This study was authored and checked with Codex. The responsible pilot role is material-3. The check is an author check.
