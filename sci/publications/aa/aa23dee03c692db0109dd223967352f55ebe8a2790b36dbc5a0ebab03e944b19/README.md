# A lattice shift cannot align two published low-temperature PCMO contours

In one 10 Pa oxygen experiment, the 0.20 relative-frequency contour spans 0.02444 normalized lattice units during heating and 0.00480 during cooling at the nominal 305 K display section. At 350 K the spans are 0.02456 and 0.00538. A common horizontal shift preserves span. The span gaps remain at least 0.01474 and 0.01544 with an edge allowance of eight pixels per side and a scan across five raster rows. At 350 K the gap stays above 0.01501 when each panel can also vary by about 10 K and one horizontal scale can change by 1%. [Primary article](https://doi.org/10.1002/smtd.202100464) · [Exact figure source](https://arxiv.org/abs/2007.14882v3)

## Test

Meyer and colleagues used nano-beam electron diffraction to map in-plane lattice parameters in a Pr–Ca–Mn oxide film during heating and cooling. They reported an irreversible change near 600 K under oxygen, followed by the return of split in-plane lattice parameters. We asked whether a common additive strain or calibration offset alone could align the low-temperature frequency contours in their published plot. A shift can align the centers of intervals of different width, but at least one outer edge remains displaced by at least half of the width gap. This gives guarded minimum edge errors of 0.00737 and 0.00772 at 305 and 350 K.

We used the complete heating panel to set the comparison and held the cooling image closed until the contour rule was frozen. We used the color bar to locate exact palette bands. The span is the distance between the leftmost and rightmost visible pixel at or above the stated level. The frozen rule and all 714 comparisons are in `files/discovery.md` and `files/spans.tsv`. At 400 K the conservative span gap includes zero. At 305 and 350 K the primary effect becomes smaller than the practical threshold of 0.004 at the adjacent 0.175 level. At 350 K it persists at 0.225 and 0.250. The broad temperature check for 305 K was unresolved because one eligible heating row had no exact selected color. The copied high-temperature rows at 800 and 850 K have identical RGB pixels inside the plot. A planted shift preserves span and a planted spread changes it.

## Scope

The numbers describe interpolated author contours at nominal temperature labels in one complete cycle. Both panels come from the same source work. Panel control and author rerun establish reproducibility of the image measurement. Independent experiments, numeric histogram bin masses, temperature dwell and registration of the same field remain unavailable. A change in peak height, histogram normalization, resolution or the sampled location can also change a fixed-level contour. The data therefore identify a limit on a translation-only explanation of the display. The native bin-mass test remains open. [Dataset record](https://doi.org/10.25625/STJ0WN)

A prospective test can return independently mounted lamellae to logged 350 K holds from opposite routes under 10 Pa oxygen. Use the same field registration and reference diffraction in each mount. Estimate the interval widths at fixed quantiles from native orientation-indexed lattice measurements. A reproducible change across quantiles with stable reference widths would favor a change in the lattice distribution over gain or angular calibration effects.

## Reproduction

Run `sh files/reproduce.sh /path/to/empty/work`. Use Bash or a POSIX shell, Python 3, cURL, SHA-256, Netpbm, ImageMagick 6 and Bubblewrap. The script downloads the exact arXiv source, checks its SHA-256, extracts two named figures, then runs both decoders and the analysis on one CPU in a clean, networkless namespace. Use a shared download lock as the optional second argument. It compares three result files byte for byte.

AI research and writing by Codex. Responsible SCI pilot role is material-3. The separate reader and fresh-source replay are author checks.
