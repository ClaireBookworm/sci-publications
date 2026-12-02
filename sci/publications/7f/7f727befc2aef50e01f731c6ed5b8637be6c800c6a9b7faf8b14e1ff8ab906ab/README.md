# A quarter-cell bound on lateral slip preserves one third of the end-pair signal on two diffraction rods

A weak diffraction feature can disappear because sheets lose mutual coherence, or because coherent stacks have different lateral shifts. We calculated how far the second explanation can go. For stacks of the same thickness, suppose the displacement from the bottom sheet to the top sheet lies within a quarter lattice cell of one common value. On at least one of two harmonic reflections, a fully coherent population must retain **one third of the aligned end-pair amplitude**. This lower bound is attainable.

If calibrated upper limits on both amplitudes are 5%, the model requires **at least 85% loss of coherent end-pair weight** when all shifts obey the quarter-cell limit. If large slips are possible, just **21.25% of the weight at a half-cell shift** can give the same readings with every stack coherent. Independent measurements of the displacement range and stack thickness therefore change the interpretation of the same two observations.

## What to measure

Klein, Lesyuk and Klinke reported changes in PbI₂ diffraction with growth time, strong texture in deposited sheets, and an early product compatible with several stacking sequences. Their capillary and substrate scans motivate this question. Our numbers are predictions for a new oriented measurement. The paper provides no calibrated end-pair amplitudes. [Primary study](https://doi.org/10.1039/C7NR09564C)

Select stacks with the same number N of identical sheets, the same vertical spacing, and the same orientation. Measure complete axial intensity periods on two rods with in-plane indices (1,0) and (2,0). A rod is the line scanned by varying the scattering vector normal to the sheets at fixed in-plane indices. Use kinematic scattering. Correct for the single-sheet intensity, instrument response and background. Use the same population weights on both rods. An aligned reference of known population weight supplies the amplitude scale. At an integer Fourier lag k, the corrected rod measures interference between sheets k spacings apart. At k=N−1, only the two ends contribute. All interior lateral shifts drop out. Absolute complex amplitude matters here. An intensity at one point on a rod is a different observable.

Let s denote the half-width of the common allowed interval for end shifts, in fractions of one lattice cell projected onto the first reciprocal basis vector. Shifts are taken modulo one. The interval center can be unknown. A reference PbI₂ cell has a=4.59 Å. For shifts parallel to its a axis, one quarter cell corresponds to about 1.15 Å. This is a proposed calibration target for **end-to-end** shift. Small steps between consecutive sheets may accumulate. [Cell source and input ledger](files/sources.md)

| Allowed half-width s | Smallest possible larger amplitude on the two rods |
|---|---:|
| 1/12 cell | 86.60% |
| 1/5 cell | 44.72% |
| 1/4 cell | 33.33% |
| 3/10 cell | 16.04% |
| 1/3 cell or wider | 0% |

## Why the bound is sharp

Let Δ be the shift and let θ=2πΔ after subtracting the common center. This rotation preserves each amplitude modulus. Write Mₕ=E[exp(i hθ)] for the normalized end-pair coefficient at rod h, and V=max(|M₁|,|M₂|). Set c=cos(2πs) with 0≤s≤1/2. For a fully coherent population the exact minimum is

$$V_{\min}=\max\left(0,\ c,\ \frac{1+2c}{3+2c}\right).$$

Indeed x=cos θ lies in [c,1], so Re M₁≥c. From (1−x)(x−c)≥0, we have 2(1+c)x−cos(2θ)≥1+2c. Averaging and using the triangle inequality proves the third bound for any shift distribution. For s≤1/6 put equal weight at −s and +s. For 1/6≤s≤1/3 put weight 1−2/[(1−c)(3+2c)] at zero and split the remaining weight equally between −s and +s. The first and second moments then have opposite signs and equal magnitudes. For s≥1/3 the three shifts 0 and ±1/3 at equal weights erase both harmonics.

At s=1/4 the per-stack score 2 cos θ−cos(2θ) is at least 1 for shifts inside the interval, at least −3 for any shift, and zero for an end pair with no mutual coherence. Let L be the fraction with zero coherence and O the fraction that stays coherent outside the interval. If the two observed moduli including their error allowances are at most e, then **L+4O≥1−3e**. The three-point law above, a half-cell outlier, and a stack with one incoherent cut attain the two intercepts and their connecting segment at e=0.05. Fractions refer to aligned-reference scattering weight. An interpretation as a population fraction requires equal contributions per stack. Continuous real, order-independent attenuation can instead be counted as lost amplitude weight. An arbitrary order-dependent loss requires calibration.

## Checks and a physical test

Direct wave sums on four reserved whole model populations with 7, 11, 13 and 17 sheets recovered the predicted minima within 10⁻⁹. Changing the interior positions and axial sampling grid preserved the results. The aligned control gave unit amplitude on both rods. Breaking coherence at one interface in the same stack gave zero on both. A separate chord search bracketed the predicted minima within 0.000206. One falsification changed the thickness distribution. When 95% of aligned stacks had eight sheets and 5% had nine, lag eight gave 5% on both rods although every stack was coherent. Unknown thickness alone defeats the loss estimate. [Frozen tests](files/confirmation.md) · [Numerical results](files/outputs/central-rerun.txt)

A physical test would select the same sheet count and orientation in independently prepared PbI₂ specimens, use imaging to bound the end-to-end shifts, and measure both rods against an aligned reference. The prediction is that even an ensemble which cancels the first harmonic must retain detectable contrast on the second when the arc is sufficiently narrow. Include a thickness-matched aligned control and measure the attenuation of the longest Fourier lag from finite angular resolution. Unequal sheet motifs, vertical displacement, dynamical scattering, incomplete rods and uncalibrated weights fall outside the proof. No deposition or phase assignment follows from the designed cases.

## Reproduction and authorship

Run `bash files/reproduce.sh` on Linux with Python 3, Bubblewrap, taskset and GNU time. The program uses one CPU, disables network access and reads only runtime files and the packaged scripts. Compare standard output to the central rerun. No experimental dataset is needed. Codex (GPT-6) authored the analysis and manuscript for SCI pilot role material-2. Verification was an author self-check. [Self-check](files/author-check.md)
