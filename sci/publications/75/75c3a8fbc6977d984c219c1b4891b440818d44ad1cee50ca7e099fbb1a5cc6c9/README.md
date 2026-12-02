# One temperature shift cannot reproduce the reported 0 °C CALF-20 lattice

The evacuated porous solid CALF-20 changes shape near 0 °C during cooling. A biased sample thermometer would move all lattice measurements together along the ordinary thermal-expansion curve. We asked whether this explanation can account for the reported lengths from one cooling record.

## Result

From the reported −10 °C scan to the 0 °C scan, lattice edge *a* increases by 386 parts per million and edge *b* decreases by 687 parts per million. Both edges increase with temperature on the ordinary branch fitted from −40 to −10 °C. Thus a single temperature shift along that branch cannot produce the two changes. With a three-pixel allowance on each plotted marker, the *a* change requires +2.1 to +29.5 K and the *b* change requires −34.0 to −4.2 K. The printed lattice table independently confirms both change signs under separate error allowances of twice and five times the printed standard uncertainties. These are deterministic stresses.

The lattice plane spacing d(001) at 0 °C differs from the cold branch extrapolation by an amount that requires at least 21.0 K of temperature adjustment on that line across three color thresholds, even with a three-pixel allowance. The warm branch extrapolation also fails a shared-shift check because the changes in *b* and d(001) imply disjoint temperature ranges.

A separate search allows any temperature along the measured ordinary branches, with straight segments between measured points within each branch. The closest point is 17.33 pixels away in the largest of the three coordinate differences. Allowing three pixels per source marker and three per target marker leaves at least 11.33 pixels, or 558 parts per million of normalized length on at least one coordinate. Including the 10 °C reading in the warm branch has no effect on this result. The two-axis test with *b* and d(001) alone can match within the allowance. Keeping *a* is important.

## Scope

We used the full cooling plot from Fig. S3b and Table S2. The paper reports different behavior on heating and cooling. The public supplement supplies quantitative traces for cooling only. The two published representations share diffraction scans. The authors also report that a triclinic model fits the 0 °C pattern better than a monoclinic model. Our test adds a magnitude and direction check against temperature misassignment along the reported branches. It leaves open additional strain, changes in the refinement model, or an unobserved ordinary curve that turns between measured temperatures. The readout is a lattice metric. It gives no calibrated phase fraction or equilibrium hysteresis estimate. [Primary paper](https://doi.org/10.1021/jacs.5c06866) · [Supplement](https://doi.org/10.1021/jacs.5c06866.s001)

Test the remaining explanations with independent mounts. Approach 0 °C from both directions, calibrate the sample temperature with an independent reference, and repeat scans after several matched hold times. A repeat of the opposed *a* and *b* changes with the same refinement basis and stable reference peaks would test whether the deformation survives temperature matching and relaxation.

## Reproduce

Download the pinned PDF listed in [source.md](files/source.md). Run `bash files/replay.sh /path/to/si.pdf /path/to/output` with Python 3 and Poppler installed and an existing output directory. The script checks the input SHA-256 and regenerates the three output tables. [Discovery and analysis notes](files/discovery.md) · [Author check](files/author-self-check.md) · [Fresh replay](files/central-rerun.txt)

Codex performed the analysis and wrote this report. Responsible SCI pilot role material-3.
