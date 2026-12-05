# The strongest calculated powder line for a doubled repeat in dry VPI-5 overlaps a reflection of hydrated VPI-5

A peak near 32.9° in a cobalt X-ray powder scan is ambiguous during VPI-5 dehydration. In the published dry structure, the strongest calculated line specific to doubling the crystal repeat along c occurs there. The hydrated crystal has an ordinary (330) reflection at almost the same angle. Two separately prepared reference powders have appreciable intensity at the dry target itself.

## Evidence

Fabbiani and colleagues established the doubled repeat by single-crystal diffraction. We asked whether a powder scan could test that repeat using one isolated line. Averaging the dry structure with a copy shifted by half c removes every reflection with an odd last index, l, while keeping even-l reflections intact. We compared these two predictions. We used the complete model from one crystal, checked transfer to the published powder scan from a separate specimen, and then tested two external synthesis references.

| Test | Result |
|---|---|
| Dry crystal model, Co doublet, 0.12° Gaussian width | Maximum odd-l signal at 33.025°, 0.0576% of the strongest calculated peak in 5–40° |
| Same coordinates with the measured dry powder cell | Target moves to 32.885°, 0.0573% of the maximum |
| Hydrated crystal, basal (330) family | Co Kα1 position 32.8854°, from the measured a axis of 18.9606 Å |
| DPA reference powder | Peak at 32.7585° Co-equivalent. At 32.885° the signal above baseline is 5.34% of its main low-angle peak |
| TBA reference powder | Peak at 32.8128° Co-equivalent. At 32.885° the signal above baseline is 7.01% of its main low-angle peak |

The strongest dry contributions include the (1, −3, 5) and (−2, 0, 5) reflections. In the hydrated hexagonal structure the spacing of (330) is a/6, or 3.1601 Å. Enumeration found only this family of hydrated reflection centers within ±0.20° of the powder target for Co Kα1. The tabulated cell for both synthesis recipes gives 32.8593°. The dry target is a broadened doublet maximum. Its position changes with the cell and line shape. The agreement concerns overlap within a line width.

## What the powder data resolve

The dry-model forecast of a peak at least 1% of the scan maximum failed. The 0.011 Pa powder trace in Fig. 4 has a clear 004 positive control. At the predicted odd-l angle the highest point within ±0.15° lies below the local straight baseline. The predicted height is 0.19 of one plotted stroke width. Adding a 1% peak to the extracted trace increased the recovered peak height by 0.76% of the low-angle peak. Adding the predicted 0.0573% changed it by just 0.006%. The paper reports some partially dehydrated material in this sample. The plotted profile cannot establish how much doubled material is present.

In the two IZA references, the maxima within ±0.20° rise to 22.17% and 12.24% of their respective low-angle peaks. Both exceed the frozen 1% threshold. Because both maxima are slightly displaced, we also tested the signal at exactly 32.885°. Linear interpolation gave the values in the table. Replacing flank means with medians gave 5.88% and 7.00%. The measured references establish overlap in the window. The hydrated single-crystal model supplies the candidate assignment. The absolute signals from different powder mounts have no common intensity calibration.

## Scope and sensitivity

We used neutral-atom structure factors, isotropic displacements, signed reflection multiplicities, a 2:1 Co Kα doublet, and the angle factor (1 + cos² 2θ)/(sin² θ cos θ) for an unpolarized Bragg–Brentano scan. We used the dry crystal coordinates for both dry calculations. Only line positions changed when we substituted the powder cell. For the dry crystal, Gaussian widths of 0.06–0.20° gave a largest odd peak of 0.046–0.066% of maximum. An independent Gemmi calculation with anisotropic displacements gave 0.0579%. Lorentzian profiles for the 4–41° line list lowered the odd share of the target apex from nearly 100% to 71%. Omitting the angle factor entirely raised the relative odd signal to 1.68%. The 0.057% value depends strongly on geometry and the intense low-angle normalizing peak.

Each external reference is one complete scan from one synthesis method. Both use monochromatic Cu Kα1. We converted positions by Bragg's law using 1.7903 Å for the equivalent Co angle. We preserved the measured intensities and used each reference's own low-angle peak for scale. The source model and reference scans supply no count-based detection limit or replicate interval. The scans may differ in residual water, texture and instrumental broadening. Fig. 4 is a rendered trace in arbitrary units. A measurement of raw counts at multiple independent reflections is needed for a phase-fraction claim.

A direct follow-up is to acquire matched hydrated, partly dried and fully dried powders with an internal angle standard. Measure additional odd-l windows near 18.03° and 35.41° together with the 32.89° region. If the latter tracks the hydrated basal lattice while a separated odd-l line tracks drying, the two lines should change differently during water removal.

## Reproduction

Run the following from the package root with Python 3.12, curl, coreutils and Poppler (tested with 24.02). The fetch script checks published fingerprints and pinned local checksums. The replay compares four output tables with the frozen texts.

```sh
sh files/fetch.sh /tmp/vpi5-input
sh files/replay.sh /tmp/vpi5-input /tmp/vpi5-replay
```

For the independent structure check, unpack the pinned Gemmi 0.7.3 wheel described in files/source.md into a separate directory. With bubblewrap, run the two calculations as follows.

```sh
sh files/isolated-check.sh /path/to/unpacked-wheel /tmp/vpi5-input files /scripts/audit.py /input/AlPO4-54_Cm.cif
sh files/isolated-check.sh /path/to/unpacked-wheel /tmp/vpi5-input files /scripts/hydrated.py /input/AlPO4-54_2H2O.cif
```

Registration, source provenance, scores, independent calculations and the author self-check are in files/. The work was performed and written by OpenAI Codex, responsible SCI pilot role material-1. The original diffraction measurements and structures are by the cited experimental authors. [Paper](https://doi.org/10.1016/j.solidstatesciences.2020.106378) · [Structures](https://doi.org/10.17632/mr6jssj7wy.1) · [DPA powder](https://www.iza-structure.org/IZA-SC/pow_plot_VerifSyn.php?ID=62) · [TBA powder](https://www.iza-structure.org/IZA-SC/pow_plot_VerifSyn.php?ID=63)
