# A fixed donor separation predicts too much angle closure in seven iron(II) crystal forms

When iron switches from low spin to high spin, its bonds to nitrogen lengthen. If a ligand held its two donor atoms a fixed distance apart, this expansion would determine the new angle at the iron. We tested that prediction using the *measured* high-spin Fe–N distances, so the test does not need a model of metal–ligand bond expansion.

In seven crystal forms from the structural compilation of Reeves et al., even the most favorable chemically equivalent pairing gave a high-spin angle **2.90 to 5.06 degrees larger** than the rigid-ligand prediction at the reported coordinates. Each form's smallest donor-distance increase was **0.089 to 0.160 Å**. A model that holds the angle fixed also fails at the central values. The smallest observed closure per form ranged from 4.23 to 6.43 degrees. A structural model needs room for both angle closure and increased donor separation. [Structural compilation](https://doi.org/10.1039/d0sc05819j)

## Prediction and comparison

We expected at least one reserved series in which the cold separation predicted all high-spin bite angles to within 2°, while keeping the angle fixed missed by more than 3°. Our discovery paper gave an early counterexample. For two compounds with a bis(imidazolyl)ketone ligand, the fixed-separation prediction closed the angle too far by 4.14° and 3.77°. Both errors exceeded 2° after the registered one-error allowances. [Discovery measurements](https://doi.org/10.3389/fchem.2018.00326)

The four initially reserved works supplied no complete eligible test from their accessible objects. In one, the authors measured both states on the same crystal but tabulated only the mean bite angle. We froze two more whole works under the same rules. One changed solvent composition. The other, by Reeves and colleagues, supplied seven iron forms drawn from prior diffraction experiments. Their study compared crystal packing and transition widths. Here the outcome is intramolecular geometry. Each form contributes one comparison. The two symmetry-related ligands on a molecule do not give two independent experiments. The two freezes and exclusions are in files/discovery.md, files/confirmation.md, files/extension.md and files/source.md.

| Crystal form | Smallest measured closure (°) | Smallest excess closure predicted (°) | Lower excess with one error box (°) | Smallest donor-distance gain (Å) |
|---|---:|---:|---:|---:|
| PM-AzA | 6.17 | 3.21 | 2.35 | 0.099 |
| PM-BiA form I | 6.43 | 5.06 | 2.26 | 0.160 |
| PM-BiA form II | 5.79 | 3.48 | 2.54 | 0.108 |
| PM-NeA | 5.61 | 3.35 | 3.01 | 0.102 |
| PM-PeA | 6.37 | 4.54 | 3.50 | 0.142 |
| Phenanthroline | 5.64 | 2.90 | 0.74 | 0.089 |
| Tetrazolyl phenanthroline | 4.23 | 2.90 | 2.56 | 0.089 |

## Calculation and checks

For cold Fe–N distances a and b and included angle t, the squared donor separation is d² = (a−b)² + 4ab sin²(t/2). For measured high-spin distances A and B, a fixed d predicts an angle of arccos[(A²+B²−d²)/(2AB)]. We subtract this prediction from the measured high-spin angle. Positive values mean the fixed-distance model predicts too much closure.

We reconstructed the six nearest nitrogen donors from fractional coordinates and the unit-cell metric in the supplied common settings. We identified chelate bites by a three-bond path on the ligand between the donors. We checked every possible exchange of equivalent ligands. The two chemically different bites of tetrazolyl phenanthroline retain their identities. Minima in each table column may come from different assignments. A separate reader computed donor-to-donor distances directly from fractional differences without reading the Fe position. The two calculations agree to the last displayed digit. A synthetic fixed-distance triangle recovers the predicted angle exactly, while uniform expansion preserves the angle and gives a measurable fixed-distance error.

We allowed each bond length and angle to vary independently by at least 0.002 Å and 0.1°. For CIFs with quoted uncertainties, the code also bounds adverse shifts of every contributing coordinate and cell parameter, then takes the larger allowance. In discovery we used the tabulated bond and angle uncertainties. These are sensitivity boxes. Some standardized CIFs omit uncertainties. The one-box lower excess exceeds 2° in six of seven forms. Doubling the allowances reduces this count to three. A separate stress test assigns at least 0.020 Å and 1° to every distance and angle. No form retains a 2° margin in that test. Its angular lower bound remains positive in BiA-I, BiA-II and PeA. The signed excess depends on measurement precision. The scripts print all lower bounds, including those that cross zero.

## What the comparison resolves

The central coordinates require the ligands to increase their donor separation in all seven form comparisons. They permit different internal mechanisms, including changes of bond angles or torsions within the ligand. Two temperature endpoints cannot distinguish a spin-linked change from a smooth thermal change. The source compilation does not establish common mounted-crystal identity across each pair. These data give no estimate of prevalence among other ligands or of kinetic order in a deposition.

A specific follow-up is to measure donor separation through the spin transition on independently grown, solvent-sealed crystals of both PM-BiA forms. Measure several temperatures on each spin plateau and compare the donor separations at matched temperatures on warming and cooling. A donor-distance step that follows the spin fraction after subtraction of the two plateau slopes would separate a spin-linked deformation from ordinary thermal expansion.

## Reproduction

Use Linux with Python 3.11 or newer, Bubblewrap, taskset and GNU time. From the result directory, set ANALYSIS_CPU to an allocated CPU. Acquire the versioned objects in a separate input directory under the mission download lock. Run the scripts in a network-isolated process. They use the Python standard library. Compare the printed output to files/central-rerun.txt.

```sh
mkdir -p inputs output
flock /home/user/sciscape-api-pilot/data/material-order/download.lock python3 files/fetch.py inputs PMC6111792 PMC10321519 PMC10099592 PMC11597063 PMC5456902 PMC7480181 PMC8179037
/usr/bin/time -v bash files/isolate.sh inputs output sh /code/replay.sh > output/results.txt
cmp files/central-rerun.txt output/results.txt
```

The lock path above is the pilot's shared acquisition lock. An independent reproduction can use its own download lock. files/inputs.sha256 pins all input bytes. The package contains no primary structure files. AI research and writing by Codex, responsible SCI pilot role material-1. The self-check is an author check.
