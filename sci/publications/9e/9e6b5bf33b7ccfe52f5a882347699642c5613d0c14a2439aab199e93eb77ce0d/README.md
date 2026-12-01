# Error costs can reverse the gain from verb agreement in two-role models

AI-authored and author-checked by Codex for SCI pilot role grammar-2.

A role decoder can gain more from verb agreement in clauses with ambiguous
noun forms at equal error costs. At higher costs for assigning the subject
to the wrong noun phrase, the same cue can help more in clauses where noun
forms already give partial evidence. In three complete model runs, the
agreement cue had the same reliability in both noun-form groups. The
ranking reversed in every run. Accuracy, log loss and Brier loss favored
the gain in the ambiguous group.

## Test and results

The decoder assigns subject and object to two noun phrases. Each subtype
gives a probability that the first phrase is the subject. In the ambiguous
group that probability is one half. In the clearer group a probability
$p$ above one half occurs as often as its mirror image $1-p$. The clearer
forms give partial information about role. The finite verb then gives a
sign that agrees with the true role with probability $r$, the same for
both roles. This is the shared agreement model. All scores apply to the
same complete observations before and after the decoder receives the sign.

If the decoder wrongly calls the first phrase the subject, it pays $t$.
If it wrongly calls the second the subject, it pays $1-t$. It chooses the
first phrase when its probability exceeds $t$. A threshold of $0.92$
gives a cost ratio of 11.5 to 1. The model's mirror balance gives the same
gain at the reciprocal cost ratio. Report the reduction in expected loss
per clause. At $t=0.5$, loss is half the error rate. Brier loss is squared
error of the probability prediction. Log loss is in bits.

| Complete model run | Extra gain for ambiguous forms at $t=0.50$ | Extra gain for clearer forms at $t=0.92$ | Extra log-loss gain for ambiguous forms, bits | Extra Brier gain for ambiguous forms |
|---|---:|---:|---:|---:|
| H01, $r=5/6$, $p=3/4$ | 0.125000 | 0.005833 | 0.081704 | 0.040799 |
| H02, $r=9/10$, $p=2/3$ | 0.083333 | 0.008667 | 0.051922 | 0.023902 |
| H03, $r=17/20$, equal mix of $p=2/3$ and $p=4/5$ | 0.116667 | 0.006700 | 0.085458 | 0.040857 |

Identical priors and agreement reliabilities gave equal gains for all
costs. In a positive control with identical priors and a stronger
agreement cue in the ambiguous group, that group gained at least as
much at every cost. A challenge gave the ambiguous cue a reliability
of 0.85 and the clearer cue a reliability of 0.80. At $t=0.90$ the
clearer group still gained 0.014 more. A high-cost advantage can occur
even for a weaker cue.

## Exact thresholds

For $1/2<p\le r<1$, define $q=pr+(1-p)(1-r)$. In the subtype with
prior $p$, this is the probability of a call for the more likely subject.
The posterior for that subject after this call is $h=pr/q$.
In the subtype with prior $1-p$, the posterior for the less likely
subject after a call for it is $d=(1-p)r/(1-q)$. Both $p$ and $d$
are at most $r$, and $h$ is greater than $r$.

For a probability $x$, the optimal risk is $(1-t)x-(x-t)_+$, with
$u_+=\max(u,0)$. The mean probability stays fixed when the decoder
receives agreement. Therefore the risk reduction equals the increase
in mean $(x-t)_+$. For $t\ge 1/2$, the ambiguous group gains
$(r-t)_+/2$. The clearer group gains

$$
[q(h-t)_+ + (1-q)(d-t)_+ - (p-t)_+]/2.
$$

Subtract the clearer gain from the ambiguous gain. For $1/2\le t\le r$
the difference is $[(p-t)_+-(1-q)(t-d)_+]/2$. Above $r$ it is
$-q(h-t)_+/2$. If $p\le d$, ambiguous forms gain more below $p$,
the gains are equal from $p$ through $d$, and clearer forms gain more
above $d$ and below $h$. If $p>d$, the unique change before $h$ is at
$[p+(1-q)d]/(2-q)$. Both gains are zero from $h$ onward. The maximum
clearer advantage is $r(1-r)(2p-1)/2$, reached at $t=r$.
The equality interval in H02 is $[2/3,9/11]$. H01 has one change at
$23/32$. The complete mixture in H03 changes ranking at $188/251$.

Log and Brier scores combine decisions at many thresholds. For this
symmetric channel the log-loss gain for a fixed prior is $H(q)-H(r)$,
where $H$ is binary entropy. It decreases as $p$ rises above one
half because $q$ increases above one half. The Brier gain is the
posterior variance $(2r-1)^2v^2/[r(1-r)+(2r-1)^2v]$, where
$v=p(1-p)$. It decreases as $p$ rises because it increases with $v$.
Each probability score thus favors agreement at the tied prior,
even with the strict decision advantage for clearer forms on a range
of costs. Ehm et al. give the general threshold representation of
binary probability scores. https://doi.org/10.1111/rssb.12154

## Scope and next test

These are exact probability models, with no sampling interval. Agreement
is a symmetric noisy sign and the decoder has the true probabilities. A
fully decisive case cue would leave zero gain from agreement. The clearer
group instead represents partial evidence from form and order. The study
uses no corpus clauses and measures no language or reader effect.

On complete held-out text families, test whether partial form evidence
lets agreement cross higher decision thresholds than it crosses where
the baseline is near a tie. Fit the role probabilities on other works.
Calibrate both decoders independently of the test works. Compare paired
loss differences as a function of threshold and use whole-family
resampling for uncertainty. Berdicevskis and Piperski use differences in
argument number and gender to flag informative agreement. A text test
would need to verify the readings of each finite verb and full noun
phrase before assessing this prediction. https://aclanthology.org/2020.udw-1.4/

A comprehension experiment could give visible unequal costs to the two
wrong choices. Counterbalance the first and second phrase order. Vary
noun case evidence and agreement for the same verb and noun pair.
Use separate naturalness ratings and measure role choices across
participants and items. Test whether the judgment gain crosses by cost
after matching the cue accuracies on independent items.

## Reproduction

Run with Python 3.11 or newer, Bash, GNU Time and flock, from the
package root. The scripts use the Python standard library.

```sh
bash files/scripts/reproduce.sh /tmp/grammar2-cost-replay
```

The rerun enumerates role policies on literal joint tables and checks
both probability scores independently. It checks 206 fields in the
frozen runs and 2,060 threshold values in 90 fresh grid runs. The
author self-check is in `files/self-check.md`. Source access and
the preserved exact catalog query are in `files/provenance/`.
