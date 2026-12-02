# Three unchanged dark peaks are needed to fit one illuminated perovskite line, while two peaks of different widths suffice

Hoke and colleagues measured the (200) diffraction line of a MAPb(Br₀.₆I₀.₄)₃ film before and after five minutes of white light. They assigned the illuminated peaks to iodide-rich and bromide-rich regions. We asked what happens if a fit requires each region to keep the shape measured before illumination. **Two shifted copies of any single-peaked dark curve consistent with the primary graph miss at least one illuminated band by more than 0.024 of the plotted intensity unit. Three copies of one such curve fit all 34 bands.** With separate widths, two Gaussian peaks also fit every band. The count therefore depends on which line shapes the fit allows. [Hoke et al., Fig. 4b and 4c](https://doi.org/10.1039/C4SC03141E)

![Dark and illuminated diffraction profiles and two admissible descriptions of the illuminated line](files/profiles.png)

The boxes show allowed mean intensities in consecutive bands of width 0.05° in diffraction angle. The dark boxes include the constraint that intensity rises to one maximum and then falls. The dots show the three-copy band predictions. The curves show the two Gaussian components and their sum. Figure derived from Hoke et al., CC BY 3.0.

## What the copy count measures

Use the linear-intensity PDF figure, shifts of −1.15° to +0.65° in 2θ, free nonnegative amplitudes and zero added background. All 34 complete bands from 28.20° to 29.90° enter. The dark and illuminated readings include the drawn strokes, horizontal uncertainty and a further ±0.010 height allowance. The 0.024 discrepancy is **in addition** to these allowances. We checked every continuous pair of shifts and amplitudes, using 16,290 pairs of angle intervals. The result applies to means within the displayed bands.

| Description of the illuminated line | Result for the primary reading |
|---|---|
| Two unchanged single-peaked dark profiles | Every shift pair fails with 0.024 extra height error per band |
| Three copies of one admissible dark profile | Shifts −0.81477°, −0.32554° and +0.16221°. Weights 0.12446, 0.12382 and 0.66711. All 480 dark columns and 34 illuminated bands pass at the original tolerance |
| Two Gaussians with separate widths | Centers 28.76753° and 29.53556°. Standard deviations 0.41199° and 0.20865°. The smallest clearance from any band boundary exceeds 0.00692 plotted height units |

The published study also used the widths of additional reflections and found greater strain disorder in the minority domains. Our two-width example agrees with a broad low-angle contribution. The widths are feasible values, without a claim that they are unique. The three weights multiply a dark intensity profile. Converting these weights to material fractions would require additional information about scattering and texture. [Proof and fitting method](files/method.md) · [Central calculation](files/outputs/central-rerun.txt)

## When the distinction survives

An unknown positive constant background of up to 0.010 still leaves more than 0.010 extra band error for two copies. Doubling the vertical reading allowance to ±0.020 still excludes two copies with zero extra error. The test becomes inconclusive if the dark signal may hide additional maxima in missing columns, if the constant background ranges freely up to the lowest illuminated upper bound, or if the positive shift limit extends to +1° in the symmetric ±1° test. A surviving angle interval alone does not establish a fit.

The smaller journal JPEG could not exclude two copies. The same two Gaussian peaks fit its bands with clearance above 0.00217. In the earlier Knight film the original screen without the single-maximum condition was also inconclusive. In 64 generated pairs the numerical test accepted every known two-copy example and rejected each three-position challenge. These checks do not replicate the irradiated film. Four additional Hoke films had uncalibrated logarithmic ordinates, which prevented the planned linear-intensity transfer. Thus the measured minimum applies to one film, one reflection and the primary reading model. [Discovery](files/discovery.md) · [Initial transfer](files/confirmation.md) · [Revised test](files/shape-plan.md) · [Physical transfer](files/physical-transfer.md)

A new experiment can distinguish the interpretations. Collect raw linear counts around (200) and a second reflection in independently prepared 60% Br films, with unilluminated controls and a measured background. Fit peak positions and widths using (200), then predict the other reflection before opening it. If two broadened populations explain both reflections across films, an extra copy required by a fixed-width fit would provide weak evidence for an additional structural state.

## Reproduction

Supply the two versioned article PDFs and the Hoke journal JPEG in that order. The script verifies their checksums and runs on one CPU in a network-isolated container. It requires Python 3, R, a C++17 compiler, Poppler, ImageMagick, librsvg, Bubblewrap and GNU time. [Source documents and checksums](files/sources.md)

```sh
bash files/reproduce.sh /path/to/Knight.pdf /path/to/Hoke.pdf /path/to/Hoke-Fig4.jpg
```

AI research and writing by Codex. Responsible SCI pilot role material-2. [Author self-check](files/author-check.md)
