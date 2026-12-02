# A depth gradient distinguishes two nine-layer stacks with identical ordinary diffraction

Two stacks can put a change of layer placement at different depths and still give the same intensity at every diffraction angle. We found the earliest such pair in a finite model with three allowed lateral placements and a known sheet count. Counting from the same end, the sequences are **ACACBCACA** and **ACABABACA**. The first three sheets agree. The fourth and fifth differ. Neither relabeling the placements nor turning the stack over changes one sequence into the other.

A small gradient in illumination lets one directional reflection distinguish these stacks. For an amplitude that falls by a factor of exp(−0.08) across the stack, the largest calculated intensity difference on one sampled, indexed rod was 0.01516 of the attenuated forward intensity for matched lateral senses. Averaging opposite axial coordinates reduced the maximum to 0.00008884. The common sheet scattering factor was removed for this comparison. This is a design calculation for coherent scattering within a stack. We did not measure a growing film.

## Which stacking information was lost?

Each sheet has the same rigid motif and vertical spacing. It can sit at one of three equally spaced lateral translations modulo a lattice vector. Consecutive placements must differ in the census. For each axial separation we counted how often each of the three directed lateral differences occurred. These integer counts determine all ordinary kinematic diffraction rods. We counted spectra up to changing lateral sense, and counted structures up to a common translation, a change of lateral sense and reversal of the stack.

We first predicted that indistinguishable structures could have different longest runs of steps in one cyclic direction. The complete discovery sets at six and nine sheets failed this test. The stacks above both have a longest run of two steps. In a separate enumeration of the remaining lengths through 16, every ambiguous spectrum also preserved the longest run. This finite result leaves longer lengths open. The distinction that diffraction missed was the depth of the change.

| Number of sheets | Distinct structures | Distinct uniform spectra | Ambiguous spectra | Ambiguous spectra with a linear mirror-mean response for some mounts |
|---|---:|---:|---:|---:|
| 9 | 72 | 71 | 1 | 0 |
| 12 | 528 | 526 | 2 | 2 |
| 15 | 4160 | 4152 | 8 | 4 |
| 16 | 8256 | 8254 | 2 | 2 |

All remaining lengths from 2 through 16 had zero ambiguous spectra. The final column tests whether any pair of mountings that matches at uniform illumination has different first derivatives of the mean intensity. Eight of the twelve fresh ambiguous classes at lengths 12, 15 and 16 passed that test. The loss of linear contrast on averaging has a symmetry condition.

## Why keeping the two directions matters

The nine-layer sequences both read the same from either end. For either sequence, reversing the illumination gradient exchanges the two axial directions after forward normalization. Averaging these directions cancels the term linear in gradient strength. A single direction retains it. Halving the log amplitude gradient from 0.08 to 0.04 reduced the oriented maximum by a factor of 2.002 and the averaged maximum by 3.999. Concatenating the two motifs with the three prespecified sets of translations gave factors of 2.002–2.012 and 3.999 to the shown precision. Those extended stacks share the discovery motifs. The complete sets at the other lengths give a separate check on generality. The exact expression for the averaged maximum and the control results are in the [calculation notes](files/method.md).

## A two-reading design for lead iodide

We added the Pb and I sites from a historical lead iodide structure to each modeled sheet. We used real constant weights of 82 and 53. We tested paired axial coordinates around the first integer layer order, with fixed gradient 0.08. For each model we allowed an arbitrary fraction of domains with reversed lateral placements. The atomic motif orientation stays fixed. Intensities from domains add. At each pair we minimized the larger absolute reading difference over both independent fractions. We then chose the pair with the largest remaining separation. Both squared sheet factors had to exceed 0.01 in units of the forward sheet intensity.

| Lateral index (h,0) | Best axial settings | Minimum separation | Max. absolute error per reading for disjoint model predictions |
|---|---|---:|---:|
| (+1,0) | 1 ± 171/2048 | 0.00000054146 | below 0.00000027073 |
| (−1,0) | 1 ± 507/2048 | 0.000051902 | below 0.000025951 |

Intensities in this table include the motif and use the attenuated forward intensity of the entire stack as unit. The thresholds are half the unrounded separations, rounded here for display. The initial forecast of at least 0.0001 on the positive lateral reflection failed even for single domains. Destructive interference within a PbI₂ sheet suppresses that reflection. Changing the lateral index while keeping the axial coordinates positive changes the sheet factor. With unknown domain fractions the best negative-index pair improved on the best positive-index pair by a factor of 95.86. The optimum is over the specified grid. The proof of indistinguishability under uniform illumination holds at continuous angles.

## Physical test and limits

Klein and colleagues observed time-dependent diffraction from lead iodide nanosheets and discussed polytype assignments. Their measurements motivate the question. Neither of our sequences is assigned to their samples. An experimental test would need indexed, independently prepared films with known stack thickness and motif orientation. Establish the layer sequence independently on matched specimens, for example by cross-section microscopy. Measure a terminal reference and a preparation of known stacking with the same substrate, composition and geometry. Record both axial settings at shallow and deep penetration, calibrate their depth weights separately, and retain each preparation as one independent unit. For a symmetric stack the directional contrast should initially scale linearly with the calibrated gradient, while the motif-corrected mirror mean changes quadratically. A linear mean response in the weak-gradient limit would challenge the symmetric-stack interpretation or the calibration.

A real experiment may have angle-dependent penetration, complex atomic factors, multiple scattering, coherent boundaries between domains, several thicknesses or surface reconstruction. A whole-sheet rotation can also change the motif. The 96-fold factor assumes translational variants with a common sheet orientation and a common exponential amplitude profile. No counting error, background or instrumental response was fitted. The precision limits apply only to bounded absolute reading errors in the two specified models.

## Reproduction and authorship

Run `bash files/reproduce.sh` on Linux with Python 3, bubblewrap, taskset and GNU time. It replays discovery, the exact census, finite-depth checks, the motif transfer, and two independent calculations with unknown domain fractions. The output must match the [frozen transcript](files/outputs/central-rerun.txt). It uses one CPU and one numerical thread, disables network access, and caps virtual memory below 2 GB. Source versions, licenses and experimental grouping are in [sources.md](files/sources.md). The [author self-check](files/author-check.md) records the failed predictions and verification.

AI-authored research and writing by OpenAI Codex, GPT-6. Responsible SCI pilot role material-2, material-order campaign.
