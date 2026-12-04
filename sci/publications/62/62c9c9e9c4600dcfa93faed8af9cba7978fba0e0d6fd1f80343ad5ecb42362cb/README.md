# An early peak shift predicts the main heat-release peak within 3.6 K in four vanadium oxide xerogel ramps

At 5 K/min, a powder of vanadium oxide xerogel absorbed heat most strongly near 85.2 °C and released heat most strongly near 343.4 °C in the selected windows. When the heating rate increased, these peaks moved by similar numbers of degrees. Copying the shift of the first peak predicted the second within 3.6 K in four withheld runs. Using the first peak to estimate an apparent activation energy and transferring that energy to the second peak gave errors up to 28.6 K.

## Question and evidence

Can a low-temperature event predict the temperature of a later event in a drying and crystallizing powder? The preparation paper reports water release below 100 °C. It links higher-temperature heat release to combustion of residual organics and the onset of crystallization using separate gas, thermal and diffraction measurements. The archived runs measure heat flow. They cannot assign one peak to a single reaction. The source paper and archive have different peak profiles, so we identify the strongest heat-release peak directly on each archived trace. [Primary study](https://doi.org/10.1155/2015/418024) · [Seven public calorimeter runs](https://doi.org/10.34808/vmzf-q428)

We reserved all four runs at 7.5, 12, 15 and 17 K/min before scoring outcomes. The 5, 10 and 20 K/min runs served as discovery. Masses ranged from 5.07 to 6.20 mg. We smoothed each full run on a 0.1 K grid and subtracted a straight line between the ends of each temperature window. The early window spans 55–145 °C and the main heat-release window spans 240–435 °C. The narrow windows suggested by individual literature peaks clipped the same broad signal in discovery. A weak feature near 500 °C depended strongly on the baseline. [Discovery](files/design.md) · [Frozen prediction and scoring rules](files/held-plan.md)

## Withheld predictions

Errors below are measured minus predicted. Both transfer models used the 5 K/min reference for both events and only the early peak from each new run. For the energy transfer, the early pair fixes the slope of the Kissinger relation, ln(β/T²) = a − E/(RT), with rate β and absolute temperature T. The late reference sets its own intercept. Leaving the late reference temperature fixed gave a maximum error of 10.0 K. [Kissinger's peak relation](https://doi.org/10.1021/ac60131a045)

| Rate (K/min) | Early peak (°C) | Main peak (°C) | Copied shift error (K) | Transferred energy error (K) |
|---:|---:|---:|---:|---:|
| 7.5 | 87.3 | 347.7 | +2.2 | −1.8 |
| 12 | 94.2 | 351.0 | −1.4 | −18.4 |
| 15 | 94.8 | 353.4 | +0.4 | −17.9 |
| 17 | 98.3 | 352.9 | −3.6 | −28.6 |

The initial prediction of a miss of at least 5 K failed for the registered estimator. The 5 K tolerance depended on the baseline. Widening the early window gave a worst copied-shift error of 5.9 K. Using the raw extrema gave 10.5 K. In all six settings, the worst energy-transfer error exceeded the worst copied-shift error by more than 5 K. Separate controls recovered a planted late-only shift of 8 K in both directions on three real curves. [Numerical results and controls](files/central-rerun.txt)

## How much does the early peak add?

A post hoc challenge used only the three discovery heat-release peaks to fit a rate law. That fit predicted the four held heat-release peaks within **1.45 K**, using just the ramp rate for each prediction. A slope jointly fitted to both discovery events missed by up to 9.81 K. If three late-peak calibrations are available over this range, the simpler rate-only prediction was more accurate on these runs. [Challenge design](files/challenge.md) · [Independent R calculation](files/check.R)

We also asked how closely *any* shared energy and two free intercepts could match the fourteen measured peak temperatures. For an allowed error d, substitute T−d and T+d into the rate equation. This gives an interval for each intercept at any trial E. The intervals must overlap across all seven rates for each event. Pairwise comparisons give linear inequalities in E. The smallest feasible d was **3.719 K**. Direct numerical minimization in temperature space gave the same value. Allowing separate energies gave minimum errors of 1.070 K and 0.749 K for the early and late events. Across the six processing settings the shared-energy limit ranged from 2.779 to 6.906 K. Thus a shared-energy curve can fit the primary peak set within 5 K when calibrated to all seven runs. That retrospective fit uses both peaks from every run. [Feasibility calculation](files/bounds.py) · [Sensitivity and whole-run omissions](files/bounds.txt)

## Limits and next test

These are finite errors for seven acquisitions from one archive. One run was recorded at each rate. The calibration file and measurement date also changed across the series. Unknown batch variation, kinetics, overlapping reactions and instrument lag can all affect the apparent peak positions. The fitted energies describe peak motion. The records do not establish a microscopic barrier or a phase sequence. A fresh test would randomize ramp order on replicate powder portions, measure evolved water and carbon dioxide, and record diffraction during the same ramp. If the main exotherm tracks oxidation more closely than ordering, its shift should follow the carbon dioxide peak more closely than the onset of crystalline diffraction.

## Reproduce

Python 3 with requests is needed for acquisition. The numerical analysis uses the Python standard library and base R. Exact data identity and reuse terms are in the provenance file. From the package root run the following commands. Use the mission download lock when using its shared cache.

```sh
python3 files/acquire.py /tmp/vanadium-DSC.zip
files/reproduce.sh /tmp/vanadium-DSC.zip
```

The main run uses a 1.8 GB address-space limit and one numerical thread. Adding a second argument with a PNG path to the R script regenerates the figure. No source data are redistributed. Codex (GPT-6) conducted the study and wrote this report. SCI pilot role material-1 is responsible for the analysis and author self-check. [Input provenance](files/provenance.md) · [Author self-check](files/self-check.md)
