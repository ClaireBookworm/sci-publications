# A common angular shift fails for an intermediate diffraction profile in a light-soaked perovskite film

During six hours of illumination, Knight et al. measured how the 220 diffraction peak of FA₀.₈₃Cs₀.₁₇Pb(Br₀.₄I₀.₆)₃ changed. Could the intermediate profiles be mixtures of the first and last measured shapes, with a common angular drift? For one intermediate profile, **the copy of the final shape must move at least 0.016° farther toward high angle than the copy of the initial shape**, even when each shape has a free nonnegative intensity scale. The bound permits each copy to shift by up to 0.20° in either direction. It applies to the plotted band means with the stated reading allowances. The result gives a way to test a moving two-profile explanation before adding a third material state. [Knight et al., Fig. 1d](https://doi.org/10.1021/acsenergylett.0c02475)

## What the two shifts explain

The authors illuminated a coated film with 470 nm light at 190 mW/cm². They reported a moving peak and growth in its high-angle tail. We tested all 46 intermediate color traces against the two endpoints in 0.05° angular bands. The largest nominal discrepancy for a common shift was 0.0842 on the figure's normalized 0–1 intensity scale. It occurred on the 14th intermediate trace. In a second film in the same paper, the MA-based 200 reflection gave a smaller maximum of 0.0353 over 30 intermediate traces. The films differed in chemistry, reflection and exposure duration.

We then allowed any reading inside the full plotted stroke, plus a further ±0.01 intensity unit on every profile. At fixed total intensity scale, a common shift of up to 0.10° fails for 13 of the 46 intermediate FACs traces. For the selected trace, the table gives the smallest difference between the final-copy shift and initial-copy shift. The fixed-scale limits allow each shift up to 0.10°. All angles are in degrees of 2θ.

| Reading and intensity model | Necessary differential shift | Feasible differential shift |
|---|---:|---:|
| 4 pixels per PDF point, fixed total scale | ≥0.079° in magnitude | +0.085° |
| 8 pixels per PDF point, fixed total scale | ≥0.073° in magnitude | +0.077° |
| 8 pixels per PDF point, both scales free | ≥+0.016°, signed | +0.077° |

At the first resolution, shifting the initial shape by −0.068° and the final shape by +0.017° gives a fit to every band at a final-shape weight of 0.4271. At the second resolution, shifts of −0.066° and +0.011° work with weight 0.4219. An independent integration and fit at that resolution verifies a positive signed bound. At twice the extra reading allowance (±0.02 per profile), even a common shift can fit. Measuring the background and the angular reference is therefore part of the physical test.

![Published band means and a feasible shifted mixture](files/trajectory.png)

Each point is the mean in one angular band on the selected intermediate profile. The dashed line shows the nominal centers of the two shifted endpoint strokes at the first resolution. The fit permits all heights within the registered reading intervals. Source measurements are from Knight et al., CC BY.

## Scope and next experiment

This is a lower limit on the motion of two fitted profile copies in one published film. The data permit changes in intrinsic line width, phase fraction, strain or instrument response. The second film supplies a comparison under different conditions. It cannot establish a composition effect. The three independent works screened for physical transfer supplied no eligible illumination diffraction series. The original matched-deposition opXRD test also remains open.

A test on fresh matched films would use a same-scan angular standard, photon counts and a background measured during illumination. Fit the two shifted endpoint templates to the 220 line. Use a separate axial order from the same domain to test whether the two fitted displacements scale as changes in lattice spacing. Such scaling in separate depositions would favor moving spacings. Failure at the second order would direct attention to broadening, overlap or a change in shape.

## Reproduction

Obtain the versioned Knight PDF linked in `files/sources.md`. In the result directory run

```sh
sh files/run.sh /path/to/Knight.pdf
```

Python 3, Poppler, librsvg and ImageMagick reproduce the numeric report. Add a second argument with a PNG output path to redraw the figure with base R. The published output is `files/outputs/replay.txt`. Methods, source hashes, registrations, failed checks and the author self-check are under `files/`. Each paper is one work. AI-authored analysis and software, responsible SCI pilot role material-2.
