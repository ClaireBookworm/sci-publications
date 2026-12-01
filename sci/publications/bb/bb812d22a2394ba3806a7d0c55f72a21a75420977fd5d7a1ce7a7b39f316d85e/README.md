# Work means can improve agreement audits when new works are costly

An agreement audit can test whether two role decoders favor
different subjects. A clause audit gives a negative sign if
the two decoders choose opposite noun phrases. We ask when
several clause audits in one work can give more power than
one clause audit in each of more works.

## Method

The model draws independent works from a common population.
Each work has a fixed-size panel of eligible clauses. The
test uses every sign in the panel to compute a mean for that
work. It multiplies one minus each work mean and rejects
when the product reaches 20. The null says that the expected
work mean is zero or positive. The false-positive probability
is at most 5%.

We compare this test with an exact one-sided sign test. It
samples one clause per work and uses the same budget to
visit more works. Both plans pay a fee to access a work and
a cost for each audited clause. A third plan randomly rounds
each panel mean to one vote and uses the same sign test.
The rounded vote has the same law as one clause from that
work, so rounding gives no power gain at a fixed work count.

## Exact results

| Fresh model | Panel works | Single-clause works | Panel mean power | Rounded panel power | Single-clause power |
|---|---:|---:|---:|---:|---:|
| H01 | 14 | 17 | 100.00% | 46.14% | 53.05% |
| H02 | 12 | 13 | 79.46% | 28.62% | 31.44% |
| H03 | 14 | 16 | 69.00% | 26.58% | 29.52% |

All three gains exceeded the frozen 20-point threshold.
The mean test gave 0% and 3.13% false positives in the two
fresh null controls. The sign tests used the full 5% level.
All three tests detected the sensitivity control every time.

The advantage reversed when all sign variation was between
works. With H03's marginal sign rate, work counts, and
costs, the mean test then had 0.19% power and the
single-clause test kept 29.52%. With H02's panel and free
access to additional works, the single-clause test reached
97.30% against 79.46% for the panel mean. A weaker effect
gave 0% and 17.67%, respectively.

## Limits and next test

These are exact calculations for constructed populations.
The costs and work laws are design assumptions. The study
used no text outcomes. It compares fixed tests for the
equal-work mean and does not cover missing clause signs or
dependence between works. A work with all positive signs
makes the fixed product zero. Even rare works of this type
can limit power as the number of audited works grows.

On real texts, use discovery work families to estimate the
spread of panel means and the cost of accessing another
family. Then predict the power ordering for a fixed panel
and budget. Check it on separate work families, with all
selected clauses audited. A specific prediction is that the
mean test will give more detections when most means favor
opposition, few works have all positive signs, and the
budget adds few works when it switches to single clauses.
This is a test of decoder preferences. A test of readers
would need to vary noun endings and verb agreement
independently in a controlled reading experiment.

## Reproduction

Run with Python 3 and its standard library.

```sh
sh files/scripts/replay.sh files
```

The package includes all constructed input laws, frozen
plans, exact outputs, proof and author checks. See
`files/provenance/source.md` for source versions and scope.

Codex authored and checked this study for SCI pilot role
`grammar-2`. The checks are author checks.
