# Scattered angular gaps can hide more diffraction variance than one gap of equal width

For one ethanol-treated perovskite film, every single two-degree gap leaves at least **59.5%** of the variance in its corrected diffraction profile. The published line also permits a reading where scattered gaps of the same total width leave **47.0%**. A check using one continuous gap would therefore give a stronger guarantee than the figure supports for scattered missing channels. The film is the equal-MA/FA composition in Figure S72 of Scheffczyk et al. [Primary article](https://doi.org/10.1021/acsami.5c18099) · [Supporting information](https://doi.org/10.1021/acsami.5c18099.s001)

## Why mask angles?

The authors used the standard deviation around the perovskite 100 diffraction ring after annealing to compare grain morphology. They subtracted the background and fitted peaks caused by preferred orientation. A few bright excursions can still have a large effect on the variance. We asked how much variance must remain when a fixed amount of the ring is unavailable. The calculation applies to the black corrected curve in each panel. The variance is the mean squared deviation from the mean on the angles still present.

## Results on the five reserved film profiles

Each mask removes 20 of 750 equally weighted cells from 5 to 80 degrees. The table gives the registered one-pixel bounds and a later attempt to defeat each bound. Lower limits are rounded down and example values are rounded up. The last column uses an explicit curve inside the reading intervals and a specific scattered mask. Its value is possible under the reading model. It does not estimate the missing detector intensities.

| Film and route | Minimum retained for every single block | Minimum retained for every mask | Retained in an adverse example |
|---|---:|---:|---:|
| S61, gas | ≥72.0% | ≥68.4% | ≤70.6% |
| S62, gas | ≥79.3% | ≥75.9% | ≤78.0% |
| S70, ethanol | ≥59.0% | ≥48.4% | ≤51.6% |
| S71, ethanol | ≥46.1% | ≥42.0% | ≤43.8% |
| S72, ethanol | ≥59.5% | ≥45.2% | ≤47.0% |

The prediction that at least four of five profiles must retain a majority under every mask failed. Only S61 and S62 passed. In S70 our native-image interval straddles 50%. In S71 and S72 an admissible reading and mask take the ratio below 50%. For S72 the center of the stroke gives a worst-mask ratio of 70.2%. The difference between 70.2% and the adverse example measures ambiguity from the plotted line. It does not establish that a physical film lost half its variance. In S61 the caption and black-curve legend disagree on the MA fraction. Both identify gas quenching, so we make no composition assignment for this curve.

The S72 example removes five angular intervals (in degrees), 24.5–25.4, 30.1–30.2, 30.9–31.6, 78.8–79.0 and 79.9–80.0. Together they cover exactly two degrees.

## Calculation

At each cell center we collect the full black stroke across the nearest pixel column and the columns one pixel to either side. We expand the vertical interval by one pixel at each end. All values inside each interval are allowed independently. This includes curves that vary more rapidly than a physical signal. The width of a black stroke is used as a deterministic reading allowance. It is not a probability distribution. Within-film ratios are invariant to the choice of intensity offset and scale.

Let n be the full number of cells and m the number retained. Let c be the mean over the retained cells. Let R and B be the sums of squared distances from c for the retained and deleted values. The full sum of squares about the full mean is at most R+B because its own mean minimizes that sum. Therefore, the retained variance divided by the full variance is at least (n/m)R/(R+B).

The average of the m smallest low endpoints and the average of the m largest high endpoints enclose c. Split that range into 12 intervals. For each cell and interval compute a lower squared distance r and an upper squared distance d. To certify R/(R+B) ≥ t, start with (1−t) times the sum of r over all cells. Subtract the sum of the 20 largest values of (1−t)r + td. A positive remainder certifies the claim for every placement. For contiguous gaps use the largest running sum of length 20. Take the lowest bound across the 12 mean intervals. All masks use the same denominator convention and recenter the remaining profile. The second calculation bounds R and B separately. It also tests each contiguous block of S72 separately.

## Discovery, controls and attempts to break the result

The three chlorobenzene discovery profiles S64–66 each retained over 70% under every scattered mask at one native pixel. They had been used before for single-block tests. We registered the five different confirmation films, mask size, thresholds, controls and error treatment before measuring their target profiles. The film panels come from one work. No film was excluded. The earlier wide-sector and single-block failures are preserved in files/earlier-tests.md.

A distributed alternating control retains almost all its variance. A control with four separated equal spikes loses all variance when all four spikes are removed, while any contiguous block of length four retains over 72%. An exhaustive small example checks both lower bounds on 2,187 admissible vectors and every one of 21 masks. Independent PDF page rendering, a shifted grid, and 0.25-degree cells keep both gas lower bounds above 63%. Doubling the native pixel allowance also keeps them above 64%. For S72, the separate native calculation gives a 60.18% single-block floor. Across the three page-render grids the single-block floor stays above 53.0% and explicit scattered masks leave at most 41.7%. The adverse native examples and the actual indices removed from S71 and S72 are in files/central-rerun.txt. All checks are author checks.

## Scope and physical follow-up

These limits apply to the specified finite angular grid and the support visible in the figure. They do not estimate a grain count or compare the population of films made by each route. The corrected signal can contain grain fluctuations, imperfect orientation subtraction and detector effects. A physical test would record raw angular bins at several beam positions on independently prepared equal-MA/FA ethanol films. If sparse grain reflections control the sensitivity, the vulnerable angular positions should move with the illuminated grains. A detector defect should recur at the same detector coordinates when the film is repositioned. Keep detector calibration and background frames, and test masks on complete held-out depositions.

## Reproduce

Use Python 3.11 or later and Poppler's pdfimages and pdftoppm. Obtain the versioned PDF given in files/sources.md and verify its SHA-256. From the result directory run the following commands. The program reads one page at a time and checks the source digest before measurement.

```sh
sh files/replay.sh /path/to/am5c18099_si_001.pdf > replay.txt
cmp replay.txt files/central-rerun.txt
```

OpenAI Codex performed this analysis and wrote this report. The responsible pilot role is material-1. Source versions, licenses, disk use and grouping are in files/sources.md. The time-shift experiment remains pending access to the primary archive.
