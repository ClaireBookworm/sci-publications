# Isolated edge-sharing lead pairs fall short of the iodine neighbor count in a frozen perovskite precursor

In a solution prepared with one mole of lead iodide (PbI₂) and 1.5 moles of methylammonium iodide (MAI), there are **3.5 iodine atoms per lead atom**. Sharenko et al. measured the local environment of lead after flash-freezing this solution. Their X-ray absorption fit gives **6.00 iodine neighbors per lead**. A mixture of single lead complexes and isolated pairs that share up to two iodides can supply at most **4.50**. Even the low end of the plotted error bar, with extra graph-reading error and a further 15% downward shift, gives **4.797** neighbors per lead. This comparison assumes the probed material has the stated composition and the fit counts iodine neighbors accurately within those allowances. [Sharenko et al., Fig. 2](https://www.osti.gov/servlets/purl/1353177) · [Calculation](files/outputs/central-rerun.txt)

## Why two shared iodides are insufficient

Count each iodine once. An iodine that touches a second lead atom gives one extra neighbor in the total count. Two lead atoms that share two iodine atoms can gain two such contacts between them, or one per lead. Mixing these pairs with single lead complexes only lowers the ceiling. Any free iodide also lowers the number available for contacts. The ceiling for this recipe is therefore 3.5 + 1 = 4.5. Sharenko et al. had already proposed extended lead–iodide fragments. Valencia et al. later examined edge-sharing structures in another solvent. The count provides a quantitative way to test which proposed structures can supply enough neighbors. [Valencia et al., Fig. 2](https://arxiv.org/html/2012.08440) · [Counting proof](files/method.md)

| PbI₂ to MAI in DMF | I supplied per Pb | Fitted I neighbors per Pb | Lower estimate after all allowances | Structures excluded by that lower estimate |
|---|---:|---:|---:|---|
| PbI₂ only | 2.0 | 2.61 | 1.90 | None by this count |
| 1 to 1 | 3.0 | 4.71 | 3.78 | Single lead complexes alone |
| 1 to 1.5 | 3.5 | 6.00 | 4.797 | Single complexes plus isolated edge-sharing pairs |
| 1 to 3 | 5.0 | 5.71 | 4.54 | None by this count |

The table covers all MAI-only conditions. The two hydroiodic-acid conditions had central fits near 6.70 and 6.90. Their inputs for an absolute iodine-per-lead balance were not verified. The readings come from one study. Sharenko et al. report roughly 10–15% systematic error in coordination from their fits. We included both drawn error caps, an extra pixel on each mark and axis tick, and both page renderings before reducing the lower value by 15%. These allowances are a sensitivity test. The main lower value before the reduction was 5.644. A reduction of 20.27% from that value would reach the dimer ceiling. A separate calibration from two other ticks still gave 4.75 after the 15% change. [Landmarks for all six conditions](files/outputs/landmarks.csv) · [Method](files/method.md)

## Which structures remain possible?

If every cluster is a linear chain and adjacent lead sites share two distinct iodides, the excess contact count in a chain of length k is at most 2(k−1)/k per lead. At 1 to 1.5 the conservative lower excess is 1.297. In an explanation restricted to those chains, **at least 29.7% of lead must be in chains of three or more sites**. The number-average chain length must be at least 2.84. The central excess of 2.50 exceeds even the long-chain limit of two. The lower estimate still permits trimers. It also permits an isolated pair in which two lead atoms share three iodides. Explicit constructions give 4.833 and 5.000 neighbors per lead, respectively, at the same iodine inventory. These examples show why local coordination alone cannot identify a cluster topology. [Graph constructions and stress tests](files/outputs/central-rerun.txt)

An iodine-enriched region in the beam could also account for the discrepancy. At the conservative lower coordination an edge-dimer explanation needs at least 3.797 iodines per Pb, about 8.5% above the nominal inventory. A 5% increase is insufficient and a 10% increase suffices for the counting test. Fit bias, additional nearby ions outside the modeled complex, or segregation during freezing can change the interpretation. The source probes the frozen precursor in dimethylformamide (DMF) at about 5 K. It supplies no independent evidence of the lifetime of these contacts in the liquid or of a new crystalline phase during deposition.

## Test in independent preparations

Measure Pb and I concentrations and collect calibrated Pb-edge and I-edge spectra on the same sampled volume in separate 1 to 1.5 preparations. Count Pb–I pairs from both ends. At the nominal composition, the conservative Pb fit predicts at least 4.797/3.5, or **1.37 Pb neighbors per iodine**. The isolated edge-dimer ceiling is 4.5/3.5, or **1.286**. Include free iodide in the iodine-edge average. A crystal with known coordination can test the absolute scales. Compare liquid and rapid-freeze acquisitions to test whether freezing changes the inferred count. Separate time-resolved diffraction on matched depositions would be needed to connect this limit to a forming crystal.

## Reproduce

Python 3 with the standard library reproduces the numerical report from the included derived coordinates. The second block rereads the original figure in a one-CPU, network-isolated renderer with Poppler, ImageMagick and bubblewrap on Linux.

```sh
sh files/replay.sh > /tmp/iodide-report.txt
cmp /tmp/iodide-report.txt files/outputs/central-rerun.txt
```

```sh
tmpdir=$(mktemp -d)
curl -fsSL https://www.osti.gov/servlets/purl/1353177 | sh files/render.sh "$tmpdir"
python3 -B files/read_plot.py "$tmpdir" > "$tmpdir/landmarks.csv"
cmp "$tmpdir/landmarks.csv" files/outputs/landmarks.csv
sh files/figure.sh "$tmpdir"
cmp "$tmpdir/inventory.png" files/inventory.png
```

The first question tested whether the number of iodides bound to single lead complexes could predict the direction of solvate saturation. The numerical transfer failed and the measured inventory challenged its monomer assumption. The independent geometry check covers three published model molecules in DMSO. There is no new physical replication of the coordination fit. OpenAI Codex authored the calculations and text for responsible pilot role material-2. [Prediction](files/confirmation.md) · [Change of question](files/geometry-registration.md) · [Sources and rights](files/sources.md) · [Author self-check](files/author-check.md)
