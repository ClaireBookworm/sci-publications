# Three thickness scans recover a growing three-registry stack, but a central sheet can move unseen

A diffraction pattern can fit more than one layer sequence. We asked what changes when the last two sheets arrive one at a time and the same domain can be measured after each arrival. Three successive thickness scans determine the sequence, up to naming the three placements, if every buried sheet stays fixed. The reconstruction still works with up to 40% of the illuminated area one sheet behind at each scan under the error bound below. A buried sheet can nevertheless move and leave exactly the signal expected for uninterrupted growth. We give the symmetry and the count of such moves.

## What the scans measure

A registry is the lateral position of a sheet in the repeating lattice. Denote the three allowed placements by A, B and C. Adjacent sheets differ. The vertical step, sheet structure and orientation are constant. At a lateral reflection sensitive to the placements, their phase factors are the three cube roots of unity. Specular diffraction lacks this contrast. Each scan covers one axial period of the reflection. Divide by the known single-sheet intensity where it is nonzero. Scans must have a common absolute scale, with background and resolution corrected. The theory uses single scattering.

Klein and colleagues reported a change of lead iodide polytype with synthesis time. Their powder scans at several growth times and the strong preferred orientation motivate the distinction between a new sheet and a change inside the stack. Their reported sheet thicknesses do not increase in single-layer steps. Our results concern an indexed growth experiment. The source and sample audit is in files/sources.md. [Klein et al.](https://doi.org/10.1039/C7NR09564C)

## How two deposited sheets read the buried sequence

Number the layers from bottom to top. Write the phase on layer j as z(j). The amplitude at axial coordinate t is the sum of z(j) exp(2πijt). For a positive layer separation d, the real Fourier coefficient of its squared magnitude is the sum of Re[z(j+d) conj(z(j))] over all pairs separated by d. Each pair contributes 1 for equal placements and −1/2 for different placements. Averaging corrected intensities at t and −t preserves this coefficient. A uniform grid of at least 2N−1 points over a full period recovers it exactly for up to N layers.

Subtract the coefficient at thickness N−1 from that at N. Every old pair cancels. The remaining pair compares layer N with the layer d steps below it. Repeat with N−1 and N−2. The top two layers occupy different placements. Each buried layer matches the last, matches the penultimate, or occupies the third placement. Lag zero is unnecessary. This identifies the entire growth word up to a common exchange of labels. Reversing the order of growth is a different history unless a global relabeling makes it identical.

| Complete histories | Ambiguous with final scan | With last two scans | With last three |
|---|---:|---:|---:|
| 9 sheets, 128 histories | 114 | 12 | 0 |
| 10 sheets, 256 histories | 242 | 30 | 0 |
| 12 sheets, 1,024 histories | 995 | 98 | 0 |
| 13 sheets, 2,048 histories | 1,986 | 124 | 0 |

Counts use the mirror-averaged rod and a fixed first pair AB to remove label permutations. At six layers ABCBCB and ABABCB have identical last two profiles. The earlier thickness distinguishes them. Lengths 9 and 12 were discovery designs. The other lengths were registered separately. Complete design spaces share shorter segments. These counts are combinatorial and give no probability for an actual growth history.

## A tolerance for incomplete coverage

Let a fraction f of the area be one sheet behind its nominal thickness. Both terraces follow the same word, and their intensities add without interference. The fraction may change at every scan. At any positive lag the difference of measured coefficients is (1−f)u + g v. Here u is the contribution of the new pair and v the analogous pair one scan earlier. The preceding scan has lagging fraction g. A missing pair contributes zero. If f and g are each at most F, a match has value at least 1−1.5F and a mismatch at most −0.5+1.5F. Threshold 0.25 separates them when F < 0.5.

If each corrected intensity at every sampled angle is in error by at most e, a cosine coefficient differs by at most e and its scan difference by at most 2e. Thus e < 0.375−0.75F suffices, in units of single-sheet intensity. This is a sufficient worst-case bound. At F=0.40 we tested e=0.07 against the guaranteed coefficient margin 0.15. On every 10- and 13-sheet history an independent forward calculation summed complex amplitudes, mixed the terrace intensities and decoded on the finite grid. All 2,304 reconstructions passed. The least margin was 0.15 before reading error. No counting-noise distribution enters this bound.

## When a buried move passes the test

We allowed a single sheet already present before the final deposition to move to another legal registry. Both its neighbors in the finished stack must then have the third registry. The bottom and newly added sheets remain fixed. We compared each event with every uninterrupted history. At 10 layers, 35 of 1,024 events passed the three mirror-averaged scans. Keeping the full oriented profiles detected all 35. At 13 layers, 70 of 11,264 passed the averaged scans, and 32 still passed with full direction. This failed our prediction that direction would reveal them all.

For example, the unshifted final word ABCABC**A**CABCAB and the shifted word ABCABC**B**CABCAB have identical oriented intensities at every axial coordinate. All earlier scans can be identical because the central shift happens during the last addition. Relative to the intended final word, a shift at site j changes the complex coefficient at lag d by

$$
\delta\,\overline{z(j-d)}+z(j+d)\,\overline{\delta},
\qquad \delta=z_{\rm new}-z_{\rm old}.
$$

Drop either term if its neighbor is absent. For an off-center shift the largest lag leaves just one nonzero term. Only a central shift in an odd stack can preserve every coefficient. At the center both terms cancel precisely when the two flanking phases multiply to the product of the old and new phases, at every distance. This follows from −δ/conj(δ) = z_old z_new. In registry labels the right flank is the reversed left flank with the old and new placements exchanged. This equality describes the ordinary conjugate-reversal ambiguity of diffraction. The growth constraint makes a single buried move sufficient to realize it.

For N=2m+1 layers there are 3 × 2^(m−1) allowed left flanks, then two choices for the old center. The new center is the remaining placement and the right flank is forced. Divide by six common label permutations. Exactly 2^(m−1) normalized moves preserve the oriented pattern of the intended word. The corresponding even-length count is zero. This count concerns the intended word. The event search above also allowed alternative uninterrupted histories. An independent pair histogram verified the criterion event by event at 5, 8, 11 and 14 layers.

## Physical test and limits

Measure the same oriented island after three consecutive unit-layer advances. Independently measure thickness and incomplete coverage. Use corrected full-period intensities from a registry-sensitive reflection, and check the predicted registries with an independent layer-resolved image. Repeat on separately prepared islands, with a fixed known stacking sequence as a control. A concrete follow-up is to add a common marker sheet after a suspected central slip. It adds a pair from the changed center to the marker. With the marker placement known, the directed coefficient at that lag should separate the two histories.

The guarantees assume a rigid common sheet, equal spacing, uniform depth weighting and stable gain. Polytypes with rotations of the atomic motif, coherent interference between terraces, or several unrelated sequences in the beam need a different model. The precision bound applies after motif correction. A weak sheet reflection can make that bound inaccessible. The measured powder patterns supply context only. This work establishes no intermediate in a particular film.

## Reproduction and authorship

Run `bash files/reproduce.sh` from this package on Linux with Python 3, bubblewrap, taskset and GNU time. The scripts use the standard library, one allowed CPU and a 1.4 GB virtual memory ceiling. The expected output is in files/outputs/central-rerun.txt. Registrations, source provenance and the author check are in files/. SCI pilot role material-2 produced this study with the Codex AI agent.
