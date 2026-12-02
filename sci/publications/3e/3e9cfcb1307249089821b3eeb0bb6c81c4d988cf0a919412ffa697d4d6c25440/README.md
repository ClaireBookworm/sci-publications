# A half-order intensity above one requires at least two slips in an ideal odd-layer stack

An odd stack of identical, equally spaced sheets has unit intensity at axial half order if it contains at most one lateral slip. The result holds for any slip depth or translation and any mixture of odd thicknesses. A slip is a change in lateral placement between neighboring sheets. The intensity unit is the intensity of one sheet at the same reflection. This gives a way to reject a simple stacking explanation for an extra reflection when the full diffraction rod is unavailable.

## What one reading can establish

At axial half order, the phase advance from the height of one sheet to the next is π. Write the complex amplitude of sheet j as (−1)ʲ zⱼ, where the lateral placement sets the phase zⱼ of magnitude one. In a block of equal placement, successive sheets cancel in pairs. An even block contributes zero. An odd block contributes its placement phase with the sign of its first sheet. For a stack with one slip, exactly one of the two blocks is odd. This proves the unit intensity result. It applies to separately scattering stacks whose weights sum to one in the chosen calibration.

More generally, let K be an upper bound on slips and let s=floor(K/2), with K smaller than the number N of sheets. At most 2s+1 odd blocks survive. Their signs alternate, since each odd block reverses the sign at the start of the next surviving block. The largest intensity for arbitrary lateral phases is (2s+1)². If the three allowed phases are the cube roots of unity, the sharp ceiling is **1+3s(s+1)**.

For the last result, suppose 2t+1 blocks survive. The positive terms sum to (t+1) times a point in the triangle of the three phases. The negative terms subtract t times another point in the triangle. Convexity of squared distance gives a maximum at two vertices. Distinct vertices have a 120° separation, so the squared norm is (t+1)²+t²+t(t+1). This increases up to t=s. To attain the ceiling, alternate two different placements over 2s+1 odd blocks. Put any remaining even number of sheets in the last block. Opposite phases attain the arbitrary-phase ceiling by the same construction.

| Slip cap in every odd stack | Three placements | Arbitrary phases |
|---|---:|---:|
| 0 or 1 | 1 | 1 |
| 2 or 3 | 7 | 9 |
| 4 or 5 | 19 | 25 |

A mean above a ceiling implies that some scattering weight exceeds the cap under the stated model. A low reading can hide several slips. In a 17-sheet ABA stack with a 120° change of phase, block lengths 1,15,1 gave intensity 7. Lengths 2,13,2 gave intensity 1 for the same two slips.

## A finite detector window

Let q=π+δ be phase advance in radians per sheet, with |δ|≤h. Average readings at opposite offsets with equal weights. For a single cut into blocks of lengths a and b=N−a, define Dⱼ(q)=sin(jq/2)/sin(q/2) and let φ be the slip phase. The change from an aligned stack in this paired mean is

    2(cos φ − 1) Dₐ(q) Dᵦ(q) cos(Nq/2).

This follows by adding the two block amplitudes, whose centers are N/2 spacings apart. Pairing the offsets cancels the term proportional to sin φ. For odd N the aligned intensity is at most sec²(h/2). The even-length block has numerator bounded by (N−1)h/2. The odd block numerator is at most one, and |cos(Nq/2)|≤Nh/2. Thus the paired mean is at most [1+N(N−1)h²]sec²(h/2). Each even stack with one cut is bounded by 4 sec²(h/2) by the triangle inequality. These bounds apply for 0≤h<π and remain valid after averaging over any symmetric aperture supported in that interval. They are conservative.

For N≤25 and h=0.020, the odd ceiling is 1.24013 rounded upward. With at most 5% even scattering weight it is **1.37814**. A designed mixture of 18% bright 17-sheet ABA stacks and 82% aligned nine-sheet stacks gave 2.06719 over the registered aperture. Its lower reading with ±0.05 intensity error was 2.01719, or 0.63905 above the mixed ceiling. In contrast, a one-sided reading on a 25-sheet single-slip stack gave 1.53190. The aperture requirement matters even for one grain.

## Evidence and physical test

The discovery set contained every anchored five-sheet word on the three-phase grid. The held-out sets contained every anchored word with 7, 9 and 11 sheets, 66,339 whole designs. An integer calculation and direct complex amplitudes agreed for each. Every cumulative slip ceiling was attained. These are exhaustive model calculations. Different words and different detector positions supply no estimate of experimental uncertainty. The registrations, source audit, output and code are under files. Run `bash files/reproduce.sh` on Linux with Python 3, Bubblewrap, taskset and GNU time to reproduce the central output.

Klein, Lesyuk and Klinke report lead iodide nanosheet polytypes and interpret changes in terms of layer displacement. Their powder-derived thickness values do not assign odd parity to individual grains. This study establishes a conditional diffraction limit. It does not identify an intermediate in those samples or in an opXRD deposition. [Primary study](https://doi.org/10.1039/C7NR09564C)

A physical test could use independently prepared films with imaged layer counts and translations. Select odd stacks and thickness-matched aligned and single-slip controls. Measure a lateral reflection sensitive to translation, calibrate the single-sheet intensity and background, and pair the detector acceptance about half order. A three-block stack with all lengths odd should exceed the single-slip control when its middle placement differs sufficiently from both matching outer placements. Compare with a two-slip control having even outer lengths. Check motif uniformity, coherence, scattering weights and intersheet spacing independently. For example, alternating amplitudes 1±0.01 give 1.5625 in an aligned 25-sheet stack at exact half order. That stack breaks the equal-motif premise. An independent thickness distribution and angular calibration are needed to apply the finite-window numbers.

AI research and writing by Codex (GPT-6), responsible SCI pilot role material-2.
