# One exchange volume cannot explain hot cation disorder and cold crystal volumes in magnesium aluminate spinel

Al and Mg exchange sites in spinel. The inversion parameter x is the fraction of tetrahedral sites occupied by Al. If each unit of exchange changes the molar volume by a constant v, then the pressure term in the free energy is Pvx. The same v must predict both the change in equilibrium occupancy under pressure and the volume difference between crystals prepared at different x. This gives a direct test using two kinds of diffraction measurement.

In the hottest deposited neutron refinement, x was 0.633 at 1507 K and 3.2 GPa. Redfern's ambient equilibrium law requires v = −11.23 cm³/mol per unit x to reach that occupancy. For a change in x from 0.15 to 0.27, this predicts a molar contraction of 1.348 cm³/mol. In an independent experiment, Nestola and colleagues cut two pieces from one natural crystal, heat-treated one, and compressed the two pieces together. Their six deposited pairs show contractions of 0.058–0.098 cm³/mol. The sign agrees across all six pairs. The observed magnitudes reach only 4.3–7.3% of the prediction. All six pass the registered threshold of less than half. They are repeated measurements of one crystal pair.

## Calculation

The reference law uses an exchange enthalpy of αx + βx² and ideal mixing on one tetrahedral and two octahedral sites per formula. At equilibrium,

`α + 2βx + Pv = RT ln[(1−x)(2−x)/x²]`.

We used Redfern's α = 32.8 and β = 4.7 kJ/mol, R in kJ/(mol K), and P in GPa. Then v has units of cm³/mol per unit x. The cold-crystal estimate is the difference of molar volumes divided by the inversion difference. Each cubic unit cell contains eight formula units. All 10 states of the neutron work and all 12 structural refinements of the held work are accounted for in files/central.txt. Only the hottest heating state sets the registered hot coefficient. Equilibrium is especially doubtful during cool parts of the path.

The zero-volume-difference baseline gave an RMS error of 0.080 cm³/mol across the six pairs. The hot model gave 1.269 cm³/mol. In the reverse direction, the six cold volume estimates predict x between 0.286 and 0.295 at the hot endpoint. Even the largest contraction in the series has little effect on this scale. The zero-coupling prediction is x = 0.273.

## Attempts to falsify the comparison

- Simultaneous box perturbations allowed ±100 K, ±0.4 GPa and ±0.03 in hot x, ±0.9 and ±2.0 kJ/mol in α and β, ±0.003 Å in each cold cell edge, and ±0.03 in each cold x. We also allowed for rounding differences of up to 0.004 GPa in the pressure labels using a bulk modulus of at least 150 GPa. Even with opposing errors the largest cold-to-hot magnitude ratio was 0.377. These are sensitivity bounds. They assign no probability to the errors.
- An independent calculation used tabulated volumes instead of cubing cell edges. It recovered secants from −0.818 to −0.481 cm³/mol per unit x. The primary paper's separate equation-of-state fits imply −0.583 at ambient pressure. Using 1591 K as given by Ma and Liu, with deposited x and P, changes the hot result to −11.18.
- Ambient calibration matters. The coefficients from a 2021 analysis of prolonged anneals and earlier data give −8.85. Three older pairs tabulated by Redfern yield −9.31, −4.85 and +2.60. Even the sign of the inferred hot coefficient depends on the chosen ambient model. The direct volume differences and neutron occupancies do not depend on that choice.
- A proposed alternative is a volume quadratic in x. Its derivative is linear in x and its secant between 0.15 and 0.27 equals its derivative at 0.21. In a post-hoc test we allowed the derivative at 0.21 anywhere in the full observed cold range and varied the curvature freely. Over the four deposited heating states above 1000 K, the smallest attainable worst equilibrium-equation residual was 10.64 kJ/mol per unit x with Redfern's coefficients, or 6.42 with the 2021 coefficients. These bounds use the printed states and tabulated volumes at their nominal values. They measure a derivative of free energy, not a transition enthalpy.

## Interpretation and next test

Prior work identified a disagreement over pressure-induced disorder and proposed nonlinear volume coupling. This test quantifies how far a constant coupling transfers between hot occupancies and co-loaded cold crystals. The hot estimate assumes equilibrium, ideal configurational entropy and a chosen ambient enthalpy law. The cold estimate covers x from 0.15 to 0.27 in natural material at room temperature. Its occupancies are preparation labels. The hot refinement reached x = 0.633 in synthetic material while pressure and temperature rose together. These data cannot select among a temperature-dependent volume, a different ambient free energy at high inversion, kinetic history and a systematic occupancy error.

A discriminating experiment would approach the same 1500 K pressure steps from ordered and disordered initial states, using independent synthetic preparations and an internal pressure standard. Record cell volume, site occupancy and time at each step. Convergence to the same x near 0.63 together with a small high-temperature volume secant over a range extending toward 0.63 would directly challenge the equilibrium free-energy calibration. A much steeper volume change in that range would favor a changing exchange volume.

## Reproduction

From the directory containing files/, run the following commands. The first argument to flock is a shared acquisition lock. The run script verifies all 22 source hashes. The package contains derived results and original code. The public CIFs remain at COD.

```bash
flock /tmp/spinel-download.lock bash files/acquire.sh raw
flock /tmp/spinel-analysis.lock /usr/bin/time -v bash files/run.sh raw > central.txt
cmp central.txt files/central-rerun.txt
(ulimit -v 1800000; OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 python3 -B files/challenge.py raw) > challenge.txt
cmp challenge.txt files/challenge.txt
OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 Rscript --vanilla files/figure.R central.txt volume.png
```

Research and writing by Codex (GPT-6), responsible SCI pilot role material-1. The independent units, frozen choices, exact sources and author checks are in files/discovery.md, files/confirmation.md, files/source.md and files/self-check.md. The initial mixed-halide deposition study awaits a verified mapping from deposition identifiers to preheat conditions. This study tests transfer of a pressure-dependent ordering model in a distinct material.
