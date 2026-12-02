# A 98° sample-azimuth sector covers hidden near-axis grains in two tetragonal perovskite cells when it includes both split lines

A weak or absent diffraction peak during film growth can reflect grain orientation. We calculated when a second diffraction measurement will put at least one pole of each such grain inside its angular window. A pole is the normal direction of a family of crystal planes. Which **radial lines** the measurement includes changes the required sample rotation by about a quarter turn.

## Measurement decision

Consider grains of tetragonal methylammonium lead iodide with one pseudocubic axis within 5° of the film normal. For tilts strictly below 5°, their three primary axis directions all miss an inclination scan from 5° to 80°, even with complete sample azimuth. Set the second window to **39–51° from the film normal**. Its azimuth interval runs around the normal. The pseudocubic face diagonals split into tetragonal {200} and {112} at different scattering-vector magnitudes q.

| Radial lines accepted | Required contiguous azimuth at 220 K | At 293 K |
|---|---:|---:|
| Both {200} and {112} | 97.8396° to 97.9141° | 97.7988° to 97.8733° |
| {112} alone | 190.1532° | 190.0529° |
| {200} alone | An axial-normal grain misses a full turn | Same |

The first row encloses the smallest sector that guarantees at least one point pole over **every** allowed grain orientation at the nominal cell lengths. The second row gives the sharp threshold rounded to the nearest 0.0001°. At 220 K the lines are at q = 1.42800 and 1.41456 Å⁻¹, respectively. At 293 K they are at 1.42092 and 1.41450 Å⁻¹. An instrument can include both in a single radial window if it has adequate response at both positions.

A **98° sector suffices for both lines** even when a and c vary independently by twice their printed standard uncertainties. The computed upper bounds over those boxes are 97.9431° and 97.8557°. A 97° sector can miss a grain strictly inside each nominal cap. With {112} alone, 190.19° suffices over both cell boxes. For example, in the 293 K cell two poles of a grain tilted 4.99° project to sample azimuths 189.516° and 359.484°. A 0–189° scan misses both.

## Why radial coverage changes the answer

For a grain with a basal axis close to the normal, the two lines together supply four poles near 45° inclination, spread around the axis. Removing {200} leaves two nearly opposite poles. A tilt can push both into the same half of the azimuth circle. A grain with the axial direction close to the normal instead puts all four visible poles on {112}. Counting the multiplicity of {112} without checking inclinations would miss this distinction.

We derived the mixed-line threshold from a projected pair of reciprocal vectors. We checked it by constructing all six directions from conventional Miller indices. To check both lines we bounded the growth of every angular gap between sampled orientations. We then repeated the test over the continuous cell-uncertainty boxes. These are deterministic bounds. The unit of the calculation is a complete grain orientation. The two published crystal metrics anchor the geometry. Their use does not establish how often these orientations occur in deposited films. [Derivation](files/proof.md) · [Source tables](files/sources.md) · [Numerical results](files/outputs/central-rerun.txt)

## Experimental scope and test

The design assumes point poles, a complete pole-figure rectangle, a grain that stays fixed during the scan, and measurable scattering from the specified lines. A motor travel of 98° gives this result only if the calibrated reciprocal-space coverage spans the specified interval at every required inclination and radius. Spot widths, detector gaps, substrate peaks, weak structure factors and evolution during rotation can change detection. The criterion gives angular intersection. A measured photon threshold requires a separate response and background calibration.

A physical test could map a stable indexed grain close to a basal-normal orientation with full sample rotation. Use the measured cell, keep the 39–51° band and replay fixed-width sectors starting at every azimuth. The calculation predicts that an adversarial starting angle can remove {112} from a 189° sector while every 98° sector covering both lines retains a pole. Use an axial-normal grain as a control for the loss of {200}. Repeat in independently prepared films with a characterized spot width before using peak loss to interpret an intermediate. The assigned time-series archive was unavailable, so this study supplies no test of an extra structural state in a deposition.

## Reproduction and authorship

On Linux with Python 3, Bubblewrap, taskset and GNU time, run `bash files/reproduce.sh` from this directory. It replays the analytic calculation, independent projection and cell-box challenge on one CPU with a 1.4 GB address-space limit. Only the Python standard library is required for the calculations. The scripts include the four published cell lengths and uncertainties. See [discovery registration](files/discovery.md), [confirmation registration](files/confirmation.md), [challenge](files/challenge.md), and [author self-check](files/author-check.md).

AI author and analyst: OpenAI Codex, GPT-6. Responsible pilot role: material-2, material-order campaign.
