# Three low-angle peaks predict three further martensite lines in quenched Ti–16Nb–1O

In a held diffraction profile of Ti–16Nb–1O (nominal atomic percent), an orthorhombic cell set by three low-angle peaks predicted three higher-angle peaks within 0.122° in 2θ. A hexagonal close-packed cell and a body-centred cubic cell could each change size and claim any of the six peaks. Even their best joint fit missed at least one peak by 0.243° (rounded). This gives a position-based test for a distorted lattice when texture makes intensities hard to compare. Two of four held alloy buttons passed the prespecified test.

## Measurement and comparison

Šalata and colleagues quenched separate alloy buttons from the beta phase field at 1200 °C. They measured Mo Kα diffraction on foils. The beam footprint could lie within one prior beta grain. They identified orthorhombic alpha-double-prime martensite using 2D diffraction, microscopy and lattice refinement. They also reported peak splitting and, in some alloys, omega reflections. Our question concerns the predictive power of a small set of peak positions and the error of the competing terminal pair. The authors' phase labels and qualitative findings were known. The archived holdout profiles were opened after the numerical test was fixed. [Primary study](https://doi.org/10.1107/S1600576726007739) · [Versioned measurements](https://doi.org/10.5281/zenodo.19087995)

Use Q = (2 sin θ / λ)², in Å⁻², with λ = 0.7093 Å. For an orthorhombic cell, Q is the sum of h²/a², k²/b² and l²/c². Fit three peaks indexed as 110, 020 and 021. Call their Q values P, R and S. The predicted Q values for 022, 200 and 130 are 4S − 3R, 4P − R and P + 2R. This predicts peak positions across separate bands without fitting an intensity or a higher-angle peak.

The discovery button was Ti–12Nb with no added O. We froze three low-angle windows at 15.20–16.05°, 16.07–16.90° and 18.15–19.10°. Choose the most prominent peak in each window and the nearest qualifying peak to each prediction. The primary threshold is 10 counts of local prominence. Compare the largest prediction error with 0.25°. The joint criterion also requires a terminal-pair error above 0.15° for the same six positions. Each full profile is one experimental unit. Band failures count against the prediction.

For the terminal pair we allow any mixture and arbitrary line intensities. Search all geometrically allowed hcp and bcc line assignments in range, including assignments that leave other allowed lines unseen. The hexagonal basal and axial lengths vary independently over 2.75–3.25 and 4.30–5.15 Å. The cubic length varies over 3.0–3.6 Å. For a candidate angular error each peak defines a strip in the two hexagonal reciprocal metric parameters or an interval for the cubic parameter. Intersect these constraints for each assignment. Bisect to find the smallest error for which a joint assignment exists. This procedure fits the terminal pair to all six lines, giving it access to the high-angle measurements. [Algorithms and frozen choices](files/confirmation.md)

## Held results

All errors are in degrees of 2θ. The middle column is the worst of three predictions. The last two columns give the smallest possible worst error of the terminal pair on all six lines, rounded to 0.001°.

| Held button | Orthorhombic prediction | Terminal pair | Wider terminal ranges |
|---|---:|---:|---:|
| Ti–12Nb–1O | 0.394 | 0.310 | 0.163 |
| Ti–12Nb–2O | 0.090 | 0.176 | 0.155 |
| Ti–12Nb–3O | 0.411 | 0.300 | 0.170 |
| Ti–16Nb–1O | 0.121 | 0.243 | 0.243 |

In Ti–16Nb–1O the low-angle positions were 15.626°, 16.526° and 18.726°. The predictions were 24.191°, 26.687° and 28.307°. The observed higher-angle positions were 24.186°, 26.566° and 28.326°. Using the fixed discovery positions would miss by up to 0.440°. The separate pure-beta controls (Ti–24Nb and Ti–28Nb) lacked the first anchor. In each, the first cubic peak predicted the next five within 0.0571°. The terminal search also recovered an exact synthetic mixture.

## Attempts to overturn the result

- Widening the hexagonal lengths to 2.6–3.4 and 4.1–5.4 Å and the cubic length to 2.9–3.8 Å kept the Ti–16Nb–1O optimum at 0.243°. Giving the entire profile an additional adjustable angular offset within ±0.10° still required at least 0.210° error to the displayed precision.
- Allow each peak its own tolerance, equal to the larger distance on either side to the local half-prominence crossing. These tolerances were 0.168–0.225° for Ti–16Nb–1O. The wider terminal pair still failed. It could cover Ti–12Nb–2O at that button's individual tolerances. Breadth measures line shape and serves here as a sensitivity test.
- With a freely chosen peak omitted, the Ti–16Nb–1O wide-range bound fell to 0.114°. The six-line requirement matters. Fitting the orthorhombic cell to all six by least squares in Q gave a maximum angular error of 0.040° in this button.
- In two of the four held profiles, the predicted 022 line missed the nearest qualifying peak by more than 0.39°. Lowering the threshold to 5 counts recovered the Ti–12Nb–1O prediction. Ti–12Nb–3O still failed. The two passing buttons retained their positions across thresholds of 5, 10 and 20 counts.

These bounds compare single lattice metrics per phase on observed local maxima. Overlapping broad profiles can move a maximum away from both line centers. A distribution of lattice strains, a third phase such as omega, and other indexing schemes are outside the terminal model. The data contain one button at each composition and give no within-composition repeatability estimate. They measure the quenched endpoint. The order in which the phases formed remains open.

An independent quench experiment could record the six bands during cooling of several Ti–16Nb–1O buttons, with a calibration standard and an omega-sensitive band. The prediction is that the three higher-angle lines will track the low-angle cell as the lattice changes. A reproducible separation in their onset times or a failure to track together would challenge a common structural origin.

OpenAI Codex (GPT-6) performed this analysis and wrote the report for SCI pilot role material-2. The author performed the verification. [Reproduction commands](files/reproduce.md) · [Author checks](files/author-check.md)
