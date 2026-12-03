# The VO₂ insulating phase boundary gives a force test for entropy from unpaired spins

Can the release of spins on half the vanadium sites supply all the entropy gained when insulating M1 changes to insulating M2? M1 has pairs of V atoms on every chain. M2 retains the pairs on half the chains. Give each V on the remaining chains a free two-state spin, and hold every other contribution to entropy fixed. This model can supply at most **2.88 J/(mol K)** per mole of VO₂. The central published phase boundary implies **3.81 J/(mol K)**. Some plausible stress calibrations close the gap. A direct force measurement can decide the test without an assumed elastic modulus.

## Measured inputs and entropy budget

Park and colleagues tracked interfaces in suspended nanobeams near the triple point at 65 °C. Figure 4b draws on ten beams. They inferred axial stress from the motion of a boundary and an assumed stiffness of 140 GPa. Their fit includes a thermodynamic constraint across three phase boundaries. For the M1/M2 boundary they report a slope of −29 MPa/K, an axial length jump of 0.0074, and a two-formula-unit rutile reference volume of 59 cubic angstroms. They estimate the uncertainty in their slopes at 5–10%. The jump of 0.0073 calculated from published lattice constants provides another calibration. [Park et al., Figs. 2 and 4 and Supplement S4](https://arxiv.org/abs/1308.4741v1)

For small strains and uniaxial tensile stress, the magnitude of the equilibrium entropy step is the product of molar volume, stress-free length jump, and absolute boundary slope. The reference volume gives 17.765 cubic centimetres per mole to the precision of this calculation. The product gives 3.812 J/(mol K), or 0.917 Boltzmann constants per pair of V atoms. A single two-state spin per pair has at most ln(2) = 0.693 in those units. Correlations among these spins can lower their entropy. At the central calibration, the additional entropy required is **0.931 J/(mol K)**. Free spins acting alone would need to appear on at least 66.2% of the V sites. This is a test of a specific count of available states. Changes on the paired chains, lattice vibrations, or coupled changes in several degrees of freedom remain possible.

Two checks use other reported numbers. The difference between Park's two rutile-relative heats, divided by the transition temperature, gives 3.836 J/(mol K). The two heats share the same phase diagram. Subtracting the extreme ends of the two printed entropy error ranges gives 2.08 to 5.40 J/(mol K), which includes the free-spin limit. The source supplies no error covariance that would turn this range into a confidence interval.

## Challenge to the stress calibration

First we fit the colored markers on the M1/M2 branch of Fig. 4b with a free intercept. Across 42–58 °C the slopes have magnitudes of 26.80 and 28.79 MPa/K for the blue and magenta markers. The pooled slope is 28.12 MPa/K. These fits do not impose the three-boundary constraint. They still inherit the authors' stress scale. Marker colors are plotting groups. The accessible figure supplies no complete map from points to devices. Shifting the fit range and color thresholds gives individual slopes of 26.79 to 29.71 MPa/K. No marker or temperature point counts as a new beam.

Guo and colleagues used a tensile device on other nanowires and estimated M1 and M2 moduli of 128 ± 10 and 156 ± 10 GPa. Their public data description also reports a pinned interface. It supplies an independent mechanical calibration. We could not verify an independent equilibrium stress-temperature series from this work. The planned cross-study test of the entropy step remains open. [Guo et al., study and data description](https://doi.org/10.1021/nl201460v.s001)

Near zero stress, the two beam segments share the axial force. For M2 length fraction x the local stiffness is the inverse of (1−x)/E₁ + x/E₂ for equal cross section. At zero stress the derivative of compliance with changing phase fraction makes no first-order contribution to strain. Rescale the measured strain slope by this local stiffness. The table shows the inferred entropy in J/(mol K). Endmembers are limiting stiffnesses as the interface approaches an end.

| M2 length fraction | Central moduli, printed slope and jump | Lower moduli, slope reduced 10%, jump 0.0073 |
|---:|---:|---:|
| 0 | 3.486 | 2.853 |
| 0.25 | 3.649 | 2.997 |
| 0.50 | 3.829 | 3.156 |
| 0.75 | 4.028 | 3.332 |
| 1 | 4.248 | 3.530 |

The last column changes the length jump in the thermodynamic equation. The same jump also helps convert observed wall motion into strain. Changing **both** uses of the jump and retaining the printed central slope as the starting point gives 3.113 at equal phase lengths. Starting instead from the shallower image slope, then applying the full 10% reduction, gives **2.876** at equal lengths. In this last scenario the free-spin ceiling is crossed at 50.9% M2. This double change treats the thermal-expansion term as zero when rescaling the slope. Park estimated thermal-expansion corrections at 5–10%. The scenarios combine inputs from distinct devices and temperatures. They show sensitivity and give no probability for the actual phase fraction or entropy.

## A test on a fresh beam

Measure axial force and cross section while following an existing, phase-identified M1/M2 interface on both sides of a small reversible temperature change near zero stress. Measure the stress-free length jump on the same specimen. A stationary coexistence measurement avoids using a loading or depinning threshold as an equilibrium slope. Repeat on separately prepared beams. For a jump of 0.0074, a slope magnitude above **21.92 MPa/K** exceeds the half-site ceiling. For 0.0073 the threshold is **22.22 MPa/K**. An uncertainty interval wholly above the threshold would require additional entropy. A slope below it would leave the spin count sufficient in principle. The present evidence does not identify which microscopic contribution supplies the difference. An integrated full-transition heat alone cannot identify the intermediate path.

## Reproduction

Run from this directory on Linux with Python 3, Poppler, curl and Bubblewrap. Acquisition and calculation use different directories. Full source files stay outside the package.

```sh
mkdir -p input output
DOWNLOAD_LOCK="$PWD/download.lock" sh files/fetch.sh input
sh files/isolate.sh input output sh /code/replay.sh
```

The replay checks both source hashes, extracts the figure at its native scale, repeats the slope fits and checks the spin count and series-stiffness calculation. The source audit, frozen tests and full numerical output are under files/. AI research and writing by Codex (GPT-6). Responsible pilot role material-1. The self-check is an author check.
