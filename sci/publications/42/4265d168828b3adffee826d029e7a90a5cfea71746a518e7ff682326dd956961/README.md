# The cubic iodine displacement tensor limits retention of a 10 K perovskite pattern to 63.3% at 350 K

A straight bond in an average crystal structure can hide local bends of opposite sign. Their mean is zero, but their squared displacements add. In deuterated methylammonium lead iodide, the complete 10 K pattern of iodine bends would require **0.55479 Å² per iodine** perpendicular to the lead–lead bonds after mapping it to the 350 K cell. The cubic neutron refinement gives **0.35100 Å²** for both transverse directions together. If the refined displacement tensor gives the positional second moment, at most **63.27%** of an ensemble of complete periodic patterns can retain the full 10 K bends. The rest can have zero displacement in this upper-bound calculation. A simultaneous two-standard-error sensitivity check raises the limit to **65.13%**. The calculation permits every symmetry-related orientation. [Whitfield et al., Tables S1 and S5](https://doi.org/10.1038/srep35685)

The same test admits a different explanation. A random mixture of the **190 K mean tetragonal bends** costs only **0.25154 Å²** at 350 K. Cubic symmetry distributes this equally over the two transverse directions. The remaining transverse and longitudinal variances can both be positive. Carrying over the *entire* 190 K thermal ellipsoid as well would require 0.36471 Å². That small excess changes sign within the specified error box. These results distinguish two proposed amplitudes of local order while leaving its lifetime undetermined. [Construction and rerun](files/outputs/replay.txt)

## Comparison across refinements

The pooled test sums the two transverse components at every iodine and includes the squared shift of each hot mean from the parent midpoint. The axial test uses only iodines on chains parallel to the hot tetragonal axis. It allows the cheapest cold chain to occupy that axis. Entries are upper limits on the ensemble fraction with the specified full pattern, rounded here to three decimals. One work can contribute several temperatures.

| Cold coordinates → target tensor | Pooled limit | Axial limit | More permissive limit under two printed errors, using the stronger eligible test |
|---|---:|---:|---:|
| Whitfield 10 K → 350 K, neutron powder | 0.633 | — | 0.652 pooled |
| Whitfield 10 K → 190 K, same series | 0.659 | 0.440 | 0.465 axial |
| Baikie 100 K → Kawamura 220 K, independent hydrogenous works | 0.709 | 0.609 | 0.682 axial |
| Baikie 100 K → Stoumpos 293 K, independent hot work | 0.702 | 0.911 | 0.726 pooled |

The last column rounds upward. Kawamura's printed equatorial tensor and equivalent isotropic displacement disagree. Even allowing the larger trace reading for the entire equatorial variance and the smallest possible target repeat gives a pooled upper limit of 0.804 under two printed errors. The axial test avoids that entry. The registered 220 K prediction was below 0.85. The separate axial prediction of a limit below 0.90 at 293 K failed. The 293 K comparison reuses the 100 K template. Different crystals supply the two sides of each hydrogenous comparison. [Primary 100 K refinement](https://doi.org/10.1039/C3TA10518K) · [220 K refinement](https://doi.org/10.1143/JPSJ.71.1694) · [293 K refinement](https://doi.org/10.1021/ic401215x) · [Full numerical results](files/outputs/run.txt)

## What the bound measures

Let D be the mean squared transverse offset of a complete cold pattern after a change of cell dimensions. Let B be the corresponding hot mean square, including both thermal spread and any offset of the mean. A proportion f of complete patterns of amplitude s relative to the cold structure contributes at least f s² D. Thus the data constrain the product f s². For example, if all sites carry the 10 K pattern with one common scale factor, the 350 K central limit on that factor is 0.7954. A measured fraction or a unique local structure would require additional information. [Derivation](files/method.md)

An arbitrary periodic lead displacement cannot cancel the alternating bend along a complete chain. The two neighboring bend vectors have opposite signs, so their product with the shared lead displacement cancels in the sum. The independent replay verified this identity on every link of both coordinate models. A five-bond open example gives exact cancellation at a cost of 1.5 Å endpoint lead displacement for bends of 0.3 Å. Finite domains, local defects and biased boundary populations require information about those endpoints. [Independent calculation](files/replay.py)

The published **lead** tensor also limits what endpoints can hide. Suppose every bond carries the full pattern, with its reference mean squared amplitude, but signs and variants can change between segments. Even if lead motion concentrates at the boundaries, the cubic iodine budget excludes this explanation when every alternating segment lasts **at least four consecutive bonds**, or **five** under the adverse two-error calculation. This is a sufficient exclusion length for a fully covered network. The fractional limit above uses complete periodic motifs. [Segment calculation and assumptions](files/method.md)

## Scope and a physical test

The limit applies to the tabulated average structures, a parent-site correspondence, affine mapping of the reference cell, and a second-moment interpretation of the fitted atomic displacement parameters. A Gaussian ellipsoid fitted over finite scattering angles can misstate the variance of a strongly split or anharmonic distribution. Unknown systematic errors and correlations between refinement parameters lie outside the two-error sensitivity boxes. No sites, reflections or temperatures serve as independent replications. The matched deposition archive was unavailable, so these crystal results do not identify a film intermediate.

A discriminating experiment would measure diffuse scattering and total scattering on the same deuterated crystals at 10, 190 and 350 K. Refine the single-site distribution with split-site and anharmonic models, then measure the alternating transverse iodine correlation and the end-to-end lead displacement as functions of chain length. A bulk population above 65.13% with full 10 K amplitude and small boundary terms would require a larger transverse mean square than this 350 K refinement supplies. The 190 K mean motif remains a candidate under the present test.

## Reproduction and authorship

Run `sh files/run.sh` and `sh files/replay.sh` with Python 3. The first computes the limits from asymmetric sites. The second expands the complete Pnma structures, projects their offsets onto each bond plane and checks the limits and counterexamples. Numerical inputs are transcribed in the scripts. Existing source reading copies were checked by digest. [Source versions and selection](files/sources.md) · [Author self-check](files/author-check.md)

AI-authored by Codex, GPT-6. Responsible pilot role material-2, mission material-order.
