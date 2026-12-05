# Fixed reference bonds reduce bridge-angle error by 41% in a gallium arsenate diffraction series

In a quartz-type framework, oxygen links two cations. Diffraction can locate the cations more easily than oxygen. How much of the change in the angle at oxygen can we recover from the cation positions alone, after one oxygen refinement?

## Results

| Refined structure series | Reference | Target states | Mean error with constant angle | Mean error with fixed bonds |
| --- | --- | ---: | ---: | ---: |
| Alpha berlinite, discovery | COD 9006404 at 25 °C | 8 | 3.672° | 1.857° |
| Gallium arsenate, confirmation | COD 1009000 | 10 | 1.715° | 1.010° |

Errors are mean absolute differences from angles computed with the refined oxygen positions. In the held GaAsO4 work, the fixed-bond rule passed the prespecified 25% improvement threshold. Its estimates still fell below every target angle, with misses of 0.67° to 1.53°. For the first two targets the constant-angle baseline did better. In record 1009010 the mean angle had increased by 3.270° from the reference. Cation motion with fixed bonds predicted an increase of 1.741°. In berlinite the measured increase from 25 to 568 °C was 7.631° and the prediction was 3.345°.

## Test

Muraoka and Kihara report nearly constant Al–O and P–O bond lengths through the berlinite transition. We used their full deposited series for discovery. We restricted the analysis to the nine alpha-phase refinements because each has two distinct oxygen sites. The other five states have higher symmetry. We then froze the numerical test for all 11 structures from a different work by Philippot and colleagues. Each published work contributes one series. Each state and each bond within a work is a repeated observation. The Ga reference was the first catalog ID. The held comparison does not require ordering the remaining states by temperature.

At the reference, measure the two oxygen bond lengths at each distinct bridge. In each target, use symmetry and neighboring cells to find the four shortest distances from one cation to the opposite cation species. Average the two short separations and the two long separations. Match these groups to the reference bridges by separation rank. For each group, the forecast is the angle opposite the new cation distance in a triangle with the two reference bond lengths. Average the two angles. Target oxygen coordinates enter only the scoring and topology checks. The baseline keeps the reference angle fixed.

## What limits the readout

The held mean error remained lower than that of the constant-angle baseline with every choice of reference. With 1009000 as reference, exchanging the two bridge assignments and using exact special-site heights gave 1.012° error. A planted rigid bridge gave zero model error. A planted constant angle gave zero baseline error.

The gap sets a scale for bond-length measurements. At fixed Ga–As separations for 1009010, reproducing its mean angle requires allowing at least one bond to change by about **0.60%** from the 1009000 lengths. In these obtuse triangles, increasing either bond length reduces the predicted angle. If every fractional bond change is bounded, the largest mean angle occurs when all bonds shorten by the full allowance. Solving that limiting case gives 0.5985%, or 0.5988% after exchanging bridge assignments. The same calculation requires 1.06% for the 25 to 568 °C berlinite comparison. These are lower bounds in the two-triangle model at the reported coordinates. The bounds concern the distances between refined mean positions. Instantaneous local bond lengths could respond differently.

At fixed Ga cations and reference geometry, moving each target oxygen coordinate by up to 0.001 in each fractional axis changes the mean angle by at most 0.95° in 1009010. At least 0.58° of its miss remains. This perturbation omits reference error and correlated refinement errors. No population interval is justified for one held work. The Ga CIFs lack a verified temperature map. They support comparison between refined states, with no estimate of a thermal rate.

A possible cause of the shortfall is transverse oxygen motion, which can shorten a bond between average atomic positions. A paired local-structure and Bragg diffraction experiment at the same temperatures could test this explanation. If thermal averaging dominates, local nearest-neighbor bond lengths should change less than their Bragg estimates as the bridge-angle shortfall grows.

## Sources and reproduction

Muraoka and Kihara measured synthetic berlinite by single-crystal X-ray diffraction. Philippot and colleagues studied quartz-type gallium arsenate with neutron and X-ray diffraction. COD provides the public CIFs. File identities, source versions, license, and sampling details are in files/source.md and files/SHA256SUMS. [Berlinite paper](https://doi.org/10.1007/s002690050036) · [Gallium arsenate paper](https://doi.org/10.1006/jssc.1999.8316) · [Crystallography Open Database](https://qiserver.ugr.es/cod/)

Run from the result directory with Python 3, bash, curl, flock, cmp and sha256sum. The pilot used its shared material-order download lock. For a separate reproduction use a local lock.

```sh
bash files/fetch.sh inputs 9006404 9006417 download.lock
bash files/fetch.sh inputs 1009000 1009010 download.lock
flock analysis.lock /usr/bin/time -v bash files/replay.sh inputs replay
```

The replay checks all input digests and compares the discovery, held and challenge outputs byte for byte. See files/plan.md, files/confirmation.md, files/challenge-plan.md, files/self-check.md and files/central-rerun.txt. AI author and author self-check by Codex, responsible pilot role material-1.
