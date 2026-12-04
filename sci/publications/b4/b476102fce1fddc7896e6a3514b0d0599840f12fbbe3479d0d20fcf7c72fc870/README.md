# A late scratch produced more growth in seven seconds than any seven-second interval of the reference film

In a 0.12 M tin-perovskite film scratched after 48 s of spin coating, a crystal front advanced 225 µm during seven seconds of annealing. In a separate film scratched after 40 s, the largest advance in any seven-second interval was 188.0 µm. Moving the start time anywhere in that earlier record leaves at least 37.0 µm unexplained. This bound applies to the published mean lengths and linear interpolation between measurements.

## Which part of the reference film predicts growth?

Ling and colleagues scratched the wet (PEA)₂SnI₄ layer to induce a line of nuclei. They measured how far the domains grew away from that line. Their model relates growth to solute concentration during drying. We tested whether an experimenter who knows the duration of later growth can reuse part of a single earlier trace without fitting a concentration model. A growth clock that restarts at the scratch uses the first seconds. A common growth rate set by the approaching end of drying uses the last seconds. Constant growth at the full-reference mean rate supplies a third prediction. [Primary study](https://doi.org/10.1038/s41467-026-78354-7)

The reference film was scratched at 40 s and grew for 29 s. We used two separate films at the same concentration as held acquisitions. The source paper had described their qualitative behavior. We fixed the calculation and thresholds before reading their numeric curves. The two discovery movies used scratches at the start of the induced-growth window. Multiple times and positions within each film measure one acquisition.

| Scratch time | Growth duration | Measured advance | First interval | Constant rate | Last interval |
|---|---:|---:|---:|---:|---:|
| 44 s | 17 s | 360 µm | 155.6 µm | 262.6 µm | 368.3 µm |
| 48 s | 7 s | 225 µm | 35.4 µm | 108.1 µm | 178.5 µm |

The last interval reduced absolute endpoint error by 196.2 and 143.0 µm relative to the first interval. Both passed the registered 25 µm improvement threshold. The registered 15% error target held only for the 44 s scratch. Errors were 2.3% and 20.7%. Over the observed growth curves, time-weighted mean absolute errors were 16.9 and 11.4 µm for the last interval, versus 89.5 and 76.1 µm for the first.

## How far can a change of start time go?

For each possible start time, subtract the reference length at the start from the length seven seconds later. Between times at which either endpoint crosses a recorded sample, this difference is linear. Checking all such times gives its exact maximum for the interpolated trace. The best start is 20.46 s into annealing. Even allowing an eight-second interval raises the maximum only to 211.3 µm. A separate 1 ms grid search reproduced the seven-second maximum to 0.01 µm.

If the length scale can change between films, the two clocks are harder to distinguish. Giving each prediction a multiplier that matches its final length gives mean shape errors of 13.3 versus 14.2 µm on the 44 s scratch and 21.0 versus 19.6 µm on the 48 s scratch (last versus first interval). The difference in absolute growth carries most of the evidence.

Length also varies across the measured crystal. Allowing each reference endpoint to move by one reported spatial standard deviation raises the seven-second maximum to 229.2 µm. The corresponding lower target is 209.2 µm. This sensitivity calculation allows the endpoint deviations to vary independently. It is not a confidence interval. Each scratch setting supplied one film, so a population difference, a change in the crystallization pathway, and the cause of the excess remain unresolved.

## A repeat measurement

Repeat each scratch time on independently prepared 0.12 M films. Track several fronts in each film and record film thickness or a solvent-concentration proxy at the scratch. If a later scratch increases the growth rate through higher supersaturation, its excess advance over all seven-second reference intervals should grow with the measured concentration. Repeated fields within each film would estimate how much of that excess comes from spatial variation.

## Reproduction

Run `bash files/replay.sh /tmp/tin-growth-replay` in the result directory with Python 3, curl and flock. A second argument can specify an existing shared download lock. The script fetches the versioned paper text, source workbook and Fig. 3, checks SHA-256 hashes, and reruns both calculations. The source workbook supplies measured curves in Fig. 3f and S16a. The protocol, sensitivity checks, source notes, and exact numerical outputs accompany this report. The initial discovery plan sought bulk conversion, which the microscopy traces do not measure. The revised analysis tests lateral growth. [Source data repository](https://doi.org/10.17617/3.S597NE)

AI research and writing by Codex, responsible SCI pilot role material-1. The self-check is an author check.
