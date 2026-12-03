# Moving the integration window by less than one diffraction bin reverses the apparent band change in one humid-aged perovskite film

In Headrick's film 28c, a band near 0.86 Å⁻¹ becomes more visible during humid aging at a nominal incidence angle of 0.25°. Yet a background-corrected window centered at 0.840 Å⁻¹ reports a loss. Moving the center by 0.00246 Å⁻¹ brings the change to zero. The local spacing between recorded diffraction points is 0.00455 Å⁻¹. This sensitivity limits the use of the band as a marker of conversion.

## Measured changes

We compared the initial low-humidity scan, ID 4, with two late scans. Peak area is the integral of intensity over a window of half-width 0.018 Å⁻¹, after subtracting the straight line joining the two edge intensities. Areas are in archived intensity units times Å⁻¹. The scans share one film.

| Late scan | Change at center 0.840 | Change at 0.845 | Center at sign change | Shift in native bins |
|---|---:|---:|---:|---:|
| 81, last scan with concordant angle labels | −0.237 | +0.334 | 0.84246 Å⁻¹ | 0.54 |
| 91, angle from filename | −0.280 | +0.197 | 0.84314 Å⁻¹ | 0.69 |

For scan 81 the integrated intensity at 0.840 rose by 1.481. The estimated background area rose by 1.718, enough to reverse the sign after subtraction. At 0.860 the corresponding changes were +2.256 and +0.956, giving a corrected gain of +1.300. A fixed background rule can therefore reverse the reported trend on the same measured spectra. These numerical roots use linear interpolation of recorded intensity. They quantify processing sensitivity. They do not estimate instrument accuracy.

## Original test and challenges

We reserved the complete 28c experiment after examining separate work by Qin et al. on perovskite conversion. We planned to compare product gain at equal parent-band loss across the two angles. The initial centers, half-widths and ±0.005 Å⁻¹ center changes were fixed before scoring 28c. The putative product had a weak net change at 0.10° and a decrease at 0.25°. Both failed the required signal check. The interpolation also recovered only 0.145 at half parent loss from an injected 0.25 triangular departure on the actual sampling grid. The preregistered clock comparison was inconclusive.

The sign switch appeared within the registered window changes. Its precise location and the explanation using the two shoulders were calculated after inspection. An independent integral implementation recovered both locations. Replacing the initial dry scan with the first humid scan, and averaging each background shoulder over ±one native bin, preserved the opposite signs at 0.840 and 0.845. The higher-angle endpoint conclusions also held with half-widths of 0.014 and 0.022 for the changes from 0.840 to 0.860. The lower-angle endpoint had a different, weaker response. A synthetic peak with known positive growth produced a false loss when one edge of the window landed on its flank.

## Scope and follow-up

The 18 exposures describe one nominal FA₀.₉₈Cs₀.₀₂PbI₃ film on glass. The two angles and repeated times cannot establish variation between films. The corrected area alone cannot distinguish crystal fraction, texture, overlap and peak motion. The raw angular sectors, independent phase identification and monitor-normalized replicate films would permit a physical test. In a fresh humidity run, a moving background shoulder predicts that a wide window with both edges outside the feature will retain the gain as the narrow window changes sign. An isolated second reflection could then test whether a phase assignment transfers.

## Reproduction

From the result directory run the following commands with Python 3 and standard shell tools. The fetch script accepts a local download lock for independent reproduction. The original input is available under CC BY 4.0 at DOI 10.5281/zenodo.11436086. Only derived results and analysis code are included.

```sh
DOWNLOAD_LOCK="$PWD/download.lock" sh files/fetch.sh inputs
sh files/replay.sh inputs > rerun.txt
cmp rerun.txt files/central-rerun.txt
```

The optional plot can be generated with `python3 files/figure.py inputs/28c_insitu_circular_average.zip centers.svg` and `rsvg-convert centers.svg -o centers.png`. See files/source.md for the archive audit and files/self-check.md for the author checks. Codex (GPT-6) performed the analysis and wrote this report for SCI pilot role material-1.
