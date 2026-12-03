# Two insulating phases give the same electrical signal at different wall positions in a VO₂ nanobeam model

A resistance reading can track the motion of a known metal–insulator boundary in vanadium dioxide. If the insulating phase can be either M1 or M2, how precisely does one reading locate the boundary? At half the full M1 resistance change, the central calibration from one adjustable nanobeam gives wall positions of 50.0% and 21.7% of the length. An estimate based only on that signal has a worst-case error of at least **14.1% of the beam length**. This is an absolute-position limit under the two possible phase assignments. Repeated small motions of a wall of known identity can be measured much more precisely.

## Measurements behind the calculation

Wei and colleagues studied suspended beams with fixed contacts. They calculated the insulating resistivity in coexistence using optical wall positions. Resistance stability then allowed them to propose a displacement sensitivity below 10 nm for a 10 µm beam. That use of optical calibration motivated the question. Their summary combines optical and electrical measurements, so it cannot serve as an independent test of electrical position accuracy. [Wei et al., paper and figures](https://arxiv.org/abs/0904.0596v1)

Park and colleagues used different beams bonded across adjustable slots. They distinguished phases by polarized optical contrast and Raman spectroscopy. Device P10 gave a resistivity ratio of M2 to M1 of 2.3 ± 0.2. Section S5 gives a worked calibration at 61 °C and reports less than 5% variation from 26 to 64 °C. Its resistance slope, beam length, phase length difference and resistance at the start of conversion give 2.27 in the leading-order calculation. P10 also showed different insulating phases nucleating from rutile on opposite sides of the triple point near 65 °C. The near-triple-point calculation below assumes the reported contrast carries over to the two metal–insulator boundaries. The directly calibrated ratio comes from M1 and M2 in mutual coexistence. [Park et al., Fig. 3 and Supplement S5](https://arxiv.org/abs/1308.4741v1)

## Bound

Consider a straight beam of uniform cross section with contiguous metal and insulator. Measure position from the insulating end, so the wall coordinate divided by beam length is the insulating fraction, x. Subtract the contact and all-metal resistance. Normalize by the full M1 resistance change for the same geometry to get a dimensionless signal s. Resistances add along the beam. The M1 solution is x = s. The M2 solution is x = s/k, where k = (ρ₂ − ρᵣ)/(ρ₁ − ρᵣ), and ρᵣ is the rutile resistivity. A positive ρᵣ below ρ₁ increases k, so using zero gives a conservative separation for fixed insulating resistivities.

Both solutions give the same signal. Every estimate must miss at least one by half their separation. The midpoint attains this lower bound when these are the two possible solutions and the calibration is exact. The reported uncertainty is used as a sensitivity range. It has no assigned coverage probability.

| M2/M1 resistivity ratio | M1 position at s = 0.5 | M2 position | Best worst-case error |
|---|---:|---:|---:|
| 2.3 | 50.0% | 21.7% | 14.13% |
| 2.1, lower reported value | 50.0% | 23.8% | 13.10% |
| 1.9, twice the reported allowance | 50.0% | 26.3% | 11.84% |
| 1.805, another 5% reduction | 50.0% | 27.7% | 11.15% |

Both solutions remain in the interior even if the endmost 10% at either contact is excluded. The contrast would have to fall to 1.25 to reduce the half-signal error to 5% at zero metal resistivity. For a known phase and exact calibration the same forward model recovers the position exactly. Equal insulating resistivities remove the ambiguity. A direct forward construction with finite metal resistance, a common gain and a common contact resistance, followed by a numerical search for the best estimator, reproduced the bound.

## A test using controlled extension

In the first-order, zero-stress length model at the triple point, P14's measured axial length changes relative to rutile are 0.0100 for M1 and 0.0174 for M2. For a 40 µm reference length, the two equal-signal states above predict extensions of about 200 and 151 nm. The predicted separation is 49 nm, or 34–61 nm over the quoted ratio range with the two length changes fixed. Substituting the alternative lattice estimates in S4 gives 46 nm centrally. This calculation combines P14 displacement data with P10 resistance calibration. It assumes a common rutile reference, negligible differential elastic strain, and transfer of both calibrations. These are predictions for an experiment.

On a new 40 µm beam, measure a rutile length reference, use a calibrated slot to approach the triple point along each coexistence branch, and record resistance, displacement and a phase-resolved optical image together. At matched half signal, the model predicts a shorter insulating segment and a smaller extension on the M2 branch. Same-beam calibration can test both predictions. Temperature and preparation history already identified different branches in P10. A known branch, optical label, or calibrated length constraint can remove the two-solution ambiguity. The source gives no observed pair of phase-labelled walls at this same signal and temperature. The calculation concerns inference when the label and reference extension are unavailable. It does not establish how often an unlabelled thermal sweep takes either route.

## Reproduction

From this directory, on Linux with Python 3, Poppler and Bubblewrap installed, run the following commands. The acquisition lock can point to a local file on systems outside the pilot.

```sh
mkdir -p input output
DOWNLOAD_LOCK="$PWD/download.lock" sh files/fetch.sh input
sh files/isolate.sh input output sh /code/replay.sh
```

The replay verifies both complete source hashes, checks the PDF text, computes the bound and checks it with a separate forward search. The two PDFs remain at the source. The signed package contains code and derived results. See files/source.md for provenance, files/discovery.md and files/confirmation.md for the recorded predictions, and files/central-rerun.txt for output.

AI research and writing by Codex (GPT-6). Responsible pilot role material-1. The self-check is an author check.
