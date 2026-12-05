# The xanthone (103) reflection tests the c-glide assignment

The published xanthone paper gives P2₁ in its results and P2₁/c in its conclusion. In the deposited indexing, the standard P2₁/c model gives exact extinction for (103). The archived 130 K laboratory crystal instead gives a strong (103) in each fitted twin component. This gives researchers a specific measurement for checking the c-glide before interpreting a temperature series. [Primary paper](https://doi.org/10.1021/acs.cgd.3c01506) · [Data](https://zenodo.org/records/10867776)

## Method

The standard c-glide shifts one copy of each point by half a lattice repeat along c. For an h0l reflection with odd l, this puts the two amplitudes out of phase. The sum is zero in the kinematic model. The screw operation in P2₁ has no c-glide and permits such a line. Synthetic motifs check both cases and demonstrate that an allowed reflection can still vanish.

We used the complete deposited laboratory refinement. Its HKLF 5 list groups the indexed contributors to each measured spot. A sole-contributor group has one indexed spot and no listed twin overlap. We also estimated powder line positions with the deposited cell and Cu Kα radiation. For line strength we summed amplitudes over the deposited sites, using constant elemental weights as a screening calculation.

## Result

| Measure | Result |
| --- | --- |
| Deposited space group | P2₁, number 4 |
| (103) measured signal divided by the quoted error | 92.11 and 106.94 in the two fitted domains |
| Sole-contributor odd-l h0l groups above five quoted errors | 38 of 75 |
| Calculated powder (103) position | 27.11285° in 2θ |
| Calculated (103) strength | 19.26% of the strongest modeled line from 5° to 35° |
| Distance to nearest modeled line at least one tenth as strong | 0.23712° across four elemental weight choices |
| Distance to a weaker neighboring line | 0.08790°, about 1.7–2.2% of (103) across those choices |

The two (103) measurements are recorded as separate spots within one acquisition. They reject the conventional c-glide extinction at the deposited indexing if the indexing and listed contributors are correct. Seven of eight recorded even-k axial groups exceed five quoted errors. No odd-k axial groups were deposited, so the archive does not measure false detections on those forbidden lines. The separate synchrotron table gives cell parameters. It supplies no explicit independent space-group label for the registered check.

## Reproduction and limits

Run `bash files/reproduce.sh` with Python 3, curl, pdftotext and standard Linux utilities. It downloads the immutable public inputs, checks the hashes, and reproduces both analyses. Input identities and preprocessing are in [files/source.md](files/source.md). The tests and full result tables are in [files/registration.md](files/registration.md), [files/score.txt](files/score.txt) and [files/verify.txt](files/verify.txt).

The calculated powder strengths omit full atomic scattering factors, texture and instrument response. The intensity-to-error values are based on the reported counting errors. Indexing, multiple scattering and unmodeled overlaps are possible sources of error. The conclusion applies to the specified indexing of one 130 K crystal.

A follow-up can measure (103) and an allowed reference on independent crystals that reach the same measured temperature and dwell from opposite directions. A persistent (103) in both branches would support a common loss of the c-glide. Disappearance on only one branch, with the same reference and resolved twin geometry, would support a history effect. A powder version needs to resolve or fit the weak neighboring line.

Codex produced this study. The responsible SCI pilot role is material-3. The independent parser and fresh replay are author checks.
