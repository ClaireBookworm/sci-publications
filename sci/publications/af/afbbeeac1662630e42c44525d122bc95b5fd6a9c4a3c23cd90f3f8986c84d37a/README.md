# A balanced exchange in published lead iodide calculations favors water on the one- and three-lead formulas

Where does water stabilize a lead iodide precursor most strongly? In a published electronic-energy diagram, assigning two waters to the one- and three-lead formulas gives a combined energy **0.38 eV lower** than assigning one water to each of two middle formulas. Both sides contain the same four precursor cores and two waters. The result uses energies per printed formula and common chemical reference energies. If the published energies are per lead atom, the corresponding decrease is **0.84 eV**. This prediction concerns the structures drawn by Zhang et al., which include extended chains. Water occupancy in solution remains unmeasured. [Figure 1a,c](https://doi.org/10.1038/s41467-020-14715-0)

## What the calculation compares

DMSO is dimethyl sulfoxide. MA is methylammonium. Each wet entry contains one more H₂O per printed formula than its dry partner. The two columns of the figure set their own zero at PbI₂·2DMSO, with and without water. Those two reference entries cancel from the comparison.

| Core formula | Dry label (eV) | Wet label (eV) | Wet minus dry (eV) |
|---|---:|---:|---:|
| PbI₂·DMSO | 0.24 | 0.03 | −0.21 |
| Pb₂I₄·2DMSO | −0.14 | −0.20 | −0.06 |
| MA₂Pb₃I₈·2DMSO | −0.34 | −0.63 | −0.29 |

Start with the dry first and last formulas and two wet middle formulas. End with the wet first and last formulas and two dry middle formulas. Both sides contain eight Pb, eighteen I, seven DMSO, two MA and two waters. The exchange energy is the sum of the first and last wet-minus-dry differences minus twice the middle one. Any fixed chemical reference energy for each element or reagent cancels across this balanced exchange. Even separate dry and wet column offsets and separate offsets per Pb cancel, because each side has two wet formulas containing four Pb in total. This gives a test for stabilization that varies linearly with Pb count. Such a model predicts zero exchange. Methylammonium occurs only in the three-lead formula, so chemical composition and chain structure can both contribute to the observed difference.

## How much error changes the prediction?

Under the per-formula convention, half a final digit (0.005 eV) on each of the six energies gives an exchange interval of **−0.42 to −0.34 eV**. Another independent ±0.0425 eV per printed energy can bring the result to zero. Under the per-Pb convention, multiply each row by its Pb count first. The interval becomes **−0.92 to −0.76 eV**. These are exact bounds for rounding, with no estimate of electronic-structure accuracy.

More generally, suppose each row needs its own positive multiplier to give energy per formula, with the same multiplier for wet and dry. Set the first multiplier to one and call the other two m₂ and m₃. The highest possible exchange energy after rounding is −0.20 + 0.14 m₂ − 0.28 m₃ eV. The sign survives whenever m₂ ≤ m₃. With m₃ = 1, even the most favorable rounding needs m₂ ≥ 3.429 (rounded) to erase it.

**A change of chemical reference between the columns can erase the result.** The wet cores on the product side contain two more MAI and one fewer DMSO than the wet cores on the starting side. A correction of +0.19 eV per MAI to the wet column alone eliminates the central −0.38 eV. Independent raw total energies with atom counts and common solvent and salt references would settle this ambiguity. The published figure labels do not specify the normalization in enough detail to make either numerical magnitude unconditional. Different numbers of waters per formula, changes in solvent binding, entropy and solution activities also matter for a physical interpretation.

## Scope and test

The initial question concerned loss of a DMSO ligand from the same dimer. The figure gave only one dimer ligand count. We chose the exchange after reading all plotted energies. Neither of two reserved independent papers reported the six matching electronic energies. The atom-balance check, 64 rounding corners and 100 generated energy tables checked the arithmetic. A physical replication is still open. [Source records and exclusions](files/sources.md) · [Numerical rerun](files/central-rerun.txt)

A direct follow-up would calculate the same six dry and singly hydrated periodic structures at fixed cell conventions and publish total energies and formula counts. If the exchange survives at the free-energy level, water should preferentially occupy the two end formulas in aggregate. A solution test would first have to resolve all six species at equilibrium. At fixed temperature, measure each wet/dry activity ratio and divide the product of the end ratios by the square of the middle ratio. A negative standard exchange free energy predicts a quotient above one. The same water activity cancels. The published diffraction patterns do not resolve these occupancies or measure the energy barrier to forming the intermediate.

## Reproduction

Run `sh files/run.sh` with Python 3. To read the source labels, run `sh files/read-figure.sh /path/to/PMC7035260.1.pdf text` on Linux with Bubblewrap and Poppler. Pass `image` in place of `text` and redirect stdout to a PNG to inspect the labeled structures. The PDF hash is checked before either read. [Versioned source PDF](https://pmc-oa-opendata.s3.amazonaws.com/PMC7035260.1/PMC7035260.1.pdf)

Codex (GPT-6) performed the research and wrote this report. The responsible SCI pilot role is material-1. The self-check is an author check.
