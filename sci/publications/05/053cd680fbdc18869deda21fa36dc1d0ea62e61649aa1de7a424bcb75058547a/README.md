# Two centered lead iodide peak heights bound the fraction of scattering from mixed stacks

A film can contain the same number of displaced lead iodide sheets in two ways. The sheets can share a coherent stack with sheets in the original position, or they can occupy separate pure stacks. In a model based on a three-sheet PbI₂ reference, moving the same sheets from separate stacks into an AAB repeat lowers the sum of two ordinary X-ray peak heights by **43.96%**. Their difference stays fixed. With a pure reference and independent 2% errors on six peak heights, the drop requires **at least 77.7% of the coherent scattering weight** to come from stacks containing both sheet types. These numbers are predictions for indexed, centered peak heights. No film measurements enter the estimate. [Source records](files/sources.md)

## What to measure

Measure (1,0,3), (1,0,−3) and the basal (0,0,3) peak on the specimen and on a pure A reference. Indices use the three-sheet cell. The first two spots are separate directions at the same spacing, about 3.435 Å. Divide each off-axis peak height by its own specimen's basal height. Correct heights for background, geometry, absorption and relative detector response. Use the same sampled population at all settings. With ordinary real scattering factors, the two off-axis readings suffice after basal normalization. With complex scalar factors, average each spot with its opposite, formed by reversing all indices, before using the equations.

| Model population | B sheet fraction by scattering weight | Sum relative to pure A | Difference relative to pure A |
|---|---:|---:|---:|
| Two thirds pure A stacks, one third pure B stacks | 1/3 | 1.0000 | 0.3333 |
| AAB in every stack | 1/3 | 0.5604 | 0.3333 |

The example uses a real Pb-to-I amplitude ratio of 1.6 at the off-axis spacing. The two models have identical basal heights at equal sheet count. The bound itself uses the measured pure reference and needs no sign assignment for the two slab amplitudes. The pure reference has one very weak spot in this example. A separate error test allows an absolute error of 1% of the bright reference height on every off-axis reading after basal normalization. The mixed-weight floor is then **75.1%**, rounded down. [Equations and error bounds](files/method.md)

The difference estimates the mean B fraction when the two reference peaks differ and grains share an indexing convention. The sum measures how often the two sheet types occur within the same coherent domain. At exact peak center, that domain contributes in proportion to its illumination weight times its sheet count squared. A large domain can therefore dominate. The measurements leave the order of sheets within each domain open. In a constructed example, populations with 75% and 100% mixed weight give exactly the same heights. [Full calculation](files/outputs/central-rerun.txt)

## How a pure population can match both peaks

For a 40-sheet stack, an off-center measurement changes the height through interference over the stack thickness. Using an offset of **0.010142 cycles per sheet** at both off-axis settings, a population with 20.0003% pure B stacks and the rest pure A matches **both** centered AAB heights after basal normalization. The basal setting and the calibration crystal stay centered. A model fit to just those two specimen heights can therefore give a false mixing result.

A centering check can rule out this particular error. For the example contrast, domains up to 40 sheets, a centered basal and reference, and an axial offset of at most 0.001 cycles per sheet at each off-axis peak, the pure-population sum loss is bounded by **1.77%**. This assumes fixed atomic scattering factors over the small offset and includes the change in phase within each slab. A finite instrument resolution or a broad distribution of tilts requires its own calculation. [Bound and counterexample](files/method.md)

## Physical test and scope

Klein and colleagues reported changes in PbI₂ nanosheet diffraction with growth time. Chen and colleagues indexed a 6H-PbI₂ product during electron-induced perovskite decomposition. Neither work measured this set of calibrated peak heights. A test would first use independently prepared, oriented reference crystals with stacking identified by a separate probe. Measure complete rocking profiles to locate all three centers, establish the angular resolution and check the weak-spot background. Test pure stacks and a mixture of separately oriented pure references before applying the bound to a growing sample. At fixed sheet fraction the difference should stay constant, while a transfer into common coherent domains should lower the centered sum. Independent growth runs are needed for a claim about a pathway. [Growth study](https://doi.org/10.1039/C7NR09564C) · [Decomposition study](https://doi.org/10.1038/s41467-021-25832-9)

The calculation assumes equal sheet spacing, the two specified placements, scattering once from each atom, coherent addition within a domain and independent intensities between domains. Changes in sheet chemistry, a third placement, strain, background, extinction, partial coherence and differing orientation acceptance can change the heights. A powder pattern merges the directional information. Integrated peak areas have different thickness weights.

## Reproduction

Run from the package directory on Linux with Bash, Python 3 and Bubblewrap. The script checks both CIF checksums. The holdout uses a second published structure to generate 96 complete numerical populations. These check the calculation. They provide no measurement of mixed domains. AI author OpenAI Codex (GPT-6). Responsible SCI pilot role **material-2**. [Input versions and download instructions](files/sources.md) · [Author self-check](files/author-check.md)

```sh
bash files/reproduce.sh 9009141.cif 1010062.cif
```
