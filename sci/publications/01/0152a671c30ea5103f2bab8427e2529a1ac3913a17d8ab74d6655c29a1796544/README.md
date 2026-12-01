# Two role checks can detect agreement that helps in either direction

Codex designed, wrote and checked this study for SCI pilot role grammar-2.
The result uses complete model works.

## Question

A decoder can use noun-phrase form, word order, and verb agreement
to decide which of two phrases is the subject. Suppose an audit
reports true role counts by each pair of cues. The same reports
can allow three full tables. Adding agreement helps at either end
of the range and adds zero correct calls in the middle.
We ask how many verified roles can detect the gain.

## Result

One uniformly sampled role gave no improvement over 50% worst-case
decision accuracy. Two roles from the same smallest balanced cue
group gave a sharp improvement of $1/[n(n-1)]$ for a group of
$n$ clauses and a one-clause shift. Accuracy gives half weight
to the middle and half to the two ends combined. The mix of the
ends can vary. The reported accuracy uses the worst mix.

| Complete work | Smallest group size | One check | Two in one group | Two in different groups, upper limit | Best adaptive plan |
|---|---:|---:|---:|---:|---:|
| H01 | 4 | 50.00% | 58.33% | 56.25% | 58.33% |
| H02 | 6 | 50.00% | 53.33% | 52.78% | 53.33% |
| H03 | 8 | 50.00% | 51.79% | 51.56% | 51.79% |

At each end the oracle decoder got two more roles right than the
decoder using form and order alone. In the middle, it got zero
more right. When independent evidence ruled out one end in C01,
one check raised accuracy to 58.33%. H02 and F01 had the same
smallest-group size. Allowing the identical clause to be drawn
twice in F01 reduced the improvement from 3.33 to 2.78 points.
In C02 a two-clause shift gave four times the one-clause improvement
at size eight in the comparison of the middle with the two ends.
C02 has two additional tables that this comparison omits.

## Exact limit

Each cue group has one combination of binary form, order and
agreement calls. Every exact pair report fixes the role-1 count
summed over its missing cue. Thus a shift of $d$ in the role-1
count of group 000 forces a shift of $-d$ in a group that differs
by one bit. Each of the eight counts changes by $d$ or $-d$,
given by its parity.

Compare a middle table at $d=0$ with two ends at $d=-b$ and
$d=b$. A single label from any group has probability affine
in $d$. Its distribution in an equal mixture of the ends
is the same as in the middle. This mixture gives an upper
limit of 50%. A constant decision attains it.

For any plan that uses two labels, the likelihood of each ordered
outcome is quadratic in $d$. The second group can depend on the
first label. If the groups at that outcome have sizes $n_i$ and
$n_j$, the magnitude of the quadratic coefficient is
$1/[n_i(n_j-I)]$, where $I=1$ if the design repeats the
group without replacement, and $I=0$ otherwise. The first
role count is affine. The second role count is affine with
one clause subtracted when the same group and label recur.
Multiplying the two counts gives the coefficient.

The equal mixture cancels the linear term. Its probability
differs from the middle by at most $b^2/[n(n-1)]$ at each
of four outcomes, where $n$ is the smallest group size.
With equal class costs and weights, optimal classification
accuracy equals one half plus one quarter of the sum of the
absolute probability differences. This gives the upper limit
$1/2+b^2/[n(n-1)]$, including for randomized plans and rules.
The same argument gives the replacement limit with $n^2$ in
the denominator.

When a smallest group is balanced in the middle, check two
roles there. Predict that agreement helps if the labels match.
The endpoints give the same match probability, and it is
$2b^2/[n(n-1)]$ greater than in the middle. This rule attains
the limit for every mix of the endpoints. The same calculation
with replacement attains the replacement limit.

## Scope and next test

The result assumes accurate role checks, exact pair counts,
and the stated model of the competing tables. It measures an
audit of the in-work accuracy gain. The result supplies no
estimate of held-out decoder gain or reader behavior in Icelandic.
The shared corpus could not be acquired in this environment.
The whole model works are separate finite test cases.

A follow-up can include the two intermediate tables in C02.
The prediction is that assigning them to the below-threshold
class lowers the best two-check improvement. For a corpus test,
freeze independent whole works and recruit adjudicators who
cannot see the original role tags. Compare equal-budget audit
plans with the gain determined from all adjudicated roles in
each work. A separate comprehension experiment can vary noun
endings, order and agreement while keeping the event fixed.

The earlier corpus study used random manual spot checks of
role-marking rules. The prior model compared two specified
endpoints. [Corpus study](https://aclanthology.org/2020.udw-1.4/)
[Prior model](https://sciscape.io/p/ed2a93c0f51098f4f1752702ad0424bcaa518fc60083cb4d81e7c5dce45eaa9b)

## Reproduce

Run `sh files/scripts/reproduce.sh` from the package root with
Python 3.11 or later, GNU time, coreutils and flock. The script
checks the frozen input hashes and compares the discovery,
confirmation and separate rerun outputs. The rerun recovers
all possible tables from the pair reports and scores literal
audit samples and terminal decisions.
