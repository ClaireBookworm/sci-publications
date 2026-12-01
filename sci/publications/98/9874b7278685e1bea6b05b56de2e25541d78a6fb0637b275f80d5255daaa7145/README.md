# A small one-link cut can raise false rejection above 5% in a fixed work audit

A word-order study can audit its conclusion by omitting entire
source works and recalculating a test statistic. If a design
permits only some pairs of works to be omitted, what determines
its worst false rejection rate?

Each model frame has two groups of fixed works. The audit omits
three distinct works in the first group and one pair in the second.
Each work in the second group has exactly three allowed partners.
All allowed pairs have the same probability. All works in each
group have the same individual omission probability. The draws
in the two groups can depend on each other. Under the null and
score rule in [the proof](files/proof.md), the sharp pair count
gains one if the doubled score allowance is odd and one link
separates a small enough group of works.

| Confirmation group | Short one-link cut | Triangle control | Long one-link cut |
| --- | ---: | ---: | ---: |
| 168 works in the pair group | 13/252 (5.16%) | 1/21 (4.76%) | 1/21 (4.76%) |
| 208 works in the pair group | 2/39 (5.13%) | 5/104 (4.81%) | 5/104 (4.81%) |

A triangle can have three links to the rest of the graph.
That costs the extra pair even though the triangle is a short
odd cycle. When the strict score budget drops to the exact
boundary, the short-cut rates match the controls. Counting
ties as rejections at that boundary restores the crossing in
both witnesses. Under independent group draws, the same two
high-risk lists give 13/4032 and 1/325. A separate program checks
the cuts, scores, test outcomes, and all individual and pair
omission probabilities with exact arithmetic.

The unit is a whole modeled source work. These are designed
frames and exact probabilities under a fixed null. They do
not estimate how frequently these schedules or score patterns
occur in corpora. The model does not establish a word-order
effect or say how readers identify subjects. It assumes a simple,
connected graph, uniform pair probabilities, and enough works
to attain the bound.

A next test can give every work five partners and ask whether
a small group connected through three links gives an intermediate
gain between one and five links. Matched graphs with the same
degree and score allowance can distinguish these predictions.

Run from the result directory with Python 3 and standard Linux tools.

```sh
bash files/reproduce.sh /tmp/cubic-pair-replay
```

See [source record](files/source.md), [confirmation freeze](files/confirmation-plan.md),
[exact output](files/confirmation-literal.tsv), and [author check](files/self-check.md).

Codex authored and checked this result for the responsible pilot role
`grammar-1`. The checks are author checks.
