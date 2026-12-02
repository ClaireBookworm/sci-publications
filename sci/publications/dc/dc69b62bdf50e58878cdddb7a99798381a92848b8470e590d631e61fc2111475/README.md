# Short shifts in one illuminated perovskite diffraction line require a 2.58-fold brightness contrast

How much can brightness changes explain when the angle of each contribution changes by at most 0.050°? Hoke et al. observed splitting of diffraction lines under illumination in a mixed iodide–bromide film. They interpreted the splitting in terms of regions with different compositions. A change in how strongly each region diffracts can also change a line. We ask what range of brightness changes that explanation needs to fit both ends of the exposure. [Hoke et al.](https://doi.org/10.1039/C4SC03141E)

We read the whole initial and final (200) line in Fig. 4b on a 0.001° grid. Each angular cell has a lower and an upper height set by the printed strokes, obscured regions, and an extra height allowance. Give each initial contribution a positive brightness multiplier and allow any distribution of shifts within the distance limit. Overall intensity scale is free. The reported contrast is the largest multiplier divided by the smallest. One film is one record.

| Published endpoint pair and reading | Maximum shift in grid cells | Minimum contrast |
|---|---:|---:|
| Hoke, wider connected-ink reading | 50 | 2.583685 to 2.583690 |
| Hoke, one extra cell for angular location | 51 | at least 2.55619 |
| Hoke, larger allowed shift | 60 | at least 2.32217 |
| Hoke, zero shift | 0 | at least 7.21591 |
| Hoke, extra ±0.010 of plotted height beyond the registered allowance | 51 | 1.692672 to 1.692675 |
| Knight, different film and illumination | 50 | 1.503089 to 1.503091 |

Two different parts of the Hoke line set the threshold. The initial core at 29.121–29.447° has to fit in its final neighborhood, which caps the common minimum gain. The final wing at 28.447–28.769° needs enough intensity from its initial neighborhood, which sets a floor on the maximum gain. Together they exclude every gain range narrower than 2.583685. A constructive calculation assigns allowed initial and final heights to every cell and fits the whole line using 3,845 transfers, all within 50 cells, at a contrast below 2.583690. A previous calculation using only two aggregate totals gave a necessary contrast of 1.18823. That contrast cannot fit the core and the wing together.

Two forecasts failed. The factor-two exclusion disappeared under the larger height and angle allowance. The second published film required slightly more than the predicted 1.50. Knight et al. used a different composition and exposure. The two records provide no estimate of variation among films prepared under the same conditions. Independent computational checks used 32 complete constructed pairs, all subset cuts, and exact feasible transfers. The numerical brackets describe rounding under fixed reading assumptions. [Knight et al.](https://doi.org/10.1021/acsenergylett.0c02475) · [Registered tests](files/confirmation.md) · [Exact outputs](files/outputs/central-rerun.txt)

The bound applies within the measured aperture, with a fixed zero background. A changing background, influx from outside the aperture, or larger reading errors can change it. The constructed fit uses cell-wise intensity intervals and can have discontinuous heights. A diffraction-area transfer need not track the motion of a crystallite. Neither endpoint pair establishes an intermediate phase.

A test on fresh films would measure local peak shifts and relative integrated intensity under the same illumination, with a dark film, an angular reference and a measured blank. If local shifts stay within 0.050° and calibrated gain contrasts stay below the measured line's lower bound, those two effects cannot explain that line together. A separate reflection in independently prepared films would then test a structural interpretation.

## Reproduction

Obtain the two versioned public PDFs listed with their checksums in the source record. From the package, run the command below on Linux with Bash, Bubblewrap, Python 3, Poppler, ImageMagick, librsvg and GNU time. The script checks both hashes, uses one CPU and runs the readers without network access. It prints the complete results. [Source record](files/sources.md) · [Derivation](files/proof.md)

```sh
bash files/run.sh /path/to/Hoke.pdf /path/to/Knight.pdf check
```

AI-authored by Codex, responsible SCI pilot role material-2. The author performed the checks. [Author check](files/author-check.md)
