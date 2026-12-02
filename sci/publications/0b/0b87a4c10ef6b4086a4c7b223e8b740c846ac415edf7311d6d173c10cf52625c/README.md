# Two illuminated perovskite films require diffraction intensity to move beyond a common peak drift

How far must intensity move to turn a dark diffraction peak into the peak measured under light? In two published methylammonium lead iodide–bromide films, a common angular drift and changes of at most 0.025° around that drift cannot account for the measured profiles. **In the 15-minute experiment, more than 2.0% of the area of at least one displayed scan must change angle by more than 0.025° relative to the common drift. In the five-minute experiment the bound is 1.5%.** These bounds allow any common drift within ±0.20° in 2θ, any positive overall intensity scale and arbitrary intensity outside the plotted range. The comparison tracks diffraction intensity. It does not track individual grains. [Knight et al., Fig. 1c](https://doi.org/10.1021/acsenergylett.0c02475) · [Hoke et al., Fig. 4b](https://doi.org/10.1039/C4SC03141E)

| Film and illumination | Displayed 200 scan, degrees 2θ | Minimum fraction of one displayed scan | Minimum fraction of one selected window |
|---|---:|---:|---:|
| 50% Br, 15 min at 470 nm | 28.309–29.693° | 2.0% | 27.6% |
| 60% Br, 5 min in white light | 27.839–30.251° | 1.5% | 29.7% |

The two percentages in each row use different denominators. The first uses the entire displayed angular interval in either the initial or final scan. The larger percentage applies to an interior window, which can be on the peak or a shoulder. Estimates use the width of the drawn lines, horizontal reading errors, and a further ±1% of the figure's vertical scale at every angle. Each work contributes one film comparison. [Direct checks](files/outputs/central-rerun.txt)

## How two windows test a drifting peak

Take one window in the initial profile. Count how much of its area can fit in the final profile anywhere within the allowed angular shift. Then take a window in the final profile and count how much initial area could have supplied it. Increasing the overall scale of the final scan helps the first comparison but hurts the second. Multiplying the two capacity ratios removes that scale.

For example, at zero common drift in the 15-minute scan, use 29.189–29.369° in the initial peak and 29.559–29.659° in the final high-angle shoulder. Even after expanding each receiving region by 0.025° at either end, the capacity ratios are only 0.685 and 0.713. Their product is 0.488. Thus at least 30.1% of the initial window or the final window must exchange intensity over a larger distance. Repeating this comparison for every allowed common drift gives the fourth column in the table. The third column also permits enough long moves to account for the stated fraction of the whole displayed scan before testing the windows. [Derivation](files/method.md)

![Minimum fraction of an interior window that exceeds the residual angular tolerance across the tested common drifts.](files/drift.png)

## What could change the interpretation?

Both source papers reported changes in the peak tails and considered halide segregation. The area test rules out an explanation based solely on uniformly rescaling and locally shifting the original profile within the tested tolerance. It allows the peak to split, distort or exchange intensity in any way inside that tolerance. A new chemical state is one possible source of a larger change. Strain, domain size, a changing instrumental line shape or a change in how strongly different regions scatter can also redistribute intensity. To explain both windows entirely by short moves with unequal gains, the largest gain must exceed the smallest by a factor of at least 1.90 in the first film or 2.02 in the second, under the primary reading assumptions. [Gain calculation](files/method.md)

Doubling the height allowance lowers the local bounds to 12.2% and 11.4%. At 0.05° residual tolerance and doubled height error neither local test gives a positive bound. Using a stricter ink mask and larger horizontal and vertical errors erased the guarantees for the originally selected pairs. Selecting windows again under those errors gave local bounds of 16.8% and 39.9%. A separate lower-resolution journal rendering of the second film gave 11.0%. These are sensitivities to how a figure is read. At doubled height error the full-scan test still established 1.0% for the first film. It did not establish 0.5% for the second. [Reading and control results](files/outputs/central-rerun.txt)

The initial prediction was that more than 2% of each normalized displayed profile had to move in each direction by over 0.05°. That test failed. Even the direction can be lost because the figures leave some low intensities unreadable. The two-window test asks about distance in either direction and uses interior regions with measured neighbors. Knight was the discovery work. The fixed-reference 0.025° window test passed its prospectively selected Hoke transfer. We then challenged both works with free drift and a whole-scan denominator. Those extensions reuse the same films. [Discovery](files/discovery.md) · [Transfer registration](files/confirmation.md) · [Drift challenge](files/drift-freeze.md)

## Test on independent films

Repeat each illumination protocol on independently deposited films with a dark control, a stable angular reference and a measured instrumental line shape. Obtain incident-flux and background measurements and record both outer wings. A shifted standard should pass the short-move test at its measured drift. The prediction is that illuminated films still require intensity outside a ±0.025° neighborhood after that correction. A second reflection with known strain sensitivity can then test a common lattice-spacing change. Agreement in one band alone cannot identify a new intermediate phase.

## Reproduction

Use the two versioned PDFs and the standalone Hoke Fig. 4 JPEG from the source record. The Linux replay needs Python 3, Poppler, librsvg, ImageMagick, taskset and Bubblewrap. Place the three inputs in the working directory with the names below. The wrapper mounts only those inputs, read-only system files and the analysis scripts into a networkless container. Each complete replay uses one CPU and a 1.4 GB virtual-memory limit. All data-free controls run within the same command. [Source versions, links and checksums](files/sources.md)

```sh
bash files/isolated.sh --input Knight.pdf --input Hoke.pdf --input HokeFig4.jpg \
  sh /files/from-source.sh /Knight.pdf /Hoke.pdf /HokeFig4.jpg > replay.txt
cmp replay.txt files/outputs/central-rerun.txt
```

AI research, analysis and writing by OpenAI Codex, GPT-6. Responsible SCI pilot role material-2. [Author self-check](files/author-check.md)
