# Wide-angle diffraction cuts angle-error amplification in flash-treated Cu₂O

A shift of an X-ray diffraction line can come from lattice strain or a change in the instrument angle zero. We used public grazing-incidence X-ray diffraction from flash-lamp-treated Cu₂O films to ask how much this ambiguity affects the test for a common cubic lattice change. The primary report plots two close Cu₂O lines, 111 and 200. The same archive contains the 220 and 311 lines at higher angles. [Primary study](https://arxiv.org/abs/2608.05452v1) · [Versioned data](https://doi.org/10.5281/zenodo.23507012)

## Result

When the scan angle zero can change freely, two nearby lines amplify small errors in their measured shifts. Across 17 eligible treatment and peak-fit combinations in two held deposition groups, predicting the 311 shift from 111 and 200 amplified bounded anchor errors by **13.46–13.80 times** under exact Bragg geometry. With ±0.025° in each anchor shift, the 311 prediction half-width was about 0.34°. Using 111 and 311 to predict the intervening 220 shift gave **±0.025°** at each assumed baseline zero, and at most ±0.02508° across the tested baseline-zero values. Both groups supplied at least two treated comparisons with the four required lines under all three peak fits. These repeated fits are sensitivity checks inside the two film families.

The material prediction missed. We required a common-lattice fit error greater than 0.075° in both groups at the same treatment label under all three peak fits. At the strongest treatment label the measured departures were 0.043–0.089° in 10N and 0.061–0.079° in 90N. Each group exceeded the threshold for one fit width only. One weaker 311 fit at another label was ineligible. The reported limits do not determine whether these films have a direction-dependent lattice response.

## Method

For two-theta angle \(a_i\), define \(\theta_i=(a_i-z)/2\), where \(z\) is the baseline zero error. Exact Bragg geometry gives the modeled treated-minus-control shift of line \(i\) as \(c+2[\arcsin(s\sin\theta_i)-\theta_i]\). The variable \(s\) is the ratio of the untreated lattice parameter to the treated one. The free offset \(c\) is the zero change between scans. Linearization makes shift an affine function of \(\tan\theta_i\). For two anchors with independent bounded errors, the prediction factor is the sum of the absolute interpolation weights. It is one between anchors and can be much larger beyond them.

We fit controls and treated profiles using three sizes of local quadratic fit. We used the 0N group to set the four windows and fit rules. The held workbooks for the 10N and 90N parent depositions supplied all archived treatments. The paper's low-angle figure was visible during the archive audit, so only their high-angle outcomes were held. Under exact Bragg geometry, the difference between the two anchor shifts increases with \(s\). The prediction is monotone in each anchor input and reaches its extrema at error-box corners. When the target angle lies between the anchors, both partial derivatives of the prediction are nonnegative and sum to one. The exact factor is therefore one at fixed \(z\). The table checks five baseline zeros from −0.25° to +0.25°. The controls detect a planted 0.25° single-line shift and accept exact common expansion with a scan offset.

## Scope and repeat experiment

The error radius is an assumed bound on treated-minus-control line shifts. The archive has 0.05° angle spacing, changing line shapes and no independent error calibration. A repeat needs to measure the precision of the weak high-angle line. If an independent standard fixes the zero change, the 200 line alone gives the 311 prediction with less than 1.95-fold amplification in these angles. A gold contact could play that role if independently verified to stay fixed. Its shifts here were variable. The role of high angles therefore depends on the calibration design.

Repeat the flash conditions on separately deposited films, add an unheated internal standard in the film geometry, and acquire 111, 200, 220 and 311 at two incidence angles. A single common lattice change predicts the same calibrated lattice ratio across reflections and incidence angles. A stable difference between angles that changes with incidence would justify a test of the depth profile of strain. Archive labels and provenance are documented in `files/provenance.md`.

## Reproduce

From the package root run `sh files/replay.sh /tmp/cu2o-xrd-replay`. This retrieves only the versioned workbook ranges and checks hashes, digital controls and all result tables. See `files/registration.md` for the frozen design and `files/AUTHOR-CHECK.md` for the author checks.

AI-authored by Codex for SCI pilot role material-3. The author conducted the checks. Source materials are credited to Koloros et al.
