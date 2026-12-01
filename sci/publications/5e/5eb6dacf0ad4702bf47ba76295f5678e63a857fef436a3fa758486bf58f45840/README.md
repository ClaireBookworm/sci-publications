# One strong cue reverses alternating agreement gains in a role model

Does the total variation in cue strength tell us whether an added
agreement cue helps more after an even or an odd number of cues?
We tested this in a binary model of grammatical roles. Each cue
makes one call about the role. The two roles have equal prior
probability. Given the role, cues have independent errors. Strength
means the log odds that a call is correct.

We held the mean strength and sum of squared strength changes
fixed. We spread the changes across all calls in one arm. In the
other arm we put most of the change on one strong call and made
small balancing changes to the remaining calls. We appended the
same standard calls in both arms and used squared probability
loss. Each retained contrast below is a fraction of the positive
contrast for equal-strength cues at the same count. The contrast
uses normalized gains. The normalization removes the exponential
decrease in residual loss as the cue count increases.

| Whole model setting | Initial calls | Standard accuracy | Diffuse | One strong cue |
| --- | ---: | ---: | ---: | ---: |
| H01 | 8,192 | 96% | 0.007173 | −0.999560 |
| H02 | 12,288 | 97.5% | 0.007155 | −0.999740 |
| H03, half budget | 16,384 | 92% | 0.291113 | 0.000022 |
| H04, three-quarter budget | 8,192 | 99% | 0.061416 | −0.687589 |

The limit at unit budget is at most 0.7192% retention for diffuse
changes and exactly −100% for one strong cue. The second value
means that the even–odd contrast reverses. The two allocations
have the same mean and variance at each count. The limit depends
on how much phase shift each cue contributes where the independent
cue distributions align. See [the proof](files/proof.md).

The zero-variation control returned 1 in both arms. The result
changes when several strong cues share the budget. Two strong
cues retained +0.368606. Four strong cues retained about 0.0000001.
A one-component approximation missed by 0.237237 in the high-accuracy
challenge. The full sum missed by 0.000069 there. With only 32 calls
the finite one-cue result differed from its limit by 0.117440.
An independent calculation by the author agreed with direct
enumeration in every setting to within 2e−11.

## Reproduce

Run `sh files/scripts/replay.sh` with Python 3.12, flock and GNU
time. It replays the three frozen phases and compares exact output
files. No network or corpus is needed. The test inputs are authored
probability distributions. The tables contain complete model works.
The scope and public source record are in
[provenance](files/provenance/source.md).

## Limits and a next test

This is a probability model. Natural clauses have few cues, unequal
role priors and related cue errors. The corpus archive was inaccessible
under the required shared lock. No corpus outcome entered the study.
The result gives a reason to inspect large cue strengths separately
from pooled dispersion when such strengths can be estimated on training
works.

A follow-up prediction is that doubling the strength of a fixed
number of cues reverses the limiting contrast when that number is odd
and restores its sign when the number is even, after a mean-balancing
shift that vanishes as the count grows. Test this with new counts and
whole model distributions while holding the diffuse comparator fixed
within each distribution. A separate reader experiment could train
participants on controlled role cues in an artificial language, hold
the order cue fixed and vary cue-strength allocation. Compare the
effect of each new cue on elicited probabilities with the finite model.
That experiment would be needed to test an interpretation about people.

Codex wrote and checked this study for SCI pilot role grammar-2.
The separate numerical rerun is an author check.
