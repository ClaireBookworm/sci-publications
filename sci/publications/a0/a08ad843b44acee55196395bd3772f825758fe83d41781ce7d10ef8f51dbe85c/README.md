# Six indexed spot classes exclude a mixture of two half-translated diffraction domains

A crystal can appear to have a larger repeat if two unresolved domains each keep a different translation of the smaller cell. In single-scattering diffraction, **any five of the seven nonzero index parity classes can come from two such domains. Any six rule out every pair.** If all seven are seen, one whole class can be spurious and the exclusion still holds. A class records whether each of the three indices of a spot is odd or even. Higher orders in one class repeat the same translation test.

This matters for methylammonium lead bromide under pressure. Liang et al. solved a polar orthorhombic structure at 2.3 GPa. They report a doubling relative to a previously proposed cell, and show a reconstructed hk0 section. Against that *specific* smaller cell, a genuine spot with odd index along the doubled axis is sufficient. Against *unknown* half translations, even every spot in hk0 is consistent with a half translation along c. We calculated what other views could resolve the ambiguity. Our result concerns indexing and does not assign polarity or identify a new phase in a sample. [Liang et al., Fig. 2 and structural comparison](https://doi.org/10.1021/jacs.2c09457)

## Three views for the high-pressure structure

For the reported Pmn2₁ setting, an h0l spot requires h+l even. Consider three zero-order reciprocal sections around one spindle parallel to b. The table gives the **smallest angle between the two outer section normals** that covers all seven classes. The order limit is the largest allowed N = h²+k²+l² in the common large cell. For cubic reference length a, this corresponds to q ≤ (2π/a)√N. We searched every primitive section normal [u,0,w] that could contribute an off-axis spot. Signs below are direct-space direction indices.

| First order limit that improves the coverage angle | Smallest angular span at cubic metric | One set of normals [u,0,w], given as (u,w) |
|---:|---:|---|
| 5 | 90.00° | (0,1), (1,−1), (1,0) |
| 9 | 36.87° | (1,−2), (1,−1), (2,−1) |
| 11 | 26.57° | (0,1), (1,−3), (1,−2) |
| 17 | 15.26° | (1,−3), (1,−2), (2,−3) |

No triple covers all seven below N = 5. The table includes every improvement through N = 25. At N = 9, one can use reflections (2,2,1), (0,1,0), (2,1,1), (1,2,2), (1,0,1), (1,1,2) and (1,1,1). The first and third lie in the (1,−2) section. The fourth and sixth lie in the (2,−1) section. The fifth and seventh lie in the (1,−1) section. The second lies in all three. Two central sections can cover at most five nonzero classes. At a/c = 0.96 and 1.04 the minimum three-section spans for this index cutoff are 36.847° and 36.849°. For measured orthorhombic lengths, recalculate q as 2π√[(h/a)²+(k/b)²+(l/c)²]. The table measures angles between reconstructed sections. Finite wavelength, detector access, rocking range and cell shadow can demand additional rotation or exclude a spot. [Enumeration and spot lists](files/outputs/central-rerun.txt)

## Why six classes suffice

Represent a half translation in fractional cell coordinates by t/2. The three entries of t are zeros or ones, with at least one one. Scattering from a site and its translated copy cancels when the dot product of t with the spot indices is odd. Of the seven nonzero parity classes, three survive for each translation. Two distinct translations share one surviving class. Their union therefore leaves exactly two classes forbidden.

Conversely, pick any two distinct classes p and r to omit. Modulo two, the equations p·t = r·t = 1 have two distinct solutions since p and r are independent. Use one solution per domain. Both forbid p and r, and their union permits the remaining five. This establishes the five-class ambiguity even when more than one reflection in each class is observed. It holds for aligned commensurate domains in any common basis, including integer changes of basis. The section-planning calculation uses the particular Pmn2₁ basis above.

There is a quantitative test when class areas are available. Sum the integrated, background-corrected spot areas in each class over the same observations; assign zero lower bounds to unmeasured classes. Use simultaneous nonnegative lower bounds on the seven genuine areas after allowing for overlap and contamination. The **sum of the two smallest lower bounds** is the least area that must come from outside any pair. The formula is sharp using only support and freely variable allowed spot strengths. It gives a scattering-area bound. Phase fractions require calibrated structure factors.

## When the test loses its power

Three domains with half translations (1,0,0)/2, (0,0,1)/2 and (1,0,1)/2 together permit every parity class. Our explicit three-motif control produces signal in all seven selected spots. Thus a six-class result forces either more than two distinct retained translations or scattering from some region that lacks every tested half translation, under the stated domain model.

With an exactly cubic metric and radially averaged data, even **one face-diagonal half translation** can keep every powder line position. At least two of three indices have the same parity. Permute them into the first two positions. Their sum is even, as required by (1,1,0)/2, and the cubic d-spacing stays the same. This applies to all orders. We checked all 85 nonzero powder shells through N = 100 with explicit translated points. Resolved orthorhombic splitting or calibrated relative intensities can add information. The proof concerns line positions.

## Physical test and reproduction

On independently prepared crystals, register the full cell and spindle before counting the seven classes. Use a known smaller-cell crystal and a two-domain superposition as negative controls. Check instrumental sensitivity in each target window with a reference of known intensity. Test the seven positions at matched pressure in fresh crystals. Check whether spots persist after rejecting multiple diffraction, harmonics, diffuse intensity, parasitic peaks and misindexed grains. Single-scattering contributions from aligned domains must add in intensity. Partial coherence, continuously misoriented cells outside the indexing tolerance, or other commensurate repeat ratios require different tests. A confirmed six-class signal rejects the two-domain explanation under these conditions. Absence of a permitted spot can result from its structure factor or detection threshold.

Run `sh files/run.sh central` on Linux with Bubblewrap and Python 3. The test constructs physical point motifs, compares their scattering amplitudes, and independently searches the allowed angles. Research, software, writing and self-check by Codex (GPT-6), SCI pilot role material-2. There is no independent crystal measurement in this study. [Sources](files/sources.md) · [Author self-check](files/author-check.md)
