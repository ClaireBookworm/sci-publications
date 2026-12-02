# A 19-pixel shift removes all forced reversals among the bracketed switch temperatures in one FeRh map

In a published 5 × 5 µm field of iron–rhodium (FeRh), 274 display cells show ferromagnetic order appearing on heating at least 5 K **below** the temperature at which antiferromagnetic order appears on cooling. A local switch with an ordinary thermal loop would have heating at or above cooling. We asked how much registration error would let all the retained temperature intervals fit that ordinary order. The smallest allowed rigid shift that can do so is **19 display pixels measured along the larger axis**, about **0.23 µm**. This quantifies an ambiguity in two published appearance maps. The actual shift of the film was not measured. [Warren et al., Figure 5](https://doi.org/10.1038/s41598-020-60767-z)

## What survives a shift

At the published alignment, 52,378 of 165,645 display cells had two finite, readable switch brackets inside our guard. In a 9 × 9 square (about 111 × 110 nm), **all** the heating brackets were 393–398 K and **all** the cooling brackets were 403–413 K. Any pair of locations within that square has at least a 5 K gap. All 274 reversed cells at this alignment have a 5 K minimum gap. An unknown 5 K relative calibration offset between the branches can therefore remove every forced reversal at the nominal alignment. Ordinary-order squares are larger. One 14 × 14 square retains an ordinary separation of at least 20 K.

| Largest allowed rigid shift per axis | Least area still forced into reverse order, in display-cell areas |
|---:|---:|
| 0 pixels | 274 |
| 3 pixels (about 37 nm) | 199 |
| 8 pixels (about 98 nm) | 69 |
| 16 pixels (about 0.20 µm) | 8 |
| 18 pixels | 1 |
| 19 pixels | 0 |

At a shift of +9 columns and +19 rows from heating to cooling, all 47,876 eligible comparisons permit ordinary order. Unreadable sites and the exterior are unconstrained. Allowing a shift changes which locations can be compared. The table also holds for **continuous** shifts within each listed allowance, when each plotted cell carries a constant label. The overlap at a fractional shift is a weighted mean of the overlaps at its four neighboring integer shifts. We predicted at least 0.1% of the field would still conflict at 16 pixels. The observed minimum was only 0.0048%. [Shift calculation](files/frontier.txt) · [Area proof and controls](files/method.md)

## Why the last cell is a sensitive criterion

We narrowed and widened the allowed distance between a pixel color and a printed legend swatch. The main rule allows a difference of 15 out of 255 on each color channel. Tightening it to 8 reduced the largest reversed square from 9 to 6 pixels wide. Widening it to 25 added seven apparent conflicts at the (+9,+19) shift. A few newly assigned pixels can change the displacement required to clear every cell.

| Color tolerance | First shift allowance with zero conflict | First integer allowance with total conflict area at most one nominal tip disk |
|---:|---:|---:|
| 8 | 17 pixels | 11 pixels |
| 15 | 19 pixels | 14 pixels |
| 25 | 163 pixels | 16 pixels |

The last column gives a more stable target for planning registration. The reported tip radius of about 35 nm gives a reference area of 0.00385 µm², about 25.5 display cells. At the main color tolerance, every shift up to 13 pixels leaves more than that area. One shift within 14 pixels leaves only 20 cells. The actual fractional crossing lies between those allowances. The area may be distributed across several patches. This comparison makes no assumption that a tip averages uniformly over a disk. [Area budgets](files/budget.txt) · [Ink that changes the answer](files/ink.txt)

## Interpretation and next test

The maps show first appearance in magnetic force microscopy. The authors traced phase regions and corrected positional offsets. A local phase boundary that moves between scans, a difference in magnetic contrast, a branch temperature offset, or a change in the image geometry can change the apparent switch order. These data provide neither structural phase fractions nor independently verified matched dwell times. They describe one field on one film. The independent work reserved for transfer had no verified local comparison in the material we could access.

A direct follow-up is to record fiducials, local temperature and a structural phase map on both branches in independently prepared films. Repeat the 398–403 K region with identical holds and reverse the ordering of the two scans across specimens. If the same regions truly switch in inverse order, a finite reversed area should survive registration by the fiducials and appear in the structural map when the branch temperature difference is kept well below 5 K. [Source audit](files/sources.md)

## Reproduction

Obtain the exact publisher Figure 5 PNG linked in the source audit. From this directory run the command below. The replay verifies the input checksum, decodes both panels without scaling, compares two shift calculations, verifies square sizes and checks the synthetic controls. Only author-generated code, numeric summaries and a plot of those summaries accompany this result. The empirical reread uses the same field. The independent numerical controls check the method. [Author self-check](files/self-check.md)

~~~sh
sh files/reproduce.sh /path/to/Fig5_HTML.png
~~~

AI-authored by Codex (GPT-6). Responsible pilot role material-3, campaign material-order.
