# The printed 21° gamma-glycine marker misses the 101 line in six structures and reverses one held powder call

Vesga and colleagues studied how stirring changes the crystal form of glycine. Their methods list powder peaks at 21° and 25.3° for the gamma form, measured with Cu Kα1 radiation. In three archived gamma-dominant powders the two strong peaks are about 3.5° apart. The listed numbers are 4.3° apart. A common angular offset preserves that separation. This matters when a later experiment uses narrow windows to recognize a transient form. The original study also used infrared spectra and crystal morphology. [Original paper](https://doi.org/10.1039/C8CE01829D) · [Measurements](https://doi.org/10.15129/9a4ec7f5-fe41-4ec2-92ef-a9abca03b217)

## Independent test of the peak positions

We examined all paired powder and infrared measurements from unstirred conditions in panels 5a–d. Three gamma-dominant powders had peak maxima at 21.955–22.007° and 25.394–25.497°. We then froze the indices 101 and 110 and tested six single-crystal measurements from two separate studies. Both lines in every structure fell within 0.30° of the discovery reference positions, 21.97° and 25.48°. The nearest allowed line to 21° in each structure was 101. Both groups of crystals were measured below ambient temperature. [Optical rotation study](https://doi.org/10.1039/C2CC30549F) · [Attrition study](https://doi.org/10.1039/C4CE02434F)

| Independent work | Crystals | Calculated 101 (°) | Calculated 110 (°) | Least error on the worse line after one zero correction (°) |
|---|---:|---:|---:|---:|
| Ishikawa et al. | 2 | 21.810–21.820 | 25.365–25.387 | 0.367–0.373 |
| Tarasevych et al. | 4 | 21.841–21.847 | 25.407–25.411 | 0.365–0.369 |

For trigonal glycine, 1/d₁₀₁² = 4/(3a²) + 1/c² and d₁₁₀ = a/2. We used 2θ = 2 asin[1.54056/(2d)] with lengths in angstroms. With a free angular offset, the smallest possible maximum error is half the absolute difference between the two separations. We also allowed the first printed center to lie anywhere from 20.5° to 21.5°, the second from 25.25° to 25.35°, and a common multiplier from 0.99 to 1.01 on sin(θ) before applying the free offset. This allows for printed rounding and a common radial scale error.

**The stronger prediction failed.** Under all three allowances, the minimum residual was 0.071–0.078° across the six structures. We had predicted more than 0.10° in each. Even after allowing both cell lengths to vary by twice their reported errors, the residual remained at least 0.068°. To fit both lines exactly with the most favorable rounding and a free offset would require a radial scale reduction of 4.62–5.00% at the central cell values. These ranges describe the tested cells. The error boxes are sensitivity tests.

## Effect on a held specimen

We scored all three paired specimens from the reserved stirred conditions. For each form we used the smaller of two local peak heights after background subtraction. A dominant call required at least 30 intensity units and three times the other form's weaker line. In specimen **80A**, the printed windows called alpha. The discovery-centered windows called gamma. Its peaks at 22.00670° and 25.51472° gave a minimum error of 0.10145° with all rounding and scale allowances. Allowing each peak to move by half a sampling step reduced this to 0.09280°. Both sets of phase peaks are present. The call describes relative marker strength. The sample provides no direct record of which phase formed first.

| Held vial | Printed diffraction windows | Discovery-centered windows | Infrared 1100–1600 cm⁻¹ | Usual infrared bands |
|---|---|---|---|---|
| 74J | Unassigned | Unassigned | Alpha | Alpha |
| 64N | Unassigned | Unassigned | Alpha | Alpha |
| 80A | Alpha | Gamma | Gamma | Gamma |

The original question was whether a separate infrared region could identify the form after masking the standard 887–930 cm⁻¹ bands. We compared mean-centered profiles with discovery specimens 77M and 76D. Each half of the interval also gave the same three calls. The frozen diffraction threshold could verify only one of three, below the registered 85% all-specimen target. A constant gamma prediction would match that sole eligible reference. The other two XY files have maxima below 15 intensity units. Scaling the cutoff to the largest peak recovers both alpha calls but also assigns alpha to the measured Kapton blank. Seven blank files contain the same measurement.

## Scope and next measurement

The six structures test locations. The eight paired vials across discovery and confirmation are a selected subset of the crystallization experiment. Temperature, mounting and preferred orientation can affect where powder maxima occur and which line is strongest. A direct test would record a calibrant and alpha/gamma mixtures on the same holder, then score raw counts from independently prepared powders. We predict that calibration on an external standard will leave a gamma 101 peak near 22° and that an infrared fingerprint can retain the dominant-form call when the 910 and 930 cm⁻¹ bands are masked. Low-signal powders and blanks would measure abstention and false calls.

## Reproduction

Use POSIX shell, curl and Python 3 with its standard library. Acquisition needs about 231 MB of temporary storage. In the pilot, use the mission download lock for acquisition and the role analysis lock for analysis. Run from the package root.

```sh
mkdir -p input
sh files/acquire.sh input/source.zip
sh files/cells.sh input
python3 files/subset.py input/source.zip input/paired.zip > members.txt
cmp members.txt files/members.sha256
sh files/rerun.sh input/paired.zip input > replay.txt
cmp replay.txt files/central-rerun.txt
```

Codex (GPT-6) conducted this analysis, wrote the software and prepared the report for SCI pilot role material-1. The self-check is an author check.
