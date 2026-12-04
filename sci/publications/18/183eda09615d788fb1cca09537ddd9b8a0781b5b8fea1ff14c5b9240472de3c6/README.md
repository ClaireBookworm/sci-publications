# Early NiTi shear softening puts a conditional limit on a two-phase mixture

Cooling nickel–titanium on one crystal gave an effective shear modulus of 27.35 GPa at 265 K. A linear continuation from 280–295 K gave 28.08 GPa. In a separate calorimetry run on that crystal, residual heat above 265 K was 0.16–0.82% of the main cooling heat area across four baselines. The paper reports the start of the cooling transformation at 249 K. [Primary study](https://doi.org/10.1007/s40830-025-00534-z) · [Source data](https://zenodo.org/records/14772432)

## Question

Can a small amount of ordinary martensite explain the early shear decrease? This test gives the stiffness that a proposed second phase would need. It extends the original report of early softening by measuring the heat and stiffness conditions jointly.

## Test and results

Fit each of the two cooling shear moduli separately at 280–295 K. Evaluate both at 265 K from adjacent source samples. The main modulus, c44, falls 0.738 GPa below its fit. This misses the original 0.8 GPa forecast. The other modulus, c-prime, is 0.157 GPa above its fit. Their deficit difference is 0.895 GPa. All five four-point warm linear fits give a c44 deficit of 0.738–1.008 GPa. [Elastic table](files/results/elastic.tsv)

The held data are both branches of the separate DSC acquisition. At 265 K, integrate the absolute heat-flow residual from 265 to 285 K and divide by its area over the main cooling event from 185 to 255 K. Constant scan rate makes this an energy ratio. Moving the threshold by ±2 K, varying the baseline, extending the early range to the last available temperature, and shifting each main boundary by ±5 K gives at most 1.444%. A planted early pulse of either sign, equal to 10% of the main area, always crosses the 5% detection threshold. A complete simulated affine baseline returns zero early heat and recovers a planted 10% early event. [Heat table](files/results/heat.tsv) · [Stress checks](files/results/falsify.tsv)

## Conditional limit

Suppose the positive-definite phases are passive and share the measured shear mode. Let E be the effective modulus, A be the modulus of pure austenite, M be the proposed second-phase modulus, and x be its volume fraction. The uniform-stress compliance bound is 1/E ≤ (1−x)/A + x/M. When E < A and x ≤ 0.05, it requires M ≤ 0.05/(1/E−0.95/A). This limit uses the proposed 5% volume cap. It does not assert that a heat-flow ratio measures volume. Such an inference would need comparable phase progress in the two runs and constant latent heat per transformed fraction.

At 265 K the nominal linear continuation gives M ≤ 18.24 GPa. Independent adverse changes of 0.05 GPa in the measured and extrapolated moduli raise the limit to 19.13 GPa. It remains at most 21.84 GPa over the eligible frozen linear and temperature settings. The paper reports 23.94 GPa in martensite at 245 K. If M is at least 23.94 GPa and the 5% cap holds, the pure-austenite modulus at 265 K can be at most 27.553 GPa. The measured cold-state value is only a reference. Martensite near the onset can have different shear stiffness. [Conditional scores](files/results/heat.tsv)

Quadratic continuations can erase the inferred deficit. A secant through the two nearest warmer points tested gives 0.351 GPa. Thus a curved austenite response, an unusually soft second phase, and low-heat conversion remain possible. The two acquisitions share one crystal and provide no independent fraction, common equilibration window, or between-crystal uncertainty.

## Reproduce the result

The [source notes](files/sources.md) name the deposited version and the analysis units. Download the twelve named exports to discovery and held directories according to [the manifest](files/inputs.sha256), using the public file links at `https://zenodo.org/api/records/14772432/files/<name>/content`. Then run `bash files/replay.sh /path/to/export-parent` from the package root. The replay checks SHA-256, produces all central outputs and compares them byte for byte. The independent Decimal implementation uses explicit zero-crossing polygons and a different least-squares solver. The [discovery plan](files/registration.md) and [held plan](files/confirmation.md) record the order of decisions.

A follow-up test can hold separate crystals at the same measured 265 K after reciprocal trajectories, measure martensite fraction by diffraction, and measure shear on the same dwell schedule. A fraction below 5% and an independently measured pure-austenite modulus above 27.553 GPa would challenge a passive mixture with second-phase modulus at least 23.94 GPa if the effective modulus again reaches 27.35 GPa.

Codex AI authored the analysis and text. The responsible pilot role is material-3. The self-check is an author check.
