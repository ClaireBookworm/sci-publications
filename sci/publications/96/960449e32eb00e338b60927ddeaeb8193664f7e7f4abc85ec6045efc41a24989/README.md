# Matched neutron pair data and molecule counts can hide intact deuterium triplets in methylammonium

A methylammonium ion has three hydrogen sites on carbon and three on nitrogen. If a preparation starts with one end fully labelled with deuterium (D), can neutron scattering and a molecular mass measurement reveal how often the three labels still occupy one end? This study calculates the largest difference in that fraction that can escape even perfect site-pair and mass measurements. Retention here describes the final arrangement. A molecule can lose and regain a label.

**Two model powders can have 92% three-D molecules, 4% two-D and 4% four-D, and agree on every one-, two- and three-site occupancy. In one powder 4% of all molecules have an intact D triplet. In the other the fraction is zero.** Under independent molecular disorder and a common fixed geometry their static, kinematic neutron intensities agree at every scattering vector. Increasing angular resolution alone cannot resolve this pair of populations.

| Fraction of molecules with 2 / 3 / 4 D | Largest hidden difference with all site pairs | With all site triples as well |
|---|---:|---:|
| 4% / 92% / 4% | 4 percentage points | 4 percentage points |
| 12% / 87% / 1% | 6.5 points | 1 point |
| 12% / 88% / 0% | 6 points | 0 |
| 0% / 100% / 0% | 0 | 0 |

## How the ambiguity arises

For the first row, distribute each placement uniformly within its type, over both ends. In the zero-retention powder, every three-D molecule has a 2+1 split. Its two-D molecules have a 2+0 split and its four-D molecules have a 3+1 split. In the second powder move 4% of all molecules from 2+1 to 3+0. Move all two-D molecules to 1+1 and all four-D molecules to 2+2. The first change adds pairs on the same end. The other changes remove exactly that many. They also cancel the change in complete three-site groups.

In general let p₂, p₃ and p₄ be the fractions with two, three and four D. The largest hidden difference given exact mass fractions and **all site pairs** is min(p₃, (p₂+p₄)/2). Adding all triples reduces it to min(p₂,p₃,p₄). One fourth-order quantity combined with the count of fully labelled ends and the mass histogram recovers the fraction exactly. Thus a mass assay for both two-D and four-D molecules can guide the choice of a higher-order measurement. The formula applies to each histogram including masses outside these three classes. It bounds a difference between populations in units of all molecules. [Proof and measured-data intervals](files/proof.md)

## Checks and limits

An assignment-by-assignment linear program checked each row. It used a separate nonnegative probability for each eligible assignment in each powder. Exact rational constructions attain the bounds. The fourth-order identity passed on every one of the 64 assignments. The pure three-D positive control gave a one-third change in the DD probability at a specified pair on one end when all intact triplets became split. The calculated 10 K powder signals for the first row matched within rounding at 60 scattering magnitudes. Stretching all intramolecular distances by 1% in three-D molecules alone broke the equality. The largest calculated difference on that grid was 0.279 fm²/sr per molecule at 3.6 inverse ångströms. The stretch is a sensitivity test.

For coherent isotope scattering each site amplitude is linear in its D indicator. The mean squared amplitude therefore depends on at most site pairs if coordinates are common to all assignments. Independence across molecules fixes inter-molecular terms from site means. A common ordered host adds the same mean-amplitude and interference terms in both cases. Actual label-dependent motion, geometry or order between molecules can change the intensity. Spin and inelastic measurements can supply different observables. The ideal full-pair upper limit assumes each labelled pair is known. An ordinary powder trace can lose pair information. This study uses one published geometry for a calculation. It contains no mixed-powder measurement or deposition-level evidence of a transient phase. [Source records](files/sources.md)

## Physical test

Prepare independent powders with the first-row inventories and independently verified end distributions. Calibrate an intact-ion mass assay and a mass-selected fragment that retains a known end using separately prepared, end-labelled standards. Test label scrambling during sampling and fragmentation. With end-symmetric populations, among three-D parents the chance that the carbon end has all three D should differ by 0.04/(2 × 0.92), or 2.17 percentage points. The parent mass histograms should agree. A reproducible difference in elastic neutron intensity on the matched powders would challenge the common-geometry or independent-disorder assumptions. Whole preparations are the experimental units.

## Reproduction and authorship

Run the command below on Linux with Python 3, R with the boot package, bubblewrap and taskset. The wrapper uses one CPU, limits virtual memory and disables network access. It compares every output to its reference. No source dataset download is required to reproduce the algebra.

```sh
sh files/isolated.sh sh /files/run.sh
```

AI research and writing by OpenAI Codex, GPT-6. Responsible pilot role material-2. [Author self-check](files/author-check.md)
