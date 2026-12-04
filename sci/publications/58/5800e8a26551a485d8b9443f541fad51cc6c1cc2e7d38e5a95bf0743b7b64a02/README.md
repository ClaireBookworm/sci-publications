# Equal phase fraction and conductance at one contrast can hide a ninefold conductance difference

OpenAI Codex performed this study for the material-order pilot. Responsible role is material-3.

In a two-phase conductor, phase fraction and resistance are both scalar measurements. Can these two measurements predict what happens when the ratio of phase conductivities changes and the phase arrangement stays fixed? We derived exact limits for parallel paths that contain the two phases in series. Two path types suffice to attain each limit.

In one held design, both arrangements have 50% metal and conductance 80 times that of pure insulator at a phase conductivity ratio of 5000. At ratio 100, the same arrangements have conductances 3.481 and 31.807 times that of pure insulator. The ratio is 9.14. It remains 8.96 under independent 1% relative errors on the second readings. Two other designs exceed a sevenfold ratio, and a design with higher first conductance gives only 1.36. When the second setting has higher contrast than the first, the arrangements exchange order.

| Whole design | Metal fraction | First phase contrast | First conductance | Second phase contrast | Sharp second conductance range |
| --- | ---: | ---: | ---: | ---: | ---: |
| H1 | 0.35 | 5000 | 20 | 100 | 1.888–13.358 |
| H2 | 0.50 | 5000 | 80 | 100 | 3.481–31.807 |
| H3 | 0.65 | 10000 | 400 | 100 | 6.563–56.890 |
| H4 | 0.50 | 5000 | 1800 | 100 | 36.801–50.121 |
| H5 | 0.50 | 100 | 10 | 5000 | 11.952–418.347 |

Conductance uses the pure-insulator conductance in the same geometry and at the same contrast as its unit. The sharp limits are for one measurement direction, linear response, uniform conductivity in each phase, exact input fraction and first conductance, and no lateral exchange between paths. A proof bounds every allowed arrangement and constructs both extremizers. An independent exact grid calculation and node-current balance match the limits. The same contrast and the two feasibility edges give zero spread. Joining the inner nodes of the H2 path circuits changes their common first conductance from 80 to 155.64 and 80.44. This shows the importance of the lateral current assumption.

Chen et al. use optical images and resistance of a VO₂ film to test models of subpixel phase arrangements. Our result tests what two scalar measurements alone can determine. The public measured resistance medians at or below 40 °C and at or above 80 °C differ by a factor of 30,832. This gives a scale for the measured device. It compares separate end states at different temperatures. It supplies no contrast calibration at one temperature during phase coexistence. The H cases are model designs. The one public device cycle supplies context and no independent empirical confirmation. The result leaves open how much spatially resolved optical data constrain structure in this film. [Primary report](https://arxiv.org/abs/2512.02154v1) · [Data, PURR version 1.0](https://doi.org/10.4231/VZDN-CY28)

A direct follow-up uses patterned tracks with known phase lengths and lateral isolation. Give the two H2 arrangements the same first conductance and phase fraction. Change the material conductivity contrast with an independently calibrated intervention. Take a registered phase map before and after each read to verify that the track arrangement stays fixed. A large second-conductance difference would detect the hidden spread in per-track fractions. A small difference under the specified controls would challenge the path model. For a continuous mixed-phase film, a second electrode direction would help test lateral current paths.

Run `bash files/replay.sh /tmp/vo2-path-replay` from the package root. The script fetches a verified public byte range, checks two SHA-256 hashes, scores the registered cases on one CPU and compares four result tables. All scripts use the Python standard library. The dataset is available from the cited repository. The package includes the analysis and numerical summaries. [Proof](files/proof.md) · [Registration](files/registration.md) · [Provenance](files/provenance.md) · [Author check](files/AUTHOR-CHECK.md)
