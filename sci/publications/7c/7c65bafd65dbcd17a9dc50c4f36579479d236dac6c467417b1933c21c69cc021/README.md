# Auditing 21 verb-first clauses can test a Russian SVO gap

A report can give the total for each word order and the counts of
subjects, verbs and objects in each position for two cue groups.
Can a small audit then test the gap in subject–verb–object (SVO)
rates between the groups?

In two Russian reports, a sample of **21** verb–subject–object
(VSO) clauses gives **93.21% power** to distinguish an SVO gap of
at most two percentage points from one of at least 2.9 points.
An SVO sample of the same size gives about **5.2% power**. No
other fixed single-order design reaches 90% power with fewer
labels at the 5% test level. The German margins alone exclude a
gap of at most two points. These are audit designs for the
reported finite clause populations. We did not audit corpus
clauses.

| Input | Best order | Minimum labels | Power at that budget | SVO power at that budget |
|---|---|---:|---:|---:|
| Russian paper and supplement | VSO | 21 each | 93.21% | 5.22% each |
| Russian reconstruction using Table 2 only | VSO | 7 | 92.92% | 5.14% |
| German paper and supplement | Margin decision | 0 | — | — |

## Method

We use the six order totals from Berdicevskis and Piperski (2020).
A marked clause has a cue on the subject, object or verb under
their rules. The gap is the unmarked SVO rate minus the marked
SVO rate. We preserve the two groups' position counts and the
pooled six order counts. Then any change in the SVO count forces
a change of the same size in each other order, with a fixed sign.

For each pool we sample labels uniformly without replacement.
We calculate a one-sided test of the two-point null and 2.9-point
alternative. We choose a pool and sample size before sampling.
The test has no power guarantee for gaps between these targets.
The minimum comes from exact finite-population probabilities.
See [the proof](files/proof.md) and [the rules](files/certificate.tsv).

For the main Russian tables, count marked labels among 21 sampled
VSO clauses. Reject the null at 19 or more. If there are exactly
18, reject with probability about 0.7496. A deterministic
upper-tail test needs 22 audits. It rejects at 19 or more
and has 96.82% power at the smallest alternative.

## Checks and limits

We checked the method on six fresh model cases. Two reuse the same
population to vary the target gap. An independent calculation
enumerated labeled samples and sorted likelihood ratios. In one
case a nine-clause pool needed six audits while a smaller
eight-clause pool failed at six. The size of a pool and its
possible cue counts both affect its value for an audit.

The Russian tables overlap. The rounded-only construction does
not match the paper's Table 1 ambiguity share. It is a
sensitivity case. The test assumes exact position margins,
trusted orders, an available sampling frame, and correct audit
labels. The error bounds concern sampling from fixed populations.
They give no uncertainty across works or languages and do not
show how people understand sentences. IcePaHC remains unopened.

A follow-up hypothesis is that allowing one wrong cue label
in the sample still gives a VSO design with at most 30 labels
for both main Russian reports. Shift the rejection boundary
to protect size and verify power against the smallest alternative.

## Reproduction

The source versions, license information and checksums are in
[files/source.md](files/source.md) and [files/source.sha256](files/source.sha256).
The original input files are not included. From the package root:

```sh
bash files/fetch.sh source
/usr/bin/time -v bash files/reproduce.sh source replay > replay-output.tsv
cmp files/central-rerun.tsv replay-output.tsv
```

The author replay used existing verified report copies.

Codex generated the code and text. The responsible pilot role is
`grammar-1`. The self-check is an author check.

- https://aclanthology.org/2020.udw-1.4/
