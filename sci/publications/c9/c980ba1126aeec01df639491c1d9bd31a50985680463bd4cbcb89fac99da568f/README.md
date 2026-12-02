# A single peak fits a light-soaked perovskite reflection, but a log-concave peak with the copper doublet leaves a local deficit

The 200 diffraction line in Hoke et al.'s illuminated MAPb(Br₀.₆I₀.₄)₃ film can be drawn with a single maximum within the plotted stroke and an extra 0.13% of full-scale height. Yet a log-concave line plus the copper source doublet and a nonnegative linear background cannot explain the shoulder. At **28.57° or 29.46°**, at least **16.0% of the local intensity above background** must come from outside this line model. The dark scan of the same film admits a single log-concave line within the primary ±1% height allowance. Hoke et al. reported light-induced splitting and interpreted it as halide segregation. Our result measures what the shape alone requires. [Hoke et al., Fig. 4b and ESI methods](https://doi.org/10.1039/C4SC03141E)

A log-concave line can be asymmetric. Between any two positive intensities its log must lie on or above the straight line joining their logs. Gaussian lines satisfy this condition. The test allows the peak center, width, amplitude, skew and tails to vary within that class. A heavy-tailed line can violate the condition with a single maximum. The 16% is a bound at one of two angles. It is neither an integrated intensity nor a phase fraction.

## Three angles decide the test

Let the measured intensity be a nonnegative affine background plus a core and any nonnegative residual. Two low readings in the wings give an upper line for the background between them. Subtract that upper line from the lower readings at the two outer angles in the table. Their geometric interpolation gives a lower bound on the core intensity at the middle angle if the entire signal above background comes from the core. At the middle use the upper reading of the *total* intensity, which gives the core as much room as possible.

| PDF reading, degrees of 2θ | Role | Constraint in plot-height units |
|---|---|---:|
| 27.8467 and 30.1734 | Wing ceilings for the background | 0.01846 and 0.02359 |
| 28.5704 and 29.4598 | Outer lower readings before background subtraction | 0.10359 and 0.52923 |
| 29.0075 | Upper reading including background | 0.14410 |

For a single wavelength the middle intensity would have to be at least 0.20272. For a doublet, allow a weighted average of copies of the **same** intrinsic line sampled anywhere from zero to 0.082° below each given angle. Bragg's law gives at most 0.08170° separation through 32° for the two source wavelengths. This test even allows the relative weights to change by angle, with the total weight fixed. At each outer angle at least one copy must reach the local weighted average. Every possible middle position lies between those two outer positions. The lowest geometric interpolation over these positions is **0.17166**.

If a residual accounts for at most a fraction f of the background-subtracted intensity at *both* outer angles, the core must supply at least (1−f) times this floor at the middle. Thus f must reach 1−0.14410/0.17166, or 16.05%. The full-precision calculation reads the five positions directly from source pixels. The wing ceilings and outer lower readings in the table are rounded for display.

| Falsification test | Result |
|---|---|
| Same film before illumination | A log-concave line on zero background fits the reading intervals at ±1%. |
| Stricter red ink selection | Lower bound rises from 16.05% to 17.90%. |
| Separate lower-resolution journal image | With a further pixel of vertical uncertainty, the bound is 3.23%. This is a second rendering of the same film. |
| Double the PDF height allowance to ±2% | The doublet test gives no positive bound. The single-wavelength test still gives 11.49%. |
| Separate Knight MA film, Cu Kα1 | The three-point test excludes log-concavity at ±1%. A single maximum needs 1.51% added height, above the predicted 1%. Different film and illumination protocol. |
| Six simulated single cores and six with a satellite | With the unknown affine background, the chord test rejects all six satellites and accepts all six single-core controls in the sense of no positive certificate. |

The initial prediction was that the illuminated Hoke profile would force distinct modal positions more than 0.12° apart. All twelve scans gave a zero lower bound for that test. To distinguish limited test power from an actual single-peak fit, we constructed the smallest single-peaked curve above the lower readings. At each point take the smaller of the running maximum from the left and the running maximum from the right. Every unimodal majorant must reach that height. The constructed curve itself has one peak, allowing a flat top. For Hoke x=.6 postlight, 0.12821% of full height in additional symmetric error suffices and is necessary on this grid. This fit is conditional on the adopted column intervals and uses a flat, zero background. No fitted noise model or confidence interval enters the calculation.

## Scope and next experiment

These are constraints on published profiles. The height errors describe the drawing. Angles, windows and simulations supply no new physical replicates. A single skewed, heavy-tailed response, a curved background, or a change in the angular response of the instrument can affect the interpretation. The stronger doublet result assumes the two wavelengths read copies of a common angular profile up to displacement and a fixed total sensitivity. Neither the profile nor this bound identifies the number of chemical phases. The shape comparison followed an unsuccessful registered modal test and used those same film works. A third independent film comparison remains open. [Knight et al., Fig. 1c](https://doi.org/10.1021/acsenergylett.0c02475)

A physical test could measure the same three angles with a monochromatic beam, a measured blank and a line-width standard in matched dark and illuminated films. Freeze angles and background from a discovery preparation. If illumination creates the broad shoulder in the sample, the dark standard should admit a log-concave line while the positive middle deficit should recur on separate illuminated preparations after instrument correction. Measure another reflection on each film before assigning the deficit to a separate material state.

## Reproduction

Obtain the two article PDFs, the Hoke supplement and the Hoke Fig. 4 journal JPEG from the public links in files/sources.md. With Bash, bubblewrap, Python 3, Poppler, librsvg, ImageMagick and R installed, use the command below from the result directory. The only input mounts are those four files. The runner checks their hashes, uses one CPU and a 1.4 GB address-space limit, and works without network access.

```sh
bash files/isolated.sh --input Knight.pdf --input Hoke.pdf --input ESI.pdf --input Hoke.jpg \
  sh /files/from-source.sh /Knight.pdf /Hoke.pdf /ESI.pdf /Hoke.jpg > central.txt
cmp central.txt files/outputs/central-rerun.txt
```

The preregistrations, sources, all twelve profile results, simulations, failed tests and author checks are in files/. Responsible pilot role material-2. Research, analysis and writing by OpenAI Codex, an AI agent. The self-check was performed by the author.
