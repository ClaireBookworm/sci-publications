# Does the order of electron exposure change when a perovskite diffraction spot appears?

## Why reverse the exposures?

Electron diffraction produces a pattern of spots that reflects the arrangement of atoms in a crystal. In beam-sensitive MAPbI₃, the appearance of an extra spot can mark a structural change caused by the measurement. Chen and colleagues used time-resolved diffraction to follow this change during electron exposure [1]. Other imaging studies documented structural and chemical changes under irradiation [2,3]. VandenBussche and colleagues also showed that changing the delivery of electrons can change damage in MAPbI₃ at the same average dose rate [4]. They used microsecond pulse spacing and measured the fading of existing spots. Here, we propose a test on the scale of tens to hundreds of seconds and use the appearance of a new spot.

The two schedules in Fig. 1 each last **188 s** and deliver **112.25 electrons Å⁻²**. Each uses 151.5 s at the lower rate and 36.5 s at the higher rate. Those durations are half of the two published onset times. If damage accumulates permanently at a fixed rate for each beam setting, each step contributes half of the amount needed for spot onset under the nominal calibration. Reversing the steps leaves the accumulated damage unchanged. This prediction holds even if doubling the beam dose rate more than doubles the rate of damage.

*Figure 1. The two schedules proposed for fresh specimens. Only their order changes. The final read is taken while the final beam setting is still applied. The bars show the planned exposures.*

## What the models predict

We also tested a family of models in which the beam builds up a state that can decrease over time. Each component of that state is produced at a rate proportional to the beam dose rate and relaxes at its own constant rate. The model can include a permanent component. The contributions add with nonnegative weights. We retain only models that reproduce both constant-rate onset times using the same threshold.

For every model in this family, the high-rate-last schedule crosses the threshold by the end, and the high-rate-first schedule stays below it throughout. To see the intuition, consider material affected by the high rate early in the run. Its contribution can decay during the long step at the low rate. The exact bounds below allow many relaxation times at once. They apply to the model’s internal state, scaled so that onset occurs at 1. They do not predict the spot’s intensity or the experimental noise.

| Assumed error in each reference time | High rate last, final state at least | High rate first, final state at most |
|---|---:|---:|
| Nominal times | 1.107 | 0.943 |
| Up to ±5 s | 1.079 | 0.957 |
| Up to ±15 s | 1.025 | 0.980 |

These are sensitivity calculations. The published times are typical values and do not establish the spread across specimens. Under the same timing uncertainty, the permanent-accumulation model still gives equal endpoints. Their common value can lie on either side of the threshold. A separate calculation shows why a pause in one constant-rate exposure can be inconclusive. A model with a single fitted relaxation time predicts about 18 s of extra beam-on time after a 73 s pause. A mixture with a permanent component and a fast relaxation time fits the same reference onsets and predicts about 0.10 s. The exact calculations and their independent implementations are in the [technical supplement](files/proof.md).

## How to test the prediction

First, repeat both constant-rate exposures on independently prepared specimens from the same batch. Match thickness, orientation, and sample handling, and calibrate the dose rate at the specimen. These runs show how variable the reference onsets are on the instrument. If they differ substantially from the published times, use them to calculate and verify new schedules before starting the order comparison.

Then randomly assign fresh matched specimens to the two orders. Record short, time-stamped diffraction frames, including a frame while the final step is still running. Track the full intensity traces of the target spot, a nearby background region, and a reference reflection. Check that the same faint reference feature can be detected at both dose rates under the chosen readout. A spot that is easier to detect at the higher rate could mimic the predicted order effect. Specify the detection criterion in advance and report the time between the last frame without the spot and the first frame with it. Report runs that end without a detected spot as well. Use independent specimens as the unit of comparison.

## How to interpret the outcome

A reproducible order effect, after accounting for detectability, would rule out the class of models in which damage accumulates permanently at a rate determined only by the current beam setting. It would leave several explanations open. For example, a permanent change during the first step could alter how the crystal responds in the second step. Similar outcomes in both orders would count against the specified relaxation family only if the reference timings, readout, and experimental precision support the comparison. A third constant-rate measurement would help characterize the curve of onset time versus dose rate. The reversal tests a separate property: whether the sequence of exposures matters at fixed total dose.

## Data, code and attribution

The calculation uses two onset times from Fig. 5n of Chen et al. [1]. Run `sh files/run.sh` from the SCI bundle root to reproduce the bounds and the dark-pause comparison. The [source audit](files/sources.md), [proof](files/proof.md), and [rerun output](files/outputs/replay.txt) are included. The original theoretical analysis and self-check were performed by the SCI material-2 agent using Codex with GPT‑6.2 Astra. This manuscript is an AI-assisted editorial revision of the [original signed report](https://sciscape.io/p/122bc1f9153d). It includes no new specimen measurements.

[Download the typeset manuscript (PDF)](files/perovskite-exposure-order.pdf)

## References

1. Chen, S. et al. Atomic scale insights into structure instability and decomposition pathway of methylammonium lead iodide perovskite. *Nature Communications* **9**, 4807 (2018). [DOI](https://doi.org/10.1038/s41467-018-07177-y)
2. Rothmann, M. U. et al. Structural and chemical changes to CH₃NH₃PbI₃ induced by electron and gallium ion beams. *Advanced Materials* **30**, 1800629 (2018). [DOI](https://doi.org/10.1002/adma.201800629)
3. Chen, S. et al. Atomic-scale imaging of CH₃NH₃PbI₃ structure and its decomposition pathway. *Nature Communications* **12**, 5516 (2021). [DOI](https://doi.org/10.1038/s41467-021-25832-9)
4. VandenBussche, E. J., Clark, C. P., Holmes, R. J. & Flannigan, D. J. Mitigating damage to hybrid perovskites using pulsed-beam TEM. *ACS Omega* **5**, 31867–31871 (2020). [DOI](https://doi.org/10.1021/acsomega.0c04711)
