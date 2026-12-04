# At least 285 of 538 bassanite needles in one gypsum core lie more than 60° from the compression axis

During gypsum dehydration, do needles grow preferentially across the load axis, or does tomography preferentially detect needles in that direction? Gilgannon et al. measured this fabric at less than 0.3% axial strain. Their passive-rotation model already showed that large rotations would need much more strain. Here we ask how strong a detection bias would have to be to produce one of their measured fabrics. [Primary paper](https://doi.org/10.1130/G51612.1)

In the published map of core VA_s_1, **285 distinct marks fall outside the 60° cone** about the compression axis. The caption and panel identify 538 measured needle axes. Even if every remaining needle lies inside the cone, the axial share is at most **253/538, or 47.03%**. This count sets an upper limit without assigning directions to overlapping markers at the plot rim.

## What detection bias would this require?

An isotropic distribution of unoriented lines puts half inside a 60° cone about an axis. Let the axial stretch divided by lateral stretch be k. After a homogeneous deformation, a line initially at angle t to the axis has tan(t') = tan(t)/k. The fraction outside the cone after deformation is therefore f = 1/sqrt(1 + 3k²). As a sensitivity test we allow twice the reported strain resolution in shortening and conserve volume. This gives k = 0.994 to the power 1.5 and f = 0.503389. The paper documents the strain resolution. Volume conservation in this calculation is a model assumption.

Suppose the *actual finite population* of eligible needles has at most this fraction outside before any are lost to detection. Suppose also that each counted mark represents a separate needle in the correct angular class and that loss is the only measurement error. A population of M needles can then supply at most fM outer needles. Thus M must be at least ceil(285/f) = **567**. The map contains 538 measured axes. This model requires **at least 29 missing needles**. Ignoring integer rounding gives a missing fraction of at least 4.97%. Dividing the measured axial-to-outer odds by the corresponding model odds gives an axial retention efficiency at most **0.900 times** the outer efficiency. Each is a bound. Additional outer needles among the unresolved marks tighten it.

The starting distribution matters. A finite population with 47% axial needles after stretch can give this lower count with complete detection. Spatially correlated nuclei, inherited crystal orientation, or chance variation among finite cores can produce an initial imbalance. Isotropy of an ensemble alone does not set a minimum number missing in any single core. The observations measure directions. No missed physical needle was observed directly.

## From the published maps to a count

Figures 3b and 4 show the same early VA_s_1 observation at two different print scales. Both use a lower-hemisphere equal-area projection with the load axis at the center. A polar angle t maps to radius R sqrt(1 − cos(t)). We obtained the native images from pages 18 and 19 of the accepted manuscript and used the circle borders for registration. The source SHA-256 and acquisition route are in the source note.

In Figure 3b we joined touching dark pixels, including diagonal contacts, at gray level below 155 on an eight-bit scale. A mark had to contain at least four pixels below 130. The four dominant contour fills in this map have gray values of 185, 211, 233 and 248. We counted a connected patch once, including merged dots. We excluded the outer six pixels of the disk and required the entire patch to lie beyond 62°. We then required dark ink below 140 within two pixels in each coordinate of the corresponding position in Figure 4. We assigned every unresolved direction adversely. An independent scanline implementation gave 285. The listed coordinates identify each accepted mark. The two printed figures share the same core, scan and needles.

| Challenge | Outer count or consequence |
|---|---|
| Vary the two grayscale cutoffs over nine combinations | 273–290 marks |
| Allow ±2 pixels in both center coordinates and radius, plus 2 pixels in mark position | All 285 still lie outside 60° |
| Also allow the core axis to tilt in any direction | At 1° at least 275 remain outside. At 2° the guaranteed count falls to 268. |
| Force a blank gap between nearby marks before counting them | The stricter rules merge visible dots. Several counts fall below 271, the threshold for this missing-needle bound. |
| Remove suspect outer marks from the central count | Removing 15 would allow the complete-detection model. |
| Add known markers to two registered synthetic contour maps | The scanline reader finds zero on the blank and all 60 outer markers with 30 axial markers present. |

The sensitivity ranges describe uncertainty in reading the figure and setting the axis. We did not estimate a population confidence interval. The central arithmetic applies to the photographed specimen and its nominal loading axis.

## Scope of the test

The discovery set was the complete Gilgannon et al. paper. Figure 4 includes VA_s_1, VA_A and VA10. The first method located 415/538, 680/921 and 1153/1786 markers respectively. Among located markers, the axial shares were 26.3%, 31.6% and 41.1%. The prediction that the axial deficit would remain at least ten percentage points after allowing for unresolved markers failed. VA_A and VA10 did not establish a positive loss bound in the conservative first count. VA10 has no second rendering in Figure 3b. The two-rendering counting method was developed after discovery. There is no independent confirmation core. No inference here assigns independent acquisitions to individual needles.

A discriminating next test would inject rods with known orientations into blank reconstructions of independent cores, with rod size, attenuation and position matched to early bassanite. Measure both orientation-dependent recovery and angular class errors. A lower bound on the axial-to-outer recovery ratio above 0.900, small class error, and an independently supported starting axial fraction of at least 49.66% would exclude detection loss alone for the central count. A separate early measurement of the starting fabric is essential to distinguish detection, inheritance, nucleation and growth.

## Reproduction

Use Linux with Python 3, Poppler, ImageMagick, bubblewrap and coreutils. From the result directory run the commands below. The input PDF stays outside the package. The analysis runs on one CPU with one numerical thread, no network and an address-space limit of 1,800,000 KiB.

    sh files/acquire.sh inputs
    sh files/run.sh inputs > result.txt
    cmp result.txt files/central-rerun.txt

The complete numerical record includes the connected-marker, separated-marker, print-matching and adverse counting tests. The last lines report the independent count and the geometry challenge. AI research and writing by Codex, responsible SCI pilot role material-1. The self-check is an author check.
