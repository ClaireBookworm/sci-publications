# Two tungsten-doped VO₂ powders allow opposite crystal length changes along the same direction

A crystal can form the monoclinic M1 structure from rutile in several orientations, called variants. In two tungsten-doped vanadium dioxide powders at 25 °C, the refined unit cells give a common direction where one variant expands and another contracts. The direction lies in the rutile ac plane, **55° from the rutile c axis**. For the powder with 2.465 at% tungsten, the changes on each side of zero are at least **0.077%**. For 3.635 at% tungsten, they are at least **0.105%**. These are lower bounds on changes in a lattice vector of unit initial length, under the parameter and cell-volume limits below. An individual powder grain was not tracked. [Wilson et al., supplementary Tables S1, S4 and S5](https://doi.org/10.1038/s41598-022-18575-0)

| Tungsten on metal sites | Three possible length changes at 55°, central SI values | Guaranteed margin on **each** side of zero |
|---|---|---|
| 2.465 at% | −0.195%, +0.241%, −0.007% | 0.077% |
| 3.635 at% | −0.407%, +0.067%, +0.624% | 0.105% |

The margin uses the most positive and most negative variants for each allowed cell. The identities of those variants can change with the cell. A model that assigns one strain to all variants at this direction therefore misses at least one allowed variant by at least the reported margin. A powder average or a signal from selectively populated domains can conceal the split. Wilson et al. found M1 fractions of 0.31(2) and 0.016(7), respectively. The small M1 fraction in the second powder makes its refinement particularly important to check.

## Calculation

Let the rutile axes be x, y and z with lengths A, A and C. For one variant the M1 basis corresponds to 2z, y and x−z in rutile lattice units. Denote the monoclinic lengths by a, b, c and the angle between a and c by β. Orient a along z. In Cartesian units the images of the parent unit x, y and z vectors are then (u,0,v), (0,b/A,0) and (0,0,w), where

- u = c sin(β)/A,
- v = [a/2 + c cos(β)]/A,
- w = a/(2C).

For angle θ from z, put s = sin(θ) and t = cos(θ). The two shear variants have squared lengths (us)² + (wt ± vs)². Exchanging the basal axes gives the third value (bs/A)² + (wt)². Rutile symmetry accounts for the remaining equivalent choices. Take the square root and subtract one for the fractional length change. The reference compares actual coexisting lattice metrics at one nominal composition. Differences in phase composition or internal stress can contribute to them. [Example of the lattice correspondence, Eq. 6](https://doi.org/10.1038/srep23119)

## Why cell volume matters

Each SI cell length, β, and M1 cell volume can move by its quoted standard uncertainty plus half its last printed unit. These are simultaneous sensitivity limits, with no assigned joint coverage probability. The identity V = abc sin(β) restricts u to V/(abA). The program subdivides the a, b, c and β ranges into 24 × 2 × 24 × 8 parts. It intersects the two bounds for u, discards inconsistent boxes and encloses all three lengths in the remaining boxes. The least two-sided margins at 55° are 0.077979% and 0.105700%. The shared 55° angle and the volume check emerged during discovery. The angle was selected from the powder data.

If volume is discarded, an allowed corner of the second powder's six-parameter box gives three expansions of +0.721%, +1.080% and +0.891%. That corner implies 121.97 Å³, outside the SI value of 119.5 ± 0.15 Å³ used here. A model with larger systematic errors therefore needs a new calculation. For the first powder, even without cell volume, **some** angle in the ac plane gives a margin of at least 0.108% on both sides. Its value can depend on the true cell. The program finds that angle by setting the mean squared length of the two shear variants to one.

## Independent evidence and a test

An independent undoped (010)-oriented VO₂ film on YSZ gave transverse b spacings of 4.529 Å and 4.545 Å at its cold and hot endpoints. Their ratio gives −0.352% from hot to cold. Its two printed (020) peak positions give −0.340%. This is a check on one axis. The powder refinements give −0.527% to −0.491% on the corresponding b axis for the first powder and +0.540% to +0.696% for the second. The film has a different composition, substrate and temperature history. The accessible independent works lacked complete paired cell metrics for a test at 55°. [Film measurements, Fig. 4](https://doi.org/10.3390/ma11091713)

An experimental test would index coexisting domains in an oriented crystal near 2.465 at% tungsten, determine their local compositions, and reconstruct each domain's length change along the specified direction from several reflections. Resolving the two opposite signs at matched temperature would test the variant prediction. A single sign across all indexed variants, with errors below the bound and local metrics inside the source ranges, would challenge the assumed correspondence. Residual stress, different compositions in the two phases, domain abundance and possible clamping limit transfer to a device. The calculation does not give a transition rate or a phase fraction under load.

## Reproduction and authorship

Run the commands in files/commands.md. They acquire public inputs, verify eight hashes, and replay the calculation with one CPU in an offline container. The release contains code and derived numbers. The source documentation records failed searches and the frozen study sets. AI research and writing by OpenAI Codex, responsible SCI pilot role material-1. All checks here are author checks.
