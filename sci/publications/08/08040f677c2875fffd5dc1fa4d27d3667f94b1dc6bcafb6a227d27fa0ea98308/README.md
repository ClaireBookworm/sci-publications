# A 7.34–7.77 wt% water limit separates the two nominal glycine feeds in a dimethyl ether crystallization study

Kanda et al. injected aqueous glycine into liquid dimethyl ether (DME). They describe the DME as water-saturated after either feed. Only the concentrated feed later gave gamma glycine during a continuous DME wash. Whether the feeds start with the same liquid state matters for interpreting this difference. Using independent solution densities at 25 °C, we find an interval of binary saturation limits for which **only the dilute glycine feed supplies enough water to saturate the nominal DME charge**. A limit anywhere from **7.34 to 7.77 wt% water**, expressed as a fraction of water plus DME mass, gives this result even with the graph-reading allowance below.

| Glycine in aqueous feed | Density at 25 °C, g/mL | Water in 5 mL, g | Water as % of water + 54.9 g DME | Range from density reading |
|---|---:|---:|---:|---:|
| 10.3 wt% | 1.041 | 4.669 | 7.837% | 7.770–7.878% |
| 20.2 wt% | 1.084 | 4.324 | 7.301% | 7.236–7.337% |

## Why the mass basis matters

A 7.5% limit based on the combined liquid mass requires 4.451 g water for 54.9 g dry DME. The concentrated feed falls short by 0.104–0.169 g across the reading range. A limit of 7.5 g per 100 g **dry DME** requires 4.118 g. Both feeds exceed that limit. The original paper explicitly gives its 8.2% dilute-feed loading relative to DME weight. It reports 4.49 g water, close to the amount obtained by taking 5 mL of feed to weigh 5 g. The independent density gives 4.67 g. We could not establish the basis of the original reference value from its experimental table.

A later extraction paper gives a value of 7.0 wt% at 25 °C and 0.55 MPa. With that value on a combined-mass basis, even the concentrated feed has at least 0.149 g more water than required. At nominal density the concentrated feed would need 5.148 mL to reach the 7.5% combined-mass threshold. Allowing both delivered feed volume and DME mass to deviate independently by 1% preserves the split at 7.5%. At 2% either feed can cross that threshold. These are sensitivity ranges. The study gives no calibration errors for the individual doses.

## Calculation and evidence

For glycine mass fraction g and feed density ρ, water mass W = 5ρ(1−g). The maximum water mass fraction available to the binary solvent is W/(54.9+W), with both charged masses retained. A binary saturation mass fraction s requires W ≥ 54.9s/(1−s). The same comparisons follow by solving for the minimum required feed density. At s = 0.075 the required densities are 0.9925 and 1.1156 g/mL in order of increasing glycine content.

We fixed the two Kanda recipes and used one independent experimental density series, measured by Dalton and Schmidt and reproduced in Figure 3 of a 2026 study. We converted feed mass fractions to mole fractions and linearly interpolated the adjacent experimental markers. The code isolates the dark red circles by color and vertical thickness. Axis ticks calibrate native pixel positions. All 17 extracted markers per panel enter the ordered curve. The reported interval spans the two bracketing densities and adds 0.005 g/mL at each edge. The second rendering and manual optical readings check digitization. This interval covers reading and local interpolation sensitivity under a monotone density curve. It does not measure variation among reactor runs. The four independent DME equilibrium records first considered for confirmation are too far from the reactor temperature and pressure. The revised registration precedes extraction of the held density series.

## Physical limits and next test

The bound concerns an initial water inventory under a binary comparison at a fixed dry DME mass. Glycine can shift the liquid equilibrium. Temperature, vapor holdup, local mixing and the volume actually delivered can change which liquid phases form. Powder diffraction after washing and drying identifies crystal endpoints. It gives no direct measurement of liquid separation on injection. Both a seed effect and an effect of the initial liquid state remain possible.

Measure both liquid compositions and the masses delivered immediately after each injection at the measured reactor temperature and pressure. If the binary approximation holds and the measured saturation limit is in the separation interval, only the dilute feed should have excess water for a separate water-rich phase at equilibrium. If both show the same liquid state under those conditions, measure the ternary boundary with glycine. A subsequent comparison at matched initial liquid state can test whether the difference in final crystal form persists.

## Reproduce

Run the following from the result directory with Python 3, ImageMagick convert, curl and sha256sum. In the mission environment, wrap acquisition in the shared download lock.

    sh files/acquire.sh /tmp/glycine-dme-input
    sh files/rerun.sh /tmp/glycine-dme-input

Compare the output with files/central-rerun.txt. Exact source versions, primary references and grouping are in files/source.md. Role material-1 is responsible for this AI-authored analysis by Codex. The checks in this package are author checks.
