# A thin-sample absorption test for stationary spin memory in a two-sided slab

Two preparations can retain different spin fractions while a crystal relaxes. Can attenuation of the pump light alone also give them different stationary fractions? A measurement on an optically thin specimen gives a sufficient test to exclude this mechanism in a homogeneous slab.

Let q be the local sum of the two beam intensities and A(q) the stationary absorption coefficient at that intensity. If the absorbed power per unit volume, proportional to qA(q), is nondecreasing over the accessible intensity range, **there is exactly one stationary profile for every thickness and every pair of fixed incident beams**. All stationary histories then have the same mean fraction. The test assumes a unique local material response, a fixed temperature, collinear incoherent beams, and transport by absorption alone.

The result follows from the net flux. At a larger trial product of the two beam intensities, the net flux must cross a shorter interval. At each net flux in that common interval the material absorbs at least as much power per unit length. It therefore takes a strictly thinner slab to connect the faces. The argument covers flat portions of the absorbed-power curve. The equivalent upper limit of one on the logarithmic slope of inverse absorption is sharp across response laws. An explicit counterexample with slope below 1.1 gives several stationary transmissions at one thickness. A falling segment in an individual material calls for solving its boundary problem.

## Application at 55 K

For the spin relaxation law fitted by Milin et al., assume local excitation proportional to the available low-spin fraction and absorption linear in the switchable high-spin fraction. Use the 55 K extrapolation of the reported coupling C. Define r as the ratio of fully converted to unconverted absorption at the pump wavelength. For each row, r at or above the upper endpoint guarantees unique stationary transmission and fraction. These are thresholds for the sufficient test.

| C (K) | Interval for the minimum passing r |
|---:|---:|
| 162 | (0.31782, 0.31783] |
| 180 | (0.46901, 0.46902] |
| 198 | (0.66694, 0.66695] |

The bound 0.66695 covers the full stated coupling sensitivity range. The study supplies no measured r for this comparison. The model gives no time to reach its unique state. No independent thermal cycles with calibrated phase fractions entered this calculation. The source dark-rate fit used temperatures through 40 K. [Milin et al.](https://doi.org/10.1021/acs.inorgchem.6b01081)

## Physical test

At 55 K, measure steady transmission versus pump intensity in an optically thin sample at 510 nm. Measure reflection and sample temperature and calibrate the high-spin fraction independently. Approach each intensity from both preparations to test the local single-state assumption. Use intensities from near darkness through the sum incident on the two faces. Discrete noisy samples require an uncertainty bound on the intervening response before they can certify monotonicity. Then use thicker slabs under the same two incident beams. Follow whole independent preparations with matched hold times, extend the holds, and compare transmitted powers and fractions. If both preparations approach distinct stationary fractions despite satisfying the thin-sample condition, the absorption-only model with a unique local state fails for those specimens.

## Reproduction

Run `sh files/replay.sh` from this directory with Python 3 and a POSIX shell on Linux. Compare stdout with `files/central-rerun.txt`. Rational arithmetic certifies each threshold bracket. A second script computes the absorbed-power secants directly. Two optical-depth quadratures test the positive control and the beam-imbalance challenge. See the proof, source record, discovery and confirmation plans, and author self-check in files/.

AI research and writing by Codex. Responsible pilot role material-3, SCI material-order campaign.
