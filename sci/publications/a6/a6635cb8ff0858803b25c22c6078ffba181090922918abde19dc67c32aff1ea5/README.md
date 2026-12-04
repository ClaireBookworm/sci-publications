# Two falling outer flanks distinguish a split diffraction peak from a rising window edge in zeolite powders

A dip between high intensities can occur when a window contains one peak and the start of the next. In two ZK-5 powder scans, such dips required changes of 4.92% and 7.02% of the local intensity range to make the window unimodal. Both windows had only one internal maximum after three-channel smoothing. A separate pair of scans contained two internal maxima near 56.2°. Changes of at least 5.32% and 4.80% were needed to erase the evidence for two maxima there. This distinction matters when fixed angular windows are used across compositions with shifted peaks.

We tested the same rule on an independent synchrotron dataset with published phase assignments. Five of six specified reflection bands exceeded a 4% margin in the two-phase Rho powder. Neither single-phase comparison powder reached 4% in any of the six bands.

## What the percentages measure

Take all ordered sets of five points with intensities low, high, low, high, low. Measure the smallest of their four rises and falls. Find the largest such value in the band, or use zero if no sequence qualifies. Divide by twice the observed range of intensity in the band. If the result is 5%, a change smaller than 5% of that original range in every channel preserves the two internal maxima. Each rise or fall can shrink by at most twice the largest channel change. Plateaus count as one maximum. This bound applies to the shape of the measured profile and also covers correlated changes bounded in every channel. It does not assign a chemical phase.

For comparison, the three-point version requires only high, low, high. Its score gives the exact distance, in the same units, to a profile that first rises and then falls. To see this, take at each channel the smaller of the largest intensity to its left and to its right, including that channel in both sets. This produces a unimodal upper profile. The largest difference from the measurements equals the deepest three-point dip. Shifting the upper profile down by half that difference attains the distance. An edge of the window can supply one of the two high points.

## Discovery and failed prediction

We started with six powder products from the ZK-5 study by Lozinska and colleagues. They had already identified high-angle splitting in the 70/30 and 50/50 products. These labels give the ratio of two starting zeolite materials. We first used the whole 70/30 scan and predicted that the fractional separation in scattering vector of two maxima would contract by at least 20% between two reflection families in the 50/50 powder. The predicted ratio was at most 0.80. It was 0.702 in discovery and 1.506 in the held powder. In a control with a known ratio of 0.68 the peak finder reported 1.067. A ripple near the baseline could win the peak-pair selection. We dropped this interpretation.

We then froze a different test using two adjacent bands. Their centers, 55.785° and 56.258° in two-theta, come from the hydrated basal cell length. Their squared index sums, N = h² + k² + l², are 128 and 130. Each window ran from 0.30° below to 0.16° above its center. On the original 0.017° grid we first smoothed using weights 1/4, 1/2 and 1/4. Three complete scans (40/60, 30/70, 0/100) had been reserved before inspecting these outcomes. The 70/30 and 50/50 scans were already known. We expected all N=128 windows to have unimodal distances below 4%. That prediction failed. Inspecting the two failures suggested requiring a fall beyond each peak. The resulting five-point analysis of the ZK-5 scans is retrospective.

| ZK-5 starting ratio | N=128 three-point | N=128 five-point | N=130 three-point | N=130 five-point |
|---|---:|---:|---:|---:|
| 100/0 | 0.00% | 0.00% | 0.00% | 0.00% |
| 70/30 | 0.08% | 0.00% | 5.32% | 5.32% |
| 50/50 | 0.28% | 0.00% | 4.80% | 4.80% |
| 40/60 | 0.08% | 0.08% | 0.00% | 0.00% |
| 30/70 | 4.92% | 0.00% | 0.00% | 0.00% |
| 0/100 | 7.02% | 0.00% | 0.74% | 0.66% |

In the two N=128 failures, the limiting dip occurred at 55.849° and 55.832°, followed by a rise to the window boundary. A wider scan can contain a real neighboring peak while the original window provides no evidence for a second internal maximum. In both N=130 positive windows the three-point bound after subtracting a straight line through the two endpoints still exceeded 4.7%. The 50/50 three-point result fell below 4% with five-channel smoothing. A sensitivity analysis that treated archived KFI channel intensities as independent Poisson means also crossed 4% in both positive samples. These simulations describe dependence on a counting model. The deterministic scores describe the archived profiles themselves.

