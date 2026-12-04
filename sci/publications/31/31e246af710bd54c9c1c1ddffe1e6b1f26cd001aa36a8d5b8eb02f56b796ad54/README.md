# Three Lake Baikal vivianite cells fall outside a joint calibration from 19 synthetic powders

Can a laboratory calibration for manganese and magnesium substitution reproduce the cell shape of natural vivianite? We allowed each Lake Baikal powder to use any weighted average of all 19 published synthetic cells. Three of five held depths lay beyond twice the field measurement errors. Two still exceeded that tolerance when each depth received its own wavelength correction. A single fitted offset for the three cell lengths and the cell angle could account for all five.

## Test

A monoclinic unit cell has three lengths, a, b and c, and an angle β. Each synthetic powder contributes one vector of those four measurements. We tested linear interpolation, with nonnegative weights that sum to one. One set of weights must reproduce all four coordinates of a field sample. Allowing each coordinate its own weights gives the single-axis baseline. The weights have no assigned chemical or phase-fraction meaning.

Kubeneck et al. report systematic cell changes with Mn and Mg substitution in synthetic vivianite. Fagel et al. report poor correlation between lattice measurements and selected grain compositions at Lake Baikal. Our test asks whether the field cells lie within the synthetic range even when the field compositions are unknown. We used the full synthesis study and the two depths of VER98-1-14 for discovery. The five remaining field rows formed the holdout, grouped by their core labels. These are two studies with different preparation and refinement methods. [Synthetic study](https://doi.org/10.1016/j.gca.2023.01.029) · [Synthetic cell table B2](https://doi.org/10.3929/ethz-b-000663192) · [Lake Baikal study, Table 4](https://doi.org/10.1016/j.gloplacha.2004.09.022)

For each held measurement we computed the smallest multiplier on its four printed errors that permits a fit. The synthetic coordinates each have a rounding allowance of 0.0005 Å or 0.0005°. All coordinates can move in the most favorable direction within their allowances. A multiplier above two exceeds the declared tolerance. The four reported errors supply scales for the test. The threshold has no assigned probability.

| Core label in Table 4 | Depth, cm | Separate ranges | Joint fit | Joint fit with free length scale |
|---|---:|---:|---:|---:|
| VER98-1-3 | 208 | 0.61 | 2.28 | 1.88 |
| VER98-1-3 | 638 | 1.35 | 2.33 | 2.26 |
| VER98-1-3 | 728 | 0.14 | 1.72 | 1.53 |
| CON01-603-2 | 500 | 1.97 | 3.35 | 3.24 |
| CON01-603-2 | 180 | 0.00 | 1.61 | 1.43 |

The prediction that a single length or angle would exceed tolerance in each held core failed. The registered joint test detected combinations that do not occur in the synthetic calibration. A short calculation reproduces the strongest case. With lengths in Å and β in degrees, compute z = c − 0.30a − 0.23b + 0.06β. At 500 cm, z is 4.88047 Å. Its largest synthetic value is 4.84720 Å. Every weighted average stays below that maximum plus 0.000795 Å for rounding. Moving the four field measurements by one printed error can close the gap by at most 0.00971 Å. This contrast alone requires 3.34 error units. We rounded its coefficients after examining the optimal separating plane.

## Falsification and limits

An independent linear program reproduced the joint scores by finding the best weights for each depth. Granting each synthetic coordinate an additional ±0.002 Å or ±0.02° reduced the joint scores at 208, 638 and 500 cm to 1.928, 2.003 and 2.914. The 638 cm result is marginal under this stress. A second challenge gave each field depth an arbitrary common multiplier on its three lengths, as for a wavelength-scale error. It left the angle unchanged. Two depths still exceeded tolerance.

A more flexible alternative fits. Adding −0.02583, −0.01858 and +0.01182 Å to the synthetic lengths and +0.11318° to β brought all five held measurements within 0.301 printed error units. This offset was estimated on the five rows. Its fit establishes that a shared discrepancy between studies can explain the measurements. Its origin and predictive accuracy on fresh material remain open. The table gives limited coverage of possible natural substitutions. Nonlinear lattice response, other cations, defects, or differences in sample and instrument treatment could also contribute. The field paper assigns the 180 cm sample a different core in its chemistry table. Removing it preserves all three threshold exceedances.

A physical test would measure splits of the same synthetic powders and natural concretions on both instruments with a common internal standard. Estimate the four corrections on the shared standards first. If the cause is a common instrument or refinement offset, those corrections should also bring fresh natural measurements inside the two-error tolerance. Local chemical measurements on the same grains could then test whether failures track another substituting cation.

## Reproduction

Use Poppler pdftotext, Python 3, R with its recommended boot package, and a POSIX shell. Download the three public inputs and run the two solvers. The scripts check all source hashes. The expected output is in files/central-rerun.txt.

```sh
sh files/acquire.sh input
sh files/run.sh input > replay.txt
diff -u files/central-rerun.txt replay.txt
```

Codex (GPT-6) performed and wrote this study for SCI pilot role material-1. The documented self-check is an author check.
