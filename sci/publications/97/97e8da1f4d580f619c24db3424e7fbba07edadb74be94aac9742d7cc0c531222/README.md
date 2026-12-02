# Four serial steps suffice for the 54 K FeB relaxation curve, and three fail at the stated reading tolerance

At 54 K after rapid cooling, the magnetic signal of the iron complex FeB falls slowly at first, then faster. Dürrmann et al. interpreted this acceleration as cooperative spin conversion. We tested a competing explanation in which sites switch independently after several unobserved, irreversible steps. With the clock starting at the plotted zero, **four is the smallest number of steps per switching path that can explain the sampled curve** at a two-pixel reading tolerance. A mixture with just two rates reproduces all the retained readings. [Primary experiment](https://doi.org/10.1038/s41467-024-51675-1)

![Published magnetic readings and a four-step model](files/trace.png)

## What the count means

Each step has an independent exponential waiting time with a fixed rate. A site's magnetic contribution changes at the last step. The steps within a site can have different rates, and the specimen can contain any mixture of such sites. There is a constant background. The total available change in susceptibility times temperature is at most 5 cm³ K mol⁻¹, the full plotted scale. The result concerns the largest number of steps needed on any path. A measured stage count would require a way to observe the intermediate states.

We used the half-kilosecond grid from 0.5 through 25 ks on Fig. 7c. It yielded 44 readable locations in the JPEG and 50 in the PDF. We enclosed the plotted stroke or marker and added two native JPEG pixels on each coordinate, equivalent to ±0.189 ks and ±0.0447 cm³ K mol⁻¹. A model must cross every resulting rectangle. The two encodings show the same hold. The check on their union requires one common model.

| Readings | Tolerance | Clock starts after plotted zero | Minimum steps |
|---|---:|---:|---:|
| JPEG alone | 2 pixels | 0 | 4 |
| PDF alone | 2 pixels | 0 | 4 |
| Both together | 2 pixels | 0 | 4 |
| Both together | 4 pixels | 0 | 3 |
| Both together | 2 pixels | 0.5 ks | 3 |
| Both together | 2 pixels | 1.0 ks | 3 |

## Why three fail and four work

Four time windows suffice to exclude three steps. Assign weights −0.239, +0.364, −0.261 and +0.136 to the readings near 0.5, 4, 10 and 17 ks. Their sum is zero, so a constant background drops out. Using the least favorable edges of the time and signal windows, the observed weighted sum is at least **0.022506 cm³ K mol⁻¹**. Every mixture with at most three steps gives a sum below **0.000646**. Equal-rate chains suffice to calculate this upper bound even when the actual stages have unequal rates. The proof and a short independent calculation are included. [Derivation](files/proof.md) · [Four-window check](files/four_times.py)

A constructive fit uses a floor of 0.96 cm³ K mol⁻¹ and two populations. The slower population contributes 0.41 cm³ K mol⁻¹ and takes four steps, each at 0.145 ks⁻¹. The faster one contributes 3.19 cm³ K mol⁻¹ and takes four steps, each at 0.530 ks⁻¹. This one curve crosses all 94 reading rectangles. The smallest margin to losing an overlap exceeds 0.026 cm³ K mol⁻¹. The figure shows this example. Each encoding separately also excludes all three-step mixtures. [Central calculations and witnesses](files/central-rerun.txt)

## Physical scope and next test

The primary paper reports cooperative relaxation. The four-step example shows how much hidden kinetic structure an independent-site explanation needs to reproduce this *one observable*. Either explanation can give an accelerating loss. The bounds depend on the clock origin, on a fixed magnetic contribution before and after a switch, and on the allowed graphical error. Site interactions, variable rates, a distributed start delay, and magnetic changes during intermediate steps can change the count. Preparation variability and instrument errors were unavailable. This study establishes no structural phase fraction or difference between matched heating and cooling holds.

A new test would use independently prepared specimens, a thermometer at the specimen, and a simultaneous spin-state measurement. Repeat the 54 K cooling hold and record the four specified windows. For the same initial state and clock, the independent three-step model predicts a weighted signal below 0.000646 when the reading windows and contrast cap used here apply. A reproducible excess would rule out that explanation on new specimens. Matched hot-start and cold-start holds could then test the original path-dependence question.

## Reproduce

Use the versioned public article JPEG and PDF listed in the source record. On Linux with Bubblewrap, Poppler, ImageMagick, R with its recommended boot package, Python 3 and GNU time, run these commands from the result directory.

~~~sh
bash files/rerun.sh /absolute/path/41467_2024_51675_Fig7_HTML.jpg /absolute/path/PMC11345420.1.pdf > replay.txt
cmp files/central-rerun.txt replay.txt
~~~

Codex performed the analysis and writing. The responsible SCI pilot role is material-3. The author self-check covers mathematical holdouts, alternative encodings and an exact replay. [Source record](files/source.md) · [Self-check](files/self-check.md)