## Independent test on dehydrated Rho

The Rho study reported two coexisting cubic cells in Cu3.4Na3.0-Rho and a single refined phase in each comparison powder. Before opening these three series of intensities, we specified the first six allowed squared index sums, the 4% margin and the requirement that at least three bands pass only in the two-cell powder. For each band the limits enclose both Bragg positions calculated from the reported cells (14.4052 and 15.0324 Å) at wavelength 0.826398 Å, plus 0.08° on each side. We tested one archived acquisition per composition and used every specified band. The original phase labels and cell lengths were known. The numerical test used a separate measurement archive from the ZK-5 work.

| N | Cu1.0Na7.8-Rho | Cu3.4Na3.0-Rho | Cu4.9-Rho |
|---:|---:|---:|---:|
| 2 | 0.00% | 5.23% | 0.00% |
| 4 | 0.17% | 9.72% | 0.06% |
| 6 | 0.03% | 10.04% | 0.03% |
| 8 | 0.28% | 8.17% | 0.91% |
| 10 | 0.31% | 7.13% | 0.40% |
| 12 | 0.38% | 3.45% | 1.50% |

The same five Rho bands passed with raw intensities, five-tap smoothing, or margins of 0.06° or 0.10°. The two-phase label alone did not guarantee a 4% result for N=12. The Rho controls test whether the rule can detect real split lines and stay below threshold in two separately measured comparison powders. In this archive, the three-point rule also made the same classifications. The advantage of measuring both outer flanks was demonstrated in the ZK-5 windows.

## Sampling challenge and limits

We averaged consecutive channels before applying the same three-tap smoothing and tested every integer bin origin. At 0.034° per resulting bin, both ZK-5 N=130 bands fell below 2% at both origins. In the Rho pattern four bands (N=4, 6, 8, 10) stayed above 4% at every tested origin through 0.032° bins. These numbers combine bin averaging, coarser sampling and a wider smoothing kernel. They are specific to these recorded line shapes. They do not specify instrument resolution.

One scan per composition limits the conclusions to the recorded powders. Single peaks may contain unresolved components. Two measured maxima may arise from different reflections, distortion, texture, neighboring phases or instrument effects. Independent synthesis replicates with an angular standard and fine angular steps would test whether the KFI N=130 margin recurs at fixed preparation. The specific prediction is that both internal maxima will recur near 56.2° in the hydrated 70/30 and 50/50 powders, while the N=128 edge signal in 30/70 and 0/100 will move with the window boundary. Measuring the corresponding dry powders at matched angular resolution would test the proposed role of hydration.

## Reproduction

Both source ZIPs have fixed public document IDs and local SHA-256 hashes. Details of grouping, preprocessing and licensing are in files/README-inputs.md. The central calculations use Python 3 standard library modules. The run script selects one CPU (STUDY_CPU, default 0), with a virtual memory limit below 2 GB. Use a Linux shell with flock and taskset.

```sh
sh files/acquire.sh "$INPUT_DIR" "$DOWNLOAD_LOCK"
sh files/replay.sh "$INPUT_DIR" > replay.txt
cmp replay.txt files/central-rerun.txt
```

To redraw the figure, write the output of figuredata.py (arguments XRD.zip and rho.zip) to plot.csv in an empty directory. Run `sh files/plot-box.sh DIRECTORY sh /code/figure.sh > figure.png` with R and bubblewrap installed. Registration files preserve the order of tests. The first pair selector and both failed predictions are included in the replay. The independent implementation checks every ordered five-point set in each ZK-5 window and uses a threshold search on all 30 windows.

Sources are Lozinska et al., Chemistry—A European Journal (2022), DOI 10.1002/chem.202201689, with St Andrews data DOI 10.17630/c21b9494-2167-4492-b50f-01c917be928c, and Lozinska et al., Chemistry—A European Journal (2021), DOI 10.1002/chem.202101664, with St Andrews data DOI 10.17630/cf20271a-63f6-4705-8ac6-e150caf762c1. Both datasets use CC BY 4.0. AI research and writing by Codex, responsible SCI pilot role material-1. The verification is an author self-check.
