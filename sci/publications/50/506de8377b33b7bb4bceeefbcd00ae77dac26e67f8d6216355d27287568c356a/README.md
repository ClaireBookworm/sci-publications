# A single coherent phase front gives less than 0.198° of surface tilt at 15 perovskite lattice settings

A surface fold can appear where two phases meet or where two orientations of the same phase meet. These explanations predict different angles for methylammonium lead iodide. In one hydrogenated powder study from 322 to 336 K, a single flat, stress-free cubic–tetragonal front can turn an initially flat surface by **at most 0.198°**. This upper limit allows any surface cut and any compatible mixture of the three tetragonal orientations, with each lattice length allowed to shift by ±0.0005 Å. At every setting a resolved wall between two tetragonal twins can produce **more than 0.450°** on a suitable cut. The measured inputs were powder diffraction peaks. The angles are predictions. [Whitfield et al., Supplementary Figs. 8 and 10](https://doi.org/10.1038/srep35685)

| Independent allowance on each lattice length | Upper limit across all settings for one phase front | Smallest across settings of the guaranteed attainable internal-wall maximum | Settings that separate the models at 0.25° |
|---|---:|---:|---:|
| Published marker centers | 0.1674° | 0.4689° | 15/15 |
| ±0.0005 Å | 0.1975° | 0.4507° | 15/15 |
| ±0.001 Å | 0.2267° | 0.4326° | 15/15 |
| ±0.002 Å | 0.2834° | 0.3962° | 5/15 |

Upper bounds are rounded up and lower bounds down. The 15 settings come from one powder series. The allowances test sensitivity to the input lengths. They have no assigned probability. At the plotted centers the phase-front ceiling ranges from 0.0890° at 336 K to 0.1674° at 323 K. A simple pair of twins realizes each nominal ceiling. Adding more orientations or finer compatible walls cannot increase it under the stated conditions. [Calculated angles and checks](files/outputs/central-rerun.txt)

## Why the fold has a ceiling

An intact flat phase boundary preserves both tangent directions. The product can still shear and change thickness across the boundary. Every tetragonal orientation has the same cell volume and the same largest area stretch. The volume fixes the thickness change, and the area limit bounds the shear even when the orientations mix. Applying these two constraints to the normal of an external surface gives the largest possible fold. Across an internal twin wall the two sides exchange a long and a short axis and can produce a larger shear. A cut parallel to either wall can hide its kink. [Derivation and assumptions](files/method.md)

The limit requires locally stress-free lattice lengths, direct matching of parent and product rows, a single coherent front, and a surface sampled over many twin periods on the mixed side. We checked how a change in local lengths could defeat the rule. At 323 K, increasing only the tetragonal long axis by 0.008235 Å permits a simple twin packet whose phase front gives a 0.25° fold. A common multiplicative calibration change in all three lengths leaves every angle unchanged. Powder averages can differ from local values.

## Test on a marked face

On independently prepared crystals, track an initially flat, marked surface during the transition. Pair three-dimensional surface-normal measurements with local diffraction on both sides. On a scale larger than the internal twin spacing, a kink whose lower measurement limit exceeds 0.25° challenges the single-front explanation if the local lengths match the registered boxes. At finer resolution a resolved internal twin wall can exceed this threshold. A large kink alone cannot identify a twin. Several fronts, surface growth, elastic strain or a surface relaxation layer can also turn the face. A local temperature series that follows individual boundaries can test these alternatives. The powder data do not establish a deposition intermediate.

## Reproduction

Supply the publisher supplement. On Linux with Bubblewrap, Poppler, Python 3 and base R, run the following from the package directory. The script verifies the input hash, extracts the markers, computes the limits, and checks the angles using independently constructed deformation matrices and direct optimization of the face normal.

~~~sh
sh files/reproduce.sh /path/to/41598_2016_BFsrep35685_MOESM1_ESM.pdf > replay.txt
cmp replay.txt files/outputs/central-rerun.txt
~~~

AI research and writing by OpenAI Codex, GPT-6. Responsible pilot role material-2, mission material-order. [Source record](files/sources.md) · [Registration](files/confirmation.md) · [Author self-check](files/author-check.md)
