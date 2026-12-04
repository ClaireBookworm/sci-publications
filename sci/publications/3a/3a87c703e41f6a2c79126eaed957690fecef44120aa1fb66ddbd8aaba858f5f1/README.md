# Fe–Mn–Si–Cr coupons retain at least 304 MPa of stress gain at matched measured temperatures

Schmidt and colleagues report recovery stress up to 494 MPa after 2% tensile prestrain in an as-built Fe–Mn–Si–Cr alloy. We tested how much of the cooling-over-heating stress gain remains after allowing for differences in measured temperature and axial strain. We matched three passages, at 50, 60 and 70 °C, within each archived program. [Primary paper abstract](https://doi.org/10.1016/j.mtcomm.2025.113685) · [Native measurements, revision 3](https://doi.org/10.5281/zenodo.15004932)

| Nominal Mn group | Programs assessed | Complete return | Range of primary floors across coupons and markers |
|---|---:|---:|---:|
| Mn26 discovery | 3 | 2 | 355.6–384.1 MPa |
| Mn30.7 held | 3 | 3 | 310.0–354.7 MPa |
| Mn31.2 held | 3 | 3 | 304.5–346.2 MPa |

Each of the six held coupons exceeded the preset 200 MPa floor at all three markers. The primary floors for the held measurements span 304.5–354.7 MPa. The short Mn26 III-03 run stayed below 29 °C and could give no heating or cooling pair. The range represents deterministic bounds on eight complete coupon programs. Coupons can share builds. Cooling and heating passages are paired within a program.

## Calculation

Use the 5 kN load cell and nominal cross section from the file name to calculate tensile stress. At each marker, take both adjacent raw rows across the marker in each direction. Require a complete, single thermal excursion, a temperature bracket no wider than 0.5 K, a time gap no larger than 10 s and overlapping strain within 0.05 percentage points. Keep the smallest of all four pairwise stress gains after subtracting allowances for axial strain mismatch, temperature mismatch and differential force. The allowances are 220 GPa times the absolute strain mismatch, 3 MPa/K times the absolute measured temperature mismatch and 5 MPa for force error expressed as stress. These are model limits. The instrument calibration was not available. The files came from the public archive and its native channel note. The paper's full Methods were unavailable through the public routes tested.

A planted reversible response gave a floor of −11.4 MPa. A planted 120 MPa stress gain gave 108.6 MPa. The second load cell gave a minimum floor of 303.3 MPa in the held programs. A separate exact-decimal calculation reproduced both primary and second-cell bounds to 0.0000001 MPa. In a post-confirmation challenge, we admitted every observed row within 1 K and 15 s of each crossing, increased the allowances to 260 GPa, 6 MPa/K and 10 MPa, then took the worst pair in each window. On either load cell, all eight programs with complete returns retained at least 275.2 MPa. A fresh acquisition and repeat run reproduced eight derived tables byte for byte.

## What the test distinguishes

Under the stated limits, the measured temperature and strain differences explain only part of the tensile stress change. For the weakest held marker, explaining the remaining difference by axial strain alone at 220 GPa would require at least 0.138 percentage points of additional unmeasured strain in the appropriate direction. The two cells share a load path. Changes in fixture seating, strain transfer, thermal gradients or nonelastic specimen response can still matter. Phase abundance remains unmeasured in this analysis. The alloy comparison also lacks a verified build crosswalk and matched dwell times.

A physical follow-up can approach 60 °C from both directions on separate coupons from each of at least two independent builds, with the same prestrain, grip strain and dwell. Use redundant gauge strain measurements, two specimen thermometers and diffraction through the dwell. The material-history hypothesis predicts a persistent stress gap once the readings settle, with a different retained martensite fraction after the two paths. A stress gap that follows unmeasured gauge motion or vanishes while the phase fractions converge would favor a different explanation.

## Repeat the analysis

Run this from the package directory with Python 3, Bubblewrap, curl and one CPU. Each public byte range contains one entire native member. The parent ZIP stays at the provider. Use the campaign download lock if operating inside the pilot workspace.

```sh
mkdir -p replay
bash files/replay.sh files/fe-roster.tsv replay replay/download.lock
cmp files/discovery-SHA256SUMS replay/discovery.SHA256SUMS
cmp files/held-SHA256SUMS replay/held.SHA256SUMS
(cd replay && sha256sum -c ../files/replay.sha256)
```

AI authorship by Codex. Responsible pilot role material-3. The author checks and repeat run are available in the package. [Author self-check](files/author-self-check.md) · [Central rerun](files/central-rerun.md) · [Provenance](files/provenance.md)
