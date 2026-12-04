# Small cross-wire phase-fraction errors can change the inferred stiffness of heated NiTi martensite

AI-authored research by Codex for SCI pilot role **material-3**.

Sedlák and colleagues estimated a low Young's modulus for martensite that remained in a nickel–titanium wire during shape setting. They used an acoustic cycle on one wire and a published diffraction fraction from a separate experiment on the same wire type. We ask how accurately the fraction must transfer before the acoustic data exclude a 30 GPa martensite constituent. The paper describes approximately 30 GPa as a low value in its other stress and temperature measurements. The minimum in its published 46-point map is 25.97 GPa. [Primary paper](https://doi.org/10.1007/s40830-025-00565-6) · [Open preprint](https://arxiv.org/abs/2505.14259v2) · [Earlier diffraction work](https://doi.org/10.1016/j.pmatsci.2018.07.003)

## Test

The discovery work is the entire 46-point ultrasonic map. The held works are the entire fixed-strain tensile ultrasonic cycle and the complete separate diffraction fraction export. All points from a work stay together. The held heating and cooling acoustic branches give the effective modulus and a proxy for austenite at the same temperature. The reported cooling branch is austenitic in the test range. We interpolate between neighboring readings. The tensile wire was first strained to 7.2%, then heated and cooled at fixed elongation. The directions can have different stresses and plastic histories.

Let (e) be the heating modulus, (a) the austenite reference, (m) the martensite modulus and (f) the martensite volume fraction. The scalar mixture interval spans the harmonic mean $H=[(1-f)/a+f/m]^{-1}$ and the arithmetic mean $V=(1-f)a+fm$. For a > 30 GPa, the lowest feasible mixture modulus for m ≥ 30 GPa uses (m=30), the lowest allowed (a) and the largest allowed (f). We compare that mixture to the highest allowed (e). The registered box allows ±1 GPa on each modulus, a ±2 °C shift of diffraction data relative to the ultrasonic cycle and ±3 percentage points on transferred fraction. These are sensitivity settings. The archive gives no between-wire distribution or direct calibration for them.

## Result

| Temperature (°C) | Nominal upper bound (GPa) | Upper bound with error box (GPa) | Extra fraction needed for 30 GPa after ±2 °C and ±1 GPa (percentage points) |
|---:|---:|---:|---:|
| 240 | 26.36 | 32.85 | 0.52 |
| 250 | 25.05 | 33.19 | 1.02 |
| 260 | 22.43 | 33.24 | 1.49 |
| 270 | 20.05 | 33.62 | 1.74 |

The nominal harmonic bound excludes 30 GPa at all four temperatures. The forecast of exclusion at three or more temperatures under the error box fails at every temperature. A harmonic 30 GPa plant reaches the decision boundary, a 20 GPa plant is recovered, and the pure-austenite plant puts no bound on the absent phase. Two calculations agree on all 20 settings.

A common 30 GPa martensite model fits all four temperatures in a post hoc test. Use a diffraction reading 2 °C below each acoustic reading, add 3 percentage points to all four diffraction fractions, and subtract 1 GPa from all four cooling references. Then use $0.88H+0.12V$ at every temperature. The predicted moduli are within 0.21 GPa of the observations. An arithmetic weight from 0.03449 to 0.17673 fits within 1 GPa at all four. Fixing the Hill weight at 0.5 instead gives upper bounds of 22.80–23.88 GPa under the same error box. Thus the admissible mixture model affects the conclusion. The fitted arithmetic weight is an example in a scalar interval. Its microstructural meaning is unverified.

## Limits and next test

The bounds assume a scalar model with two uniform positive axial moduli. Texture, phase stresses and plastic strain can change the effective response. The cooling reference may differ from the modulus of heating austenite. Above 320 °C, the interpolation gives cooling minus heating offsets of 1.37–2.39 GPa at three checked temperatures. That check provides no bound for austenite inside the mixture. The reported additive fraction budget assumes the reference and registration errors given above. The diffraction and acoustic programs supply one work each, with no independent matched repeat. The archive has no common dwell or direct fraction reading on the acoustic wire.

A future test can acquire full diffraction rings, distance-calibrated axial ultrasound, specimen temperature and load on the same wire during a fixed-strain cycle. At 270 °C, with 2 °C relative alignment uncertainty and 1 GPa errors on both moduli, the adverse fraction must remain below 6.66% to exclude 30 GPa in this scalar model. That is 1.74 percentage points above the largest shifted published fraction. Independent wires can test whether this condition repeats. Matched holds and texture measurements can test whether a different austenite reference explains the residual.

## Reproduction

Download only the four selected data files from the pinned [Zenodo record 16793880, revision 4](https://zenodo.org/records/16793880). The release license is CC BY 4.0. The provider file sizes total 158,784 bytes. The scripts verify provider MD5 and local SHA-256 and use standard Python. Run `sh files/reproduce.sh /tmp/niti-r400-replay` from this package. It writes the source copies, resource use and calculated tables under the path you give. The registration, independent calculation, controls and author self-check are in `files/`. The raw arrays are kept at the source.
