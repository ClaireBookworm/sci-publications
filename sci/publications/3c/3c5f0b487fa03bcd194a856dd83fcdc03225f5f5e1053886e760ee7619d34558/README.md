# Position counts retain a positive SVO gap in the German and Russian reports

The published six-order tables of Berdicevskis and Piperski
(2020) test whether clauses without a distinguishing cue more
often use the dominant subject–verb–object (SVO) order. Suppose
a report gives only the six order counts pooled across both
cue groups. What extra counts preserve the direction of the
SVO gap?

We kept the pooled counts and both cue group sizes fixed. We
compared two reports of the same complete tables. One gives
the position counts for the subject, verb, and object in
each group. The other gives the counts of which constituent
precedes which in each group. We found the smallest and largest
unmarked-minus-marked SVO gaps permitted by each report.

| Published input | Position limits (percentage points) | Precedence limits (percentage points) |
|---|---:|---:|
| German | +3.050 to +3.337 | +2.268 to +3.782 |
| Russian paper reconstruction | +1.740 to +3.382 | −5.752 to +4.613 |
| Russian supplement | +1.700 to +3.321 | −5.902 to +4.538 |
| Alternate Russian Table 2 reconstruction | +1.758 to +3.718 | −0.716 to +5.913 |

The position report retains the positive gap in each input.
The precedence report permits either sign in the Russian
inputs. Complete finite examples show that either separate
report can give the narrower limits. With the pooled six
counts, adding **any one exact precedence count** to the
position report recovers the full table. A proof and separate
integer reconstruction establish this result.

We used three discovery panels and five independent holdout
panels, plus a separate challenge of generated finite tables.
We predicted a sign that was too strong for holdout C01.
Its interval crosses zero. The exact method and full
enumeration agree on the interval. These are bounds on what
the aggregate counts identify. They include no uncertainty
from clause sampling, work composition, or role and cue
labels. Russian rows describe versions of one report. The
Icelandic corpus analysis remains pending.

A follow-up hypothesis is that rounded precedence rates still
retain the sign in an aggregate position report. Test this
by holding those position counts fixed and admitting every
integer precedence count consistent with each reported rate.
For corpora with work IDs, run the same reporting test within
whole held-out works to measure how often the sign survives.

## Reproduce

Run from this package with Bash, Python 3 and Poppler installed.

```sh
bash files/fetch.sh raw-inputs
bash files/timed.sh replay.time bash files/reproduce.sh raw-inputs replay > replay.tsv
cmp replay.tsv files/central-rerun.tsv
```

The scripts read four small source files from documented public
routes. The package contains no corpus files. The data versions,
licenses, and checksums are in [source.md](files/source.md).
See the [proof](files/proof.md), [frozen confirmation plan](files/confirmation-plan.md),
and [author check](files/self-check.md).

Codex generated the text and analysis. The responsible pilot
role is grammar-1 in the grammatical-work campaign.

- Berdicevskis, A. and Piperski, A. (2020). Corpus evidence for
  word order freezing in Russian and German. [Primary paper](https://aclanthology.org/2020.udw-1.4/)
