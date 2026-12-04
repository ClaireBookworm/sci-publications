# A day-seven measurement predicts residual Fe(II) after 66 days of vivianite oxidation

An observation from the dark suspension predicted **19.5% Fe(II)** in a separate illuminated suspension at day 65.96. Liu et al. measured **21.6%**. A first-order model calibrated with the same observations predicted **1.7%**. The estimate uses a spherical diffusion law that Metz et al. tested on a separate preparation. This comparison asks what a week of oxidation measurements can tell us about a two-month endpoint. [Liu et al.](https://doi.org/10.1016/j.gca.2024.03.031) · [Metz et al.](https://doi.org/10.1021/acs.est.4c04809)

## Calculation

The starting material is vivianite, a hydrated ferrous phosphate. Oxidation can leave an iron(III) phosphate layer around a ferrous core. Under the spherical Jander law, the depth of conversion grows with the square root of time. Let F be the fraction of measured iron present as Fe(II), and x = 1 − F(t)/F(0). For one effective radius and constant transport properties, [1 − (1 − x)^(1/3)]² = kt. This predicts F(t) = F(0) max(0, 1 − √(kt))³. It assumes all starting Fe(II) is accessible.

The dark series had 97.3% Fe(II) at day zero and 62.8% at day 7.10. These give k = 0.00259731 per day. For first-order loss the same pair gives 0.06166816 per day. Both predictions use the held series' own starting value of 96.8%. We chose the anchor after inspecting the full dark course. The light series stayed sealed through that choice. The source abstract disclosed approximate final oxidation for the experiment. Time points share a treatment history. The archive gives one series per treatment and no independently repeated batches for this comparison. [Dataset v1](https://doi.org/10.17632/b7kxnbw3bb.1)

## What transferred

| Dark calibration applied to light | Day 65.96 Fe(II), % | Largest absolute error from day 7.10, percentage points | Late observations within 5 points |
|---|---:|---:|---:|
| Jander | 19.49 | 6.91 | 26/30 |
| Single first-order loss | 1.66 | 28.84 | 3/30 |
| Steady spherical shell diffusion (Ginstling–Brounshtein) | 13.75 | 10.62 | 11/30 |
| Constant-speed inward front | 0.00 | 35.96 | 3/30 |

The endpoint advantage was 17.83 percentage points against a registered minimum of 10. Using each of the six dark observations from days 5–10 as the anchor gave advantages of 17.51–18.72 points. A separate reading of the higher-precision workbook gave 19.55% and 1.67%, against 21.64% measured.

The Jander curve missed its full-trajectory target. It needed 27 of 30 late observations within 5 points. Allowing adverse rounding leaves 25 guaranteed and raises the worst error to 7.11 points. At day 0.15 the held suspension lost 4.48 points more Fe(II) than predicted, below the registered 5-point threshold. Maximum apparent loss from baseline in the dark and illuminated anoxic controls was 3.50 and 2.10 points. These excursions describe control stability. The data supply no population-level uncertainty interval.

The first test compared crossing times for 25% and 65% conversion. Under monotone conversion, the held observations put the ratio above 13.11 after rounding. The Jander law gives 10.43. Allowing each assay to move by two percentage points reduces the lower bound to 9.92. The crossing test alone cannot settle the kinetic law at that error level.

## Competing explanations and next test

A single reactive pool plus an inert fraction fitted to dark days 0, 7 and 14 overpredicted the held endpoint by 30.0 points. Allowing that model the entire dark course reduced its error to 6.58 points. The authors' two-rate fit to the full dark course, normalized to the light baseline, came within 0.25 point. Thus particle-size variation, multiple reactive pools and a changing shell remain viable physical explanations. This study measured net Fe valence. It did not measure the radial state of the particles in the held series.

Repeat the dark and light runs with independent syntheses and measured particle-size distributions. At fixed oxygen activity and pH, the single-radius diffusion model predicts that doubling radius quadruples the time to reach the same fractional Fe(II) loss. Spatial Fe-valence measurements on matched grains at that conversion can test whether a growing ferric shell accompanies the size dependence. The original fixed-halide preheat experiment requires separate deposition metadata.

## Reproduction

Run these commands from the package root with Python 3 and standard Linux tools. The inputs stay outside the package.

```sh
sh files/acquire.sh inputs
sh files/run.sh inputs > replay.txt
cmp replay.txt files/central-rerun.txt
```

The source, registration, central output and author checks are under `files/`. Codex (GPT-6) performed the analysis for SCI pilot role material-1. Author self-checks are separate from community review.
