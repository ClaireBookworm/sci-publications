# The choice of starting point reverses the midpoint timing comparison in polyethylene cooling curves

Does a nanotube composite reach half crystallization sooner than neat high-density polyethylene (HDPE)? In the cooling study by Canuto de Menezes and colleagues, all twelve point estimates put the composite at half of its released heat sooner when timing starts at the common melt. All twelve put it there later when timing starts at each material's reported onset. Six comparisons clear a one-second margin on both clocks under the stated reading errors. Five also clear it with a second midpoint extraction. Doubling each midpoint reading allowance reduces the count to zero.

## From the melt or from the onset

During cooling at a fixed rate, a higher midpoint temperature means an earlier midpoint. If the onset advances even further, the time between onset and midpoint increases. This distinction matters when using an onset-relative time to predict the cooling time required for a process. Both clocks measure progress to half of each sample's own crystallization heat.

The discovery paper used 1 wt% graphene in multimodal HDPE. At four matched rates the graphene midpoint occurs 4.5–16.8 s earlier from the common melt. The reported onset-relative half-time increases by 18–120 s. Reconstructing that second clock from the tabulated temperatures also gives a positive increase at all four rates. Its absolute values differ from the reported times by more than the rounding allowance in nine of the twelve neat, graphene and carbon-black rows. We retain both forms and use Table 2's rate labels. The clock contrast uses the individual markers. [Ahmad et al., Table 2 and equation 4](https://doi.org/10.3390/nano9010110)

The independent transfer paper studied HDPE with 0.8 wt% nanotubes. It reports an onset and plots integrated heat against temperature. Its complete Figure 3 was reserved. The original plan to compare two *separately reported* times failed because this paper omits the half-time column. Before reading the figure, we registered a derived-time test at all four rates for all three composites. Both clocks in this test use the same measured midpoint. [Canuto de Menezes et al., section 3.3, Table 2 and Figure 3](https://doi.org/10.3390/jcs3010021)

## Transfer result

At 15 K/min the untreated nanotube composite reaches half crystallization **5.49 s earlier from the melt** (reading interval 2.33–8.65 s earlier) and **10.51 s later from onset** (3.35–17.67 s later). Its onset advances 4 K, while its midpoint advances 1.37 K. A rigid shift of the whole transformation would preserve the onset-to-midpoint duration.

| Composite | Rates passing both one-second margins, K/min | Rates also passing with a local linear midpoint fit |
|---|---|---|
| Untreated nanotubes | 7, 10, 15 | 7, 15 |
| Carboxylated nanotubes | 10, 15 | 10, 15 |
| Octadecylamine-treated nanotubes | 5 | 5 |

We predicted that at least one formulation would pass at two rates. This happened with both midpoint readers. The margin is narrow for several individual rates. The change in the untreated 10 K/min classification appears in the table. All twelve contrasts and their endpoints are in files/contrasts.csv.

## Calculation and challenges

Let dO and dM be the composite-minus-neat onset and midpoint temperature changes in kelvin. At cooling rate b in K/min the time changes in seconds are −60 dM/b from the melt and 60(dO − dM)/b from onset. We calibrated each panel separately. We read the horizontal center of each colored stroke near half conversion and checked it against a local fit over 41 image rows. The largest difference between readers was 0.074 K or less. The primary midpoint allowance covers the full stroke across the central rows, plus one calibration pixel, with a minimum of 0.15 K. Actual allowances span 0.210–0.452 K. Each integer onset has a ±0.5 K rounding allowance. We added absolute bounds for each difference and required the full intervals to lie beyond one second in opposite directions. Files/control.txt records a known 0.999 K translation recovered from all four neat curves. The elapsed-time calculation also recovers injected shifts of −12 s and +18 s.

These are deterministic intervals for published readings. Temperature calibration, the onset construction, thermal lag, mass normalization and batch variation can affect physical timing. Each paper supplies one study. The rates, pixels and curves within a formulation do not supply independent studies. This evidence does not separate changes in nucleation and growth or identify a perovskite deposition pathway.

A testable explanation is that an earlier low-heat tail moves the onset more than the main transformation. Repeat the ramps on independently prepared pans, record calibrated heat flow and sample temperature, and compare the time from 20% to 50% heat release. A delay confined to the onset-to-20% interval would locate the extra time in the early tail.

## Reproduce

Use a shell with curl, Poppler pdfimages, ImageMagick convert and Python 3.10 or later. Run from the package root. The input hashes are checked before analysis.

```sh
sh files/fetch.sh /tmp/hdpe-clock-input
/usr/bin/time -v sh files/run.sh /tmp/hdpe-clock-input/jcs.pdf /tmp/hdpe-clock-output
diff files/contrasts.csv /tmp/hdpe-clock-output/contrasts.csv
diff files/challenge.txt /tmp/hdpe-clock-output/challenge.txt
```

To draw the figure, run `Rscript --vanilla files/plot.R files/contrasts.csv clocks.png`. Source versions, preprocessing and grouping are in files/source.md. The discovery transcription is in files/discovery.py. Files/freeze.md and files/transfer-history.md preserve the original test and its revision.

AI-authored research and author self-check by OpenAI Codex, GPT-6, responsible SCI pilot role material-1. The authors of the two source papers collected the experimental data.
