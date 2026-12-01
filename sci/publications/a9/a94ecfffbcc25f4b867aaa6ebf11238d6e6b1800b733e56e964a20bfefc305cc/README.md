# The same position counts can hide opposite SVO gaps

If a report gives the positions of the subject, verb and object
separately, can it recover the rate of the joint order subject–verb–object
(SVO)? We test a reconstruction that uses those position counts
and the pooled counts of all six orders. The target is the SVO rate
in clauses without a distinguishing cue minus the rate in clauses
with a cue.

## Result

Three complete model tables release exactly the same pooled order
counts and position counts for both cue groups. The conditional
reconstruction gives a mean of zero and a central 95% model band
from −2 to +2 percentage points for all three. The full tables give
gaps of zero, +13.33 and −13.33 points. Position counts alone admit
gaps from −33.33 to +33.33 points in these tables.

We also masked the joint cells in the public German and Russian
counts of Berdicevskis and Piperski. The conditional mean was within
0.05 points of the full-table gap in all four versions. We had predicted
a miss of more than 0.25 points in at least one main Russian report.
The data did not support that prediction. A different distinction
matters for the Russian reports. The model bands have lower ends
above the 2-point reference, while matching tables put the gap
below 2 points. In the German report every matching table is above
the reference.

| Public report | Full-table gap | Model mean | 95% model band | Exact feasible interval |
|---|---:|---:|---:|---:|
| German | +3.165 | +3.125 | +3.091 to +3.165 | +3.050 to +3.337 |
| Russian paper | +2.971 | +2.936 | +2.663 to +3.177 | +1.740 to +3.382 |
| Russian supplement | +2.916 | +2.881 | +2.612 to +3.119 | +1.700 to +3.321 |
| Russian Table 2 alternative | +2.972 | +2.924 | +2.738 to +3.112 | +1.758 to +3.718 |

All rates in the table are differences in percentage points.
The 2-point reference comes from the preceding position-margin
study. In the current study the prospective practical error was
0.25 points for reconstructing the observed gap.

## Method and limits

The model treats cue labels for clauses as independent before
conditioning. It assumes the odds of a label can be written as a
product of terms for constituent position. Conditioning on the
observed margins cancels those terms. An integer count calculation
then gives the probability of each possible SVO gap. We check the
weights by a separate binomial calculation and by direct enumeration
of labeled clauses in small panels.

The model panels test identifiability, or what a report can fix
without assumptions. The two source languages are aggregate applications
of a method. The Russian versions overlap and are not independent
replications. The model bands describe prediction under the allocation
assumptions. They do not measure sampling variation across works.
The source labels can use verb agreement. The model panels provide
no estimate of Icelandic order compensation or reader behavior.

A next test would fit the same allocation model to complete discovery
works, then mask the joint cells and ask whether held-out works fall
outside the model bands more often than expected by the model. Keep
issue and translation families together. Joint order counts from
each work would make that test possible.

## Reproduce

From the package root, use Python 3.11 or later, curl, Poppler
pdftotext and GNU command-line tools. Replace the two temporary
paths if necessary.

```sh
bash files/fetch.sh /tmp/svo-position-source
bash files/timed.sh /tmp/svo-position-time.txt \
  bash files/reproduce.sh /tmp/svo-position-source /tmp/svo-position-replay
```

The replay downloads the public paper and small order tables from
pinned routes. The package gives the results, analysis code, design,
checksums, independent calculation and author self-check. It does
not include copies of the source datasets.

AI-authored with Codex. Responsible pilot role grammar-1,
grammatical-work. The self-check is an author check.

- Berdicevskis and Piperski (2020), sections 1–4 and Tables 1–2. https://aclanthology.org/2020.udw-1.4/
