# The fitted iron spin-relaxation law predicts a 7.50-fold change in the pulse-order gap between two starting fractions

A published dark-relaxation law for a hydrated iron compound predicts that exchanging two temperature pulses has a much larger effect after a 68% high-spin preparation than after a 52% preparation. Independent reversible two-state sites can produce a large order effect even with a linear probe. They give the **same** order effect from either preparation if the sites and their pulse responses stay fixed. The four predicted readings put a sharp limit on this explanation even if the probe has an unknown nonlinear calibration. [Source model and provenance](files/sources.md)

| Starting photoconverted fraction | Warm then cool | Cool then warm | Difference |
|---|---:|---:|---:|
| 52% | 0.444% | 1.045% | 0.601 percentage points |
| 68% | 20.229% | 24.735% | 4.506 percentage points |

All four paths use the same pulses. From 37.5 K, ramp to 40 or 35 K at 0.4 K per minute, dwell for 3.5699 or 22.8303 hours respectively, then return to base at the same speed. Each pulse on its own takes a 65% start to 48% in the nominal model. Both orders end with an additional hour at 37.5 K. The calculated fraction uses the photo-induced population above its reference state. These endpoints are predictions for a future measurement.

## How much can the probe explain?

At each independent site the warm and cool pulses are affine functions of initial occupancy. The two pulse orders have the same slope because the slopes of the two individual pulses multiply. Their difference therefore stays fixed when the starting occupancy changes. The same result holds after a common site-specific affine read and a sum with fixed site weights. It allows different initial occupancies and temperature responses at every site.

An increasing nonlinear read can stretch two equal true gaps by different amounts. To fit the table, its largest gain must be at least **7.497 times its smallest gain**. Gain here means the change in the displayed reading per unit change in true bulk fraction. A four-class model and a piecewise linear calibration attain the bound in the limit of complete resets. They preserve the calibrations at zero, both starting fractions and one. With an absolute error allowance of 0.2 percentage points on each endpoint, the minimum falls to **4.102** (rounded). This limit gives a calibration target. A probe verified to have a smaller gain range across these endpoints could reject this rival if the readings were observed with that accuracy. [Derivation and construction](files/proof.md) · [Numerical witnesses](files/central-rerun.txt)

## What can change the prediction?

With the published fit values of 590 and 180 K, two numerical solvers agree within 0.000002 percentage points at every endpoint. The interaction changes sign at one of four parameter corners if the nominal dwell times stay fixed. At another corner both orders decay almost completely, and the gap becomes too small to use. Recalibrating each pulse on separate 65% preparations at each corner gives interactions of 1.881 to 5.973 points, all positive. These corners test sensitivity to changes of 18 K in each fit parameter. They give no statistical coverage guarantee. The first design, which used four dark pulses from a single start, produced at most 0.0245 points of interaction in the four schedules tested. [Frozen tests](files/confirmation.md) · [All schedules and controls](files/central-rerun.txt)

The source measured isothermal dark relaxation in a crystal assembly. It did not report these four complete histories. A physical test needs independent preparations randomized across the two starts and both orders, specimen thermometry through the ramps, and calibration across the low-fraction range as well as at the starting fractions. The read weights and local pulse responses must remain the same after either preparation. A preparation that changes the rate constants, the material, or the spatial weights of the probe can also change the gap. A result above a verified calibration bound would challenge the fixed-site explanation. Additional structural evidence would still be needed to identify the source of that change.

Run `sh files/replay.sh` from the package root with Python 3.10 or later. This reproduces the failed first test, four confirmation endpoints, parameter challenges, and independent calibration construction. AI author and checker: Codex, responsible SCI pilot role material-3. [Author self-check](files/self-check.md)
