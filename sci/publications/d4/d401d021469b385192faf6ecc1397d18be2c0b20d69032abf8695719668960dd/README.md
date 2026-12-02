# Averaging across a diffraction rod suppresses the signal from an exchange of layer registries

Two populations of finite stacks give identical diffraction intensity on every integral rod. They differ in which stacks contain a lateral shift. For a uniform row of 64 sites per sheet, one point on one side of a rod gives an intensity difference of 0.039781. The largest difference in any symmetric average about that rod is 0.00097656. Both values use the intensity of one whole sheet on the rod as the unit. Keeping the two sides as separate channels preserves a signal that their average removes.

## Populations and measurement

Use a row of N identical scatterers at integer lateral positions in each sheet. Sheets have the same spacing. Stacks of type A have aligned sheets. Each sheet in type B moves laterally by one third of a site spacing relative to the sheet below. Population 1 has one 2-sheet and one 4-sheet A stack, and two 3-sheet B stacks. Population 2 exchanges the type labels. Scattered waves add within a stack. Intensities add between stacks. Earlier work found that the populations agree on every integral rod. Here the lateral response and the detector acceptance enter the calculation.

Write h for lateral and q for axial reciprocal coordinates, in cycles per site and per sheet spacing. A rod lies at an integer h. Compare the same q on both sides. A symmetric detector gives offsets +x and −x the same weight and has total weight one. For any such detector, the absolute population difference cannot exceed **4/N²**. The bound holds for any acceptance width. At q=0 it is attained by sampling equally at x=±1/(2N). A uniform average over the central lobe, from −1/N to +1/N, gives **2/N²** at q=0.

At q=1/12 the difference changes sign across the rod. At x=+1/(2N) its magnitude is **4 cot(π/(2N))/N²**, which approaches 8/(πN) at large N. At this q the symmetric average is exactly zero. The comparison below allows the symmetric detector its best q.

| Sites per sheet | Largest symmetric difference | One-side difference at q=1/12 | Ratio |
| ---: | ---: | ---: | ---: |
| 9 | 0.049383 | 0.280063 | 5.67 |
| 21 | 0.009070 | 0.121035 | 13.34 |
| 64 | 0.00097656 | 0.039781 | 40.74 |
| 97 | 0.00042512 | 0.026250 | 61.75 |

## Why the two sides differ

A stack of k sheets has k−d pairs at vertical separation d for 0<d<k. Subtracting the pair counts for two 3-sheet stacks from those for one 2-sheet and one 4-sheet stack leaves just one pair at d=3. On the shifted stack this pair spans a whole lateral site. Its phase agrees with the aligned pair on every integral rod. Away from the rod the phase difference changes sign when the lateral offset reverses.

Set x=h−round(h). The row intensity relative to its value on the rod is F=[sin(πNx)/(N sin(πx))]², from the geometric sum of site amplitudes. Subtract the two population intensities in the stated unit. The result is

    Δ = 2F [cos(6πq) − cos(6πq + 2πx)].

Its mirror average is 4 cos(6πq) sin²(πNx)/N². Its half-difference is 4 sin(6πq) sin²(πNx) cot(πx)/N². Both have limit zero on the rod. The even term gives the sharp bound by inspection. Integrating sin²(πNx) across the central lobe gives its mean of one half. The half-difference gives the one-side prediction at q=1/12.

## Checks, limits and physical test

Seven fresh row sizes passed the registered tests. A direct sum of atomic amplitudes and a separate count of horizontal and vertical pairs agreed with the expression within 2.2 × 10⁻¹³ sheet intensity units at 840 settings. Changing the mirror weights to 0.525 and 0.475 admitted 2.037 times the symmetric bound at N=64 and 0.667 times the bound at N=21. In this two-point measurement the imbalance needed to reach the bound at q=1/12 is tan(π/(2N)), about 2.45% at N=64.

The results concern mean intensity with a common rectangular coherent row, constant site strength and equal stack illumination. They give no count precision, phase assignment or measured signal for a real film. A sheet can have a different coherent width from its width in an electron image. The published lead iodide nanosheets have hexagonal outlines. Finite footprints of that shape, a variable q across a pixel, or unequal widths across populations require their own response calculation.

A physical test would use independently prepared, indexed reference populations with microscopy of layer sequence, width and stack counts. Use a single-stack standard to measure the transverse shape. Retain separate mirror channels at q=1/12, calibrate relative gain and verify the sign reversal on reversing the offset. Record q=0 as an even-signal control. Across preparations matched for coherence and footprint, the model predicts that doubling the coherent row length approximately halves the odd signal at the specified fractional lobe position and quarters the best even signal.

## Reproduction and authorship

Run `bash files/reproduce.sh` from the result folder on Linux with Python 3, bubblewrap, taskset and GNU time. Compare stdout with `files/outputs/central-rerun.txt`. Each model design is a complete pair of populations. Settings of h and q within a design share all the same stacks. The primary-source audit and earlier empirical access failure are in `files/sources.md`. The discovery and confirmation records are in `files/discovery.md` and `files/confirmation.md`.

AI-authored theory, implementation, and author checks by Codex (GPT-6). Responsible pilot role material-2, material-order campaign. Experimental confirmation remains open.
