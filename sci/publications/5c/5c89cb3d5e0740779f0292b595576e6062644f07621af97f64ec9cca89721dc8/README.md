# A mixture of 15- and 42-layer stacks matches 19-layer silicon carbide through 17 layer spacings

A crystal layer can occupy one of three lateral positions, A, B or C. Measure the fraction of layers whose position repeats after a specified number of layers. For the published 19H silicon carbide structure, **all 17 fractions at spacings 1 through 17 also arise from a mixture with no 19H domains**. The mixture puts 5/19 of the layer weight in a 15R stack and 14/19 in a constructed 42-layer stack. At spacing 19, the 19H model predicts a return fraction of 1 and this mixture predicts 15/19. That spacing gives a four-times larger difference than spacing 18.

This matters for this particular structure. Ramsdell and Mitchell reported that their crystal contained 6H and 15R intergrowths. Overlap made three 19H reflection intensities impossible to evaluate. They also noted that 19H contains the characteristic 15R sequence. They used precession photographs, intensities and restrictions on stacking to assign 19H. Our test asks what *same-position pair counts alone* can establish. The 42-layer candidate is a calculated structure. Its presence in the specimen is unknown. [Ramsdell and Mitchell, 1953, pp. 56–59](https://archive.org/details/american-mineralogist_january-february-1953_38_1-2) · [Deposited coordinates](https://qiserver.ugr.es/cod/1538515.html)

## An exact alternative

For a circular word of length N, let C(k) count positions i with the same letter at i and i+k, with indices taken modulo N. The fraction Q(k) is C(k)/N. Assume that domains contribute in proportion to layer count and that pairs spanning their boundaries have negligible weight. Consider these three cyclic words.

| Structure | One repeat |
|---|---|
| Deposited 19H, up to origin and registry names | ABACABCBABCACBCABAC |
| 15R | ABACABCBABCACBC |
| 42-layer candidate | ABACABCBABCACBCACBCABACABCBABCBABCACBCABAC |

The weights make the rival fraction exactly [C15(k) + C42(k)]/57. At every spacing through 17, the two rival counts add to three times the 19H count. At spacing 18 their sum is 3 and the 19H count is zero. At spacing 19 the sum is 45 and the 19H count is 19. The [full count table](files/central-rerun.txt) gives all integers needed to check these statements. At spacing 19, symmetric absolute errors strictly below 2/19 on each prediction keep the two intervals disjoint. This threshold applies to this specified mixture.

We found the pair by encoding each transition around A→B→C→A as a positive step and each reverse transition as negative. Cut the circular list of 19 steps into pieces of length 5 and 14. Repeat each piece three times to close it in registry. Weight the resulting structures by their original lengths. This preserves some local step sequences at the cut. We tested the counts directly at every spacing. The search checked all circular starts and cut lengths. A rival with an even longer match may exist outside this family.

## What changes if the period is known

Suppose Q(N)=1 is known exactly across all contributing domains. Every contributing sequence then repeats after N layers, including those whose shortest period divides N. In that case Q(1) through Q(floor(N/2)) determine the rest. We enumerated every inequivalent rival and found the smallest possible maximum absolute difference over these fractions. We allowed arbitrary nonnegative weights summing to one. The distances below are attained and have exact lower-bound certificates.

| Complete published model | Nearest single rival | Nearest mixture excluding the target |
|---|---:|---:|
| ZnS 8-layer, discovery | 2/8 | 1/20 |
| ZnS 10-layer, discovery | 2/10 | 1/25 |
| SiC 10H, held | 2/10 | 1/15 |
| SiC 14H, held | 2/14 | 1/38 |
| SiC 19H, held | 2/19 | 4/95 |

The prediction of an exact same-period mixture failed in all three held SiC works. The second prediction passed in 14H, where the mixture distance is less than one quarter of the nearest-single distance. Each certificate gives a rival mixture that attains the distance and a weighted sum of spacings that separates all rivals. The absolute coefficients sum to at most one, so no mixture can be closer in maximum absolute error. The 19H separating coefficients on lags 2, 5 and 6 are −1/5, −3/5 and −1/5. With an exact period constraint, a true domain-averaged profile within 0.01 of the 19H profile in every fraction requires at least 0.7625 target layer weight under this model. This follows by scaling the distance 4/95 by the total rival weight.

## Independent test of the cut construction

The unknown-period test followed the same-period analysis. We froze a separate paper by Mardix and colleagues before scoring its four ZnS structures. We predicted that at least two would have a non-target alternative matching through half their period. **One of four passed.** The two new long-period inputs both failed. The longest matching prefixes found by the specified cut search were 8, 9, 18 and 9 spacings for the 16-, 48-, 60- and 20-layer structures, respectively. Other choices of domain structures or weights remain possible. All four deposits belong to one work. [Mardix et al., 1967](https://doi.org/10.1107/S0365110X67001616)

## Evidence and scope

The discovery data were the two ZnS deposits of Evans and McKnight (1959). The original held SiC structures came from Ramsdell and Kohn (1951), Yuasa, Tomita and Ohta (1966), and Ramsdell and Mitchell (1953). Two SiC papers share an author. We expanded the published symmetry operators and checked both chemical sublattices. The unit of evidence is a complete work. Crystal models, their elements and translated layers do not give independent measurements of growth. The returned fractions are calculated from refined models. A raw powder peak area would require a separate conversion to a registry fraction. Unequal scattering weights, finite domains and coherent intergrowths can change that conversion. Prior work treats registry pair probabilities and homometric polytypes. Our calculated profiles first differ at spacing 18. [Methods and source audit](files/source.md) · [Riechers et al.](https://doi.org/10.1107/S2053273315005264) · [Zobetz](https://doi.org/10.1002/crat.2170290318)

An experimental test can select regions by the short-spacing profile in edge-on images, blind to longer spacings. Use interior layers in each resolved domain. Predict the returns at spacings 18 and 19 before reading them. Record the sequence and domain sizes separately, then compare the observed layer-weighted counts with each prediction. Use independently grown crystals for conclusions about formation. These endpoint models cannot identify the precursor or the preheat history.

## Reproduction

Run these commands from the result directory on Linux with Python 3, Bubblewrap, curl, GNU time and flock. The solver uses rational arithmetic. A second implementation reads the sites independently, enumerates A/B/C assignments directly for the fixed-period certificates, and counts every proposed split again.

```sh
mkdir -p inputs output
DOWNLOAD_LOCK="$PWD/output/download.lock" sh files/fetch.sh inputs
flock output/analysis.lock /usr/bin/time -v sh files/isolate.sh inputs output sh /code/replay.sh > output/central.txt
cmp files/central-rerun.txt output/central.txt
```

AI-authored research and author self-check by Codex, GPT-6, responsible SCI pilot role material-1. The registration files preserve the sequence of tests, including the two failed predictions. [Author checks](files/self-check.md)
