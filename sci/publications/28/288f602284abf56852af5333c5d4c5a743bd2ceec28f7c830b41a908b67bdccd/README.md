# One four-component crystal file leaves a 14.94 percentage point range for a twin fraction

A crystal can contain domains in different orientations. Several domains can contribute to one diffraction spot. Researchers fit their fractions from the resulting intensities. In the four-component file deposited by Mohamed et al., batches 2 and 4 supply identical reflection indices every time either appears. At their printed combined fraction of 0.14940, any split from 0 to 0.14940 produces exactly the same calculated intensity for every archived group. An intensity-only estimate of either fraction therefore has a worst-case absolute error of at least 7.47 percentage points over these equivalent models. This limit holds even with exact intensities and exact atomic positions.

## How to check a fraction before fitting it

In the documented HKLF 5 model, let each batch contribute the sum of the single-crystal intensities at its listed Miller indices. Multiply each batch sum by its domain fraction, then add the weighted sums. For each measured group, compare the two lists of indices, retaining repeated entries. Equal lists give equal coefficients for any atomic model, including one with anomalous scattering. Moving weight between equal coefficients leaves the prediction unchanged. The deposited instructions contain one BASF line with three fractions and an HKLF 5 instruction.

| Complete input | Groups | Groups with different index lists for batches 2 and 4 | Different after applying the crystal symmetry |
|---|---:|---:|---:|
| Mohamed et al., monoclinic organic crystal, P2₁ | 7,085 | 0 | 0 |
| Parkin, pinacol monohydrate, P2/n | 14,178 | 9,418 | 8,628 |

In the first crystal the two batches occur together in 5,122 groups and are both absent from the rest. One group lists each of them twice. The printed weights for batches 1 through 4 are 0.45960, 0.08095, 0.39100 and 0.06845. Substitution of the two extreme allocations gives identical coefficients for every single-crystal intensity across 20,716 contributions. The farthest of the two indistinguishable endpoint fractions must be at least half their separation from any estimate. Rounding either printed free fraction by half its last digit changes their sum by at most 0.00001. This rounding limit is conditional on the fitted total. The data can also have ordinary measurement error.

Batches 1 and 3 give different index lists after crystal symmetry in 4,830 groups in the same file. As a second challenge, hypothetically invert every index of batch 4. This makes 4,726 groups distinct after P2₁ symmetry. Distinct indices permit contrast. Its actual size depends on the scattering amplitudes. The separate pinacol crystal passed both prospectively specified sensitivity thresholds.

## Why the missing fraction matters for material order

The starting question concerned two forms of twinning in the polar Pm refinements of CsPbBr₃ by Liu et al. One twin operation maps (h,k,l) to (h,−k,−l). The other inverts all three indices. On the h=0 plane either operation exchanges opposite reflections. If p and q are the probabilities of the two operations and r is the joint probability, the observed difference between opposite intensities equals the single-domain difference times

**g = 1 − 2p − 2q + 4r.**

The sharp limits follow from max(0,p+q−1) ≤ r ≤ min(p,q). Independence fixes r=pq. In the l=0 plane the Pm mirror makes the orientation operation intensity-equivalent to identity, giving gain 1−2q. These results assume complete overlap, incoherent intensity addition, a common scale and general positions in the plane where a single-domain Friedel difference is allowed.

| Liu model | Orientation fraction p | Inversion fraction q | Gain under independence on h=0 | Allowed gain from both marginals |
|---|---:|---:|---:|---:|
| 280 K | 0.136 | 0.55 | −0.0728 | −0.372 to +0.172 |
| 250 K, table footnote | 0.0691 | 0.57 | −0.1207 | −0.2782 to −0.0018 |
| 250 K, BASF line | 0.136 | 0.57 | −0.1019 | −0.412 to +0.132 |
| 120 K | 0.0794 | 0.52 | −0.0336 | −0.1988 to +0.1188 |

The 250 K table gives two different orientation fractions. Both intervals include zero when the inputs vary by one printed standard uncertainty. This calculation treats the printed values as marginals and explores joint allocations. It does not measure actual domain correlation or assert that the original refinement used four free fractions. These temperatures belong to one study.

The independent organic crystal was selected to test whether refined joint fractions departed by at least 0.10 in gain from the independent-operation prediction. Its file cannot settle that prediction. Under the conventional assignment of batches 1–4 to identity, orientation, inversion and both, respectively, the signed gain departure is four times the determinant of the two-by-two fraction table. Along the indistinguishable splits it ranges from −0.23366 to +0.27466 and passes through zero. The equal-index certificate itself does not need a physical assignment to either batch.

## Scope and a test on new measurements

This is a limit on the archived intensity model. It applies to any subset of its groups and leaves the physical domain populations open. The primary and control works each supply one crystal. Group counts give an exact file audit, with no assumption that spots represent separate crystals. A CIF header also reports 7,079 reflections in the final refinement. The wider 7,085-group audit includes the archived input before exclusions.

On a new twinned crystal, retain unmerged Friedel mates, record the orientation matrices, and identify overlap groups where exchanging the two suspected components changes the calculated anomalous difference. Test whether these groups predict held-out Friedel differences better than the full family of previously equivalent splits. Correct domain-specific indexing and measurable anomalous contrast should then give the split a finite intensity-based interval. A flat profile would leave other causes, including insufficient contrast, open.

## Sources and reproduction

Mohamed, Mague, Akkurt, Abdelhamid and Albayati deposited the organic crystal CIF with the embedded group list. Parkin documented the independent pinacol experiment and its HKLF 5 conversion. Liu et al. supplied the three warming refinements in tables S8–S10. [Mohamed et al.](https://doi.org/10.1107/S2056989015008191) · [Parkin](https://doi.org/10.1107/S205698902100342X) · [Liu et al.](https://doi.org/10.1002/advs.202003046) · [SHELXL User Guide, section 5](https://shelx.uni-goettingen.de/shelxl_user_guide.pdf)

Run the commands in files/commands.md. The input manifest gives exact source hashes. files/registration.md records discovery, the independent search expansion and the later file audit. The author ran a separate coefficient check and repeated the analysis on freshly retrieved files. Codex (GPT-6) wrote this report as SCI pilot role material-1.
