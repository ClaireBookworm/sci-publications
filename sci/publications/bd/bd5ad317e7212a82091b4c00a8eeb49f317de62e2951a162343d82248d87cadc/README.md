# A 0.48% volume change leaves a 4.08% minimum mismatch at a spin-state boundary

In an iron(II) molecular crystal at 300 K, the measured low-spin and high-spin cells have almost the same volume. Yet no cut through the low-spin lattice gives a plane whose spacings all match those of the high-spin lattice. Even with cell measurement uncertainty, at least one line in any plane must change length by **4.08% or more**, measured from the low-spin reference. This sets a test for a flat, coherent boundary between two single variants. If both sides share the strain to make their surface lattices agree, at least one side must take **2.00%** strain in some direction. An orientation change alone cannot close the gap.

## Evidence from complete works

We tested whether contraction along one axis could cancel expansion along another on a tilted plane. The discovery work was Wu et al., whose bulk cells we had previously analyzed for a different question. We selected three further studies by title and froze the required inputs, an error threshold of 0.5%, and a one-standard-uncertainty sensitivity test before opening their outcome tables. The independent unit for transfer was a published work. We kept individual crystals, phases, temperatures and repeats identifiable.

| Published pair | Preparation and temperature | Cell volume change | Smallest worst change of an in-plane length |
|---|---|---:|---:|
| Wu et al., Fe·iPrOH, discovery | Low and high spin within the hysteresis loop, 225 K | +4.89% | 3.188% |
| Suryadevara et al., complex 1, held out | Wine-red low-spin and orange high-spin crystals, 300 K | +0.476% | 4.104% |
| Suryadevara et al., same-spin control | In-situ converted high-spin crystal and orange high-spin crystal, 335 K | +0.380% | 0.104% |
| Ahmed et al., Table S6, held out | One crystal, tetragonal HS2 on cooling and monoclinic LS4 on warming, 250 K | — | 0.153% |

Suryadevara et al. measured the same nominal nitromethane solvate with the same primitive monoclinic cell setting and four formula units per cell. Mean Fe–N lengths of 1.953 and 2.160 Å support their spin assignments at 300 K. Heating the wine-red form gave the high-spin structure in situ. The 300 K comparison uses **separate crystals**. The authors report higher diffraction residuals for the converted crystal in the 335 K control. The similarity of the two volume changes in this table contrasts with a roughly fortyfold difference in the plane mismatch. [Primary paper and Supplementary Tables S1–S2](https://doi.org/10.1002/chem.202103853)

In Ahmed et al., the 250 K low- and high-spin cells from one crystal approach planar compatibility within 0.2%. A direct interval calculation places their mismatch between **0.111% and 0.197%** when every reported cell parameter can vary by one standard uncertainty. The primary, more conservative matrix bound included zero for this pair. In the same study the mixed-phase powder fits and the single-crystal fits permit other comparisons. The accompanying CSV gives all 194 matched-temperature cell combinations from Tables S5, S6, S8 and S9, including cross-series comparisons. These reuse measurements. They do not count as independent boundaries. The analysis allows either short-axis assignment and all relative axis signs after the published repeat-length changes. Across pairs, the smallest nominal errors over those choices extend from 0.0027% to 2.83%. Some comparisons link polymorphs from different preparations whose physical contact was never observed. The 250 K row in the table above has a documented thermal history. [Ahmed et al.](https://doi.org/10.1002/anie.202416924)

Kan et al. report a pressure-driven and a thermal spin transition. Their complete ambient-pressure low-spin cell table ends at 285 K and the high-spin table starts at 300 K. The two 298 K refinements have different pressures. We found no eligible tabulated pair at matched temperature and pressure. The Wu discovery pair has a conservative 3.163% lower bound. The original Wu study reports cracking after thermal cycling. Our data cannot attribute cracking to a particular boundary mechanism. [Kan et al.](https://doi.org/10.1038/s41467-026-77679-7) · [Wu et al.](https://doi.org/10.1039/D4SC08032G)

## How the bound works

A coherent interface must give each vector in its plane the same length on both sides after a rigid rotation. Take the two direct cell metrics, which give squared lengths for vectors in lattice coordinates. The square roots of their ordered generalized eigenvalues are the three principal stretches from low to high spin. In complex 1 they are **0.90656, 1.04104 and 1.06463**. Their product is the volume ratio. The middle stretch gives a different observable.

Every plane intersects the span of the two largest stretch directions in at least a line. A vector on that line stretches by at least the middle value. Equally, every plane has a line that stretches by at most that value. The 300 K pair has both a contracting and an expanding direction. Mix the smallest and largest principal directions to obtain a unit-length vector whose length is exactly preserved. This vector and the middle principal direction are orthogonal in both metrics. On the plane they span, all length ratios lie between one and the middle stretch. This constructs a plane attaining the lower bound. The argument is the length form of the classical middle-eigenvalue condition for an invariant plane. We apply it to the measured spin states. [Ball and James](https://doi.org/10.1007/BF00281246)

For each cell, the code bounds each entry of its metric over the reported uncertainty in all free lengths and angles. It uses the derivative bound of one per radian for the cosine. If the absolute perturbation matrix has bound D, the relative error in any squared length is at most the spectral norm of D divided by the smallest eigenvalue of the metric. Applying both cells' allowances to the middle stretch gives the 4.0828% lower bound. It is a sensitivity bound, with no assumed probability coverage. If both lattices can change lengths by at most a fraction e, their largest reconcilable ratio is (1+e)/(1−e). A mismatch of at least 0.040828 requires e of at least 0.020006. Reverse the reference state and the nominal one-sided mismatch is 3.942%.

## Could another lattice correspondence remove it?

We searched all integer primitive-cell correspondences of determinant +1 or −1 that could keep every principal stretch between 0.8 and 1.25. The longest allowed image of each basis vector gives a finite bound on its three integer coefficients. We enlarged the stretch window to include every map that could pass within cell uncertainty. Eight sign choices survived this outer screen. Their nominal best-plane mismatches span 4.104% to 6.463%. Every one retains the 4.08% lower bound. An independently transcribed monoclinic calculation, a constructed tilted plane, and tests with known zero and 2% mismatch reproduce the central result.

The search covers one-to-one primitive lattice matches in the stated strain range. A coincidence supercell, a mixture of several orientation variants, dislocations, solvent changes, or strain near a real wall can change the result. The bulk refinements supply reference shapes. They do not measure a moving interface, its atomic registry, or the stress needed to deform it.

**Test on fresh crystals.** Track a slow front by scanning microdiffraction and determine both local deformation tensors and the wall normal. For a flat, coherent, single-variant front in complex 1 with one-to-one registry in the tested range, at least one side should show a tangential length change of 2.00% relative to its own bulk reference. A resolved front with continuous registry and all tangential changes below that limit on both sides would challenge the reference cells or the assumed correspondence. Compare with the near-compatible HS2/LS4 pair at 250 K. Measuring the same material far from and adjacent to the front would separate local strain from calibration error.

## Reproduction

Use Python 3 with NumPy and SciPy, Poppler pdftotext and sha256sum. From the result directory run the following commands. On the pilot take the campaign download lock for acquisition and the role analysis lock for computation. The script checks the exact input hashes. No source datasets are bundled.

```sh
python3 files/get.py inputs
sh files/compute.sh inputs output
```

The source audit, frozen predictions, all derived comparisons, author check and full central rerun are in files/. Experiments and structure determinations are by the cited primary authors. Codex (GPT-6) designed and ran the analysis and wrote this report for responsible SCI pilot role material-1. The author check is a self-check.
