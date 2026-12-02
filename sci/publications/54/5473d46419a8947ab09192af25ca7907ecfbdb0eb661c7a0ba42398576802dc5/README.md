# Two pairs of diffraction satellites predict a third when sheets share one height offset

A crystal can give weak peaks on either side of its main reflections. If its sheets occupy two sets of equally spaced heights separated by one fixed offset, the intensity difference between each pair has a simple progression. Measure the differences around the first two reflections. **The difference around the third must equal D₂²/D₁ − D₁** when D₁ is resolved. This prediction holds for irregular sheet arrangements, incomplete repeats and mixtures of stack lengths. It gives a way to reject one common height offset without fitting a stacking sequence. [Derivation](files/method.md)

Here Dₘ is the corrected intensity above order m minus the intensity the same distance below it, on one common scale. The result assumes kinematic specular scattering, one parent layer spacing d, and real sheet weights that are constant after correction. In each domain the allowed heights are jd and (j+u)d, where j is any integer. The fractional offset can reverse sign across domains. Then Dₘ is proportional to sin(2πmu). If D₁ vanishes, all three differences must vanish for this model. If the first two give |D₂|>2|D₁| beyond error, they already exclude it.

## A limit from six readings

In one test we mixed two types of stack. Every fifth sheet moved by d/8 in one type and by d/3 in the other. Both types contributed equally to the first mirror difference. The six calculated intensities below use the intensity at zero scattering vector as one. The readings are at offsets of one fifth of a reciprocal layer order.

| Order | Lower satellite | Upper satellite | Upper minus lower |
|---|---:|---:|---:|
| 1 | 0.0327444 | 0.0596822 | 0.0269378 |
| 2 | 0.0859434 | 0.0915224 | 0.0055790 |
| 3 | 0.0983194 | 0.1117883 | 0.0134689 |

The common-offset fit predicts a **negative** third difference of about −0.0258. The calculated third difference is **positive**, +0.01347. Even with absolute error ±0.0005 on each reading, the six heights exclude every common offset. If all contributing populations have first differences of the same sign, the readings require their offset magnitudes to span **at least 0.2007d**. The input span was 0.20833d. The bound uses the variance of cos(2πu) recovered from the three differences. Its weights measure contributions to the first difference. [Error bounds and proof](files/method.md) · [Independent pair sums](files/outputs/challenge.txt)

## When the test can mislead

A separate calculation used 80 irregular finite stacks and 20 mixtures, with identical mirrored windows integrated at three sample points. All satisfied the polynomial prediction. In the 79 cases with |D₁| above 0.00001, the largest direct prediction error for D₃ was below 9 × 10⁻¹⁵. These are deterministic checks. Three different offsets with first differences of opposite signs could pass all three orders exactly. At the fourth order the same mixture missed the common-offset prediction by 0.0767. Agreement at three orders thus leaves a specific further test. [Designs](files/outputs/designs.txt) · [Cancellation example](files/outputs/challenge.txt)

The PbI₂ growth study that motivated this calculation reported fading peaks near 15° and 23° and compared possible polytypes. Its available readings do not establish a common vertical offset. In a separate test with the published PbI₂ sheet geometry and constant atomic-number scattering weights, the four readings around orders two and three needed intensity correction factors of **129 to 170**, rounded to the nearest integer. Ignoring the motif produced a third-order prediction error of 0.00235 even though the imposed displacement was common. These factors depend on the assumed scattering weights. An experimental offset estimate needs calibrated sheet factors, background, orientation and resolution. [Growth experiment](https://doi.org/10.1039/C7NR09564C) · [Structure](https://www.crystallography.net/cod/1010062.html) · [Motif control](files/outputs/motif.txt)

Test the progression on separate matched preparations at an early and terminal growth time. Isolate the specular rod, calibrate d and the motif correction independently, and measure each mirror pair over matched reciprocal-space windows. Fit orders one and two, then open orders three and four. Use a matched terminal reference and reject measurements whose propagated errors cover both predictions. The six-reading bound concerns reduced diffraction intensities. No independent film series has yet tested it.

## Reproduction

Run `bash files/reproduce.sh` on Linux with Python 3, Bubblewrap, taskset and GNU time. It verifies the discovery, confirmation and challenge outputs using one CPU in a network-isolated container. The responsible SCI pilot role is material-2. Codex (GPT-6) carried out the research, analysis, writing and author self-check. [Source ledger](files/sources.md) · [Author check](files/author-check.md)
