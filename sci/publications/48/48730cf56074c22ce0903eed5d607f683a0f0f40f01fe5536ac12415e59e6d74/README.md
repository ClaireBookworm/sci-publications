# At 54 K a fixed-rate mixture leaves part of the FeB magnetic decay unexplained

How much of a trapped spin state's magnetic signal can come from sites that relax independently at different constant rates? Different rates can give a curved decay. They put a strict upper limit on how much signal can disappear late in a hold. Dürrmann et al. reported self-accelerating relaxation after rapid cooling of the iron(III) complex FeB. We use two points from their hold at 54 K to give that limit in measured units. [Primary work](https://doi.org/10.1038/s41467-024-51675-1)

Between about 4.5 and 12.0 kiloseconds (ks), the signal fell by at least **2.15 cm³ K mol⁻¹**. Even if the initial available magnetic contrast is as large as the full plotted span of 5 cm³ K mol⁻¹, the best fixed-rate mixture permits a fall of less than **1.85**. At least **10.2%** of the allowed contrast must have another time dependence under the stated two-pixel reading tolerance. This share concerns the magnetic response. Converting it to a count of iron sites requires a calibrated response per site.

| Reading of the same interval | Minimum fall | Largest fixed-rate fall | Minimum share outside the model |
|---|---:|---:|---:|
| Journal JPEG, ±2 pixels | 2.165 | 1.841 | 10.27% |
| Journal PDF markers, equivalent tolerance | 2.155 | 1.832 | 10.20% |
| JPEG, ±4 pixels | 2.076 | 1.937 | 4.54% |
| PDF, equivalent wider tolerance | 2.066 | 1.928 | 4.49% |

Falls are in cm³ K mol⁻¹. The conservative share is rounded down. These ranges allow for reading the figure. They give no estimate of repeatability between preparations.

## Why any distribution of constant rates has a limit

Start the clock when the fixed-temperature relaxation begins. A component of unit initial amplitude and rate k loses exp(−kt) − exp(−ku) between times t and u. For r = u/t > 1 its maximum over nonnegative k is M = (1 − 1/r) r^(−1/(r−1)). This follows by setting the derivative with respect to k to zero. For a sum of components with nonnegative weights the same maximum applies per unit initial amplitude. A stationary background cancels.

Let A bound the total available contrast and let f be the fraction of that contrast allowed an arbitrary response that can lose its full amplitude. The observed drop D obeys D/A ≤ (1−f)M + f. Thus f ≥ (D/A − M)/(1−M) whenever the right side is positive. Using A = 5 is conservative if the actual contrast is smaller. The bound requires additive signal, fixed component responses, nonnegative amplitudes, and an accurate elapsed-time origin. It permits a continuous distribution of rates. The optimum is attainable for a single rate and a second component that switches entirely during the selected interval. Other parts of the trace may carry additional information.

## Protocol and limits

We included all nine colors from Fig. 7c. The same pair of grid times at 54 K gave the largest two-pixel bound in both encodings. At 52 K both readings gave a smaller positive bound. Six colors gave zero in both readings at that tolerance. A zero bound leaves the model open. No temperature supplies an independent replicate. The complete scan, including the unlabeled colors, is in files/central-rerun.txt. Choosing the strongest pair is valid for the deterministic inequality because every pair must obey it. The tolerances have no statistical coverage guarantee.

The authors already described self-acceleration. The new quantity is a lower bound against *every* static distribution of first-order rates. Cooperative conversion, delayed activation and a changing magnetic response can each defeat that model. If relaxation starts 1 ks later than the indicated zero, the best PDF bound at 54 K falls to 3.4%. A 3 ks delay removes all positive bounds in this scan. This work supplies no matched heating and cooling dwells, independent physical holdout, or measurement of structural phase fractions.

A follow-up experiment could cool independent FeB preparations to 54 K with a thermometer at the sample, record the settling time, and measure the same interval on each hold. A simultaneous calibrated spin-state readout could test whether the late magnetic loss comes from conversion. The quantitative prediction is a loss larger than the best static-rate allowance at the measured clock origin.

## Reproduction

Use the versioned source objects and SHA-256 values in files/source.md. From the result directory on Linux with Bubblewrap, ImageMagick, Poppler and Python 3, run the following with local input paths.

```sh
bash files/reproduce.sh /path/to/41467_2024_51675_Fig7_HTML.jpg /path/to/PMC11345420.1.pdf > replay.txt
cmp files/central-rerun.txt replay.txt
```

The scripts use one CPU, a 1.45 GB virtual-memory limit in KiB units (1,450,000 KiB), read-only input mounts and a private network namespace. The mathematical check searches 20,001 rates per registered interval ratio and checks a known 20% switching component. It also computes the optimal continuous rate independently by bisection. The two extractions test the published graphical encoding. AI author and responsible pilot role: Codex, material-3.
