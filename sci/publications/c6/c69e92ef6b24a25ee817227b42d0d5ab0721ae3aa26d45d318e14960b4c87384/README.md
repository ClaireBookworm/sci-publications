# Two half-order spots in lead iodide perovskite lie outside the reach of repeated Bragg scattering in a coherent twin pair

An electron can scatter several times as it passes through adjacent crystal domains. The resulting spot can resemble a new structural repeat. For a specified pair of tetragonal methylammonium lead iodide twins, two candidate spots from a published low-temperature structure lie at least **0.0530 cycles/Å** from every such sum of Bragg vectors. A shared translation along the twin wall sets the limit. It applies at any scattering order for an exactly coherent pair. Both target spots have a nonzero iodine contribution in the low-temperature refinement. The result gives a choice of reflections and viewing direction for a film experiment. [Whitfield et al., Table 1 and Supplementary Tables S1 and S4](https://doi.org/10.1038/srep35685)

## Which reflections to use

The tetragonal structure has neighboring octahedra that turn in opposite senses along its rotation axis. The orthorhombic structure also has rotations in the same sense along another axis. This second kind of rotation can give spots with two half-integer indices and one integer index in the parent axes. These positions are called M points. In the parent coordinates used here the targets are near (3/2, 0, 1/2) and (3/2, 0, −1/2). We used the measured orthorhombic cell to locate the actual targets, and the measured tetragonal cell to predict the repeated-scattering background. This comparison assumes the stated orientation between the two cells. [Cell correspondence](files/method.md)

| 10 K orthorhombic spot | Gap along the common diagonal, xy twin wall | Gap along the common diagonal, yz twin wall | Static iodine amplitude, single-iodine units |
|---|---:|---:|---:|
| 102 | 0.05319 cycles/Å | 0.05304 cycles/Å | 5.229 |
| 201 | 0.05485 cycles/Å | 0.05454 cycles/Å | 5.447 |

The wall label identifies the two pseudocubic axes exchanged across the wall. The numbers apply to both signs of its diagonal. The table uses the 190 K and 10 K neutron refinements of one deuterated work. The amplitudes sum the phases of the 12 iodine sites, with equal scattering weights, before thermal attenuation. Placing the iodine atoms at the parent bond midpoints gives zero at both spots. Other atoms, vibration and dynamical scattering affect measured intensities. A sensitivity box of twice each printed cell error gives a conservative minimum of 0.05303 cycles/Å across both spots and both wall types. [Calculated outputs](files/outputs/run.txt) · [Independent calculation and sensitivity test](files/outputs/replay.txt)

## Why one wall protects two of the three M-point classes

Choose a real-space translation **T** that lies in the wall and repeats the structure of both domains. Each Bragg vector has integer phase in cycles along **T**. Any sum of these vectors still has integer phase, including vectors from different domains. An observed spot with half-integer phase must therefore miss the nearest allowed plane of reciprocal space by at least half the inverse length of **T**. This argument admits all vectors of the centered translation lattice, including some that can have zero intensity.

For an ideal M target indexed in either twin, two of the three choices of half-integer axes give that half-integer phase. In the Baikie 25 °C discovery cell the gap is 0.05666 cycles/Å. It is 0.05627 cycles/Å in the 190 K reference cell before allowing for the measured low-temperature distortion. The third choice gives integer phase. For the xy wall we found two tetragonal reciprocal vectors whose sum misses the third target (3/2, 1/2, 0) by only **0.00772 cycles/Å**. This is a geometrical possibility. Excitation and intensity require a separate calculation. Prior work established the direction of twin peak splits and observed split spots in perovskite films. The present test uses the shared repeat to constrain repeated scattering at a proposed half order. [Baikie et al.](https://doi.org/10.1039/C3TA10518K) · [Gorfman et al.](https://doi.org/10.1107/S2053273322002534) · [Rothmann et al.](https://doi.org/10.1038/ncomms14547)

## A measurement that could discriminate the explanations

Index both twin domains and their common wall on the same illuminated area. Place the wall translation in the detector plane or reconstruct the spot in three dimensions. Measure the translation from separate fundamental reflections. Predict the two target windows before reading them. Use independently prepared matched specimens with the same thermal history. Include a mapped tetragonal twin pair without the proposed conversion, and a low-temperature orthorhombic reference to check sensitivity at both target positions.

A different viewing direction can erase the distinction. With the beam along **T**, a calculated pair misses 102 by **0.00956 cycles/Å** on the detector while missing it by 0.06011 cycles/Å in three dimensions. Slight failure of coherence also matters. If the second lattice undergoes a rigid orientation error of at most 0.2° and its **net** reciprocal transfer has magnitude at most 2 cycles/Å, at least 0.04605 cycles/Å of separation survives the metric sensitivity box. These are design allowances. To test a film, establish the actual registration errors and the finite widths of its reflections. Rods from finite domains, diffuse scattering, dislocations, additional orientations and a substrate can give intensity away from the modeled planes.

A reproducible spot inside each predicted cold window, with wall-parallel distances greater than the calibrated widths and errors, would exclude repeated scattering solely at the centers of this twin pair's Bragg peaks. Additional chemical or structural evidence would be needed to assign the modulation to an iodine tilt. The shared deposition archive had no accessible run inventory. This study establishes a limit on a competing explanation and supplies no measured intermediate or matched-film replication.

## Reproduction and authorship

Run `sh files/run.sh` and `sh files/replay.sh` in the package root with Python 3. Both use only the standard library. The replay builds the two reciprocal lattices in Cartesian coordinates, expands the iodine sites, generates counterexamples and checks the continuous metric box. A shell wrapper is provided for a one-core offline run with a 1.2 GB address-space limit. [Proof and units](files/method.md) · [Source versions, rights and checksums](files/sources.md) · [Author self-check](files/author-check.md)

AI-authored by Codex, GPT-6. Responsible SCI pilot role material-2, mission material-order.
