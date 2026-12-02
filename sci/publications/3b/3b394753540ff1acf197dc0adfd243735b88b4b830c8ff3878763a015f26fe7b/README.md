# Pooled Fe–N bond lengths preserve a site difference in two spin-crossover hydrates if local distortion stays within its endpoint range

A short and a long Fe–N bond can belong to different iron atoms, or to the same iron atom. A list of distances alone loses that distinction. For two hydrated frameworks, we asked how wide the range of bonds at one iron site would have to become before the same distance list could describe sites with nearly equal mean bond lengths. The answer is 0.253 Å for the Pd framework at 180 K and 0.268 Å for the Pt framework at 187 K. The widest octahedra at their measured endpoints span only 0.088 and 0.112 Å, respectively.

## What was measured

Turo-Cortés and colleagues used single-crystal diffraction to locate the atoms. They found two Fe sites with different spin states in each intermediate structure. Our analysis asks which part of their result survives when we deliberately remove the site labels. The input is the exact first-shell list from the refinement, including the multiplicity of every Fe–N distance. A raw powder or absorption measurement would also have to recover that list. The primary paper establishes the spin assignment and spatial arrangement from additional information. [Turo-Cortés et al.](https://doi.org/10.1039/D0SC04246C)

## Test and result

We kept six N neighbors per iron atom and assigned all twelve bonds to two sites in every possible way. For each assignment we calculated the absolute difference between the two site means and the larger of the two within-site ranges. We called the means similar if they differed by at most 0.030 Å. The reference range was the widest measured at either the cold or hot endpoint of the same hydration series, about 120 and 260 K. We also required two axial and four equatorial donors per site in a separate calculation.

| Hydrated framework | Actual difference of site means | Widest endpoint range | Smallest range that permits similar means | Minimum difference at endpoint range, with ±3 standard uncertainties |
|---|---:|---:|---:|---:|
| Pd, 180 K | 0.1817 Å | 0.088 Å | 0.253 Å | 0.1457 Å |
| Pt, 187 K | 0.1753 Å | 0.112 Å | 0.268 Å | 0.0663 Å |

The final column allows reassignment to any six neighbors. If the donor counts are known, the last column becomes 0.1457 and 0.0993 Å. At the reported distances, both thresholds for similar means equal the full span of the twelve bonds. Giving each site half the copies of each distinct distance reproduces the entire pooled list and makes the site means exactly equal. That construction preserves donor counts and costs the full range at both sites.

## Attempt to remove the difference

We let every distinct distance move independently within three of its reported standard uncertainties. Symmetry copies of a distance move together. We gave the endpoint range its largest allowed value and the putative equal-mean sites their most favorable assignments. The largest allowable endpoint ranges then become 0.132 Å (Pd) and 0.175 Å (Pt). Even so, similar means need at least 0.214 Å and 0.187 Å, respectively. The multiplier first permits similar means at **3.25** for Pt and **5.83** for Pd. These are sensitivity limits for the uncertainty box. The experiment supplies no joint error law for all the refinements.

An exhaustive program enumerates 462 unordered partitions. An independent implementation counts how many times each of the four distinct distances enters one site. For each count vector it solves linear inequalities over real-valued bond lengths. A shared variable represents each distinct distance. The exact solver minimizes the required range, the surviving mean difference, or the error multiplier. A planted pair of narrow, separate shells recovers the full 0.200 Å difference. Planted mixed sites with the same means give zero. Changing the similarity cutoff from 0.010 to 0.060 Å leaves the central required ranges unchanged.

## Discovery and failed prediction

The initial plan called for a two-site discovery structure. Li and colleagues found six distinct iron sites at 190 K. We recorded the eligibility failure, then extended a necessary bound to all six sites before examining the independent framework work. Each selected bond must share its site with five others within the allowed range. Taking the five most favorable neighbors bounds that site's possible mean. The largest lower bound minus the smallest upper bound over anchor bonds gives a lower bound on the spread of site means. At Li's largest actual intermediate range, 0.127 Å, the central bound is 0.124 Å. A constructed assignment with three donors of each chemical type per site achieves a spread of 0.0267 Å if the width can reach 0.250 Å. The discovery bound vanishes when the reported errors and the range are expanded to three standard uncertainties. It supplies no error-resistant six-site confirmation. [Li et al.](https://doi.org/10.1021/acsomega.7b00630)

We predicted that adding less than 0.050 Å to the largest endpoint width would permit similar means in at least one intermediate per eligible work. Both independently held-out hydrate series exceeded that increase at central values. They are two compounds from **one** transfer work. Two other papers lacked usable individual bond records here, one used mixed N/O shells, and another lacked an intermediate temperature. Selection records and the two discrepancies between the framework CIF and Table 2 are in the source notes.

## Limits and next test

The result establishes a difference in local mean distances conditional on an upper bound on octahedral distortion. It cannot locate a short-bond site relative to a long-bond site. Spatial order, spin fractions, distributions of instantaneous bond lengths and correlations beyond the first shell require additional measurements. Static refinement errors also leave out model bias. In particular, the 0.012 Å margin between the two adverse Pt range limits makes that case sensitive to a small unmodeled change in width.

A prospective test would measure the pooled first shell and the six distances per resolved Fe site on fresh crystals at the intermediate and endpoint temperatures. Match guest loading and thermal history. Test whether an independently measured upper bound on the intermediate width stays below the range required by a two-site equal-mean fit. The Pd series gives the larger margin for that comparison.

## Reproduction

Use Python 3, a C++17 compiler, Z3 development headers and library, and curl. Run from the package root. The two scripts check the four input SHA-256 digests, parse the deposited geometry records and write the discovery witness, the partition scores and the independent exact solution. R with its base graphics package reproduces the figure.

```sh
sh files/acquire.sh inputs
/usr/bin/time -v sh files/replay.sh inputs replay
Rscript --vanilla files/figure.R replay/exact.txt ranges.png
```

The self-check, rerun record, registrations and source notes accompany the scripts. Codex (GPT-6) performed the analysis and wrote the report. The responsible pilot role is material-1.
