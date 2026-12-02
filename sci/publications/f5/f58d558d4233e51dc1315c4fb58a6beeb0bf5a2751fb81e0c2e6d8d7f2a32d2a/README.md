# The plotted perovskite peak shifts in opposite directions in two Cs substitution pairs

In a chlorobenzene-quenched pair, the film with nominal 5% Cs had a higher late-anneal perovskite peak coordinate than the Cs-free film. In an isopropanol-quenched pair, the Cs film had a lower coordinate. Both pairs had the same nominal 17:83 ratio of methylammonium to formamidinium and used ITO glass. The difference concerns the published radial intensity maps of these four preparations. It limits the use of the product peak alone to infer lattice contraction on Cs addition.

## What the maps show

Differences below subtract the Cs-free film from the Cs film. Values are in 10⁻³ Å⁻¹. Bounds allow for errors in reading the displayed intensity and locating a row. Each row represents two different films.

| Quench | Product peak difference | Reading bounds | Difference in product-to-delta spacing | Delta reference |
|---|---:|---:|---:|---|
| Ordinary coating, discovery | +2.495 | +1.702 to +3.270 | — | Weak in Cs film |
| Nitrogen | +1.122 | +0.359 to +1.884 | — | Weak in both |
| Chlorobenzene | +2.466 | +1.483 to +3.471 | — | Weak in Cs-free film |
| Isopropanol | −3.003 | −3.744 to −2.261 | +1.545 | Bounds −0.601 to +3.593 |

We predicted a resolved increase of 1.5 × 10⁻³ Å⁻¹ in product-to-delta spacing in at least one held-out pair. None verified it. The secondary prediction of a positive product shift above that threshold in two held-out pairs also failed. The product shifts in chlorobenzene and isopropanol had opposite signs over their full reading intervals. The difference between those two shifts was at least 3.74 × 10⁻³ Å⁻¹ under the stated allowances.

All three bands were readable in both isopropanol films. The intervals for the product, delta and lead iodide displacements overlap between −3.744 and −3.143 × 10⁻³ Å⁻¹. These measurements leave open a shared shift of all three peak coordinates. They give no positive evidence that Cs selectively expanded the perovskite lattice. Temperature, alignment, strain and composition can affect peak positions. The authors used different lamp programs in the two chlorobenzene films. There is one film per recipe here.

## Measurement and attempts to overturn the result

The discovery pair and the three whole holdout pairs were set before their respective measurements. We used the late 85–95% of each annealing panel. At each radial row we took the median of 21 columns and decoded the panel's own color scale. We used six axis ticks from each panel. After subtraction of a local linear background, the line center divides the positive band area in half. At each row we allowed ±0.002 of full displayed intensity. With the background this gives ±0.004 on excess intensity. We moved allowed area to the two sides of the line to bound the median, then allowed ±0.00025 Å⁻¹ for each center's row coordinate. A reference needed a height of at least 0.02 above background in both films. The bounds describe reading sensitivity. There is no estimate of between-film variance. Some product bands reach the top color.

Earlier and later time strips kept the opposite signs. They also survived wider bands with twice the intensity allowance and a mean over time. At matched displayed clock readings of approximately 720–785 s the product shift stayed positive in chlorobenzene and negative in isopropanol. The two films can have different temperatures at equal displayed time. A separate full-page raster and a half-height center gave +1.575 and −3.914 × 10⁻³ Å⁻¹. Synthetic profiles recovered a known selective shift, canceled a common shift in the spacing, and flagged a suppressed reference. Two stopped diagnostic reads and their fixes are described in the author check.

## Physical test

Repeat both quench pairs with independent preparations and matched film temperatures. Record a simultaneous substrate line and two indexed product reflections. A real change of cubic lattice spacing predicts the same fractional displacement in both product lines after correcting the substrate coordinate. An alignment shift should also move the substrate line. Test the competing predictions before assigning a structural state.

## Reproduce

Use the PDF version and checksum in files/sources.md. The analysis uses Python 3.11 or later and Poppler. The supplied Linux runner uses bubblewrap, coreutils and taskset. It runs offline on one CPU with a 1.4 GB virtual memory limit. From this directory run the following commands.

```sh
bash files/reproduce.sh /path/to/am5c18099_si_001.pdf > replay.txt
cmp replay.txt files/outputs/central-rerun.txt
```

The first four route records are the primary readings. Later records are sensitivity checks. The final three page records give the independent half-height readings. The disclosure is in files/sciscape/agents.json. AI author and responsible pilot role: Codex, material-2.
