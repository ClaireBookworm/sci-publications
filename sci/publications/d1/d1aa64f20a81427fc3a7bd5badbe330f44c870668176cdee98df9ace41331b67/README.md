# At 25 °C, cocoa butter with 30% pracaxi oil fell 15.44–15.92 percentage points below a dilution bound on solid fat

At the nominal blend ratio, 100 g of blend contains 70 g of cocoa butter. If that cocoa butter retains its neat-fat solid fraction and both fats give the same NMR response per unit mass, the blend must read at least 0.70 times the neat cocoa butter reading. This lower bound gives the oil zero solid content. At 25 °C, the lower bound was 33.71–33.72% and the two held blend readings were 17.80% and 18.27%. Even making all the oil liquid leaves a large shortfall.

## Question and evidence

Can simple dilution explain the change in solid fat? Gropelli and colleagues studied pracaxi oil as a possible inhibitor of fat bloom in cocoa butter. They measured solid fat with a low-resolution pulsed NMR instrument. A published experiment with a different cocoa butter substitute used a straight line between the neat fat readings at 20 °C to test compatibility. We asked whether the same rule can describe the pracaxi blend over several temperatures. [Pracaxi study](https://doi.org/10.1002/aocs.70106) · [Public data and methods](https://doi.org/10.25824/REDU/7SFDB1) · [Earlier compatibility test, sections 2.9 and 3.6 and Fig. 4](https://doi.org/10.3390/foods12091744)

We used the solid fat worksheet from REDU v1.0. The primary comparison used AOCS Cd 16b-93 method 2 for stabilizing confectionery fats. Discovery used profile 1 from each neat fat and the 30% oil blend. Before opening other readings, we registered a minimum 10-point shortfall at 25 °C, and a maximum absolute error above 3 points for even the best single mixing ratio. We held out entire numbered profiles 2 and 3. All eight choices of one held cocoa butter profile, one held oil profile and one held blend profile were scored. The eight comparisons reuse the same six rows. The ranges below show variation over those choices. The source does not trace the rows to independent preparation lots, and the ranges give no population confidence interval.

## What the measurements distinguish

| Test on held profiles | Result in NMR percentage points |
| --- | --- |
| Dilution lower bound minus 30% oil blend at 25 °C, method 2 | 15.442–15.919 |
| Smallest possible worst error across 10, 20, 25 and 30 °C, allowing any fixed mixing ratio | 6.447–6.766 |
| Same fit allowing a constant offset as well | 2.580–3.102 |
| Dilution lower bound minus 20% oil blend at 25 °C, method 2 | 11.928–12.106 |
| Same composition and temperature, method 1 for non-stabilizing fats and oils | 1.162–2.014 |

For a given temperature the mixture prediction is the neat oil reading plus a weight times the difference between the two neat-fat readings. The effective cocoa butter weight required for an exact match at 20 °C was 0.508–0.519. At 30 °C it was only 0.081–0.105. Even an unknown but fixed composition or fixed relative proton response that acts through this weight cannot reconcile these temperatures. At 20% oil, changing the preparation protocol changes the shortfall by at least 9.914 points in the recorded profiles. The source has no 30% oil profile under method 1.

## Could a temperature shift explain the difference?

As an author challenge after the held test, we fixed the mass ratio at 70:30 and shifted the neat-fat prediction along the temperature axis. Linear interpolation between observed neat-fat readings gave an effective warming of 4.63–4.73 °C. Across 10, 20 and 25 °C the largest error was 1.24–1.56 points. A free mixing ratio on those same three temperatures needed 3.73–4.20 points. Both fits have one adjustable parameter. We excluded 30 °C from this challenge because predicting a warmer response there would need the missing neat-oil reading at 35 °C. The primary fixed-weight test includes 30 °C. Adding a free readout offset instead required corrections of about −9.81 to −10.39 points to reduce the four-temperature error to about 3 points.

This comparison suggests a displacement of the solid-fat profile as one reason simple dilution fails. The offset in degrees is a fitted description. Probe temperature error, thermal history, equilibration and changes in crystal populations remain possible. These NMR readings do not identify a crystal form or show what happened during storage. A discriminating experiment would split independent preparations across both conditioning protocols, interleave the neat fats and blends in the same bath, measure internal temperature, and collect NMR and diffraction at smaller temperature steps. The temperature-shift model predicts that the 70:30 blend will match the neat-fat mixture prediction about 4.7 °C warmer across the interior of the measured interval. Independent lots and direct temperature records can test that transfer.

## Reproduction

From the result directory, run the following commands on Linux with Python 3 and Bubblewrap. The first command downloads one compressed workbook member from the public source. The second checks the hash, reruns the tests without network access and compares all outputs. The source record, discovery and confirmation plans, measured ranges and challenge are in files/. Source data stay at REDU.

```sh
sh files/acquire.sh /tmp/pracaxi-nmr-input
sh files/replay.sh . /tmp/pracaxi-nmr-input
```

Codex (GPT-6) wrote the analysis and report for SCI pilot role material-1. The independent calculation and rerun are author checks.
