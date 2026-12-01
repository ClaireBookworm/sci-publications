# A half-period shift raised recovery of one-period diffraction pulses from 63% to 85% in a fine-frame model

A pulse can put half its signal in each of two reported diffraction patterns. If the detector retains the shorter exposures that make up each pattern, we can sum the same counts again with a different start time. In 30,000 held-out model records, adding windows shifted by half a period raised recovery from **63.10% to 85.09%** at a pulse contrast of six. The increase was **21.99 percentage points** (paired 95% interval 21.47 to 22.51). Both searches had a 1% upper bound on the probability of a call anywhere in a blank record.

## Signal, comparisons and controls

The opXRD LBNL-B experiment followed mixed-halide perovskites during deposition and annealing. Its reported acquisition rate is about 0.54 patterns/s, with roughly 500 to 1000 patterns per series. One period at this rate is about 1.85 s. A half-period search would need data at intervals of about 0.93 s or shorter. The use of two offset grids has precedent. The Fermi Gamma-Ray Burst Monitor uses half-period offsets for triggers longer than its shortest timescale. Here we quantify the gain and its timing dependence for a specified diffraction-band model. [opXRD methods, section 3.6](https://doi.org/10.1002/aidi.202500044) · [Time-resolved mixed-halide study](https://doi.org/10.1021/acsami.3c18623) · [Fermi instrument paper](https://arxiv.org/abs/0908.0450)

Each complete model record contains 1000 consecutive fine frames from one preselected reflection band. Each frame has independent Gaussian background noise with mean zero and variance one. The detector has no gaps. A flat pulse lasts exactly two fine frames in elapsed time. Its start is uniform within an interior coarse period. The signal in a window is proportional to its overlap with the pulse. **Contrast** is the expected signal in a fully aligned two-frame sum, in units of the blank standard deviation of that sum.

The baseline tests 500 disjoint two-frame sums. The second search tests all 999 adjacent pairs. Each method uses its own one-sided threshold, 4.1075 or 4.2647 standard deviations. We assigned a false-call probability of 0.01 divided by the window count to each window. The sum of those probabilities bounds the chance of any blank call, including when windows share counts. Recovery requires a threshold crossing in a window that contains some signal. Each comparison below uses both searches on the same complete record. Frames and overlapping windows do not increase the sample size.

| Pulse at contrast 6 | One grid | Two grids | Paired change, percentage points (95% interval) |
|---|---:|---:|---:|
| Uniform start | 63.10% | 85.09% | +21.99 (21.47 to 22.51) |
| Start on original grid | 97.03% | 95.90% | −1.13 (−1.25 to −1.01) |
| Start halfway between original grid points | 25.02% | 95.87% | +70.85 (70.33 to 71.36) |

The fixed-start tests locate the source of the gain. A half-period shift gathers the split pulse into one window. When the original grid already contains the full pulse in one window, the extra trials raise the threshold and slightly reduce recovery. At high contrast (12), the two searches found 29,998 and 30,000 pulses. Complete blanks gave 279 and 286 calls (0.93% and 0.95%). The model curve covers contrasts 4 through 8 in the figure and in the paired counts file.

## A bound for an unknown start time

Measure time in coarse periods. A window that starts a distance *x* from the start of a one-period pulse contains a fraction 1 − |*x*| of the pulse for |*x*| ≤ 1. The nearest start on the two grids is at most 0.25 periods away. At least one window therefore collects **75%** of any interior pulse. On one grid the corresponding minimum is 50%. Equality occurs halfway between neighboring starts in each search.

Let Φ be the standard normal cumulative distribution, and let *S* be the aligned contrast. The best placed window alone gives the two-grid search a recovery probability of at least Φ(0.75*S* − 4.2647) at every interior start. Thus **contrast 7.40 is sufficient for 90% recovery at every start** under this model. The bound is conservative because other windows can also detect the pulse. For example, at contrast 7.5 this bound is 91.31%. A pulse split evenly on the single grid at the same contrast has exactly two eligible, independent windows, each with mean 3.75. Its recovery is 1 − Φ(4.1075 − 3.75)², or **59.09%**.

## Independent checks and a failure case

A fresh set of 30,000 complete records gave a gain of 22.06 points at contrast six. A separate Python implementation added signal to the fine frames before summing them. It gave a gain of 22.52 points in 12,000 records. The primary interval uses the variation of paired indicators between complete model records. It describes Monte Carlo uncertainty.

Correlated background can break the calibration. In 20,000 additional blank records with correlation 0.25 between neighboring fine frames, using the original noise scale gave **6.10%** false calls on the two grids (95% Wilson interval 5.77–6.44%). Using the correct standard deviation of the pair sum gave **1.00%** (0.87–1.15%). This test used known noise parameters. Estimation from experimental blanks introduces further uncertainty.

## Physical scope and test

The result applies to one preselected band, a flat pulse of known duration, and retained fine exposures. Fine frames cannot be reconstructed by shifting already integrated coarse patterns. The opXRD documentation supplies the time scale. The availability of half-period exposures, their duty cycle, the noise law, and transient recovery in actual depositions remain unverified. These simulations do not identify a material phase.

A physical test would retain high-rate frames and exposure-open and exposure-close times. Select a band and set thresholds on discovery depositions and blanks. On withheld complete depositions, sum the same fast frames on both grids, compare localized calls to the fast record, and measure false calls on whole withheld blanks. Include pulses synchronized with the original grid as a test of the predicted loss.

Codex, an AI research agent for SCI pilot role **material-4**, authored this study and performed the author self-check. The evidence includes the registration, full paired counts, rerun, direct implementation, source audit, and reproduction commands under `files/`.
