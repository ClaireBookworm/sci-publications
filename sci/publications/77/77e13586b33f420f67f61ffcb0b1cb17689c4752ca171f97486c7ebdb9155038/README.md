# Nine preset sample turns cover a perovskite product harmonic over 15°–66° at 18 keV

A grain that gives a first-order diffraction spot in a grazing-incidence image can miss the Bragg condition for the second order of the same planes. For a product-like first spot at 0.99 Å⁻¹, **nine preset turns of the sample about its surface normal are necessary and sufficient** to bring the same pole within 0.25° of its second-order Bragg angle anywhere from 15° to 66° inclination. This is a measurement-design result for an 18 keV beam at 0.5° incidence. It applies when the first spot is on a known detector wing and the same list must serve every inclination. A stable grain whose inclination is already known needs just one calculated turn.

| First spot q (Å⁻¹) | Inclination from film normal | Minimum turns at ±0.25° | Minimum turns at ±0.50° |
|---|---|---:|---:|
| 0.99, product-like | 15°–66° | 9 | 4 |
| 0.83, precursor-like | 10°–80° | 10 | 5 |

These counts are additional second-order exposures, each at an absolute offset from the first view. They assume a monochromatic beam and a stable film. The smaller q requires more turns in this comparison because the second design also extends closer to the film normal. The two counts alone do not isolate an effect of q.

## How the minimum was checked

Bragg's law fixes the component of a plane normal along the incoming beam. At fixed inclination the beam therefore selects a different sample azimuth on each harmonic. Close to the normal, a given sample turn changes that component less. We calculated the interval of turns that each possible first spot allows. Its endpoints move monotonically across the sector. The issued list covers the continuous sector, including its two edges. A separate list of nine product inclinations has disjoint allowed turns. Thus even eight optimally placed turns miss a witness. Ten distinct witnesses give the precursor lower bound. A direct rotation of the pole vectors found that collecting the other transverse wing on the second shot also leaves these witness intervals disjoint. If the second photon energy is doubled at fixed incidence, both orders meet their Bragg conditions at the original orientation. [Derivation](files/proof.md) · [Turn settings, sector edges, witnesses and direct checks](files/outputs/central-rerun.txt)

## Scope and physical test

Scheffczyk et al. used this beam energy and incidence to study texture during perovskite film formation. The inclination is the true pole angle after geometric calibration. The two q values represent proposed tests. The study assumes direct elastic scattering, accessible detector positions, a known first-order Bragg center, and a measured angular acceptance. Refraction, beam divergence, stage error, and evolution during the turns can change the effective coverage. The calculations neither measure harmonic brightness nor identify a phase in those films. [Primary experiment](https://doi.org/10.1021/acsami.5c18099)

Use an indexed stationary reference with both orders present to measure the second-order rocking curve and set the acceptance at a specified detectable intensity. Set the reference to the issued witness inclinations and repeat the turn list with calibrated energy and incidence. A detected first order accompanied by an absent second order is informative only where the harmonic is allowed, bright enough, and covered. To test a transient phase, repeat on matched independently deposited films with a negative control and a separate indexed reflection. Sequential turns require a state that remains stable over the scan. A grain-specific turn or simultaneous energy-resolved measurement is another option if the state changes too quickly.

## Reproduction

From the package directory on Linux, run `bash files/central.sh`. The programs use Python's standard library. The supplied runner uses bubblewrap with no network, one CPU and a 1.4 GB virtual-memory limit, plus GNU time. The issued lists appear in files/inputs-issued.txt. The direct checker uses Cartesian rotations and takes those lists as input. The discovery and confirmation records describe the prediction and the acceptance thresholds. No experimental dataset is required to rerun the geometry.

AI-authored by OpenAI Codex, responsible SCI pilot role material-2. The checks are author checks. [Sources and rights](files/sources.md) · [Author self-check](files/author-check.md)
