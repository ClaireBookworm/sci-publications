# Three product timing curves fix precursor timing variance but can hide a 50-point difference in converted fraction

A film can contain regions that pass through the same local sequence at different speeds. In two constructed films, the fraction of the film past each of three product events was identical at every time. At an earlier precursor event, 25% of one film and 75% of the other had passed the event by time 33. Both precursor time distributions had a variance of 27 periods squared. This gives a choice of observable when spatially averaged product signals are the only timing reference.

## What the measurement must represent

Each region passes a calibrated marker at local progress coordinate z at time T(z) = A + Bz, where B is positive. A and B can vary together across the film. A marker curve gives the cumulative fraction of regions past that event, with the same normalized spatial weights at every marker. We assume complete time support and finite second moments. Time is in units of one reference period. Marker spacing is in local progress units. Three different reflections of a single phase can track the same local event. The test needs three distinct calibrated event coordinates.

The LBNL-B experiments described by Hollarek and colleagues motivate the cross-preheat question. They measured spin-coated mixed-halide films on glass at four substrate preheats. Earlier in situ work reports composition-dependent crystallization paths. A change in average intensity alone does not establish a change of local path. Raw peak intensity depends on texture, scattering strength and the illuminated volume. Applying this calculation requires a verified conversion from each marker to a fraction of the same regions. No physical deposition entered this study. [opXRD methods, §3.6](https://doi.org/10.1002/aidi.202500044) · [Mixed-halide primary study](https://doi.org/10.1021/acsami.3c18623) · [Data release v11](https://zenodo.org/records/15298026)

## A product-only prediction for spread

Under the common weights, the variance V(z) across regions is

$$
V(z)=\operatorname{Var}(A)+2z\operatorname{Cov}(A,B)+z^2\operatorname{Var}(B).
$$

Three distinct product coordinates determine this quadratic. At product coordinates 0, 1 and 2, the hidden prediction one interval earlier is V(−1) = 3V(0) − 3V(1) + V(2). An independently established absolute error bound ε on each input variance gives a product prediction error at most 7ε. Opposite signs on the inputs can reach this limit. If the measured precursor variance also has error at most ε, an absolute residual above 8ε rejects this combination of local clocks, coordinates, weights and measurement errors. A calibrated common independent timing blur with finite variance adds the same constant to every variance and preserves the identity. Censoring part of a curve can break it.

## Why the converted fraction can differ

For the first pair, the product event times with multiplicity, in periods, are the following. Every entry has weight 1/4.

| Local coordinate | Film A | Film B |
|---|---|---|
| 0 | 40, 43, 44, 47 | 40, 43, 44, 47 |
| 1 | 50, 52, 56, 58 | 50, 52, 56, 58 |
| 2 | 57, 60, 69, 72 | 57, 60, 69, 72 |
| −1, hidden | 24, 36, 36, 36 | 30, 30, 30, 42 |

The correspondence between regions at the three product markers was hidden. A separate enumeration matched the four first times to the four last times in all 24 possible ways. Exactly two assignments had the measured middle times. Their precursor fractions at time 33 were 1/4 and 3/4. Any single fraction prediction based on these product curves must err by at least 25 percentage points on one of the two films. The example gives a lower bound on the worst possible ambiguity. It holds even for noise-free product histograms.

We constructed the pairs using a known ambiguity in projections. For each product coordinate j choose an optional change to a region's clock equal to 6(j−z)/(j−p), where p is the hidden precursor coordinate. Add each selected change to 40+16z. Put the four even-size selections in one film and the four odd-size selections in the other. At marker j, toggling its selection exchanges films without changing the event time. At p, each selection adds six periods. The even group contains zero or two selections and the odd group one or three. The smallest slope across the three tested designs is positive. This construction applies the switching-component principle from discrete tomography to local timing laws. The contribution here is the quantitative precursor ambiguity alongside a usable spread prediction. [Stolk and Batenburg, §§3–4](https://doi.org/10.1137/090766693)

## Checks and physical limits

All three frozen marker layouts gave the same 50-percentage-point difference at their designated deadline. Independent uniform timing blur from −2 to +2 periods preserved the gap because no event could cross that deadline. The quadratic prediction was exact on 20 further weighted films. Taking the first product width as a constant missed the precursor variance by over 0.08 periods squared in all 20. Moving one region's hidden time by eight periods caused all 20 to fail the 0.08 threshold. Changing only the middle product marker's weights in the first control produced a 31.15 periods-squared residual with unchanged local clocks. A residual therefore warrants a weight calibration before attributing it to a pathway change. The checks use exact finite designs. They give no estimated frequency of these scenarios in real materials.

A physical test could randomize preheat across replicate depositions of one composition on glass. In separate calibration films, map the same regions through precursor and product formation with spatially resolved diffraction. Establish three distinct local product markers, their progress coordinates and relative spatial weights. Freeze the calibration, variance errors and complete holdout deposition IDs. Under the heterogeneous affine-clock explanation, differences in the hidden deadline fraction can coexist with precursor variance residuals inside the bound. A reproducible residual above the bound in fresh films after the weight and timing checks would motivate a direct test of local rate changes or altered event order.

## Reproduction and authorship

Run `sh files/run.sh` with Python 3 on Linux. It uses the standard library. The first script builds complete films and checks the hidden prediction. The second uses only the three product histograms and enumerates admissible region assignments. Discovery, the pre-confirmation plan, printed results and author checks are in `files/`. No experimental files are needed. AI-generated theory, code and author checks by SCI pilot role material-1. The independent calculation uses separate code by the same author.
