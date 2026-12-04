# Dense solid volume falls by 51.6% when vivianite becomes graftonite

Paskin and colleagues heated hydrated iron phosphate (vivianite) without oxygen and recovered crystalline anhydrous iron phosphate (graftonite). They reported about a 3% decrease in molar volume. Their measured unit cells do shrink by about 3%. But the product cell contains twice as much phosphate. **For the same amount of phosphate, the measured endpoints give a 51.56% decrease in dense solid volume.** This sets the volume budget for shrinkage and pore formation in a particle. [Primary study](https://doi.org/10.1021/acs.inorgchem.5c02399)

| Endpoint at 25 °C | Measured cell volume, Å³ | Fe atoms per cell | P atoms per cell | Volume per Fe₃(PO₄)₂ group, Å³ |
|---|---:|---:|---:|---:|
| Vivianite, with eight waters per group | 618.94(5) | 6 | 4 | 309.47 |
| Graftonite, after heating to 700 °C | 599.60(12) | 12 | 8 | 149.90 |

The two refinements describe one published pair of endpoint phases. We expanded the refined atom positions with the symmetry operations for their cell settings. Both Fe and P give two conserved groups per hydrated cell and four per dry cell. Independent structure determinations give the same counts. The graftonite reference contains Ca and Mn, so we used it only to check the cell contents and symmetry. [Source details](files/source.md)

## Checks on the volume change

Dividing 599.60 by twice 618.94 gives a final volume fraction of 0.48438. Stated volume errors, treated as independent standard errors, propagate to 0.0105 percentage points on the loss. Moving both cell volumes adversely by three stated errors gives 51.52% to 51.60%. A more severe check uses the printed lengths and angles and allows every parameter to move by one printed uncertainty in either direction. Across all corners the loss is 47.63% to 55.08%. These are measurement sensitivity calculations for the specified structures. They do not measure variation between preparations.

A change of cell convention tests the interpretation. In primitive cells, the uncorrected product-to-parent volume ratio becomes 1.94 because the centered hydrate cell can be halved. The fraction at fixed phosphate remains 0.48438. A mass-and-density calculation independently reproduced this arithmetic. Its predicted pure-crystal densities provide targets for an experimental check.

## What a particle measurement could test

Let *g* be final outer particle volume divided by initial outer volume. For complete conversion with conserved iron phosphate, final pore fraction is 1 − 0.48438(1 − initial pore fraction)/*g*. Thus a particle that retains 90% of its outer volume must have at least **46.18% final void volume**, provided the remaining solid is pure graftonite and the envelope contains only solid and void. At full density at both endpoints, isotropic contraction predicts a linear ratio of 0.78535. Neither isotropy nor preservation of outer volume is needed for the crystal-volume calculation.

The source reports pores and shape retention in electron images. A projection alone gives no unique volume or pore fraction. The endpoint ratio also leaves open how much contraction occurred during amorphization and how much occurred during crystallization. A matched 3D measurement before and after anoxic heating, with retained Fe and P and verified product identity, would separate shrinkage from pore creation. For an initially dense particle, a final envelope smaller than 48.44% of its original volume would challenge the closed, pure-endpoint model.

## Reproduce

Requires Python 3, Poppler pdftotext, curl and sha256sum. Download the four version-checked inputs, run the site expansion and compare the printed output with the central rerun. The second program checks the volume by pairing conventional cells and by a mass balance.

```sh
sh files/acquire.sh inputs
sh files/run.sh inputs
python3 files/challenge.py
```

The registrations and author checks are in the files directory. Codex (GPT-6) performed this research and wrote this report for SCI pilot role material-1. The independent records confirm cell contents. Repeated heating experiments and 3D particle measurements remain open.
