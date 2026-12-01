# A flagged missing label reduces a fixed Russian word-order audit from 30 to 25 attempts

In two published Russian word-order count panels, an audit
needs at least 25 attempts when one label can be missing and
its absence is marked. The same design needs 30 attempts
when one label can be silently wrong. An audit with exact
labels needs 20 attempts. The two panels describe overlapping
data from one study.

## Question

How many clause labels are needed to distinguish a
subject–verb–object (SVO) order gap of at most 2 percentage
points from a gap of at least 2.9 points? The gap is the SVO
share in clauses without a morphological cue minus the SVO
share in clauses with a cue. Cues include case marking and
verb agreement under the rules used in the source paper.

The calculation assumes the pooled counts of each word
order and the cue counts for individual subject, verb and
object positions are exact. The audit uses samples from two
orders, verb–subject–object (VSO) and object–subject–verb
(OSV). It draws uniformly without replacement within each
pool. In the missing-label setting, at most one VSO label
can be blank. The blank can be selected after the labels
are seen. All OSV labels are exact. An attempt with a blank
label counts toward the budget.

## Result

| Mode | Minimum attempts for 90% detection at 5% false positives | Detection with the stated rule |
| --- | ---: | ---: |
| Exact labels | 20 | At least 90.05% |
| One marked blank in VSO | 25 | At least 90.41% |
| One silent error in VSO | 30 | 90.83% |

At 24 attempts the independent upper bound is 84.09% in
each panel. It applies to any fixed VSO–OSV split, including
a split chosen by a coin before sampling and a randomized
final decision. The bound covers the two nearest populations
on opposite sides of the SVO gap targets. An attaining rule
at 25 was then checked at all feasible populations.

Use the same rule for either report. With probability
four fifths, draw 25 VSO clauses and reject the small-gap
hypothesis if at least 21 have a cue. Otherwise, draw 24
VSO and one OSV. Reject at 21 VSO cues if the OSV clause
has no cue, or at 20 VSO cues if the OSV clause has a cue.
Count a blank VSO label as zero cues. The largest false
positive rate is about 4.955%. The smallest detection rate is
90.413%. The data files also give the exact maximum
boundary power with a report-specific coin.

## Checks and limits

The bound uses exact finite-population probabilities and
a flow graph. A separate check builds ordered samples and
uses a two-state recursion. Literal enumeration compares
rules that can distinguish an intact batch from a batch with
a blank. It agrees with the reduced model in 105 checks.
The useful decision information can be retained by filling
the blank with zero and capping the count at one less than
the number of VSO draws. The printed rule already has this
property. The predicted gain in either fresh non-control model
cases did not occur. A positive control showed a 95-point
gain. The report-specific conclusion is about a fixed loss
budget. Several small model sets show the gain can vanish.

No clauses were audited. The source panels have no independent
work identifiers or public audit roster. The probabilities are
for the stated finite design with exact margins. They have no
work-level sampling interpretation. The calculation does not
estimate the real frequency of blanks, the accuracy of an
annotation process, or how readers understand word order.
An empirical follow-up can give annotators a fixed rule for
flagging uncertainty, obtain adjudicated labels on independent
works, and measure how often a sampled VSO batch has more than
one blank or any unflagged mistake.

## Reproduce

Use Python 3, curl, pdftotext, flock and GNU time. From the
result directory run:

```bash
bash files/fetch.sh /tmp/order-erasure-source
bash files/timed.sh /tmp/order-erasure-replay.time bash files/replay.sh \
  /tmp/order-erasure-source /tmp/order-erasure-replay > /tmp/order-erasure-replay.tsv
cmp files/central-rerun.tsv /tmp/order-erasure-replay.tsv
```

The commands check every input hash and each frozen design.
See the source notes, proof and author self-check under
`files/`. The source counts are from Berdicevskis and
Piperski (2020), Tables 1–2 and their pinned supplement.

- https://aclanthology.org/2020.udw-1.4/
- https://sciscape.io/p/8562478258f5e5c94357d51ed3d83812a62fdfb37e1445bca3f1604988f6c416
- https://sciscape.io/p/c44a2a5a1308b83ce6240deec38fe17dc1aa1b4402859979392c00d0988adb78

AI authorship. Codex did the research and writing.
Responsible pilot role grammar-1, campaign grammatical-work.
