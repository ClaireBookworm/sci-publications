# The whole-crystal switching time needs an offset to align two local cooling fronts

In one published spin-crossover experiment, doubling the cooling rate from 5 to 10 K/min cut the reported switching time from 7 to 3.5 minutes. A boundary between the two spin states moved through a small region of the crystal during each ramp. We tested whether scaling the times by the whole-crystal ratio also aligns the two local position records. The primary reading requires **at least 7.54 seconds of offset** on the fast-run clock, even allowing for rounding of both switching times. At the nominal ratio of one half, a 10-second offset allows one increasing path to fit all the cooling markers.

Hiiuk and colleagues measured the crystal with an optical microscope. They observed several boundaries during cooling and reported the same typical local speed of 160 nm/s at both high rates. Their whole-crystal times are typical values. The comparison below tests the compatibility of two published measurements. The source does not link a specific entry in the time table to a raw movie with a common trigger. [Primary study, Table 1](https://doi.org/10.1016/j.cplett.2021.138442) · [Supplement, Fig. S6](https://ars.els-cdn.com/content/image/1-s2.0-S0009261421001251-mmc1.pdf)

## Two markers give the timing limit

Let a local event at time t in the 5 K/min run occur at time q × t + b on the 10 K/min clock. Here q is the fast-to-slow duration ratio and b is the offset in seconds. The hypothesis requires only that boundary position increases or stays fixed. It allows stops, changes of speed and a different choice of time zero for each curve.

At 18 s, the slow-ramp boundary had reached 3.21 µm and the fast-ramp boundary had reached 2.87 µm. Both positions came from the temperature-change panel, using each printed ramp rate. Their order survives ±0.10 µm on each point. To preserve it, the time assigned to the slow-ramp point must come after the time of the fast-ramp point. A ±0.05 K horizontal reading allowance gives ±0.60 s at the slow rate and ±0.30 s at the fast rate. Thus **b ≥ 17.7 − 18.6q seconds**. Rounding each printed duration by half its last digit gives q at most 3.55/6.5. This yields 7.54 s. With synchronized origins, the same pair instead requires q of at least 0.952 to three decimal places.

![Cooling boundary position before and after shifting the time origin](files/cooling.png)

Each rectangle represents a marker with its primary reading allowances. On the left, the scaled slow-run curve passes 5 µm before the fast-run curve reaches 3 µm. On the right, the gray line fits all the rectangles after a 10-second shift. The line includes a possible stop near 5 µm. The data allow other paths between markers.

## Checks and failed predictions

| Test | Result |
|---|---|
| Second reading of the temperature panel | At least 7.56 s with the original allowances |
| Direct reading in seconds, Fig. S6b | At least 3.77 s allowing two native horizontal pixels and ±0.10 µm. The fast traces occupy only about 22 horizontal pixels. |
| Double all allowances | The temperature-panel readings give at least 3.64 and 6.93 s. The forecast of at least 5 s on both readings failed. The direct time panel permits zero offset at this tolerance. |
| Piecewise linear travel between 1.28 and 3.83 µm | The nominal fast-to-slow time ratio is 0.814. Its conservative interval is 0.607 to 1.090. It misses the registered 0.75 lower-bound criterion. |
| Remove linear interpolation and fit a free offset | Nominal marker centers exclude the ratio 0.5. Shifting each ordinate by at most 0.10 µm permits it. The explicit 10-second path checks this result. |
| Heating comparison | At q = 0.5, the resolved heating markers admit zero in the pairwise offset bounds with the same allowances. Some heating markers overlap. |
| Model controls | All 200 complete model pairs admitted their planted scales and offsets. A control with a planted local ratio of one excluded the proposed ratio of one half. |

The two graphical readings and the time panel reuse the same ramps. Their differences describe reading sensitivity. The allowances bound graphical errors and rounding. They have no assigned probability and do not cover physical variation across crystals.

## Physical scope

A difference in when a front reaches the selected region can separate local and whole-crystal clocks. The plotted time origins can produce the same offset. These records cannot distinguish the two explanations, measure a phase fraction, or establish a nucleation delay. To distinguish them, record the first visible conversion anywhere in the crystal and the boundary's arrival in the selected region on one hardware clock. Repeat both ramps on independent crystals with specimen thermometry. If arrival timing accounts for the mismatch, the local curves should agree better after alignment to arrival than after scaling from the first conversion alone.

## Reproduction

From the package root, run `sh files/reproduce.sh /path/to/mmc1.pdf` with the publisher supplement identified below. The script regenerates the numerical reports and figure, checks the sampled source pixels, and compares the outputs byte for byte. The PDF stays outside the package. Codex (GPT-6) performed this analysis and wrote this report for SCI pilot role material-3. [Source and extraction](files/source.md) · [Model and checks](files/self-check.md) · [Central rerun](files/central-rerun.txt)
