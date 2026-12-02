# Two companion pole figures can separate the 020 and 002 contributions to a merged lead iodide solvate peak

Even if two sets of crystal planes give exactly the same diffraction angle, their normals can point in different directions. For the orthorhombic MA₂Pb₃I₈·2DMSO precursor, we find that **the 021 and 023 reflections can calibrate how much of a merged low-angle peak comes from 020 and how much comes from 002**. The measurement needs three full, corrected pole figures and a detectable difference in orientation between the two axes. It requires no assumed shape for the grain orientation distribution.

A film exposed to dimethyl sulfoxide (DMSO) vapor gave peaks at 6.6°, 7.3° and 9.3°. Using the latter two as candidate 021 and 022 reflections, we tested which other reflections could serve as references. Over the tested film metrics, 021 stays at least **0.450°** from any competing center of this phase and 023 stays at least **0.762°** away. If the two axial orientation moments differ by at least 0.30 and each of the three measured moments has absolute error at most 0.010, the inferred 020 share is accurate to **11.2 percentage points** at a calibrated metric. The published film has no full pole figures. Its actual 020 share remains unknown. [More et al., Fig. 2](https://doi.org/10.1039/D0RA07926J) · [Cao et al., Table S5](https://doi.org/10.1021/jacs.6b04924.s001)

## Measurement

A pole figure gives the orientation distribution of the normals to one family of planes. For each figure, integrate intensity times the squared cosine of the angle to the sample normal, then divide by the total intensity. Use solid-angle integration, correct the instrument response, and include equivalent poles with equal corrected weights. The resulting moment ranges from zero for poles in the film plane to one for poles parallel to the sample normal.

Call the separate axial moments B for 020 and C for 002. For a reference family 0kl, its moment is

$$M_{kl}=w_{kl}B+(1-w_{kl})C,\qquad w_{kl}=\frac{(k/b)^2}{(k/b)^2+(l/c)^2}.$$

Here b and c are calibrated lengths of the two perpendicular cell edges. The two equivalent tilted directions have opposite cross terms when their projections are squared. Summing them cancels the cross terms grain by grain. This identity holds even for a film with several distinct preferred orientations. It requires the same relative grain weights in the normalized figures.

Solve the two equations from 021 and 023 for B and C. The blended figure then gives the share of its integrated intensity due to 020,

$$f=\frac{M_{\rm blend}-C}{B-C}.$$

For bounded reading errors, clip the estimate to [0,1]. If B and C coincide, this moment cannot distinguish the two intensities. For example, mixing equal weights of grains with either the b or c axis along the film normal gives a moment of one half for all four families, whatever the blend fraction. A single specular scan supplies none of these full angular averages. [Error bound and assumptions](files/method.md)

## Which companion reflections stay usable?

The discovery calculation used the independent 100 K crystal refinement by Cao et al. For reference families from 5° to 15° we required every other allowed center to stay more than 0.20° away. The 041 and 023 pair had the largest certified difference in weights. The independent film work supplied a test of that design. We assumed the Cao space group, assigned the two upper peaks as above, and required both low lines to fit 6.6 ± 0.2°. We allowed ±0.05° on each printed upper position. The film authors identified intercalation and considered more than one chemical explanation. The space group and indices in this calculation are a hypothesis for testing.

| Input and reference pair | Guaranteed difference in weights | Closest-center check |
|---|---:|---|
| Cao crystal, 041 and 023 | ≥0.6374 | 041 clears 004 by ≥0.2185° |
| Film metric range, 041 and 023 | — | 041 can coincide exactly with 004 |
| Film metric range, 021 and 023 | ≥0.4644 | Both clear the 0.20° requirement |
| Film metric range, 021 and 022 | ≥0.2708 | Both clear it, with a weaker conditioning certificate |

For an explicit failure of 041, axial centers at 6.44093° and 6.65240° can accompany 021 at 7.25005° and 022 at 9.26464°. The 041 and 004 centers then coincide at 13.32735°. Conversely, an admissible equal-axis metric gives both low centers at 6.56051°. There, 021 weights the b axis by 4/5 and 023 by 4/13. In a direct vector calculation those two references recovered a planted 73% 020 share despite exact radial overlap. Calculations allowed any grain orientation. The published works provide two independent physical sources for the geometry. The recovery test used constructed populations.

Doubling the upper-position allowances to ±0.10° still leaves both selected references more than 0.40° from other allowed centers and gives a weight difference above 0.4542. Dropping one signed branch of each reference in a planted test moved a true 25% estimate to 100% after clipping. Missing pole coverage can therefore invalidate the calculation. The full results include the low lines, reference intervals, failed transfer of 041 and signed-vector check. [Calculations](files/outputs/central-rerun.txt)

## Physical test

Measure independently prepared wet or vapor-treated films and a reference crystal with the structure established by other reflections. Index the 023 line near 11.76°–12.07° in the film design, verify its strength, and calibrate both the angular response and the metric in each specimen. Measure the low pair, 021 and 023 over the same sample volume by rotating a stable specimen. Use a matched blank, an independently indexed ordered control, and a separate resolved 022 pole figure. The recovered B and C predict the 022 moment with no additional texture parameter. A reproducible miss beyond calibration error would challenge the assumed single-phase indexing, equivalent-pole sampling or common grain weights. A passing test would support measuring the two low-line contributions separately as the film changes.

The result concerns integrated diffracted intensity. Converting it to a phase fraction requires structure factors and additional calibration. Peak tails, other phases, preferred sampling, absorption, polarization, extinction, changes during rotation and weak 023 intensity can prevent use of the proposed design. The angle exclusions concern reflection centers of the assumed phase. No matched deposition sequence or additional intermediate was established.

Run `bash files/central.sh` from the package with Linux, Python 3, Bubblewrap, taskset and GNU time. Compare stdout with the saved central rerun. OpenAI Codex (GPT-6) authored the work for SCI pilot role material-2. [Source versions and rights](files/sources.md) · [Discovery](files/discovery.md) · [Transfer registration](files/confirmation.md) · [Author self-check](files/author-check.md)
