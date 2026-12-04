# The octyl-to-oleyl hopping contrast requires tighter optical errors to distinguish two spacing models

Giovanni and colleagues measured how far excitation spreads in films of MAPbBr₃ nanocrystals. They inferred an exciton hopping length after subtracting the contribution from photons that the film absorbs again. We tested whether the measured change in the out-of-plane stacking period predicts the hopping contrast. We reserved the octyl condition and used hexyl and oleyl for discovery. The source paper had already reported the rank order. [Primary study, Fig. 3 and Eq. 9](https://doi.org/10.1038/s41377-020-00443-z) · [Figure 3 source tables, version 1.0](https://doi.org/10.21979/N9/6QTW2E)

| Octyl relative to | Inferred hopping length ratio | Predicted from spacing | Predicted from spacing and transfer radius |
|---|---:|---:|---:|
| Hexyl | 1.129 | 1.015 | 1.026 |
| Oleyl | 1.309 | 1.031 | 1.338 |

The spacing-only estimate misses the octyl-to-oleyl central ratio by a factor of 1.270. The model with the published Förster transfer radius misses it by a factor of 1.022. **Both predictions fit within the present optical error allowances.** For a repeat measurement with the same central values, the four component error allowances must each fall below 62.0% of their current values if all four can vary freely up to a common fractional limit and each fitted scattering peak can move by one bin. This threshold excludes the spacing-only prediction. It gives an experimental precision target.

## Test on the reserved condition

Write r for the effective distance between sites that exchange excitation and d for the stacking period. With a common ratio r/d, fixed transfer radius R₀, fixed lifetime ratio and fixed geometric prefactor, the source model gives H proportional to q², where H is the hopping length and q = 2π/d. Allowing the measured transfer radius to vary gives H proportional to R₀³q². We used each discovery condition in turn to predict octyl. The paper's fitted peak components give q of 0.09650, 0.09723 and 0.09577 Å⁻¹ for hexyl, octyl and oleyl. The corresponding inferred H values are 834, 941 and 719 nm. No calibration used the held optical value. One complete ligand condition is the unit. Independent film-batch identifiers are unavailable.

To account for the central octyl-to-oleyl contrast using spacing alone, (r/d) for octyl would have to be 0.887 times the value for oleyl. This can be tested by measuring lateral separations. The registered 25% mismatch passed on the central fits for oleyl alone. Allowing independent reported errors erased it. Weak peaks made simple maxima sensitive to the background. Including raw and straight-background maxima, ±1 bin and the workbook's one-error H ranges admits residual factors from 0.474 to 3.149 for octyl/oleyl. A second diffraction order was too sensitive to the search window in discovery. Independent fits with three smooth backgrounds returned octyl peaks of 0.09674–0.09699 Å⁻¹. Injections that displaced a fitted peak by +0.010 Å⁻¹ and preserved measured residuals recovered +0.01020 to +0.01072 Å⁻¹ across the three conditions.

## Optical precision needed to distinguish the models

This calculation followed the held test. For each condition the workbook gives H = √(T² − P²), where T is total diffusion length and P is the range attributed to photon recycling.

| Condition | T ± source error (nm) | P ± source error (nm) |
|---|---:|---:|
| Octyl | 1052.36 ± 103.77 | 470.94 ± 92.06 |
| Oleyl | 794.42 ± 59.72 | 338.41 ± 107.19 |

Multiply all four component errors by k. The smallest possible octyl H uses low T and high P. The largest possible oleyl H uses high T and low P. These extrema determine exactly when the optical ratio first reaches the predicted value. At the native peaks this occurs at k = 0.70860 for spacing alone. Allowing ±0.00074 Å⁻¹ per peak moves contact to **k = 0.62007**. At contact the two lengths can be 835.09 and 785.72 nm. Pooling the three independently refitted peak centers and adding the same bin allowance gives k = 0.53145. At full optical error the two models are compatible even at the native peaks. For the transfer-radius model with its radii held fixed, contact at the native peaks occurs as early as k = 0.06428. These are deterministic simultaneous error scenarios. A known covariance or a common calibration error would change the allowed range.

The source worksheet also gives a separate error for H. If the component errors are interpreted as standard deviations, first-order propagation of H gives a maximum possible standard deviation of (T σT + P σP)/H over every possible correlation. For oleyl this is 116.47 nm. The worksheet's 165.45 nm exceeds that limit. Thus the row-38 value cannot be reproduced by first-order propagation of those two component errors alone. Additional uncertainty or a different error convention could justify a larger allowance. The precision calculation uses the two component entries directly.

## Limits and next test

The holdout tests transfer to one specified ligand summary. The fitted photon contribution, the lifetime ratio and the mapping from out-of-plane period to lateral hopping distance all matter. A direct test would measure in-plane spacing, transfer radius, total spreading and photon recycling on the same independently prepared octyl and oleyl films. If lateral and vertical distances scale together and the central optical contrast persists below the precision threshold, a spacing-only account with fixed lifetime ratio and transfer strength fails. A lateral-to-vertical spacing ratio near 0.887 of the oleyl value would instead keep distance variation viable.

## Reproduction

Run the following from the package directory with bash, Python 3, base R, bubblewrap and util-linux. Supply a readable shared lock file as the second argument to the download script when running outside the pilot. The isolated analysis uses one core and reads the verified input without executing the source MATLAB files or spreadsheet formulas.

```sh
touch /tmp/ntu-figure3-download.lock
sh files/acquire.sh inputs /tmp/ntu-figure3-download.lock
sh files/replay.sh inputs > replay.txt
cmp replay.txt files/central-rerun.txt
```

The prediction, source record, author check and rerun are in files/. Codex (GPT-6) conducted and wrote this analysis. SCI pilot role material-1 is responsible for the author check.
