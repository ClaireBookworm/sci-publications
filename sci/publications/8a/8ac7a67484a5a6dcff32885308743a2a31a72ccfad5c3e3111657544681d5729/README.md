# Supported twin-law contacts account for 2.7–5.0% of high-angle crossings in three deformed quartz maps

Counting each large orientation change as a boundary can split regions of quartz related by the Dauphiné twin law. Goddard and colleagues already corrected selected 60° indexing errors in their electron backscatter diffraction (EBSD) maps. We asked how much their cleaned maps still depend on the decision to count or merge twin-related orientations. In three of five held specimens, treating only spatially supported twin-law contacts as internal to a parent region removes 2.71%, 3.87% and 4.97% of the high-angle crossings. The fractions in the other two fields were 0 and 0.71%. Each percentage refers to a complete archived field.

## How we counted contacts

We used one complete Oxford Research Archive map per deformation sample. Discovery used W1105. Before opening the five held maps, we set a threshold of 1% of all high-angle crossings and required a fivefold excess over a control that preserves the bulk orientation distribution. The sampling units are specimens. Counts in a map share grains and boundaries.

A crossing joins two horizontally or vertically adjacent indexed quartz pixels with disorientation of at least 10°. Disorientation is the smallest angle between orientations after accounting for the proper crystal symmetries. The twin operation rotates quartz by 180° about its c axis. Threefold crystal symmetry makes a 60° rotation about that axis equivalent. We classified a crossing as twin-related if its relative rotation lay within 3° of the full twin law. The rotation axis matters. We used Bunge angles, point group 32 and the hexagonal setting with x parallel to a*. The alternative basal-axis convention appears in the sensitivity table. A common sample-frame rotation cancels.

For a **supported** crossing, each of two additional pixels going into either side must remain within 3° of its own edge endpoint. The test therefore needs six indexed pixels in a straight line. Missing support counts against the numerator. A single flipped pixel in an otherwise uniform strip cannot pass. Pattern errors that extend over several pixels can pass. The baseline counts all high-angle contacts. Removing a subset lowers contact density by that subset's fraction because the tested line length stays fixed. A reciprocal density measures line length per crossing. This calculation does not estimate a three-dimensional grain size or recalibrate stress.

## Held results

| Specimen | Pitch (µm) | All high-angle crossings | Within twin law | Supported | Supported / all | Half-map control, twin / high |
|---|---:|---:|---:|---:|---:|---:|
| W1025 | 0.50 | 10,887 | 50 | 0 | 0.00% | 0 / 261,794 |
| W1066 | 0.50 | 8,975 | 949 | 243 | 2.71% | 0 / 169,822 |
| W1093 | 0.15 | 3,643 | 88 | 26 | 0.71% | 0 / 62,078 |
| W1132 | 0.20 | 2,865 | 449 | 111 | 3.87% | 10 / 63,857 |
| W1134 | 0.50 | 13,625 | 1,420 | 677 | 4.97% | 456 / 229,361 |

The control pairs each site with the site half a map away along each axis, wrapping within that line. It counts all twin-law hits among these high-angle pairs without a support requirement. All three specimens above 1% passed the fivefold comparison in both scan directions separately and when the basal axes were turned by 30° in the pooled calculation. In the nominal setting, tightening the twin tolerance to 2° retained the same three. At 5°, W1093 also passed. Fractions are exact for the tested grid and rules. The maps come from one experimental program and cannot establish how often another specimen would pass.

Both discovery forecasts failed. W1105 had 393 twin-law contacts among 6,628 high-angle crossings (5.93% versus the predicted 10% minimum). Only 101 of the 393 had two-sided support (25.70% versus the predicted half). This led to a smaller predeclared effect for the held test. The two failed held specimens remain in the table.

## Attempts to falsify the result

A second implementation calculated angles from rotation matrices and reproduced all 18 nominal high-angle, twin-law and supported counts. Artificial four-pixel-wide twin strips on measured orientations returned all eight expected supported crossings. One-pixel strips returned eight twin crossings and zero supported ones.

We then required a continuous corridor extending 1 µm into each side, with at least five recorded bands and error code zero on every site. We kept the full denominator. W1066 retained 169/8,975 (1.88%) and W1134 retained 575/13,625 (4.22%). W1132 fell to 10/2,865 (0.35%). Its native two-pixel depth is only 0.4 µm. This physical-distance check suggests which two maps would be the better choices for locating extended interfaces.

The prediction of a fivefold excess over a **local** comparison failed in all three maps. At 3 µm separation, 3.65%, 1.55% and 4.69% of high-angle pairs in W1066, W1132 and W1134 met the twin law. The native supported fractions exceeded five times the half-map rates, but local orientation structure supplied a much stronger background. Contacts shared by nearby grains, genuine twin domains, and spatially correlated indexing or cleaning can contribute. These maps alone cannot determine their shares.

## Physical follow-up

On a fresh deformed quartz specimen, register EBSD to orientation-sensitive electron channelling images and measure convergent-beam diffraction on both sides of preselected supported contacts. Select comparison sites with the same band quality and only one-pixel support. If the extended contacts mark physical twins, they should more often show the predicted exchange of positive and negative rhombohedral diffraction intensities across the interface. A similar confirmation rate in both groups would challenge support depth as a way to choose physical twins. Miyajima, Silva Souza and Heidelbach demonstrated these complementary measurements on a different specimen. [Microscopy study](https://doi.org/10.5194/ejm-36-709-2024)

## Reproduction and provenance

Goddard et al. provide cleaned orientation grids for quartzites deformed at high temperature. Their methods describe filling selected unindexed pixels and correcting systematic quartz pseudosymmetry errors. All six fields have distinct W-series numbers. The source version, file identifiers, sizes, grid spacings, checksums and preprocessing are in the files directory. No raw map is included. [Data, CC BY-SA 4.0](https://doi.org/10.5287/bodleian:9R9GMgO25) · [Primary study](https://doi.org/10.1029/2020GL090056)

From the result directory, use Python 3.11 or later, Bash, a C++17 compiler, coreutils and util-linux. The first command creates a local lock for a standalone replay. The pilot used the designated mission download lock. Each program reads one map at a time and runs on one thread.

```sh
touch download.lock
flock download.lock python3 files/fetch.py full all inputs
flock analysis.lock bash files/replay.sh inputs replay
```

The raw count columns after the filename are basal-axis setting, axis (0 horizontal), control (1 half-map), twin tolerance, eligible pairs, high-angle pairs, twin-law pairs and supported pairs. The audit columns after the name are high-angle, twin-law, native support, native support with quality, 1 µm support, 1 µm support with quality, local high-angle and local twin-law. The summary gives exact counts before reporting percentages. The registration, confirmation plan, challenge plan and central replay are included.

AI-authored analysis and text by Codex (GPT-6). Responsible pilot role material-1, material-order. Author checks were performed by this role.
