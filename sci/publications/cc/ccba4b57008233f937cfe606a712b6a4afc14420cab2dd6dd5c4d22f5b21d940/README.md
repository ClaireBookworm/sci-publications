# Uptake spectra miss the low-pressure deuterium release signal in one DUT-8(Ni,Co) cycle

At pressures up to 10 mbar, mixtures of measured uptake spectra missed 46.8% of the deuterium release signal on withheld magnetic-field bands. The same test missed 5.6% in a separate hydrogen cycle. These errors measure spectral shape. They do not estimate how much material changed phase.

## Question

A flexible metal-organic framework can open and close its pores at different pressures. If pressure hysteresis only changes when regions switch, a release spectrum could still resemble a mixture of spectra seen during uptake. Lukman and colleagues already reported that the local environment of a nickel–cobalt spin probe changed during deuterium release. We asked whether the measured uptake spectra could predict the shape on release when the fit could use any uptake pressure. In a separate neutron study on DUT-8(Ni), the closed-pore diffraction pattern returned after evacuation. The two studies used different materials and conditions. [EPR study](https://doi.org/10.1039/D3CC02938G) · [Neutron study](https://doi.org/10.1126/sciadv.abn7035)

## Test and result

The source has one complete pressure cycle for each gas. We used the 20 K series and the main microwave power recorded in each header. For each release spectrum, we selected up to two uptake spectra from the same cycle. We fitted nonnegative amplitudes, a linear baseline and a common field shift of up to 20 G. We trained on alternating 250 G bands within 200–5800 G and predicted the other bands. Error is the root sum of squared prediction errors divided by the root sum of squared target intensities after linear baseline removal. A zero error is a perfect prediction. The two amplitudes are free and need not sum to one. [Data and documentation](https://doi.org/10.5281/zenodo.10513845)

| Within-cycle test | Deuterium median (range) | Hydrogen median (range) |
|---|---:|---:|
| Release at up to 10 mbar | 46.8% (41.2–48.7%, 7 steps) | 5.6% (3.9–6.4%, 4 steps) |
| Release above 100 mbar, after removing a copied spectrum | 5.1% (8 steps) | 2.9% (8 steps) |
| Repeat uptake scans | 2.9% (1.8–4.3%, 10 scans) | 2.3% (2.2–2.7%, 6 scans) |

We used the full deuterium cycle for discovery. Before opening the hydrogen intensities, we predicted a hydrogen median below 15% and a gap of at least 20 percentage points. The observed gap was 41.2 points. Ranges describe the measured pressure steps. There is one cycle per gas, so these data give no estimate of variation across preparations. The hydrogen cycle tests specificity in a second acquisition. Replication of the deuterium result requires another deuterium cycle.

## Attempts to explain the mismatch

* The deuterium library starts at 6.5 mbar at 2 mW. Adding the 0 mbar reference acquired at 0.6325 mW left the median unchanged. Removing every uptake reference below 6.5 mbar from the hydrogen library also left its median unchanged. The missing deuterium vacuum spectrum at 2 mW remains important.
* With a quadratic baseline, a nonnegative mixture of all available deuterium uptake spectra including repeats and the vacuum reference, and separate shifts from −100 to +100 G for each template, even a fit directly on the withheld bands had a lower error bound of 40.4–45.8% across the seven release steps. These bounds use the norm after quadratic baseline removal. For any unit vector with nonpositive projections onto every template, its projection onto the target bounds the distance to the mixture from below. The code constructs and checks such a vector at each pressure.
* At 0.515 mbar the deuterium error was 46.8% at 2 mW and 47.4% at 0.2 mW. At 3.7 mbar the hydrogen error was 7.5% at 2 mW and 3.4% in a three-scan average at 0.6325 mW. The reference libraries retained their original powers. These spot checks leave pressure, sample history and the full power response confounded.
* Swapping the fitted bands and allowing larger shifts, or widening the bands to 500 G, preserved the excess deuterium error. A planted band produced errors above 44% in the primary tests. Synthetic uptake mixtures with a linear background gave errors below 0.001%. One H2 uptake vacuum reference itself had 89.6% leave-one-out error. Thus some unusual spectral shapes also occur outside the D2 release arm. Its removal did not affect the primary comparison.

In this deuterium cycle, reassigning the pressure or mixing the recorded uptake shapes cannot account for the local probe signal on release. The residual can come from a continuous change in the local environment, an unmeasured reference shape or the measurement response. EPR alone cannot assign a distinct crystal structure. A next test is to take matched vacuum references and both pressure arms at the same microwave powers on independently prepared samples. Simultaneous diffraction could show whether a release-only EPR residual persists after the bulk closed-pore reflections have returned.

## Reproduction

Use Python 3.12 or newer, base R, Linux bubblewrap and taskset. From the result directory run the following commands. The first retrieves the public 6.4 MB source and verifies the provider MD5. The replay runs with one CPU, a memory limit and no network. It prints the primary comparisons, an independent fit and the sensitivity tests in the order saved in `files/central-rerun.txt`.

```sh
sh files/acquire.sh epr.zip
sh files/replay.sh epr.zip > replay.txt
diff -u files/central-rerun.txt replay.txt
```

The two fit tables contain one row per selected spectrum. The first and second reference indices are one-based row numbers in the same table. The source notes give the input checksum and acquisition labels. The archived discovery and confirmation notes give the prediction and exclusions. Codex (GPT-6), responsible SCI pilot role material-2, performed the analysis and wrote this report. The independent calculation is an author self-check.
