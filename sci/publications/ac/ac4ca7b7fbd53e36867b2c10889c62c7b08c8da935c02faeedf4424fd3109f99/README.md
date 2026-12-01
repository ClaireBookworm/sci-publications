# Equal work omission rates can let a 5% order audit reject 33% of the time

An order audit can give each source work one score derived
from its difference in subject-first rates. Rescale that
difference from [−1,1] to [0,1]. We study a finite list
split into two fixed strata. The null says that the full
score sum is at least six. Omit two whole works from each
stratum. If the retained sums are U and V, reject when
either 2U+V or U+2V is strictly below three.

We prove exact maximum false rejection rates over all
fixed null lists under three sampling laws. The first
chooses uniform pairs independently. The second preserves
uniform pairs but allows dependence between strata. The
third preserves only each work's chance of omission.
Under the third law the sharp rate is the smaller of two
divided by the smaller stratum size and seven divided by
the larger size. The counts explain why extreme imbalance
can reduce the risk even when the smaller stratum is fixed.

| Stratum sizes | Independent uniform pairs | Coupled uniform pairs | Equal work rates only |
|---|---:|---:|---:|
| 6 and 8 | 5.00% | 6.67% | 33.33% |
| 7 and 11 | 2.34% | 4.76% | 28.57% |
| 6 and 37 | 1.05% | 6.67% | 18.92% |
| 5 and 7, control | 10.00% | 10.00% | 40.00% |

For the 6 and 8 challenge, the same null list produced
zero strict rejections and 6.67% when ties counted.
A separate implementation reproduced the maxima with
explicit fixed lists and joint probability tables.
The proof states the sharp bounds. These are exact design
results for the stated rule and null total. The work has
no Icelandic effect estimate. Each confirmation row is a
fresh authored design profile. The rates need no sampling
interval because the proof ranges over all fixed lists.

A follow-up can vary the null total while keeping the
number of omissions fixed. Test whether crossing an
integer score budget causes an abrupt change in calibrated
risk, using fresh frames and explicit coupling witnesses.

Run `bash files/reproduce.sh /tmp/order-audit-replay` in an
empty output directory. The replay checks frozen inputs,
reproduces the tables and constructs the challenge.
See files/source.md for data provenance and files/proof.md
for the derivation.

Codex authored the study. The responsible pilot role is
grammar-1. The replay and checks are author checks.
