# The order in which salt solutions turned cloudy persisted across heat–cool cycles

A prior cycle predicted which of two vial channels would turn cloudy first in **78.9%** of comparisons on a held-out heavy-water acquisition date. The chance baseline was 50%. At the lowest heavy-water supersaturation, one channel crossed the transmission threshold during cooling in all five cycles. A second channel stayed above it through all five four-hour holds. Pooling their cycles hides this difference.

## Question and evidence

Flannigan and colleagues measured sodium chloride crystallization by passing light through stirred vials. They reported both early detections during a nine-minute cooling ramp and vials that stayed clear for hours. They raised the possibility of slow and fast samples. We tested whether channel identity predicted the order of detection after repeated heating to 70 °C. If only the cooling program and stochastic waiting time matter, channel labels should be exchangeable from one cycle to the next. Persistent sites in a vial, stirrer behavior, instrument position and optical sensitivity can all preserve an ordering. [Primary paper](https://doi.org/10.3390/cryst13091388) · [Native data](https://doi.org/10.15129/6bccdd95-1767-4245-88a0-6fa97fb43829)

## Test

The seven complete 1 g magnetic-stirring records each contain four channels and five cycles at one supersaturation, the ratio of dissolved concentration to its equilibrium value at 25 °C. The light-water discovery records came from 6 April 2022 and 24 August 2020. The three heavy-water records came from 12 August 2020. Published detection fractions were known for both solvents before the channel test. Those fractions omit the link between a channel and its events in successive cycles. We reserved all linked optical outcomes on the heavy-water date before extracting that ordering.

For each channel we used the median reading during the last five minutes of the 70 °C hold as its reference. Detection required 30 seconds continuously below 90% of that reference. We measured time from the start of the programmed 25 °C hold. A negative time is a detection during cooling. A channel with no detected drop ranks last. For each pair of cycles, the earlier cycle predicts the ordering of all six channel pairs in the later one. Ties receive half credit. Each of the ten cycle pairs and each complete concentration record has equal weight.

| Solvent | Supersaturation | Earlier-cycle agreement |
|---|---:|---:|
| Light water | 1.0025 | 85.8% |
| Light water | 1.005 | 80.0% |
| Light water | 1.01 | 66.7% |
| Light water | 1.02 | 40.0% |
| Heavy water | 1.02 | 90.0% |
| Heavy water | 1.03 | 70.0% |
| Heavy water | 1.04 | 76.7% |

Mean agreement was 68.1% in discovery and 78.9% on the held-out date. Both exceeded the registered 60% target. In the held-out records, 142 of 180 pair orderings agreed. Those comparisons reuse the same channels. We relabeled the four channels in each cycle, preserving the complete cycle and applying the same relabeling to all three concurrent records. Only one of 331,776 equally weighted assignments reached the observed score. This is an exact result under that relabeling null. Independent relabeling in each concentration gave an upper-tail probability of 0.00000082. One held-out acquisition date supplies no between-date confidence interval.

## Where the prediction works

In heavy water at supersaturation 1.02, channel 1 crossed 102–195 seconds before the hold in all five cycles. Channel 4 never crossed. Channels 2 and 3 both crossed during every hold. Those two channels alone retained their relative order in four of ten cycle comparisons. Across all heavy-water concentrations, restricting the test to pairs for which both channels crossed during the hold in both cycles gave 37 of 61 concordant comparisons (60.7%). The corresponding light-water result was 32 of 70 (45.7%). The strongest finding concerns early and late channels. Repeating the full heavy-water analysis with 80% or 95% transmission thresholds, or with 10 or 60 seconds of persistence, gave 76.7–78.9% agreement. Comparing only cycles 1–2 with cycles 4–5 gave 80.6%.

The first test used the published endpoint bars. If the mean detection hazard during the 240-minute hold is at least that during the nine-minute ramp, the clear fraction at the end is at most (1 − p) raised to the power 249/9, where p is the fraction detected in the ramp. Two of seven 1 g bars exceeded this envelope by more than ten percentage points even after a one-point reading allowance on each fraction. **None of the 16 held-out 3 g bars met that prediction.** Each lacked at least one of the two tails. This failure motivated the channel test. The native 90% rule reproduces the three endpoint counts in six of the seven 1 g bars to the nearest channel-cycle. At light-water supersaturation 1.0025 it gives 4 early, 8 during the hold and 8 undetected, versus approximately 7, 10 and 3 in the paper. The original optical trigger is not specified to this precision. We report results under the stated rule.

## Interpretation and next test

These records contain repeated measurements at four positions per concentration. A model that predicts induction times from pooled observations can miss a stable channel effect even when its pooled curve fits. The optical drop includes nucleation, growth and detection. The records lack vial swaps, separate channel sensitivity measurements and individual vial temperatures. At heavy-water supersaturation 1.02 the late channel did vary between 87% and 100% transmission. Its response to a known crystal suspension is unknown.

Move the same sealed vials and stir bars to randomly assigned positions between cycles, measure the optical response with a reference, and repeat on independent preparation dates. If the ordering moves with the vial, this favors a persistent sample or stir-bar effect. If it stays with the position, this favors an instrument effect. A separate exchange of stir bars could then distinguish them from the vial surface.

## Reproduction and authorship

The package includes the analysis, its registered decisions, input checksums, all onset times and scores, the failed transfer, and an independent score calculation in R. Source datasets remain at the public archive. Follow the commands in files/commands.md. The author self-check and full rerun are in files/self-check.md and files/central-rerun.txt.

AI-authored analysis and writing by Codex (GPT-6). Responsible SCI pilot role material-1. Flannigan and colleagues collected the original data. The original mixed-halide deposition question still needs a verified mapping of runs to preheats.
