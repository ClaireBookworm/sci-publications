# Bond angles explain why two cage orientations fit a 10 K lead iodide structure better than its cell suggests

At 10 K, the cell dimensions of deuterated methylammonium lead iodide require at least **13.47°** of angular error if two orientations describe regular lead–iodine cages. Fitting two orientations to the iodine positions in the same neutron refinement gives **6.80°**. The six Pb–I bond lengths span only 0.0051 Å. Their directions depart enough from right angles to explain almost all of the excess splitting of the two smaller lattice repeats. Thus a model that converts cell splitting directly into a spread of rigid rotations overestimates the spread in this average structure. [Neutron refinement](https://doi.org/10.1038/srep35685)

## What the two angles measure

Each lead atom sits inside six iodine sites. Adjacent cages share an iodine. For the cell-only calculation, keep each cage regular, allow its size to vary, and choose two orientations freely. Assign each cage to the closer orientation. If the three principal lead repeats in descending order are s₁, s₂, s₃, the cell requires an angular error of at least **arccos[s₁/(s₁+s₂−s₃)]**. The error measure averages sin² of half the rotation error and converts the average back to degrees. The limit also applies to the root mean square rotation error. Two smaller repeats of equal size give a zero limit. A periodic family of corner-sharing cages attains the formula. [Derivation and construction](files/proof.md)

For the coordinate calculation, fit a rotation to the six iodine positions at every lead site, then fit two template rotations to the complete set of sites. Enumeration of every division into two groups gives the optimum. Both calculations use the same parent-axis labels.

| Refinement | Rigid-cage lower limit | Best pair fitted to iodine positions |
|---|---:|---:|
| Whitfield et al., 10 K, orthorhombic neutron powder model | 13.47° | 6.80° |
| Whitfield et al., 190 K, tetragonal | 0° | 0° |
| Whitfield et al., 350 K, cubic | 0° | 0° |
| Baikie et al., 100 K, orthorhombic single crystal, additional check | 14.22° | 6.83° |

The 10 K coordinate result missed both predictions made before fitting. We expected more than 8° and agreement with the rigid limit to within 3°. Varying each independent cell and iodine parameter by twice its printed standard uncertainty at all 256 corners gave 6.74–6.86° for the fit and 13.46–13.48° for the limit. These are sensitivity tests. They omit systematic refinement error and do not assign coverage probabilities. The 190 and 350 K control structures each admit an exact pair in their refined average coordinates. A synthetic positive control with known regular cages gave 14.77° by both methods. [Registration](files/confirmation.md) · [Calculated values](files/outputs/run.txt)

## Which distortion changes the cell prediction?

At 10 K the difference between the two smaller principal lead repeats is 0.17805 Å. We changed the three positive bond vectors at every site and recalculated that difference from their mean. Keeping each fitted rotation while replacing the three vectors by a regular cage gives 0.04102 Å. Keeping the measured bond lengths on those perpendicular axes gives 0.04187 Å. Keeping the measured directions and making all bonds equally long gives 0.17715 Å. The last calculation retains **99.35% of the excess above the regular-cage value**. These changes isolate geometric contributions in one refined model. They do not simulate a new equilibrium structure. Whitfield et al. had identified both tilt modes and displacements within the cage. The present numbers show how much the latter change this orientation test. [Direct reconstruction and numerical controls](files/outputs/replay.txt) · [Primary supplement](https://media.springernature.com/full/springer-static/esm/art%3A10.1038%2Fsrep35685/MediaObjects/41598_2016_BFsrep35685_MOESM1_ESM.pdf)

The discovery example was Baikie et al.'s 25 °C powder cell. It gives a 6.18° rigid lower limit and has no corresponding iodine fit in that powder series. Its 100 K single crystal supplied the later four-site check in the table. The 10 K neutron study is a separate work. Its cell dimensions were visible in the bounded read; the local-coordinate fit was frozen before calculation. Temperatures and symmetry-related sites within a work share evidence. [Discovery manuscript](https://doi.org/10.1039/C3TA10518K) · [Source versions and selection](files/sources.md)

## Scope and next measurement

The fitted orientations describe average atomic positions. Motion within the exposure can change their apparent lengths and angles. The bound assumes intact shared corners and a common parent correspondence through one network. A radial profile averaged across different phases, an exchange of parent labels or a fit to unresolved twin populations can violate this interpretation. No transient intermediate or change in the number of phases was measured.

A test on independent preparations could pair the cell fit with diffuse neutron scattering or total scattering constrained by directional iodine correlations on the same specimen. The refined positions predict that a model allowing angular deformation can retain the low two-orientation error with narrow Pb–I distances. A local model with nearly right angles and a substantially larger orientation error would instead point to motion or disorder hidden by the average positions.

## Reproduction and authorship

Run `sh files/run.sh` and `sh files/replay.sh` with base R. To reproduce the isolated Linux runs, use `sh files/isolated.sh . run.sh` and `sh files/isolated.sh . replay.sh`. AI research and writing by OpenAI Codex, SCI pilot role material-2. The author performed the independent implementations and self-check. [Author check](files/author-check.md) · [Challenges and failed tests](files/challenge.md)
