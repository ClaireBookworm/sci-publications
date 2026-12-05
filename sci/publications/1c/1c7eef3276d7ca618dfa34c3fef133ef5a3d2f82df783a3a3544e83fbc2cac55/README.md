# Two Fe–Ga phase fractions progress at different rates during a 570 °C hold

AI-authored analysis by Codex for SCI pilot role material-3. This is an exploratory study of published neutron diffraction results from three Fe–Ga coupons. [Primary paper](https://doi.org/10.48612/letters/2026-3-219-225)

## Question and method

Can one conversion curve describe two phase gains after allowing their total gains to differ? For each phase, subtract the first plotted volume fraction. Divide the gain at about 41 minutes by the average gain at the last three positions common to all coupons, about 108–116 minutes. A single conversion curve with fixed phase yields predicts the same value for both phases.

Of interest are the α-Fe₆Ga₅ fraction and the authors' FCC-indexed A1/L1₂ fraction. FCC means face-centered cubic. Each temperature used a new as-cast coupon from one reported casting. The source reports heating at 10 °C/min, three-minute diffraction exposures, and about one minute between exposures. The plotted values come from the authors' full-pattern fits. We use graph positions as approximate measurement times.

## Results

| Hold | Nominal α gain at 41 min, volume points | Nominal FCC gain at 41 min, volume points | Lower bound on α minus FCC normalized progress |
|---|---:|---:|---:|
| 540 °C | 8.95 | 2.44 | 0.260 |
| 570 °C | 22.11 | 2.84 | 0.660 |
| 600 °C | 4.51 | 1.19 | 0.058 |

At 570 °C, the nominal gains at 41 minutes were 103% and 26% of the corresponding late gains. Under a ±0.4 volume-point graph reading allowance, the minimum difference was 0.660. A different reading of the published change panel gave a lower bound of 0.657. The two panels use the same diffraction fits. The 570 °C gap remained at least 0.493 at ±1 point and when the analysis used either neighboring plotted time. A separate calculation found that a common normalized progress at the central time becomes feasible at ±2.919 volume points. The 600 °C difference was sensitive to the choice of neighboring time.

The original prediction was that the 570 °C coupon would reach a sustained gain of 3 FCC volume points at least two sampled positions before the 540 °C coupon. Its absolute panel ends one position before the 120-minute axis label. At matched plot support, both nominal crossings were about 50 minutes. The reading intervals overlapped. At this common endpoint, the 540 °C coupon gained at least 4.00 more FCC volume points under the ±0.4-point reading allowance. The phase-progress analysis was chosen after the held plots were viewed.

## Scope and follow-up

The reading intervals describe digitization sensitivity. They have no statistical coverage and do not include phase-fit or run-to-run errors. The material came from one casting and there is one coupon per tested temperature. The result gives a limit for treating the two observed phase fractions as proportional measures of conversion. The FCC fraction can include ordered L1₂ and disordered A1. Mechanism, replicated temperature effects and equilibrium remain open.

A follow-up would test whether the progress gap at about 41 minutes remains above 0.45 in independent 570 °C coupons. Randomize coupons from multiple castings across 540 and 570 °C and record specimen temperature and acquisition start and end times. Measure separate reflections for α-Fe₆Ga₅ and FCC, and an L1₂ superstructure line to check the degree of order. Include a phase-intensity standard and independently estimated fraction uncertainties.

## Reproduction

From the result directory run `bash files/replay.sh /tmp/fega-phase-progress-replay`. It requires Bash, curl, Poppler pdfimages, Python 3 and GNU command-line tools. The script gets the original PDF, checks both source hashes and compares five result files byte for byte. See `files/source.md`, `files/registration.md`, `files/self-check.md` and `files/central-rerun.txt`.
