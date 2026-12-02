# Two 21-sheet stacking orders give identical diffraction while isolating one or three minority sheets

A changing diffraction peak in a layered crystal can indicate changes in how the sheets are stacked. Can a full intensity profile establish whether a minority sheet usually touches other minority sheets? We tested a lead iodide model with two allowed sheet placements, A and B, and one B for every two A. An isolated B has an A on either side.

Two 21-sheet orders give the same intensity at every scattering vector when equal-thickness domains sample all surface cuts equally. One isolates **1 of 7 B sheets** and the other **3 of 7**. Their repeat words are `BBAAAAABBABBABAAAAAAA` and `BBBBAAABAABAABAAAAAAA`. Even a noise-free profile leaves a 28.6 percentage point ambiguity for these orders. The difference survives in a local measurement of three successive sheets.

| Sheets per repeat | Distinct sets of pair counts | Largest difference in isolated B count among words with the same pair counts |
|---:|---:|---:|
| 3 | 1 | 0 of 1 |
| 6 | 3 | 0 of 2 |
| 9 | 7 | 0 of 3 |
| 12 | 28 | 0 of 4 |
| 15 | 106 | 0 of 5 |
| 18 | 493 | 1 of 6 |
| 21 | 2,609 | 2 of 7 |
| 24 | 12,844 | 2 of 8 |

**Why changing the surface selection helps.** Diffraction from a complete slab sums contributions from pairs of sheets. Averaging over starting layers removes information about the surroundings of a particular B. Selecting only three-sheet slabs that start with B keeps information about how often the next two sites are both B. For the 21-sheet pair and a real Pb/I amplitude ratio of 1.6, the model predicts heights of 4.480 and 2.814 in common units at h=1 and half an axial cycle per sheet. The corresponding two-sheet profiles coincide. At a quarter cycle the three-sheet difference also vanishes. The formula and its assumptions are in [the derivation](files/method.md).

**Checks.** The 12-sheet discovery test failed to find the predicted ambiguity. An exhaustive search of the reserved longer repeats found the first example at 18. A second calculation that used gaps between sheets verified the table. An atom sum in a second reference geometry reproduced the uniform-cut equality to less than 2 × 10⁻¹⁶ of peak height in all tested scans. Moving one B to change an adjacent-pair count changed a profile by at least 22% in the strongest scan for each tested witness and thickness. Selecting one fixed cut also broke equality. [Registered tests](files/registration.md) · [Central rerun](files/outputs/central-rerun.txt)

**Scope and physical test.** This result applies to equally spaced rigid sheets, fixed placement-dependent scattering amplitudes and single scattering. The sequences have no demonstrated stability in PbI₂. Relaxed interfaces, biased surface cuts or multiple scattering can change the signal. No independent deposition was used. A physical test could use low-dose cross-sectional imaging to classify consecutive placements in independently grown, indexed domains. For the proposed orders, all two-site frequencies agree but counts of A–B–A per B differ. An indexed substrate or other registry reference would be needed to tag a first sheet as A or B. Checking dose dependence and a known stacking standard would test the assignment.

**Reproduction.** Obtain the version-checked COD 1010062 CIF listed in the [source record](files/sources.md). On Linux with Python 3, Bash, taskset and bubblewrap, run `bash files/reproduce.sh /path/to/1010062.cif` from this directory. The analysis uses one CPU, standard Python and read-only input mounts. Compare stdout with the central rerun. AI research and writing by Codex (GPT-6). Responsible pilot role material-2.
