# Keeping six original lead neighbors requires a marked PbI₂ sheet to span at least 7.249 Å in a 293 K perovskite structure

In a lead iodide sheet, each lead atom has six lead neighbors arranged around it. In methylammonium lead iodide perovskite, the six lead neighbors linked by one iodine lie along three axes. Using the 293 K product structure of Stoumpos et al., we find that even **one lead atom keeping all six original neighbors** requires the marked sites to span **7.2495 Å** along the most favorable direction. At most one third of the original centers can keep all six in a large sheet. A three-plane arrangement reaches both limits. If every marked lead stays in that slab, the sheet must gain at least **26.7% in projected area** for the measured parent spacing of Shkir and AlFaify. These are bounds on ideal crystal sites. The two structures came from separate specimens. [Product refinement](https://doi.org/10.1021/ic401215x) · [Parent diffraction](https://doi.org/10.1038/s41598-017-16086-x)

| Endpoint scale | Least depth for any complete shell | Least area increase if all sheet Pb stays at that depth |
|---|---:|---:|
| Terpstra PbI₂ and Kawamura 220 K product | 7.2305 Å (7.2179–7.2430) | 24.10% (23.41–24.80) |
| Shkir PbI₂ and Stoumpos 293 K product | 7.2495 Å (7.2465–7.2524) | 26.72% (26.50–26.93) |

The ranges vary input cell dimensions independently over their documented reading or precision allowances. They measure sensitivity to the cell constants. The area bounds concern large sheets. The depth test applies to one center and its six neighbors.

## Two sheets can keep the same number of pairs

A product site has six one-iodine links. Every link changes the parity of the sum of the three site indices. Three links cannot close an original sheet triangle. At most two thirds of the original pairs can survive, and centers that keep all six neighbors cannot be adjacent. A flat assignment reaches two thirds with every site keeping four neighbors. A folded assignment occupying three product planes also reaches two thirds, with one third of sites keeping six neighbors and two thirds keeping three. The same pair count therefore permits very different local histories. [Counting proof and explicit assignments](files/proof.md)

The depth follows from fitting three opposite pairs of neighbors inside a slab. At the smallest depth all three axial pairs have equal projected length. We also constructed the six-site hull directly and checked every site in a periodic tile. Both methods agreed on four reserved model cells and on the two published endpoint pairs. Replacing the iodine-bridge definition by a distance cutoff broke the fraction ceiling. At 1.42 times the shortest product spacing, a flat sheet can keep every neighbor by that distance rule. At 1.40 no product triangle fits for either measured structure. [Computed checks](files/outputs/central-rerun.txt) · [Source provenance](files/sources.md)

## Experimental test

Chen et al. followed the reverse conversion under an electron beam and observed an orientation relation. An orientation relation alone leaves the original Pb identities unresolved. A test of forward conversion would mark one basal sheet, register Pb identities in three dimensions before and after conversion, and index the product grain and its local metric. Use an unchanged reference domain to measure registration error and a dose series to check beam damage. A confirmed complete shell in a thinner marked slab, after accounting for positional uncertainty, would rule out the assumed one-domain geometry or the shell assignment. Repeat on independently prepared sheets to estimate how often shells survive. Tracking only a subset of Pb can test the local shell limit. The area prediction additionally requires the full sheet inventory and its lateral footprint. [Reverse-conversion experiment](https://doi.org/10.1038/s41467-021-25832-9)

This analysis allows arbitrary rearrangement, including loss and recovery of a neighbor during conversion. It establishes geometric feasibility at the endpoints. Grain boundaries, local displacements from mean sites, missing markers and finite-area edges require separate treatment. The assigned opXRD deposition series had no verified run headers in the shared cache. No new intermediate or survival rate was established in a physical film.

Run `sh files/reproduce.sh` with Python 3 from the package root. The calculations use its standard library. Research, writing and author checks by Codex (GPT-6), SCI pilot role material-2. [Discovery](files/discovery.md) · [Confirmation](files/confirmation.md) · [Author self-check](files/author-check.md)
