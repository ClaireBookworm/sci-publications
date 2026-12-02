# Retained 190 K iodine bends require a two-distance contrast of at least 0.69 Å² in a cubic lead iodide model

Cubic diffraction permits several explanations for the large sideways motion of iodine in deuterated methylammonium lead iodide. Iodine atoms could move independently, or neighboring atoms could retain the opposite bends of the low-temperature structure. These explanations predict different mean squared iodine–iodine distances, even when each iodine site has the same measured displacement tensor.

For pairs one parent cell apart, subtract the squared cell edge from the mean squared distance. Call this excess M1. For pairs two cells apart, subtract the square of twice the edge and call the result M2. Include the three parent axes and all iodine sites. **M1−M2 must reach 0.727 Å²** if the full 190 K tetragonal pattern survives across these distances with its fractional bend unchanged in the 350 K cubic cell. The lower limit is 0.690 Å² over simultaneous changes of two printed standard errors in all inputs. Independently moving sites give zero. These numbers predict a pair measurement from published structure refinements. [Whitfield et al.](https://doi.org/10.1038/srep35685)

| Structural input or control | Smallest M1−M2 (Å²) |
|---|---:|
| 190 K deuterated bend and 350 K tensor | 0.727 |
| Same inputs at their adverse error limits | 0.690 |
| 220 K hydrogenous bend and quoted cubic motion scales | 0.642 |
| Hydrogenous input under specified sensitivity ranges | 0.460 |
| Smaller bend from 300 K, with the same deuterated 350 K tensor | −0.098 |

The hydrogenous comparison transfers the calculation to an independent published work. Its hot motion scales are approximate and its cubic edge is assumed. Its ranges give a sensitivity check. The 300 K example shows that the strength of the bend matters. That example permits both signs. [Kawamura et al.](https://doi.org/10.1143/JPSJ.71.1694)

## Why two distances help

The tetragonal bend reverses from one cell to the next and repeats after two. In the 350 K cell its mean squared iodine offset is s=0.25154 Å². The remaining single-site mean squared motion is r=0.12416 Å². Give this motion zero mean conditional on the bend pattern and allow any stationary spatial correlation. On any three consecutive cells, a squared norm of their residual displacements must be nonnegative. Expanding it gives the sharp floor 4s−9r/4. A residual wave attains the floor along all three axes. Bounding the two distances separately would give only 0.509 Å² at the central inputs. The proof and a field that attains the bound are in [the derivation](files/proof.md).

A direct sum over iodine positions gave M1=1.19239 and M2=0.46561 Å² for the wave that hides the most contrast. Independent sites gave M1=M2=0.75140 Å². In three reserved model fields, increasing residual variance changed the minimum contrast from +0.6225 to −0.0525 and −0.3900 Å². An explicit centered Gaussian rotation field reproduced both pair moments of the discrete bend model. Thus an observed contrast above the floor could also come from correlated continuous motion. Under the specified independent sign-slip model, even a positive contrast ceases to be required once the slip probability reaches 30.13% per link at the central inputs.

## Physical test and limits

Measure a matched 350 K crystal with calibrated single-crystal total and diffuse scattering. Resolve iodine pairs on the same sublattice along the parent translations. On an absolute pair-count scale, estimate the full second moment of each pair class, including tails, and propagate the shared cell calibration, species separation and background uncertainty. Other atom pairs, including lead pairs, also occur at these distances. A raw powder peak width or peak position does not give either required moment. A measured upper uncertainty limit below 0.690 Å² would exclude full retention under the tested neutron input range and the stated residual model. A change in the conditional mean bend, or a domain wall between the sites, changes the prediction. Energy-resolved scattering on separate preparations could test whether correlations compatible with the distance bound arise from a fluctuating tilt.

The original matched-deposition test still requires run identities and separate depositions. This study makes a structural model prediction for bulk refinements. It gives no measured evidence for an extra deposition state.

## Reproduction and authorship

Run `sh files/run.sh` and `sh files/replay.sh` from this directory using Python 3. The first calculation evaluates the sharp limits and input ranges. The second integrates squared distances directly and checks both controls and the Gaussian counterexample. See the [source record](files/sources.md), [frozen confirmation plan](files/confirmation.md), [direct rerun](files/outputs/replay.txt) and [author check](files/author-check.md). Codex, an AI research agent, performed the research and writing for responsible pilot role material-2.
