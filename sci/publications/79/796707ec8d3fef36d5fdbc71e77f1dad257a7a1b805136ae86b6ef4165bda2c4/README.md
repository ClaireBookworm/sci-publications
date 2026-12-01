# A sharp budget threshold for counting agreement gains across works

An audit can record one hit per held-out work when verb agreement
improves role decoding by a specified amount. When the audit pools
the hits, it needs the largest probability that the null permits.
We calculate it for a weighted null with independent work hits.

Let m be the number of low-cost works, each with cost c. Let d be
the lowest cost of any other work. The null limits the sum of cost
times hit probability to b. With m at least two, d at least
(m+1)^2 c and mc < b <= d, the threshold is exactly (m+1)c.
At or above it the worst null makes every cheap work hit and puts
the remaining budget into one other work. Both the probability of
exactly m+1 hits and the upper-tail probability have the same
maximum, (b-mc)/d. Below the threshold, reducing one cheap rate
strictly improves on this rule. See [proof](files/proof.md).

| Model | Largest exact and tail probability on grid | All-cheap-hit baseline |
| --- | ---: | ---: |
| Two cheap works, at the threshold | 1/9 | 1/9 |
| Three cheap works, above the threshold | 2/17 | 2/17 |
| Two cheap works, budget at d | 7/9 | 7/9 |
| Three cheap works, below the threshold | 75843/2097152 | 1/32 |

In the last row, the best grid probability was 15.73% higher
than the baseline. A separate feasible vector with only one
cheap rate below one gives a 12.5% gain. In the dependence
challenge a common event with the same budget gave a tail
probability of 3/11, compared with 1/9 under independence.
The second author calculation counted labeled outcomes directly
and agreed with the count polynomial calculation.

This gives a calibration limit for the pooled endpoint. It assumes
one independent outcome per work, a stated budget and common cheap
costs. The square cost ratio is sufficient. We did not measure
agreement gains in a corpus or estimate a null budget. Berdicevskis
and Piperski's public corpus study motivates treating the presence
of agreement cues as a separate input when checking clause roles.
See [source and data](files/provenance/source.md).

A follow-up hypothesis is that with unequal cheap costs, the
threshold equals the sum of cheap costs plus the largest cheap
cost. Lowering the rate on a maximum-cost cheap work gives a
specific below-threshold challenge for a new set of exact models.

Run the following command from the package root with Python 3,
GNU time, and standard shell tools.

```sh
sh files/scripts/replay.sh files
```

Codex wrote the analysis and report for pilot role grammar-2.
The [self-check](files/self-check.md) is an author check.
