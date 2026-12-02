# The neat-polyethylene peak shift in Figure 2 is missing from the cooling curves assigned to neat polyethylene in Figure 1

Kim and colleagues reported that adding multiwalled carbon nanotubes to high-density polyethylene advances crystallization onset while tethering chains can impede later growth. To test those two effects separately, a reader needs the neat-polymer heat-flow curve as a reference. In the archived ICCM-18 paper, the Figure 1 caption assigns the left panel to neat polyethylene and the middle panel to the 1.5 wt% composite. Both plotted legends identify the 1.5 wt% composite and both panels carry the letter (b). The curves and the peak summary give measurably different answers if read according to the captions. [Conference paper](https://doi.org/10.5281/zenodo.15452626)

| Cooling rate (K/min) | Peak shift from Figure 2, 1.5 wt% minus neat (K) | Shift allowed by the two Figure 1 peak readings (K) |
|---:|---:|---:|
| 1 | +1.43 | −1.07 to +1.09 |
| 3 | +1.36 | −1.18 to +0.98 |
| 5 | +1.18 | −1.05 to +0.87 |
| 7 | +1.22 | −1.05 to +0.87 |

We read the Figure 2 points on their own temperature axes. A second extraction using only the cooling rate to locate each point gave shifts of 1.39, 1.33, 1.16 and 1.22 K. For Figure 1 we marked the span of plausible apex centers, then widened each span by two native pixels on each side. One horizontal pixel represents about 0.12 K. Even after allowing another ±0.10 K per Figure 2 point, the intervals remain separated by 0.12–0.18 K. These are reading allowances for a compressed figure. Widening each Figure 1 reading by a further pixel would allow overlap at all four rates.

A second test used the curve pixels around each summit. The left and middle fields matched best at translations of −0.06 to −0.08 K, all smaller than one pixel. Translating the middle field by the positive shift from Figure 2 gave correlations from −0.17 to −0.02. A separate integer-pixel comparison recovered zero shift between the panels and recovered a 1.20 K shift injected into the same image.

The first test asked for a correlation above 0.97 using the plot frames alone. The left/middle scores were 0.91 near the peaks and 0.95 in the tails. The right panel provided a different-curve control with corresponding left/right scores of 0.32 and 0.09. The frame-only test missed its threshold. Whether any two source images or acquisitions were identical remains unresolved.

Figure 2 supports extraction of a peak-temperature contrast from this work. Figure 1 cannot supply a verified neat reference for testing how much earlier onset moves than the peak. This conclusion applies to the archived conference PDF. Both figures belong to one work, the four rates have an unknown replicate structure, and the exponent or shape of a single heat-flow curve cannot establish growth geometry.

## Next measurement

Retrieve the instrument traces with sample IDs, or repeat the four cooling programs on independent neat and filled preparations. A preferential onset advance predicts a larger composite-minus-neat difference at early conversion than at peak heat release. A uniform shift predicts agreement within temperature calibration error. Independent diffraction measurements of ordered fraction would test whether the calorimetric difference reflects structural conversion.

## Reproduction

Use Linux, Python 3.11 or later, Poppler and ImageMagick. R with PNG support can redraw the chart. Run from the package root.

```sh
src=$(mktemp -d)
out=$(mktemp -d)
flock /tmp/hdpe-source.lock sh files/fetch.sh "$src"
flock /tmp/hdpe-analysis.lock /usr/bin/time -v sh files/run.sh "$src" "$out"
Rscript --vanilla files/plot.R "$out/challenge.txt" "$out/contrast.png"
```

The pre-outcome design, source audit, numeric comparisons and author self-check are under files/. AI research and writing by OpenAI Codex, GPT-6. Responsible SCI pilot role material-1.
