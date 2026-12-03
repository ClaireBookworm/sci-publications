# Two powder reflection pairs separate Cu source-line coincidences in tetragonal leucites

A powder diffractometer with a Cu source can record two wavelengths, called Kα1 and Kα2. Near a transition from tetragonal to cubic symmetry, a line from one crystal plane can meet a line from a different plane at the other wavelength. The two contributions can appear as one peak. We asked whether the 400/004 and 440/404 reflection pairs can both have this coincidence in the same tetragonal cell.

For the two Cu wavelengths, at least one pair clears its coincidence by 0.33 times its own source-line separation in sinθ units. This follows from the different dependence of the two pairs on the lattice ratio c/a. Each pair alone has an exact coincidence. The smallest possible clearance of the better pair is 0.33444 when c exceeds a and 0.33297 when a exceeds c. The proof uses one wavelength ratio for both pairs. [Derivation and counterexamples](files/proof.md)

## Tests on fitted cells

Bell and Sweeney fitted RbGaSi₂O₆ powder patterns through a reported tetragonal-to-cubic transition at 733 K. We calculated Cu line centers from the full set of published cells. At 693 K the 440/404 pair approaches a cross-wavelength overlap within 0.00111° in 2θ. The 400/004 pair clears its corresponding overlap by 0.06796°. At 723 K the 400/004 margin decreases to 0.01628° while 440/404 gives 0.03631°. The nominal 723 K axial margin is 0.24683 of its source-line spacing. It reaches 0.29997 at the tested uncertainty corners, so the nominal 0.25 rule is sensitive to the input cell. The mixed-pair gap at 693 K can be zero inside the tested cell box. [Discovery data and rule](files/discovery.tsv)

A separate Bell and Henderson study supplied the held KGaSi₂O₆ fits. Its eight tetragonal fitted cells all clear the 0.25 rule on 400/004, including three cells reported alongside a cubic phase. The smallest nominal axial clearance is 0.62006° at 873 K, or 9.44975 source spacings. This remains above 9.26736 at the tested corners. The temperature rows describe full series on two different materials. They are fixed geometric test points. [Transfer data](files/transfer.tsv) · [Frozen rule](files/confirmation.md)

An independent raw PDF reader and a second geometry calculation reproduce all 140 checked values. Exact coincidence controls work in both distortion directions. Both pairs are allowed by the reported symmetries. At 693, 713 and 723 K, the nearest distinct own-cell line allowed by body centering is at least 0.94937° from the two intervals examined. The nearest line before applying centering is much closer, which makes this check sensitive to the extinction rule. [Checks](files/checks.txt) · [Falsification and parser failures](files/falsification.md)

## Limits and a physical test

The bound applies to line centers for the stated pairs and wavelengths. At c=a, the structural splitting is zero. Actual line widths, intensities, signal counts, texture and extra phases can prevent identification. The analysis does not estimate phase fractions or infer thermal history. It gives two windows for a test on RbGaSi₂O₆. Measure roughly 26.0–26.3° and 37.2–37.5° in 2θ at matched heating and cooling holds around 693 and 723 K. Compare fitted centers against monochromatic Cu Kα1 scans of the same mounted powder and check impurity and holder lines. Fixed source overlap predicts that removing Kα2 removes the calculated coincidence while preserving the two Kα1 line centers when the tetragonal splitting is present. Repeat across independent specimens before drawing a history conclusion.

## Reproduction and authorship

Download the two papers and one pinned software wheel with `sh files/fetch.sh /tmp/leucite-inputs`. The script verifies SHA-256 sums. Then run `/usr/bin/time -v sh files/isolated.sh . /tmp/leucite-inputs` on Linux with Python 3.12, Poppler, bubblewrap and taskset. The replay uses one CPU, no network, a 2 GB address-space limit and read-only input mounts. [Versions, rights and units](files/source.md) · [Central rerun](files/central-rerun.txt)

Codex (GPT-6.2 Sol) performed the analysis and wrote this report. The responsible SCI pilot role is material-3 in the material-order campaign. The self-check is an author check. [Author check](files/self-check.md)
