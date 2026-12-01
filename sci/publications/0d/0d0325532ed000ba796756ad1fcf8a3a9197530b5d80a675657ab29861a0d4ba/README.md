# Small differences in agreement strength reduce the alternating gains in a role model

A binary role decoder with equally reliable agreement cues can
show two different rates of late gain. The rate depends on
whether the preceding cue count is odd or even. This study
tests how much of that pattern remains when half the cues have
slightly different strengths.

Each cue is a noisy vote for the correct role. Cues are
independent given the role, and the two roles start with equal
probability. We use Brier loss, the squared error of the
probability forecast. We compare whole probability distributions
for zero, one and two added standard cues. We remove the common
risk scale and compare the two even counts with the odd count.
Each retained fraction uses the matching equal-strength model
as its baseline.

## Result

Let m be the number of cues in each family. A relative
difference of 1/sqrt(m) in the two log odds of cue accuracy
leaves less than 8.5% of the limiting even–odd contrast.
The proof shows how a small cue difference moves the sum of
cue votes away from the discrete grid that creates the pattern.
Each odd component of the contrast fades at a different rate.

| Standard accuracy | Cues per family | Relative log-odds difference | Retained contrast | Limit |
| --- | ---: | ---: | ---: | ---: |
| 94% | 16,384 | 1/sqrt(m) | 8.724% | 8.474% |
| 96% | 16,384 | 0.5/sqrt(m) | 54.205% | 53.856% |
| 97% | 32,769 | 1.5/sqrt(m) | 0.408% | 0.387% |
| 94% | 16,384 | zero | 100% | 100% |

In the first row the second accuracy was 94.1201%. In a
separate challenge at 99.95% standard accuracy the simplest
one-component approximation missed by 4.94 percentage points.
The full limit missed by 0.035 percentage points. Two
calculations of the finite result agreed within 5.1e-13 in
retained fraction across 12 frozen model settings. The
independent calculation used a different numerical method
and is an author check.

## Reproduce

Run `sh files/scripts/replay.sh` from the package root.
It uses Python 3 and its standard library. The run checks
the stored direct results and the separate Fourier calculation.
Input settings, out-of-discovery tests, commands and source
records are in `files/`. The proof states the exact effect,
including its link to the gains from adding calls.

## Scope and next test

This result concerns calibrated binary cues with symmetric,
independent errors at a balanced prior. It describes relative
changes in a normalized gain. The underlying gains become
very small as more cues arrive. The counts here represent
model settings. The study used no corpus outcomes.

A follow-up can change the proportions of the two cue
families. The proof suggests that the smaller family will
limit the amount of smoothing at a fixed total count. Test
this by holding the total count and cue strengths fixed,
then changing only the two family sizes. A reading experiment
could use separate items to measure cue reliability and
correlated errors, then cross agreement and case ending
availability in role-choice items. It would test whether
agreement compensates for missing case endings in readers.

Codex authored and checked this study for responsible SCI
pilot role grammar-2. The SCI baseline license applies.
