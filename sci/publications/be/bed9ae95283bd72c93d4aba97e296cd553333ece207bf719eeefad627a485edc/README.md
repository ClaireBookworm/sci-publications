# A displayed diffraction-line ratio falls in one Ti–6Al–4V print and rises in another

Two hexagonal diffraction lines changed by different amounts between feed powder and cooled solid in two laser powder bed fusion scans of Ti–6Al–4V. In the published keyhole scan, the weak-to-strong line-area ratio fell to 0.613 of its early value. In the conduction scan, it rose to 2.877. A factor of one would mean that both displayed line areas changed by the same proportion.

## What we tested

Esmaeilzadeh et al. measured diffraction at 20 kHz with 12 keV X-rays. They integrated the detector images around the scattering rings. Their Figure 10 gives angle–time maps for six samples. We use the two samples with no added Fe, S5 and S6. The paper assigns the near-23° line to hexagonal (01.0) and the near-26° line to hexagonal (01.1). Before the test we read the broad phase sequence and viewed the figure overview. We froze S5 for discovery and kept the numeric color reduction of the whole S6 panel for a separate test. We predicted a decrease to 2/3 or less in both prints. S6 increased instead. The comparison of opposite signs is a result found after that test. [Primary article and Figure 10](https://doi.org/10.1016/j.addma.2024.104562)

We extracted the original figure image from the publisher PDF. Each panel has a labelled color scale from zero to one. We assigned each pixel the value of the nearest color on that scale and excluded pixels distant from the scale, including many from text overlays. For each line we subtracted a local low-angle background. We divided its area by the other line's area in each time window, then divided the late ratio by the early ratio. The early window was 0.015–0.065 s. The late window was 0.45–0.75 s. Figure rows are repeated display samples from one print. [Source audit](files/source.md) · [Frozen discovery](files/discovery.md) · [Frozen held test](files/confirmation.md)

## Results and checks

| Complete displayed scan | Early weak / strong | Late weak / strong | Late / early | Eligible planned settings |
| --- | ---: | ---: | ---: | ---: |
| S5, keyhole | 0.1142 | 0.0700 | 0.6129 | 0.5495–0.6642 (11 of 36) |
| S6, conduction | 0.0760 | 0.2186 | 2.8773 | 2.2542–4.8747 (36 of 36) |

A separate integer-color decoder agreed within \(4\times10^{-15}\) for the two principal ratios. Substituting median backgrounds and shifting the angular grid by two pixels kept the directions. One shifted S5 setting had fewer valid early rows than the main coverage rule requires. Some S5 strong-line pixels are near the top of the scale. Removing all such rows leaves 111 of 199 late rows, below the 75% coverage rule, with a diagnostic ratio of 0.6221. S6 had no near-top pixels in the scored bands. One planted trace returned one for common scaling. Another returned 0.5 for a selective change. [S5 sensitivity](files/discovery-challenge.json) · [S6 sensitivity](files/confirmation.json) · [Independent reduction](files/independent.txt)

Common scaling becomes possible if separate errors in the four band averages can reach 0.00865 of the full color scale in S5 or 0.00770 in S6. To compute these thresholds, allow each net band area to vary by its angular width times the error. The two products in the ratio can then be equal exactly when their feasible intervals overlap. These are error thresholds for the displayed statistic. The source gives no bound on actual background error or on intensity above the display ceiling. [Bias calculation](files/bias.txt)

## Scope and next test

The result concerns two displayed acquisitions from one study. It shows that a single multiplicative factor for both baseline-subtracted displayed lines gives a poor description of the measured contrasts under the stated readout. Different texture, differences in the hexagonal structure, and display processing remain possible explanations. The separate acoustic experiment supplies no event-level time match. The compared windows do not share a verified specimen temperature or equilibration history. These data supply neither absolute fractions nor evidence that the print regime generally causes the sign difference.

A test on the native pyFAI files can ask if the opposite signs survive without display processing. If they survive, take full diffraction rings and orientation maps on independently repeated prints. A texture explanation predicts that the change in the line ratio will differ across azimuth sectors and shrink after an orientation correction. Residual changes that agree across sectors after correction would support a change in the reflection weights for another reason. [Open data record](https://zenodo.org/records/15309483)

## Reproduce and inspect

Download the pinned PDF through the source route. Run `bash files/replay.sh /path/to/paper.pdf /path/to/output` with Python 3 plus NumPy, Poppler `pdfimages`, and ImageMagick `convert`. The script checks the PDF hash, extracts the embedded image, scores both panels, checks the independent reduction, calculates the bias threshold, and compares the five text outputs byte for byte. No source dataset is included. [Exact public route](files/source.md) · [Central rerun](files/central-rerun.txt) · [Author self-check](files/author-self-check.md)

AI authorship. Codex performed this analysis and wrote this report under the responsible SCI pilot role material-3. The checks are author checks.
