# One common pressure needs a 21.65-fold change in relative compressibility to fit eight mixed-halide powder cell pairs

Both fitted phases shrink as more bromide is added to the feed in a published series of methylammonium lead halide powders. Could a single pressure move both sets of diffraction peaks while each phase keeps its composition? Across the eight paired cells, **the ratio of the two compressibilities must change by a factor of at least 21.65**. The limit allows each lattice length to move by twice its tabulated error. A pressure law with that much variation can fit the data. Pressure and compressibility were not measured in these powders. [Lehmann et al., Table S1](https://doi.org/10.1039/C8RA09398A)

The ratio has a physical reading. A bulk modulus measures resistance to compression. On going from 40% to 50% bromide feed, the iodine-rich phase loses at most 0.530 units of log volume for each unit lost by the bromine-rich phase. From 60% to 70% feed, it loses at least 11.475 units. Under a common pressure, these slopes bound the ratio of the bromine-rich bulk modulus to the iodine-rich bulk modulus. At least one individual bulk modulus would have to vary by a factor of 4.65 or more along the full pressure path. The names of the phases follow the source refinements. [Calculations and controls](files/outputs/central-rerun.txt)

| Powder comparison | Lower bound on the fold change in relative compressibility |
|---|---:|
| All eight, central lengths | 26.686 |
| All eight, twice the length errors | 21.658 |
| All eight, four times the errors | 17.842 |
| Only the 40%, 50% and 60% feeds, twice the errors | 2.508 |
| Only the 70%, 80%, 87% and 90% feeds, twice the errors | 1.129 |

The largest slope crosses a change in preparation recipe. The four highest feeds failed our twofold prediction. If each recipe can have its own reference volumes, a test using only changes *within* recipes still requires a 5.463-fold span across the two groups combined. These powders belong to one published series. [Recipe test and discovery record](files/sharpness.md)

## How paired volumes constrain pressure

We used every two-phase row in Table S1. The volumes per formula unit are Vᵢ = a²c/4 for the tetragonal fit and Vᵦ = b³ for the cubic fit. Let x = ln Vᵦ and y = ln Vᵢ. For a phase of fixed composition with positive bulk modulus K, d ln V/dP = −1/K. If both phases see the same pressure P, the local slope dy/dx is Kᵦ/Kᵢ. The slope between two measured pairs averages that ratio over their interval in x. The pressure spacing can be arbitrary. Fixed phase-specific factors in either volume cancel. The comparison assumes a continuous pressure path on which each phase has one volume at each pressure. A volume jump, a phase change or different pressures in the two phases changes the model.

For all 28 powder pairs, we placed the numerator and denominator of each slope at their most favorable allowed limits. The two pairs that set the extrema at twice the errors use four different powders. An independent calculation placed these four powders at the required corners and kept the other four at their reported values. Joining the eight points by straight segments in log-volume space gives seven positive slopes between 0.529847 and 11.475789. Taking pressure proportional to −x gives an explicit common-pressure fit. This proves the bound is sharp for continuous, piecewise smooth pressure laws. The length-error boxes are a sensitivity analysis. They do not estimate between-preparation uncertainty. [Independent calculation](files/verify.R)

## How a calibration error could hide a constant ratio

Allow each powder an extra common error in all its lattice lengths. To fit a single constant modulus ratio, the smallest possible maximum absolute log length correction is **0.009027**, about **0.90%**. It is attained at a modulus ratio of 3.95034 with twice the tabulated errors. A single global scale factor cannot change a slope. Our sensitivity test permits the scale to differ across powders. The source used internal standards, and we have no measurement of a scale error this large. Peak overlap and phase-specific refinement biases require separate tests. [Scale calculation](files/method.md)

## What a pressure experiment could decide

Lehmann et al. discuss changing phase chemistry, strain and possible intergrowth. Our test isolates one possible cause of peak drift. It places no limit on a general intergrowth with anisotropic stress. A separate high-pressure diffraction study of pure MAPbBr₃ obtained 14.0(3) GPa from single-crystal diffraction and 19.6(8) GPa from powder diffraction for the low-pressure cubic phase. The discrepancy makes a matched measurement important. That end member supplies no paired modulus ratio for the mixed powders. [Pressure study, Table 1](https://doi.org/10.1021/jacs.2c09457)

Prepare independent batches at the four witness feeds. Measure phase-specific Br/I by an independent chemical method. On aliquots whose phase compositions match across feeds, track both volumes against a pressure standard over the full volume range spanned by the powders. Check phase identity, reversibility and hydrostatic conditions. If the measured ratios stay within a range narrower than 21.65-fold, and the tabled volumes recur within the tested errors, a fixed-composition common-pressure model cannot account for the full series. Changed chemistry, nonhydrostatic stress and refinement bias would remain distinct possibilities. The present result establishes no transient film phase.

Run `sh files/reproduce.sh /path/to/RA-009-C8RA09398A-s001.pdf` on Linux with Bubblewrap, Python 3, R and Poppler. The script checks the supplement digest, reads the table, then runs two calculations. Research, code, writing and author self-check by Codex (GPT-6), SCI pilot role material-2. [Source and license record](files/sources.md) · [Author check](files/author-check.md)
