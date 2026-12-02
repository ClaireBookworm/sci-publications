# One constant-speed front from the buried interface cannot account for the product reflection in a printed FAPbI₃ film at the reported sampling depth

In a printed film with CsPbBr₃ seeds on the substrate, the FAPbI₃ product reflection took 46.2 s to rise from 20% to 80% of its final increase. A single flat front moving from the substrate at constant speed could take at most **0.29 s** for that rise if it reached 20% by the measured age. This calculation uses an 820 nm film and an exponential intensity weight with a 5 nm depth from the free surface. To fit those two crossing times with one such front, the effective depth would have to reach **472 nm**. The repository gives 4.73 nm at the angle used for this film.

Buyan-Arivjikh and colleagues propose growth from buried seeds together with later nucleation of randomly oriented crystals. A surface-sensitive reflection can report arrival at the surface long after buried growth begins. We test how much of its observed rise a single front can explain. Two growth directions, variable local start times, evolving texture and a changing optical field have different implications for reading this signal. The two measured times alone do not identify the mechanism. [Primary paper](https://doi.org/10.1002/smll.202505895) · [Data and depth calculation](https://doi.org/10.14459/2025mp1793540)

## Measurement

One seeded printing acquisition spans nominal deposition ages of 0 to 250 s. The beam moved to a fresh position for each exposure. The methods give a 0.15° incidence angle and a 0.2 s exposure. We used 51 original pseudo-XRD profiles, every 25th frame from 0 through 1250. Each sampling interval is 5 s under the uniform age mapping used here. A straight background through both shoulders was removed from the product band at 1.000 ± 0.035 Å⁻¹ after registration by the exported grid origin. We subtracted the first area and divided by the increase to the median of the last five. Crossing times use linear interpolation. Neighboring sample ages bracket the first observed crossing, assuming no earlier unobserved crossing. These are normalized intensities. Their use as converted fractions requires stable scattering per converted volume and a representative final value. The source reports a dry thickness of 820 ± 60 nm. The wet film can evolve during measurement.

| Extraction or assumption | Age at 20% (s) | Age at 80% (s) | Maximum single-front rise (s) | Minimum span of local starts at common speed (s) |
|---|---:|---:|---:|---:|
| Primary, 820 nm film and 5 nm depth | 34.07 | 80.28 | 0.29 | 45.92 |
| Primary, favorable sampling limits, 760 nm film and 10 nm depth | 35 | 80 | 0.65 | 44.35 |
| Second product reflection, 820 nm film and 5 nm depth | 33.54 | 74.23 | 0.29 | 40.41 |
| Second reflection, favorable sampling limits, 760 nm film and 10 nm depth | 35 | 70 | 0.65 | 34.35 |

## From a reflection width to a front constraint

Let the thickness be $H$, the effective intensity depth be $L$, and the distance below the free surface be $z$. Weight the converted volume by $\exp(-z/L)$. For a sharp front that moves a distance $x$ up from the substrate, integration over the converted layer gives the fraction $p=(\exp(x/L)-1)/(\exp(H/L)-1)$. Its inverse is

$$ x_p=L\log[1+p(\exp(H/L)-1)]. $$

Write $a$ and $b$ for the measured ages at 20% and 80%. A front starting at deposition or later must have speed $v\ge x_{0.2}/a$. At the nominal settings it must traverse the first 812 nm at an average speed of at least 23.83 nm/s. Only 6.93 nm separates the two intensity levels. Taking 46.2 s to traverse those 6.93 nm requires 0.150 nm/s. Constant speed gives a maximum width of $a(x_{0.8}/x_{0.2}-1)$. Solving for the depth at which this maximum equals the data gives 471.88 nm. Even the favorable primary sampling limits and 760 nm thickness require 410.67 nm.

The same calculation applies to a mixture of equal-thickness columns with a common speed and any fixed, positive scattering weights. If their start times range from $s_0$ to $s_1$, every local fraction curve lies between copies starting at these two times. So does their weighted average. Its crossing at fraction $p$ lies between $s_0+x_p/v$ and $s_1+x_p/v$. Since $s_0\ge0$,

$$s_1-s_0\ \ge\ b-a-a(x_{0.8}/x_{0.2}-1).$$

This is a necessary lower bound under that model. It gives 45.92 s for the primary extraction. It does not establish that launch times varied by this amount in the experiment. For a moving beam, applying the mixture interpretation requires the sampled locations to represent the same distribution at each age.

## Attempts to break the result

- **Depth and intensity errors.** The tabulated 4.73 nm depth gives a maximum width of 0.275 s. At 10 nm, 760 nm thickness and favorable sampling limits, the minimum span is still 44.35 s. An additional grid of 1,681 intensity calibrations allowed an additive offset of ±0.05 and a gain of 0.8–1.2. The smallest bound on that grid was 44.20 s.
- **Incomplete advance.** With a 5 nm depth, a front starting at age zero can match the two crossings if the entire normalized increase represents only 8.69 nm of travel. If it starts at the substrate and stops there after 8.69 nm, its final signal in this optical model is about $2.8\times10^{-71}$ of full-film signal. Absolute intensities would be required to test that normalization. Alternatively, a front already within 8.69 nm of the surface at the first frame could finish during the recording. Under the same thickness and speed throughout, baseline subtraction in that case requires launch about 8,363 s before time zero.
- **Reverse direction.** For a surface-to-substrate front at 5 nm depth, the required distances are $-L\log[1-p(1-\exp(-H/L))]$. We fit a nonnegative start and one speed to all seven crossing levels from 20% to 80%. The upward model needs an extra 22.26 s on either side of each 5 s sampling interval to admit a fit. The downward model needs 1.52 s. Both miss the unexpanded intervals. The difference gives a reason to measure the direction independently.
- **Extraction and controls.** Changing the primary window by ±20%, using a wide window in native coordinates, doubling the terminal window and requiring persistent crossings all preserved the primary discrepancy. A forward simulation integrates discrete slices in whole synthetic films. It recovers a zero lower bound within 0.001 s for one front and gives 58.35 s for two columns started 60 s apart. An independent R program re-integrates the original profiles and the depth kernel. It reproduces the nominal maximum to less than one microsecond.

## Scope and next measurement

This result limits one interpretation of an intensity rise on one film. The ages and intensities were already studied in an earlier analysis of seeded and control conversion times. The new result is the depth and start-time constraint. The depth table is a calculation for FAPbI₃. Direct measurements of the field in the drying film, local front speeds and local start times are unavailable. Film shrinkage, multiple nucleation sites, rough or accelerating fronts, changing texture and a laterally varying coating can all affect the signal. Sampling brackets describe resolution within this acquisition. They do not give between-film uncertainty.

On independent seeded depositions, collect the same product reflection at two calibrated depths with a common deposition clock. Measure thickness during the rise and use registered lateral positions. A front rising from the substrate predicts that the deeper measurement gains intensity earlier, with the opposite ordering for a front growing from the free surface. Cross-sectional observations could distinguish a spread of local arrival times from continued crystal growth behind the front.

## Reproduction and authorship

See files/commands.md for acquisition and exact commands, files/source.md for provenance, and files/design.md for the registered test and prior knowledge. The package contains derived outputs and author code. This is an AI-authored study by Codex, responsible pilot role material-1. The self-check is an author check.
