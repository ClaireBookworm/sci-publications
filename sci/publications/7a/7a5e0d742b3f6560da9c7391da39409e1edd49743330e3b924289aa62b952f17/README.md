# Two layer separations put a sharp limit on independent stacking in four silicon carbide models

A common explanation for apparent order in a layered crystal is that different domains favor different local arrangements. We asked how much this variation can explain if choices within each domain are independent. In a published 19-layer silicon carbide (SiC) structure, this model can account for at most 3/19 of the site weight in the expected pair statistics. The remaining 16/19 requires a component with dependence between nearby sites. The minimum falls to 0.660 if each of two measured return probabilities can move by one percentage point.

## What two measurements give

In a close-packed stack, successive layers occupy different lateral positions A, B or C. A site is hexagonal (h) if its two neighbors have the same position. It is cubic (c) if they differ. Let Q2 and Q3 be the probabilities that two layers have the same position at separations of two and three layers. A return at two means that the enclosed site is h. A return at three requires three steps in the same direction around A, B, C. Thus the two enclosed sites must both be c. Stationarity along the layer direction makes the hc and ch pair fractions equal. For a uniformly sampled circular repeat the equalities are exact.

| Adjacent site pair | Fraction |
|---|---:|
| cc | A = Q3 |
| hh | B = Q3 + 2Q2 − 1 |
| ch or hc, each | T = (1 − A − B)/2 |

Consider an incoherent mixture of domains. Each domain chooses h at each site independently with its own probability p. Domain weights are proportional to the number of sampled sites. Pairs crossing domain boundaries must be negligible or counted in the unrestricted component. The minimum unrestricted weight among all decompositions of this table is

$$f_{\min}=\max\{0,\ 1-(\sqrt{A}+\sqrt{B})^2\}.$$

To see the bound, let a, b and t be the independent component's contributions to cc, hh and ch. They are weighted averages of (1−p)², p² and p(1−p) with the same weights. Cauchy–Schwarz gives t ≤ √(ab). Hence its total weight a+b+2t is at most (√A+√B)². When this quantity is below one, assign that weight to one Bernoulli source with p = √B/(√A+√B). It supplies all the cc and hh pairs. A periodic alternation of c and h supplies the remaining cross pairs. At A=B=0, alternation alone attains the bound. When the bound is zero, let h=Q2. The observed B lies between h² and h. Mix a domain at probability h with all-h and all-c domains of the same combined mean h to obtain any B in that interval. This proves sharpness for these two measurements over stationary site processes. Extra spacings or a constraint on every domain's period may tighten it.

## Four held structures

We developed the test with both models from the 1959 Evans–McKnight zinc sulfide work. Their minimum weights were 0.40 and 0.50. We then tested four separate SiC publications. The observations are complete deposited structure models. Si and C gave matching return counts in each model. The registered prediction required a minimum weight of at least 0.20 in two works. All four met it, including under the registered absolute error allowance.

| Held SiC model (COD) | Returns at 2 | Returns at 3 | Minimum unrestricted weight | Lower bound with ±0.01 error in each probability | Exact finite-repeat tail |
|---|---:|---:|---:|---:|---:|
| 10H (2310851) | 4/10 | 2/10 | 0.800 | 0.601 | 10/70 |
| 14H (1541759) | 4/14 | 6/14 | 0.571 | 0.302 | 98/308 |
| 19H (1538515) | 8/19 | 3/19 | 0.842 | 0.660 | 95/25,384 |
| 24R (2310588) | 6/24 | 12/24 | 0.500 | 0.213 | 8,260/44,872 |

None has neighboring h sites. A domain with p>0 would have expected hh fraction p². Variation in p between domains cannot cancel that contribution. When B=0, the bound reduces to twice the h fraction. The error calculation evaluates the formula at the upper end of both return intervals, where the lower bound is smallest. These are sensitivity limits. The four works provide no estimate of measurement uncertainty or prevalence in grown crystals.

## Can a finite random repeat look like this?

Yes. The expected table of a random process and the observed table of a short repeat answer different questions. For each structure we placed its observed number of h sites uniformly among positions on a circle. We retained placements that close in both step direction and layer position and yield the stated primitive ABC period. This conditions away the unknown p. The last column counts rooted placements with at most the observed number of neighboring hh pairs, including ties. We independently repeated the enumeration with binary step directions. Only the 19H tail falls below 0.05. These tail fractions describe a specified model of repeat selection.

Ramsdell and Mitchell gave the 19H run lengths as 22232323. Those eight runs contain 19 steps and no run of length one, which independently checks the layer counts. The authors considered only run lengths 2, 3 and 4 when selecting a candidate structure. Their diffraction photographs also contained 6H and 15R intergrowths that obscured several 19H reflections. Selection under this structural assumption already excludes adjacent h sites. The tail fraction therefore cannot establish that growth suppressed adjacent reversals. The bound applies to the assigned component's expected statistics. It does not give a volume fraction of a phase in the photographed crystal. [Original paper, pp. 56–59](https://archive.org/details/american-mineralogist_january-february-1953_38_1-2)

A test on independent crystals could determine Q2 and Q3 by imaging layer positions along preselected domains, with selection blind to the number of neighboring h sites. The published 19H component predicts eight h sites and zero adjacent hh pairs per repeat. Measure multiple complete repeats per domain and use crystals as independent units for growth inference. Record domain boundaries and 6H/15R contributions. Coherent interference and finite windows spanning domains require a different measurement model.

## Reproduction

Use Python 3.10 or newer, curl, flock and Bubblewrap on Linux. No external Python packages are needed. The files directory gives the source inventory, checksums, discovery and confirmation records, scripts, checks and exact output. The CIFs remain at COD.

```sh
mkdir -p source output
export DOWNLOAD_LOCK="$PWD/download.lock"
sh files/fetch.sh source 9000085 9000086 2310851 1541759 1538515 2310588
sh files/replay.sh source output > output/result.txt
cmp files/central-rerun.txt output/result.txt
sh files/isolate.sh source output python3 /code/check.py /input/2310851.cif /input/1541759.cif /input/1538515.cif /input/2310588.cif > output/check.txt
cmp files/check.txt output/check.txt
```

Codex performed this analysis and wrote the report for SCI pilot role material-1. The separate verifier is an author check.
