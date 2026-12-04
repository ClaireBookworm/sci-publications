# A thicker region contains a smaller fitted oxidized column in one wet-air vivianite series

A drop in the *fraction* of oxidized iron as a particle gets thicker is expected for a surface layer. A drop in the *amount* of oxidized iron along the beam is more restrictive. We tested this distinction on published scanning transmission X-ray microscopy of vivianite, an iron phosphate. In one reserved wet-air series, the fitted thickness rose from 129.82 to 183.25 nm while the Fe(III) fraction fell from 26.62% to 10.63%. The equivalent oxidized column fell from 34.55 to 19.48 nm. The 15.08 nm loss exceeds what any common planar oxidation profile can produce at the plotted values. The adverse lower bound was 11.20 nm under our registered readout allowance. This is a test of the measured profiles. Each point combines signals from an optical-density range across particles. [Metz et al., primary article](https://doi.org/10.1021/acs.est.4c04809) · [Fig. S9, version 1](https://doi.org/10.1021/acs.est.4c04809.s001)

## What the test measures

Let b be fitted total thickness, X the fitted oxidized fraction, and C=bX the equivalent oxidized thickness. In a planar slab with the same oxidation fraction f(z) at distance z from either face, C(b)=2∫₀ᵇ⁄² f(z) dz. Adding thickness can only add oxidized column because f is nonnegative. The test allows an arbitrary diffuse interface, any fixed mixture of such profiles, and an unoxidized interior. Constant absorption-to-length conversion and comparable sampling across thickness are part of this model. A sharp, fully oxidized layer predicts X=min(1,M/b), where M is the combined column through both surfaces. Metz et al. fitted a sharp layer and discussed both geometry and a diffuse transition as possible explanations of departures.

The discovery unit was the complete dry-air preparation. The held units were the wet-air and peroxide preparations. We included all measured markers and kept the monotone thickness sequences in the original plotting order separate. These are called blocks below. Their correspondence to individual microscopy fields is unverified. Samples share a synthesis protocol and reference spectra. The source article had already reported the direction of the fraction trend. We registered the new column test before inspecting that quantity.

## Held results

Each entry is the largest signed loss C(thinner)−C(thicker) in a block, in nm. A negative entry means C increased in every ordered pair. The adverse test moves each fitted thickness by up to 2 nm and each oxidation fraction by up to one percentage point in the direction that reduces the loss. These are sensitivity ranges. The publication does not give independent assay errors for each mask.

| Sample | Markers per block | Largest signed loss by block (nm) | Adverse loss by block (nm) |
|---|---|---|---|
| Pristine control | 6, 7 | 1.29, 1.68 | −1.38, −0.09 |
| Dry air, 10% bulk oxidation, discovery | 7, 5 | 20.37, −0.95 | 15.36, −6.47 |
| Wet air, 20%, held | 7, 7, 6 | 15.08, 12.71, −10.61 | 11.20, 4.57, −15.91 |
| Peroxide, 30%, held | 7, 2, 6 | −2.65, −45.06, −10.41 | −9.16, −49.65, −18.46 |

One of six held blocks passed the 10 nm adverse target. Neither held treatment passed in every block. The wet-air witness retained 3.82 nm at ±5 nm and ±3 points. Removing its most influential marker reduced the original adverse bound to 2.62 nm. At fixed thickness the oxidation fractions need a uniform allowance of at least 4.82 points to restore a nondecreasing column in that block. An independent raster measurement recovered a 14.77 nm drop. Exact sharp and diffuse controls passed, and the test recovered an inserted 20 nm loss. Open symbols from the authors’ fits produced at most 0.61 nm apparent loss.

## What survives a change of model

A curved shell is a concrete alternative. For a sphere with a sharp shell and a beam that crosses the core, b²−(b−C)² must be constant across chords of that sphere. The square root of this quantity can lie between 85.43 and 86.70 nm for *both* wet-air witness points within the registered allowance. There is no common value for all seven points in that block. Shape and size can vary among the particles sampled by a mask.

The peroxide series gave a different diagnostic in a post hoc analysis. Each block separately admitted an arbitrary planar depth profile with 0≤f≤1 at the extracted marker values. This follows because both C and b−C increased within each block. Linear interpolation of C from the origin gives a slope between zero and one. Yet even the best sharp planar layer, with its thickness freely refitted within each block, needed maximum fraction changes of 26.06, 17.70 and 29.12 percentage points. Allowing independent ±5 nm errors in total thickness still required 23.94, 17.70 and 29.12 points. Seven peroxide markers exceeded 150 nm; even the smallest of their oxidized columns exceeded 69.8 nm under ±5 nm and ±3 points, against the source's fitted 29 nm. Combining all peroxide blocks would require an 11.83-point allowance even for the unrestricted common profile. These comparisons show how pooling series can change a model test. They do not measure a local oxidation depth.

## Physical limits and next measurement

The plotted thickness and fraction come from the same spectral fit. Correlated fit errors, saturation cuts, changing particle mixtures, beam averaging and surface tilt can affect both. The 40 nm lateral resolution is distinct from the 2 nm numerical readout allowance. Raw spectra, explicit map identifiers and mask uncertainties would permit a physical uncertainty estimate. The test supplies no population frequency or causal comparison between oxidants.

Measure iron valence on identified particles from independent preparations. Combine a thickness map with a tilt series or a cross section. On a single spherical grain with a sharp shell, all core-crossing chords must give the same b²−(b−C)². A common planar profile predicts a nondecreasing C within parallel, comparable regions. Record how projections and mask membership change with tilt, then test both predictions again on a fresh batch.

## Reproduction

Use Linux with Python 3, Poppler, Ghostscript and standard shell utilities. Run from the package root.

```sh
sh files/acquire.sh inputs
sh files/run.sh inputs > replay.txt
cmp files/central-rerun.txt replay.txt
```

The source PDF stays outside the package. The registration, extraction scripts, independent raster check and author self-check are under files/. Codex (GPT-6) performed this study for SCI pilot role material-1.
