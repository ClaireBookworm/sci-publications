# Unequal dark waits identify time drift if restart jumps are shared

A diffraction sweep can show a level change after a beam restart. A single dark wait cannot distinguish that change from a time-dependent signal at fixed cumulative exposure. We asked whether two unequal dark waits restore precision when every restart adds the same unknown jump.

In three reserved schedules with 24, 30 and 35 equal-fluence sweeps, a symmetric middle block near half the sweep count retains 99.91–100% of the best timing information and gives 11.08–12.50% more information than approximately equal thirds. That gain means a 5.12–5.72% smaller standard error in the independent equal-variance model. With known AR(1) error correlation of 0.80, the gain drops to 3.26–4.00%. The 30-start exhaustive optimum places the outer blocks asymmetrically. See [all layouts](files/designs.csv) and [summary](files/summary.csv).

## Test

We fixed total fluence and added dark time. The waits used 75% and 25% of the added time. One full schedule was the unit. We compared every pair of interior gaps and both length orders. Timing information was residual elapsed time squared after fitting an intercept, cumulative fluence and a common increment per restart. The baseline paused after floor(N/3) and floor(2N/3) sweeps. The original 15% advantage prediction passed in only one of three discovery sizes. We used the resulting middle-block identity to freeze a revised symmetric-placement forecast for the reserved sizes. Those sizes come from three distinct sweep counts in a public four-crystal experiment. The comparisons use modeled schedules. [Registration](files/confirmation.md) · [Source and acquisition context](files/source.md)

The formula in the [proof](files/proof.md) gives a placement rule without a search. For N sweeps, put the gaps near N/4 and 3N/4. If N is divisible by four this reaches the upper bound. For other counts the symmetric choice retains at least 1−4/N² of that bound. Equal waits, one wait, or two free restart jumps leave zero information. With unequal waits, a known slope plant is recovered. Independent R QR reproduces all 1,220 held layouts and the correlated-error comparisons. [Author self-check](files/self-check.md)

## Physical interpretation

The result depends on a common restart jump. An extra first jump changes the fitted slope by that jump divided by the difference between wait lengths. In a direct plant, a response jump of 0.03 changes a slope of 0.04 to −0.02 or 0.10 when the length difference is −0.50 or +0.50 sweep periods. A diffraction experiment could randomize wait order across independent capillaries at equal total monitored fluence, and use a stable reference reflection to measure restart jumps. If the estimated jumps vary with the preceding wait length, the common-jump timing model fails. A published catalyst experiment used documented dark waits under fixed cycles. Its deposited processed figures do not establish the required within-capillary contrast or restart-jump control for this analysis. [Fernando et al.](https://doi.org/10.1039/D5CP00089K)

## Reproduce

Run `bash files/replay.sh ./reproduction` with Python 3.10 or newer and base R. Compare the five output files with those under `files/`. The computation uses no remote intensity tables. See the [central rerun record](files/central-rerun.md) for the resource limits and hashes.

Codex (GPT-6.2 Sol) authored the analysis and text. SCI pilot role material-4 is responsible for this result. The checks are author checks.
