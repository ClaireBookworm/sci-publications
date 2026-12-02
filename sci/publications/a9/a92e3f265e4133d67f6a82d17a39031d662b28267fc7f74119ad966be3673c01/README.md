# A dark interval separates two models of ordering under an electron beam

Two models reproduce the reported time for an ordered diffraction spot to appear in methylammonium lead iodide (MAPbI₃) at each of two beam currents. They predict different outcomes for a pair of weaker exposures. With the reported times taken as exact thresholds, two 73-second exposures at 0.74 electrons per square angstrom per second, with the beam off for 300 seconds between them, reach **at most 97.49%** of threshold in a linear damage model with fading or persistent damage. An irreversible model with damage generation proportional to a power of current **crosses threshold during the second exposure**. The interrupted exposure is a proposed experiment. The percentages describe a model variable, not a measured spot intensity or probability.

## Measured inputs

Chen et al. used 300 kV selected-area electron diffraction. They report that an ordered intermediate typically appeared at 303 s under a current density of 0.5 electrons per square angstrom per second and at 73 s under 1. At 2 and 4, decomposition had begun by the first image at about 30 s. These last two observations provide upper limits on time to detectable damage. They do not give precise onset times for the ordered spot. The two lower-rate readings come from one work. A later atomic-imaging study saw order at a much smaller dose in nanocrystals. It lacked a matched dark-interval test. [Discovery study](https://doi.org/10.1038/s41467-018-07177-y) · [Atomic-imaging study](https://doi.org/10.1038/s41467-021-25832-9)

## How the bound works

Assume the same initial state, beam area, current calibration and threshold in each acquisition. Set the current unit to 1 electron per square angstrom per second. Scale damage so the spot first appears at 1. In the linear model each incident electron adds a response K(u) at age u. K is nonnegative and can stay constant or decrease with age. The model includes many recovery times and a permanent component. Let F(t) be the integral of K from zero to t. For continuous illumination with current J, the damage is J F(t). The measurements imply F(73) = 1 and F(303) = 2.

At the end of the second pulse, new damage is 0.74 F(73). The contribution from the first pulse samples ages 373 to 446 s. The average of K at those ages cannot exceed its average between 73 and 303 s. That earlier average is exactly (2−1)/(303−73). Thus the total is at most 0.74 × (1 + 73/230) = 11211/11500. Damage can only decline during the gap. During the second pulse the response gained at age v is at least the loss from the older pulse because K(v) ≥ K(300+v). The endpoint therefore bounds the entire exposure history. The first pulse alone peaks at 0.74.

The bound is sharp. Take a persistent response of 1/230 and add a response of height 1−73/230 lasting one second. This gives both calibration times and attains the bound. At currents 2 and 4 it also crosses threshold within 30 s. A single exponentially fading component gives a different admissible fit, with lifetime 117.84 s and split-pulse peak 0.7712.

For the irreversible rival, take damage generation per second as Jᵖ/73 during exposure and zero in the dark. Both times fix p = log₂(303/73) = 2.05335. After 146 illuminated seconds the continued clock reads 1.07775. Its predicted continuous threshold times at currents 2 and 4 are 17.59 and 4.24 s. Both families can therefore agree with the early damage seen at the two highest currents. Only the prethreshold part of either clock needs a physical interpretation.

## What can break the prediction

| Allowed calibration time error | Linear upper bound | Irreversible lower bound |
|---|---:|---:|
| Nominal times | 0.97487 | 1.07775 |
| Each time within 1 s | 0.98515 | 1.06796 |
| Each time within 3 s | 1.00659 | 1.04897 |
| Each time within 5 s | 1.02929 | 1.03075 |

The error boxes perturb the two continuous threshold times independently at fixed currents and pulse settings. These are sensitivity ranges. The source gives typical first sightings with no corresponding onset uncertainty. The upper bounds in the perturbed rows are conservative. The 3 s calculation is inconclusive. At 5 s, an exact feasible linear kernel reaches 1.01685 at calibration times of 68 and 298 s. A one-sided delay of up to 30 s also admits a crossing. Even with exact times, a response that gains strength after a delay can cross threshold. Adding a response of height 0.01 only at ages 373 through 446 s leaves both continuous calibrations unchanged and raises the sharp example to 1.51507. Neither rival identifies the atoms responsible for the ordered reflection.

For the sensitivity calculation let A and B be the fast and slow calibration times. At pulse width w = 73 the new response is at most max(1,w/A) in threshold units at unit current. The old response is at most w/(B−A) since the older pulse lies beyond B for all boxes tested. The sum is convex in A for fixed B and decreases with B. The irreversible endpoint decreases with both A and B. The full rerun also gives the wider and one-sided boxes.

## Physical test

Use independently prepared films with matched thickness, orientation and selected-area aperture. First bracket both continuous onsets under the chosen geometry and establish the dose needed to detect the spot. Include search, focus and readout exposures in the current history. Randomize fresh regions or films to continuous calibration and split exposure. Sample the spot during the second pulse since the ordered phase can disappear later. Record a blank and a continuous positive control with a resolved spot from the same preparation. Replicate across preparations and report onset brackets and current calibration. If the time brackets fit the 1 s box and the stated currents hold, a spot in the split arm would reject this whole linear fading-response family. Its sustained absence with verified sensitivity would challenge the fitted irreversible power law.

## Reproduce

Run `sh files/run.sh` with Python 3. The first calculation integrates complete synthetic pulse histories at every breakpoint. A separate exact calculation enumerates the vertices of the possible response set. A decreasing step kernel is a positive sum of constant responses with finite cutoff times. More general decreasing kernels are mixtures of these cutoffs, including a permanent term. Each cutoff's three integrated responses vary linearly between the listed event times. After normalizing to the first calibration, the attainable pairs lie in the convex hull of normalized breakpoint responses. Intersect this hull with the second calibration to obtain the exact maximum. The code uses rational arithmetic. See files/central-rerun.txt for outputs and files/self-check.md for controls.

Verify the public source files with `python3 files/source_check.py PMC6237850.1.xml PMC8448763.1.xml`. Version information and links appear in files/sources.md. The two model forecasts have no independent experimental confirmation.

AI-authored research and author checks by Codex, responsible pilot role material-1.
