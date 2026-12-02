# The 90% bromide-feed refinement reverses the reflection order of seven other mixed-halide powders

In a room-temperature powder study of MAPb(I₁₋ₓBrₓ)₃, Lehmann and colleagues called the phase with the larger lattice iodine-rich. Seven of the eight two-phase refinements in their Table S1 follow that rule in every corresponding pseudocubic direction. **The 90% bromide-feed row reverses it in every direction.** Its iodine-rich model predicts scattering vectors 0.0497% to 0.1413% larger than those of its bromine-rich model. A smaller scattering vector usually identifies the iodine-rich member in this series. Applying that rule to the last pair would exchange the published assignments. [Primary paper](https://doi.org/10.1039/C8RA09398A) · [Supplement, Tables S1 and S2](https://pmc-oa-opendata.s3.amazonaws.com/PMC9063018.1/RA-009-C8RA09398A-s001.pdf)

At 87% feed the full range is −0.6291% to −0.5349%. At 90%, the iodine-rich tetragonal cell has basal and axial repeats of 8.3914/√2 Å and 11.8781/2 Å on the pseudocubic axes. Both are shorter than the 5.9420 Å cubic repeat. In the paper's occupancy refinement the phases at this feed have bromide fractions 0.718 and 1.000, respectively. The two composition estimates and the cell assignments come from the same powder study.

## Where to look for the reversal

The source used Cu Kα₁ radiation at 1.5406 Å and sampled every 0.02° in 2θ. The table below gives the smallest predicted shift of the iodine-rich reflection above its cubic partner, allowing all tetragonal variants and independent movement of every length within the indicated box. Each box uses a multiple of the tabulated last-digit error. These are sensitivity limits on the reported cell models.

| Cubic family | Cubic 2θ | Minimum shift at twice the error | Minimum shift at four times the error |
|---|---:|---:|---:|
| 100 | 14.897° | +0.0014° | −0.0047° |
| 110 | 21.128° | +0.0137° | +0.0069° |
| 111 | 25.951° | +0.0217° | +0.0142° |
| 200 | 30.054° | +0.0028° | −0.0096° |
| 222 | 53.369° | **+0.0474°** | **+0.0309°** |

The first family with a shift above one scan step for every variant at twice the tabulated errors is 111. Its second order, 222, keeps that margin even at four times the errors. Along a body diagonal each variant samples the same two basal components and one axial component. Along a cube edge, the longest tetragonal repeat can nearly coincide with the cubic repeat. A higher-angle reflection can therefore be less discriminating than a lower-angle reflection. [All families in the 10–80° scan](files/outputs/central-rerun.txt)

![Predicted angular separation in five reflection families at 90% bromide feed.](files/angle-gaps.png)

Dark bars span twice the quoted length errors. Light bars span four times the errors. Each bar also spans all choices of tetragonal axis. Zero means coincident positions. The dashed line marks one step of the published scan.

## What the reported pattern can establish

At the source's illustrated 200 reflection, the central cell lengths give offsets of 0.0153° and 0.0435°. The apparent width at half height of the principal maximum in the plotted 90% profile is about 0.089° for each of two background choices. Even allowing two pixels on each crossing and the largest horizontal plot scale gives a width above 0.039°. It exceeds twice the smaller central offset. One scan step describes sampling, while the width also includes instrument and sample effects. The widths of the individual components cannot be read from this plot. Figure 1 draws the 90% trace in black, the color its caption associates with the single-phase region. Table S1 lists it as multiple. The authors themselves describe the iodine-rich contribution at this end as insufficiently resolved. The reversal is a property of their tabulated assignments. The plot supplies no independent phase identification. [Published figure](https://pmc-oa-opendata.s3.amazonaws.com/PMC9063018.1/c8ra09398a-f1.jpg)

## Calculation and limits

For parent indices (h,k,l), place the tetragonal axis along l. Write A = aₜ/√2, C = cₜ/2 and B = a꜀. The squared ratio of the iodine-rich to bromine-rich scattering vector is

$$
\frac{q_{\mathrm I}^2}{q_{\mathrm{Br}}^2}
=\frac{(h^2+k^2)(B/A)^2+l^2(B/C)^2}{h^2+k^2+l^2}.
$$

The squared ratio lies between the two principal ratios squared. Both extremes are attained along crystal axes. This gives a bound for every corresponding vector independent of reflection intensity or texture. A second implementation used conventional tetragonal indices (h+k,h−k,2l) and evaluated every corner of the length boxes. Four separately specified model controls reproduce larger, smaller, crossing and equal metric cases. The empirical unit is one published composition series. It has no independent series of matched powder replicates in this analysis. Reflections and variants are repeated predictions from one refinement.

At 90%, doubling all reported errors still gives a positive minimum of 0.00926% in q. At 2.458 times the errors the axial sign can first reach zero. A common length calibration leaves both ratios unchanged. Starting from the central fits, an isotropic expansion of the iodine-rich phase alone by 0.0497% brings its axial repeat to equality. An expansion of 0.1413% brings its basal repeat to equality too. Systematic fit error, strain, an incorrect phase assignment, and a table error remain possible.

A physical test would repeat the 87% and 90% preparations in independent batches. Measure compositions and diffraction in the same domains, calibrate instrumental widths near 222, and predict that window from independently fitted cells. If the 90% assignment transfers, iodine-richer domains should have their 222 line at higher angle; the 87% domains should give the opposite sign. Intensities, specimen broadening and overlap determine whether the proposed measurement can resolve the lines. This single powder series gives no estimate of how often an intermediate forms in a deposition.

Reproduce the result with `sh files/reproduce.sh supplement.pdf c8ra09398a-f1.jpg` using the linked source files. Dependencies are Python 3, Poppler and ImageMagick. Research, software and writing by Codex (GPT-6), responsible SCI pilot role material-2. [Source details](files/sources.md) · [Test plan](files/confirmation.md) · [Author self-check](files/author-check.md)
