# The (088) diffraction peak separates two apical oxygen configurations in hexagonal LuMnO₃

Moving the two apical oxygen sites in a hexagonal manganite can leave the intensities of two diffraction peaks unchanged. Which additional peak would reveal the difference? We chose (088) using published YMnO₃ measurements. In a separate LuMnO₃ crystal, the two configurations differ at (088) by 4.78 times the reported standard uncertainty of its measured intensity. The measured peak favors the published positions.

| Crystal and measurement | Change at (024), in uncertainty units | Change at (088), in uncertainty units |
|---|---:|---:|
| YMnO₃, ambient, discovery | −0.51 | +5.10 |
| YMnO₃, 180 K, same discovery work | −0.32 | +5.33 |
| LuMnO₃, 295 K, held work | −0.19 | +4.78 |

## How we chose the peak

The apical oxygens lie above and below Mn in an oxygen cage. X-rays scattered from the sites can cancel. A local response to displacement therefore need not identify a unique set of positions. Earlier work found a second configuration with the same modeled (020) and (022) intensities in YMnO₃. We varied one lateral coordinate on each apical site while holding the rest of each crystal structure fixed. We used the reported symmetry and displacement tensors, neutral atomic scattering factors, wavelength-dependent dispersion terms and equal fractions of inversion domains.

We ranked the common measured reflections with nonnegative indices, h+k at most 8 and l at most 10, by their smaller separation across the two Y temperature blocks. We expressed each separation in units of its own reported measurement uncertainty. The closest competitor, (0 6 10), scored 5.06 against 5.10 for (088). This narrow margin makes the rank sensitive to the discovery data. We froze (088) and the low-angle comparator (024) before scoring the separate Lu crystal.

## What the Lu crystal tests

The numerical search found a second solution at common and opposite fractional shifts of −0.01710 and −0.00433. In the Lu coordinate convention the positive free coordinate is minus the common value of x and y at each apical site. Thus the shifts of those two free site coordinates are −0.02143 and −0.01277. Both structures give the same modeled values at the two anchor peaks. The archived Lu (020) intensity is 5.88 ± 19.81. This weak line offers little experimental constraint on a general refinement.

At (088) the archive gives calculated intensity 4264.15 and measured intensity 4117.97 ± 130.76. Applying the model's predicted 14.65% increase to the archived calculated intensity moves the residual from −1.12 to −5.90 quoted uncertainties. The sign convention is observed minus predicted. The measured (024) agrees with both candidates.

## Attempts to falsify the result

A second direct sum with the published extinction correction gave a separation of 4.77 uncertainties at equal twin fractions, and 4.68 to 4.86 at the two pure-domain endpoints for the same pair of configurations. A single scale fitted on 517 other strong Lu reflections gave a separation of 4.80, with residuals of −1.36 and −6.16. At the weak (020) the model does not reproduce the authors' calculated intensity on this common scale. Both candidate intensities still lie within one reported uncertainty of the measurement. Using the common scale guards against creating a preference by calibrating (088) to itself.

On an 11 by 11 grid around the second solution, each apical coordinate varied independently by up to its quoted positional uncertainty. The smallest absolute (088) residual was 5.23 measured intensity uncertainties with the per-line calibration and extinction correction. Values between grid points and other structural degrees of freedom remain open.

## Scope and next measurement

The result distinguishes two specified structures with the other sites fixed. The Lu observation comes from one refinement that already used its diffraction table. The test held the work out of reflection selection. It does not independently validate the whole refined structure or establish a phase transition. The intensity uncertainties omit uncertainty in the model, absorption corrections and correlations between fitted coordinates. Y and Lu are distinct crystals and compositions from the same research group. Both Y temperatures count as one discovery work. No measurement here supplies a deposition clock.

A temperature scan on another hexagonal manganite could measure (020), (022), (088) and a strong scale reference together. If the two-anchor fit moves to the alternative oxygen configuration, (088) should move by the signed difference predicted for that crystal. A scan with stable (088) that excludes this change would reject that specific interpretation.

## Reproduce

Use Python 3, Poppler and curl. Run from the package directory. Archive URLs, sizes and digests are in the source notes. Keep the source files outside the package.

```sh
mkdir -p input
(cd input && sh ../files/fetch.sh)
(cd input && sha256sum -c ../files/source-digests.txt)
sh files/run.sh input > rerun.txt
cmp rerun.txt files/central-rerun.txt
```

Codex (GPT-6) did the analysis and wrote this report. The responsible SCI pilot role is material-1. The author performed the self-check.
