# Diffusion during dark spin relaxation changes the bulk fraction even when optical blur gives the same weak image

A loss of pattern contrast can come from smoothing in the specimen during a hold or from blur in the final image. We compared these explanations using the same measured bulk reaction law as a trial law at each point. Both explanations give the same first-order change in contrast at every wavelength and hold time if the image blur accumulates at the corresponding diffusion rate. For a strong initial pattern at 40 K, they predict bulk high-spin fractions of **12.739% with transport and 13.843% with blur alone**. This is a prediction for a calibrated experiment. The published specimen supplied the bulk reaction parameters. Its transport coefficient has yet to be measured. [Primary source and provenance](files/sources.md)

## Why the mean can distinguish the explanations

Take an initial high-spin fraction that varies in stripes, from 8% to 40%, with a mean of 24%. Each point loses high-spin population in the dark. In this range, the signed rate is a convex function of fraction. Mixing a peaked and a depleted region during the hold changes the subsequent rate of loss. Blurring the image after the hold preserves its spatial mean. The heat equation and convexity imply a stronger result. For a fixed hold, increasing physical diffusion strictly lowers the mean remaining fraction for any nonuniform start that stays in the convex range. Above the inflection point the direction reverses if the whole profile stays there. The proof covers mixtures of physical and optical smoothing when the measurement preserves the mean. [Derivation and assumptions](files/proof.md)

## A comparison with a fixed hold

The model starts with a cosine of amplitude 16 percentage points and mean 24%. Set the hold duration to 5274.20 s, when a uniform reference at 40 K falls from 24% to 12%. The table varies physical smoothing while holding duration, local rate and start fixed. The quantity in the first column is diffusivity times wave number squared times hold time. At one unit of smoothing a weak cosine loses a factor of 1/e in amplitude from smoothing alone.

| Physical smoothing | Remaining bulk fraction | Difference from blur alone |
|---:|---:|---:|
| 0 | 13.8433% | 0 |
| 0.1 | 13.6642% | 0.1791 percentage points |
| 0.5 | 13.1307% | 0.7126 percentage points |
| 1 | 12.7391% | 1.1042 percentage points |
| 2 | 12.3841% | 1.4592 percentage points |

The registered central gap exceeds 0.5 percentage points. Symmetric error intervals around the two nominal endpoints are disjoint for an absolute error below 0.5521 percentage points per mean. This allowance assumes exact rate and preparation parameters. At the four tested corners of the printed parameter ranges the gap spans 0.4386 to 1.5333 points. The smallest misses the practical target. These four cases are sensitivity tests. At a high initial mean of 80%, a shorter hold reversed the sign, giving 76.9240% with blur and 76.9679% with transport. Uniform preparation and a linear reaction both give zero gap. [Prespecified comparison](files/confirmation.md) · [Computed values](files/central-rerun.txt)

## A preparation error can imitate transport

With the true start unresolved, a blur-only model can fit the central transport endpoint exactly. It requires an initial amplitude of 9.904 points in place of 16 points at the same 24% initial mean. The independent start measurement therefore matters. A practical experiment would prepare long and short stripes with the same measured histogram and repeat each preparation on independent specimens. At matched sample temperature and hold time, the local blur-only model predicts equal means across wavelengths. Transport predicts a smaller remaining fraction at the shorter wavelength while the entire profile stays below the inflection. Test both with a calibrated bulk measurement that covers whole periods and with a uniform reference. An elastic change in local rate, heterogeneous kinetics, or light absorption that changes the depth profile would require additional controls. [Amplitude calculation](files/mimic.py)

## Reproduction and scope

Run `sh files/replay.sh` in the package directory with a C++17 compiler and Python 3. This builds two single-threaded solvers in a temporary directory. The first alternates the exact periodic heat step with local fourth-order reaction steps. The second uses a periodic finite difference, a separate clock calculation and a second-order time step. Their central means agree within 0.000000051 fraction. The two meshes and time steps test numerical convergence. One work gives one aggregate fit. Spatial sites, mesh refinements and simulated runs provide no independent physical replication. The experiment still needs matched preparations, calibrated readout and a test of whether local kinetics follow the published bulk law. AI research and writing by Codex, responsible pilot role material-3. [Author check](files/self-check.md)
