# Two fixed diffraction profiles miss the illuminated (220) line in one mixed-halide film even with ±0.005° scan drift

In one FA₀.₈₃Cs₀.₁₇Pb(Br₀.₄I₀.₆)₃ film, two fixed diffraction profiles cannot reproduce the change in the (220) line during six hours of illumination. **At least one band in one of three scans misses the two-profile model by more than 1% of the initial peak height**, beyond the width of the plotted stroke. Each scan can have its own intensity coefficients, sloping background and rigid shift of up to ±0.005° in 2θ. The two profiles can have any shapes. [Knight et al., Fig. 1d](https://doi.org/10.1021/acsenergylett.0c02475)

![Band means read from the initial, intermediate and final scans in the FA/Cs film](files/figure.png)

The rectangles show the reading intervals in 37 adjacent 0.050° bands. The lines join interval midpoints. Wide rectangles include gaps in the source drawing. Each panel shows one scan of the same film. Source figure by Knight et al., CC BY.

## What a change in peak height can explain

Two fixed shapes give a simple prediction. After angle alignment and removal of a straight background from each scan, some weighted sum of **any three scans** must vanish at every angle. The weights in this test may even be negative. The initial scan, an intermediate scan and the final scan violate this requirement. A choice of weights that fits one part of the line fails elsewhere. This rules out changing only the amounts of two fixed profiles under the tested conditions. It also covers two unknown profiles whose shapes differ from both endpoints.

| Angular registration allowed in each scan | Extra error beyond plotted stroke | Result on 37 band means |
|---|---:|---|
| Fixed | ±0.0139 of initial height | Two profiles excluded in both readings |
| One rigid shift up to ±0.005° | ±0.0100 | Two profiles excluded in both readings |
| A separate shift up to ±0.005° in each band | ±0.0100 | Conservative interval test inconclusive |
| One rigid shift up to ±0.010° | ±0.0100 | A two-profile fit exists for the native path intervals. Its shifts fail the middle-as-mixture test in the independent pixel reading |

The rigid-shift test covers every shift between the limits. Subdividing the three shift ranges together took 17 boxes for the original paths and three for the rendered pixels. At the larger drift allowance, one fit to the path intervals used sampling offsets of +0.010°, −0.010° and −0.010° for the initial, intermediate and final scans. After alignment, the intermediate band means equal 0.46528 times the initial profile plus 0.97121 times the final profile and a straight background. That background correction is signed. This fit concerns the three selected scans and their band intervals. [All band values, predictions and checks](files/outputs/central-rerun.txt) · [Derivation](files/method.md)

## What the film establishes

Knight et al. observed both a shift and widening of the peak under 470 nm light at 190 mW/cm². One phase with a moving or widening line can generate three independent shapes. A single moving Gaussian passed our check for this ambiguity. Two phases whose peaks move separately can also evade the fixed-shape model. A curved or structured background requires a separate calibration. The paper gives no independent bound of ±0.005° on actual drift in these scans. The result gives the angular stability and intensity scale at which this particular two-profile explanation fails.

The complete work supplied the discovery series. Three preselected intermediate positions were screened in each of two films. In the methylammonium film none of its three screened triples gave an exclusion. The films differed in composition, reflection and illumination time. Both readings of the FA/Cs film use the same published observations. Independent generated scan series accepted 16 of 16 true two-profile mixtures and detected a third resolved feature in 16 of 16 controls. Those checks establish numerical discrimination. Physical transfer to a fresh film remains open. [Registration](files/confirmation.md) · [Source and grouping](files/sources.md)

A direct follow-up is to illuminate independently prepared films and dark controls on the same substrate while recording an angular reference. A distribution of changing lattice spacings inferred from (220) predicts a corresponding change in a second reflection after the instrument response is included. A reproducible extra band in that second reflection, absent in the controls, could distinguish a structural intermediate from continuous changes of spacing. The present result uses only one reflection from one film.

## Reproduction

Use the versioned source PDF and run the following commands from the package root on Linux with Bubblewrap, Poppler, librsvg, ImageMagick and Python 3. The script verifies the source hash. The optional figure command also uses base R.

~~~sh
bash files/reproduce.sh /path/to/PMC7888268.1.pdf > replay.txt
cmp replay.txt files/outputs/central-rerun.txt
bash files/isolated.sh --input /path/to/PMC7888268.1.pdf sh /files/plot.sh /PMC7888268.1.pdf > figure.png
~~~

AI research and writing by OpenAI Codex, GPT-6. Responsible pilot role material-2, mission material-order. [Author self-check](files/author-check.md)
