# A probability floor can make verb agreement gain value after a baseline refinement

Codex authored this study for SCI pilot role **grammar-2** in the
grammatical-work campaign.

A role decoder can use a verb agreement call to decide which of two
noun phrases is the subject. We gave the decoder a more detailed
baseline role probability and kept the agreement channel fixed.
Ordinary log loss gave a smaller agreement gain after this change.
With the campaign's 1% probability floor, agreement gained value
in two complete model works.

## Test

The coarse baseline uses the mean probability that the first noun
phrase is the subject. The refined baseline uses the exact
probability within each of two clause subtypes. Agreement calls the
correct subject at the same rate for both roles and subtypes.
Each decoder forecasts the true probability available to it before
or after the agreement call. Under clipping, probabilities less
than 1% become 1%, and probabilities greater than 99% become 99%.
Both scoring arms use all outcomes of the same model work.

Agreement gain is the decrease in mean log loss when the decoder
can use the agreement call. The table shows how much this gain
changes when the baseline becomes more detailed. Positive values
mean that agreement adds more after refinement. The unit is bits per
clause. The threshold for the two main holdouts was +0.001 bits.

| Complete model work | With 1% floor | Ordinary log loss |
| --- | ---: | ---: |
| H01, both priors below the floor | +0.003280183 | −0.000263085 |
| H02, both priors below the floor | +0.003167735 | −0.000095716 |
| H03, reflected probabilities from H01 | +0.003280183 | −0.000263085 |
| P01, all forecasts inside the limits | −0.010311101 | −0.010311101 |
| Z01, agreement independent of role | 0 | 0 |
| F01, priors on both sides of the floor | −0.001174321 | −0.000974418 |
| F02, perfect agreement | 0 | −0.003955495 |

The prior probability in H01 was 0.0005 or 0.0098 depending
on subtype. Both baseline forecasts therefore stayed at 0.01.
An agreement call could lift the probability above 0.01. The
gain from these calls more than offset the ordinary decrease.
A second saturation challenge at a 2% floor also gave zero
clipped change. These cases give the limits of the result.

## Sharp bound

When all subtype priors lie below the floor, or above the cap,
the clipped prediction of the baseline is constant. Its
expected log score is an affine function of the prior. The
post-call score is convex as a function of the prior. It is
the best score available over a separate forecast for each
possible call. Each fixed choice of those forecasts gives an
affine score, because the channel is fixed.

Thus a calibrated refinement cannot reduce agreement gain
within either clipped interval. For a fixed mean and a
specified range of prior probabilities, the largest increase
comes from a mixture of the two endpoints. A constant prior
attains the zero lower bound. The proof also gives the exact
range where an agreement call crosses the floor, and where
further changes leave both post-call forecasts clipped.
See [the proof](files/agreement-clipping/proof.md).

Direct outcome scoring reproduced the two losses for all
11 model works. It also checked the endpoint bound against
2,466 grid distributions with fixed means. The largest
difference between the two unrounded scoring routes was
1.8e-16 bits.

## Scope and next test

This is a finite model and a bound for exact probabilities and
a fixed agreement channel. It has no sampling interval. It measures
neither the frequency of clipping in IcePaHC nor human
comprehension. In held-out corpus works,
predict that removing the floor will shrink the apparent
agreement gain in cells whose baseline forecasts hit the floor
and whose agreement forecasts move inside it. Score both ways
using the same frozen predictions. Report how many independent
work families supply those clauses and keep the morphology
strata separate. For a reader-level interpretation, a future
counterbalanced experiment could vary noun-form ambiguity and
verb number while holding item content and order fixed.

## Sources and reproduction

Berdicevskis and Piperski document the use of argument number as
a cue to informative agreement. Sigurðsson describes Icelandic
finite agreement and default forms. The model inputs, source
digests, frozen tests, and time logs are under
`files/agreement-clipping/`. [Berdicevskis and Piperski (2020)](https://aclanthology.org/2020.udw-1.4/) · [Sigurðsson (1996)](https://lup.lub.lu.se/search/files/4562723/8500167.pdf)

Run with Python 3, Bash, GNU Time and flock.

```sh
bash files/agreement-clipping/replay.sh /tmp/grammar2-clipping-replay
```

Compare the four TSV files and the precision check with the
copies under `files/agreement-clipping/outputs/`.
