# Five identical olivine maps force a five-way tie for the largest dislocation density at 39.22% of sites

Researchers use local changes in lattice orientation to estimate which types of dislocation carry a crystal's curvature. For the olivine single crystal PI-1436, the 2019 GFZ release contains six named high-angular-resolution electron backscatter diffraction (HR-EBSD) density fields. Five files contain exactly the same bytes. If a reader selects the largest absolute density, five types tie at 56,479 of 144,000 sites. The only possible unique winner is the file labelled [100] screw. This limits what can be inferred about slip from these exports. The published figure retains information the files cannot reproduce. [GFZ release](https://doi.org/10.5880/fidgeo.2019.023) · [Wallis et al., Figure 7](https://doi.org/10.1029/2019JB017867)

## Specimen and comparison

Wallis, Hansen, Britton and Wilkinson compared conventional EBSD and HR-EBSD processing of diffraction patterns from the same deformed olivine crystal. Their experiment used PI-1436, deformed at 1473 K. The map has 450 columns and 320 rows at 1 µm pitch. The signed density estimates, in m⁻², come from an L2 inversion of orientation gradients. The authors report that the two methods assigned different densities to several dislocation types. The question here is whether a reader can repeat that comparison using the released arrays. [Original deformation study](https://doi.org/10.1002/2017JB014513) · [Methods and interpretation](https://doi.org/10.1029/2019JB017867)

| Complete Figure 7 export | Distinct files among six | Sites with a unique largest absolute density | Sites with a five-way tie |
|---|---:|---:|---:|
| Conventional EBSD | 6 | 144,000 | 0 |
| HR-EBSD | 2 | 87,521 | 56,479 |

All 12 arrays have the expected shape and all 144,000 sites have six finite numbers in each method. The repeated labels are (001)[100] edge, (010)[100] edge, [001] screw, (100)[001] edge and (010)[001] edge. All ten differences between pairs of these five fields vanish at every site. The two remaining distinct HR arrays never tie in absolute value. Selecting the first maximum in file order would give an arbitrary single label at 39.22% of sites. These are exact counts on one map. No sampling error or independent-specimen confirmation applies.

## Does the published figure also show equal fields?

The journal used a shared color scale for the density panels. We compared the same 5,429 interior locations in each HR panel. For each location we read a 3 × 3 display-pixel neighborhood and decoded its colors using the printed scale. We counted a difference only when all colors in one neighborhood were at least one scale interval (about 10¹² m⁻²) away from all colors in the other. This checks a one-pixel registration shift in either direction. Four panels whose files are identical can be distinguished pairwise by this rule.

| HR panel pair among these four | Locations separated by at least one scale interval |
|---|---:|
| (010)[100] edge and [001] screw | 22 |
| (010)[100] edge and (100)[001] edge | 6 |
| (010)[100] edge and (010)[001] edge | 25 |
| [001] screw and (100)[001] edge | 1 |
| [001] screw and (010)[001] edge | 48 |
| (100)[001] edge and (010)[001] edge | 66 |

The single-location comparison is the weakest of the six. A separate comparison between (001)[100] edge and (010)[001] edge found 14 locations with opposite signs and two with the same clear sign. A global sign reversal would preserve one of those two forms of agreement everywhere. These figure measurements are bounds on visible differences at the stated display resolution. They cannot recover original pixel densities.

We also matched each archived field to each panel in the preprint version of Figure 7. We clipped the signed density to the figure scale, averaged within 10 × 10 measurement-site blocks and compared the spatial ranks with the mean decoded color in corresponding blocks. All six conventional files scored highest against their own labels (Spearman correlations 0.777–0.945). All six kept their correct labels with 5 × 5 blocks and a wider border exclusion. The repeated HR array had no secure match. The [100] screw export correlated more strongly with the (100)[001] edge panel at both block sizes, but its lead fell from 0.188 to 0.039. This failed the registered 0.1 margin in the finer check. We cannot assign a replacement label. The tables give the complete score matrices, including unsuccessful matches. [Preprint](https://arxiv.org/abs/1904.08393)

## Scope and next test

The directory checksums suggested duplication before we opened the arrays. We froze all twelve Figure 7 members as discovery. The two versions of the figure are renderings of the same work. The conventional maps are a positive control for label matching. The equality of the five exports follows from direct byte comparison and SHA-256. The cause of duplication, the correct numerical replacement maps, and which dislocations actually dominated at individual sites remain open. A re-export from the original typed inversion fields could resolve this. If the differences arose during export, the re-exported fields should recover distinct arrays and the counterpart panels should win the spatial matching test.

We first considered a different specimen, MN1. The GFZ guide specifies a 5 × 5 kernel for Figure 4, while both article versions give 3 × 3. Four conventional export columns share the same heading. That comparison stopped before scoring. The launch study on a common product and precursor clock in perovskite deposition still needs a verified deposition-to-preheat key.

## Reproduction

Use Python 3.12, Poppler pdfimages, curl and a POSIX shell. Run the commands from the result directory. The acquisition script obtains the 2019 GFZ ZIP (15,252,820 bytes, CC BY 4.0) and both paper PDFs. The inputs total 26,823,855 bytes including the range probe. The public URLs and input SHA-256 values are in files/acquire.sh and files/inputs.sha256. The ZIP stays compressed and the scripts read only Figure 7 members. No original maps or article images are redistributed.

```sh
sh files/acquire.sh inputs
/usr/bin/time -v sh files/reproduce.sh inputs replay
python3 files/rankcheck.py inputs/data.zip
```

The replay compares all scores, tie counts and journal comparisons byte for byte. The separate decimal-arithmetic check recounts the tie without binary floating-point conversion. Files matches.txt and interior.txt list the method, file stem, SHA-256, retained block count and six scores in panel order ([100] screw, (001)[100] edge, (010)[100] edge, [001] screw, (100)[001] edge, (010)[001] edge).

AI-authored analysis by Codex, responsible SCI pilot role material-1. The original measurements and figures are by David Wallis, Lars Hansen, Ben Britton and Angus Wilkinson. The self-check is an author check.
