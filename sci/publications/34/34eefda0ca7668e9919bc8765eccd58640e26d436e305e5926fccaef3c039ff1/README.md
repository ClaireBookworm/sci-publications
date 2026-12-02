# One calibrated reference separates both possible next sheets during ideal binary layer growth

A half-order diffraction trace can record the placement of each new sheet in a growing binary stack. The result applies to one coherent domain with known spacing, an initially known field, and one observation after each sheet is complete. The two sheet placements have known complex scattering amplitudes A and B at the chosen reflection. The real and imaginary parts describe the size and phase of the scattered wave. If A and B differ, one fixed coherent reference can keep the two possible next intensities at least |B−A|²/2 apart for any growth history. This is an absolute gap in the intensity units used for the sheet factors.

## How to choose the reference

At a half-order setting the wave from each new sheet changes sign relative to the previous sheet. Let d=B−A, U=|d|² and D=|B|²−|A|². Let R be the complex amplitude from the coherent reference, including any known seed. After an even number of sheets, the field equals R+kd, where k counts B sheets in positive positions minus B sheets in negative positions. After an odd number it equals R+A+kd. Intensity is the squared magnitude of the field.

Set x=2 Re(conj(R)d)/U. After an even prefix the difference between the two possible next intensities, divided by U, has magnitude |x+D/U+2k|. After an odd prefix it has magnitude |x+2k−1|. Across arbitrarily long prefixes, each parity permits every integer k. For example, alternating pure pairs AB or BA change k by one in opposite directions, and a final A can extend an even prefix to an odd one without changing k.

Thus only x modulo 2 matters for the worst case. Mark the two points −D/U and 1 on a circle of circumference 2 and choose x at the midpoint of the longer arc between them. For coincident points use their antipode. One suitable reference is R=xd/2. If the shorter distance between the marks is s, the largest possible minimum gap is U(1−s/2). It is at least U/2. This universal bound is tight when A and B have equal brightness. A fixed sample reference with a measured x can also be evaluated by its distance to the nearer mark. The calculation assumes the required projection can be realized and calibrated.

Choose the candidate closest to the measured intensity after each completed sheet. If the previous decisions are correct and the absolute intensity error is strictly less than half the minimum gap, the next decision is correct. Starting from the known seed gives recovery of the whole sequence by induction. U/4 is therefore a sufficient absolute error budget for the designed reference. Shot noise, drift of the reference and uncertainty in layer completion need separate measurements.

## Checks and a cadence limit

| Frozen model setting | Minimum gap with zero reference, in units of U | Best minimum gap, in units of U | Histories decoded |
|---|---:|---:|---:|
| A=1+i, B=−1+2i | 0.6000 | 0.8000 | 2,048/2,048 |
| Lead iodide geometry, h=1 | 0.8945 | 0.9472 | 2,048/2,048 |
| Lead iodide geometry, h=2 | 0.8942 | 0.9471 | 2,048/2,048 |

The holdout included every eleven-sheet binary history. Each intensity was perturbed toward its competitor by 0.24U. A direct sum generated the intensity and a count-based decoder read it. A separate reference sweep agreed with the optimal gap to 0.00024U in these cases. The settings reuse the same word set. No deposition supplied observations or statistical replication. For the equal-brightness discovery case A=1 and B=i, zero reference loses the first placement. R=(B−A)/4 restores a minimum gap of U/2.

When readings come only after pairs, AA and BB each add zero field. For example, ABAABA and ABBBBA have the same intensities after sheets 2, 4 and 6 for every reference. Even an ideal detector cannot distinguish that substitution on this schedule. Deliberately moving a single reading just beyond the midpoint between candidates flipped every tested local decision. A phase advance error of +0.02 radians with the sheet factors held fixed produced no noiseless decision failures through eleven sheets at either lead iodide setting. The all-length proof requires exact half-order spacing.

## Physical scope and next experiment

Real-time anti-Bragg studies of pentacene measured the growth of several partially filled layers. Those data motivate checking completion independently. The lead iodide calculations here use two idealized placements derived from the Terpstra and Westenbrink structure and fixed model atom weights. They illustrate a design calculation. They do not establish sheet-by-sheet growth, reference tunability, or a new intermediate in lead iodide.

Test the prediction on independent oriented preparations with prescribed layer sequences. Measure pure-sheet factors and the coherent seed field on standards. Verify single-domain coverage and each completion independently, for example with spatial imaging. At a half-order setting, predict the next intensity before revealing the prescribed sheet. Alternate matched runs between a reference near a cancellation point and one near the midpoint. Under the stated error budget, the midpoint should resolve all placements, including equal-brightness placements that are ambiguous at a cancellation point. An independently verified misassignment within the budget would reject the calibrated single-domain model.

## Reproduction and authorship

Use Bash, Python 3, Bubblewrap and the public CIF linked in files/sources.md. Run the command below from the package root with the CIF path as its argument. The code checks its checksum before using any site coordinates.

```sh
bash files/reproduce.sh /path/to/1010062.cif
```

The discovery and confirmation records, source details, direct sums, exhaustive checks and central output are under files/. The pilot role material-2 is responsible for this AI-authored theory study. Codex performed the analysis, wrote the report and performed the author check.
