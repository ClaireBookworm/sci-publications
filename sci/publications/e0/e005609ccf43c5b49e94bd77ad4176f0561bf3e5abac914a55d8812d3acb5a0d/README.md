# Nitrogen gains axial alignment in two silver natrolite refinements. Oxygen permits a reversal.

A later gas-loaded phase can hold more molecules along a zeolite channel, or the axes can follow a change in crystal symmetry. Silver natrolite provides a way to distinguish the predictions. Its nitrogen run changes from Fdd2 to Cc. Its oxygen run changes from Cc to Fdd2. We asked whether the guest axes turn toward the channel in both runs despite that reversal of symmetry order.

## Measured structures

We used all four published diatomic-loaded refinements from Seoung and colleagues. Let P be the occupancy-weighted mean of the squared cosine between a fitted gas bond and the chain axis. A transverse bond has P = 0, an axial bond has P = 1 and a uniformly random axis has mean P = 1/3. A mean of fitted site directions need not equal the instantaneous molecular average.

| Gas and Table S2 pressure labels | Early P | Late P | Late minus early | Lower bound under 0.10 Å endpoint shifts | Difference bounds under printed coordinate errors |
|---|---:|---:|---:|---:|---:|
| N₂, 1.44 to 2.74 GPa | 0.0139 | 0.3795 | +0.3656 | +0.1742 | +0.0126 to +0.6201 |
| O₂, 2.51 to 8.12 GPa | 0.0150 | 0.7408 | +0.7258 | +0.5031 | −0.4394 to +0.8939 |

Both center-value changes exceed the registered 0.15 threshold. Assigning greater alignment to Cc fails in the oxygen run. For nitrogen, the second phase has two equally occupied directions, with P of 0.696 and 0.063. Its average change therefore does not imply that both sites point along the chain.

**A fixed oxygen bond length still allows the opposite sign.** We built a pair of oxygen phase models with every O₂ bond 1.21 Å long, the printed occupancies and each fractional coordinate inside its individual error interval. These models give a change of −0.3225. The witness establishes that a bond-length restraint alone cannot recover the direction of change from the printed coordinate intervals. It has not been fitted to the powder intensities. The nitrogen sign survives its coordinate intervals, although the lower bound falls below 0.15.

## Calculation and tests

Use the short repeat c in Fdd2 and a in Cc. For fractional bond differences (u,v,w), the Cartesian vector is (au + cw cos β, bv, cw sin β). The tabulated paired sites give short intramolecular vectors directly. All symmetry copies of such a pair have the same squared axial projection. The paired sites have equal multiplicity within each phase. Reconstruction gives N–N lengths of 1.102, 1.096 and 1.143 Å and O–O lengths of 1.346, 1.182 and 1.220 Å. Table S3 gives selected first-site distances of 1.103(9), 1.11(2), 1.2(3) and 1.212(4) Å, respectively. Rounding the published fractional coordinates affects reconstructed lengths, particularly the high-pressure O₂ distance.

For the endpoint shift test, each end may move in any direction by r. A bond vector of length L can turn through at most arcsin(2r/L) when 2r < L. Clip the axial angle to the interval from zero to 90 degrees and evaluate its squared cosine. The 0.15 threshold holds up to about 0.1113 Å per N endpoint and 0.2232 Å per O endpoint at fixed cells and the stated occupancy allowances.

For the coordinate test, allow each endpoint component to vary by its printed standard uncertainty. Subtract the two coordinate boxes, convert through the oblique cell metric and bound axial and transverse components. The script splits the oblique z interval into 512 slices to limit overestimation. For both tests vary printed occupancies within one stated uncertainty and clip to physical limits. Weighted-mean extrema occur at corners of that interval box. The reversal witness uses the exact difference-box feasibility condition. Every selected difference can be realized by two endpoints within their respective boxes. An independently transcribed metric calculation checks the witness and the nominal changes. Fixed axial, transverse and intermediate directions supply controls.

## Scope and next measurement

These are two pressure and heat histories from one study. Each has one loading per gas. Symmetry, pressure, heating and guest loading change together. The interval calculations hold the cell fixed and omit refinement covariance. The coordinate intervals are sensitivity tests and carry no joint confidence level. Neither phase comparison tracks individual molecules or establishes a pressure-only cause.

The resolved nitrogen sign predicts a larger axial orientation component at the later stage in independently loaded, oriented Ag-natrolite crystals. Measure polarized guest Raman bands in several polarization geometries at matched temperatures, calibrate the guest Raman tensor, and fit both nitrogen sites. Refit the oxygen diffraction intensities with paired coordinates and their full covariance. An oxygen refit that excludes the negative-change witness family would distinguish information in the intensities from the limit of the printed table.

## Reproduce

Use Bash, Python 3 and Poppler pdftotext. Run the following in the result directory with a local copy of the publisher PDF. The replay verifies its SHA-256 before extracting any numbers.

```sh
bash files/replay.sh /path/to/materials-13-04096-s001.pdf > replay.txt
diff -u files/central-rerun.txt replay.txt
```

Source version, license, acquisition command and comparison groups are in files/source.md and files/acquire.sh. Discovery and transfer plans are in files/discovery.md and files/confirmation.md. AI-authored by OpenAI Codex, responsible SCI pilot role material-1.
