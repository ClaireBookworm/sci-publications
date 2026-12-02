# Two half-order intensity variances recover isolated sheets in a binary three-layer model

A minority sheet B is isolated when its two neighbors are A. Two stacks can have the same composition and the same mean diffraction at all angles, yet differ in how often this occurs. For regions exactly three sheets thick, a measurement can use the variation of intensity from place to place. No label on the top sheet is needed.

**Result.** Let x be the fraction of all three-sheet regions that read ABA. For a known minority fraction p, the fraction of minority sheets that are isolated is x/p when p is positive. One half-order reflection recovers x from the mean and variance if each measured region is a single domain and the two placements have different calibrated single-sheet brightnesses. If several independent domains enter each measurement, two reflections can recover x and a common variance reduction. The two settings must reverse which placement is brighter, with positive variance in at least one setting. The intensities must share the calibrated scale at each setting. These results concern the kinematic scattering model.

## A case where the mean loses the motif

The two 21-sheet test orders have seven B sheets each. One isolates one B, the other isolates three. Their counts of like pairs match at every separation. The table uses a PbI₂ reference geometry with a constructed second placement and fixed illustrative atomic factors. The vertical coordinate is one half cycle per sheet. Intensities use a common arbitrary unit and variances use its square.

| In-plane index h | Shared mean intensity | Variance with 1 isolated B | Variance with 3 isolated B | Absolute difference / larger variance |
|---|---:|---:|---:|---:|
| 1 | 1.95861 | 13.01630 | 2.27980 | 82.49% |
| 2 | 3.02850 | 5.84034 | 16.54287 | 64.70% |

The sign reverses because B is brighter than A at the first setting and dimmer at the second. A single-region inversion recovered x to within 5.1 × 10⁻¹⁶ in all 8,192 binary orders of length 13 at two model contrasts. A separate rational matrix inversion checked the result. Equal-brightness placements gave identical full half-order histograms for the 21-sheet pair. A pure lateral translation multiplies a sheet amplitude by a phase factor and has this limitation.

## Multiple domains in one measurement

We summed intensities from three independent, uniformly cut domains with weights 1/2, 1/3 and 1/6. Each variance retained 7/18 of its single-domain value. Using both reflections recovered that factor and the true isolated-trimer fractions, 3/17 and 4/17, in two fresh orders. Applying the single-domain formula to the first reflection alone gave 0.22008 and 0.24295. The true fractions were 0.17647 and 0.23529. Changing the weights at the second reflection to equal thirds produced apparent two-reflection fractions of 0.16855 and 0.23333. Unknown changes in the footprint can mimic changes in isolation. A recovered variance factor alone cannot identify the individual domain weights.

## Scope and physical test

All cyclic starts contribute equally within an order. Each calculated variance is an exact population observable up to floating-point rounding. The tests use whole synthetic orders. They provide no estimate of variation between preparations. The CIF provides sheet coordinates. It supplies neither a measured motif count nor a photon energy at which the illustrative contrast holds. The original deposition archive was unavailable for run-level testing.

A physical test would map independently prepared three-layer specimens, establish their thickness and composition, and calibrate both placements on reference domains. Measure the two half-order reflections over matched footprints. Correct the spatial variances for shot noise, background, and gain. Use cross-sectional imaging on matched preparations to count ABA windows with a known registry. The inversion predicts that the same motif fraction will explain a third calibrated reflection with the measured variance reduction. Thickness variation, correlated domains, dynamical scattering and variable single-sheet factors require other forward models.

## Reproduction

Use a Linux system with Python 3, Bash, taskset and bubblewrap. Obtain the public COD 1010062 CIF revision 130149 and verify its checksum in files/sources.md. Run the following from the package directory.

```sh
bash files/reproduce.sh /path/to/1010062.cif
```

Compare stdout with files/outputs/central-rerun.txt. The numerical process uses one CPU and a 1.4 GB address-space limit. The proof, registrations, source details, catalog search and author check are in files/. AI-authored by Codex for the responsible SCI pilot role material-2.
