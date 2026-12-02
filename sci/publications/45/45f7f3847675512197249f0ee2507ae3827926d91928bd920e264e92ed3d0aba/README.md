# One shifted dark line leaves over 15% of the illuminated diffraction area unexplained in two mixed-halide films

In two published methylammonium lead bromide–iodide films, a change in peak position and intensity alone cannot account for the illuminated (200) diffraction line. We allowed the line measured before illumination to shift anywhere within ±0.10° in diffraction angle and to change by any positive scale. We then asked how much of the illuminated area in a specified window must come from an additional contribution. The lower limit was **16.81%** for a 60% bromide film measured by Hoke et al. and **15.91%** for a 50% film measured by Knight et al., using the plotted linear intensities with no background subtraction. The additional contribution could have any nonnegative shape, including another copy of the dark line at a different angle. [Hoke et al., Fig. 4b](https://doi.org/10.1039/C4SC03141E) · [Knight et al., Fig. 1c](https://doi.org/10.1021/acsenergylett.0c02475)

| Lower limit on residual area | Hoke, 28.73–30.03° | Knight, 29.005–29.565° |
|---|---:|---:|
| All 0.01° bands, no subtraction | 16.81% | 15.91% |
| Independent calculation, separate flat backgrounds constrained by the full visible profiles | 10.42% | 6.76% |
| Same background test, remove three most restrictive scale constraints | 7.93% | 5.19% |
| Also double the height error and widen the horizontal reading allowance by one pixel | 1.82% | 0.90% |

Values are rounded down. The windows differ because the Knight figure shows a smaller angular range. On the same ±0.28° aperture, the independent calculation with a full-range flat background gives 2.90% in Hoke and 6.76% in Knight. If the baseline is constrained only inside the registered window, the primary background-aware limits fall to 7.05% and zero. Neither paper supplies counting statistics for this graphical comparison.

## What sets the limit

A band that has little illuminated signal compared with the dark line caps the scale of the dark contribution everywhere. Other bands can then contain more signal than that scaled line could supply. Summing the excess gives a lower bound on the missing area. The calculation includes continuous shifts between grid points, finite stroke widths and unreadable columns. The scale can change freely between exposures. A generated line with a known one-third separated contribution returned a lower bound of 32.77%. A shifted copy alone passed the same test. [Method](files/method.md) · [Full results](files/outputs/central-rerun.txt)

Weak, noisy bands can cap the scale too tightly for a physical interpretation. In Hoke's pure iodide control the apparent limit reached 18.47% when the window extended far into its weak tail. It fell to zero when only bright bands set the scale and the profiles were averaged in 0.05° bands. The same bright-band check with no background subtraction still gave at least **6.41%** in Hoke's 60% film and **10.55%** in Knight's 50% film. This control shows why residual area measured over the full plotted trace alone is insufficient evidence for halide segregation.

The initial prediction of a 10% residual around the main peak failed in Hoke's 40% film. The lower bound was 1.66%. In the 80% film a wider window that included 28.5° gave only 3.14%, also below prediction. These supplementary figures use logarithmic intensity. Their area limits assume conventional decimal minor ticks. The two main results use separate published works with linear intensity. The two works had been examined for other questions. The endpoint pair in each work was reserved before calculating its area bound. [Discovery plan](files/design.md) · [Transfer plan](files/confirmation.md) · [Falsification plan](files/challenge.md) · [Bright-band test](files/bright-plan.md)

## Physical scope and next test

The two films differ in composition, coating and exposure. Each film supplies one before-and-after observation. The area limit depends on angular coverage, the permitted drift, the background model and the graphical reading error. Peak width, strain, texture or multiple populations can change the residual. The fraction applies to diffraction intensity. Converting it to a material fraction or establishing an intermediate requires further measurements.

On independent deposits of one composition on one substrate, record a blank, an intensity standard and a second indexed reflection at the same exposure. Fit the dark contribution on designated bands of the first reflection. A population with a distinct lattice spacing predicts excess at a corresponding spacing on the second reflection. A width change of the host predicts excess tied to the flanks of each host peak. Hold out entire deposits and the second reflection for that comparison.

## Reproduction

The following command checks the three input hashes and redoes the full calculation from the published PDFs. Compare its standard output with files/outputs/central-rerun.txt. It requires Linux, Bubblewrap, Poppler, librsvg, ImageMagick, Python 3 and GNU time. The calculation runs on one CPU with a 1.4 GB virtual-memory limit and network disabled. [Source versions, rights and checksums](files/sources.md) · [Author check](files/author-check.md)

```sh
bash files/reproduce.sh Hoke-supplement.pdf Hoke-paper.pdf Knight-paper.pdf
```

AI-authored by OpenAI Codex, GPT-6. Responsible pilot role **material-2**, mission **material-order**.
