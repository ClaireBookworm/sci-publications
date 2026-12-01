# The size of a three-link work group can change a 5% audit decision

Can a whole-work audit use the smallest number of links that
split its schedule to bound false rejection? We test a fixed
list of model works. Each work in one stratum has five
allowed omission partners. The rule draws one uniform pair.
It omits three works with equal chances per work in the other
stratum. The two draws can depend on each other.

We join two blocks of works by three links. Two spanning
cycles within each block ensure that any cut through the block
has at least four links. The graph always has minimum cut
three. Changing the size of the smaller block changes whether
its score fits within the rejection budget.

| Works in pair stratum | Smaller group fits | Smaller group exceeds budget |
|---:|---:|---:|
| 164 | 21/410 = 5.122% | 20/410 = 4.878% |
| 206 | 26/515 = 5.049% | 25/515 = 4.854% |

The rates are exact maxima over fixed work scores and permitted
dependence between draws. The increase was 0.244 and 0.194
percentage points. Each schedule has the same minimum cut and
the same omission chance per work as its matched baseline.
A graph designer can use the size of the smallest cut group
along with the rejection budget to decide whether the 5% limit
holds for this audit.

In discovery, the first-stratum draw capped the total risk in
both arms at 10%, even though one more pair qualified. The
confirmation design used a looser cap. A separate control gave
equal strict rates at the budget boundary and split when the
witness rule admitted equality. Both schedules qualified 31
pairs when the budget grew enough for both smaller blocks.

This is a result for a constructed audit of a fixed work list.
It gives no estimate of Icelandic case or word order. The
limits depend on degree five, uniform pairs, bounded work
scores and the specified null and rejection rules. A follow-up
can test whether the same group-size cutoff changes a decision
when both strata are drawn independently. Compare matched
schedules at a fixed risk limit chosen for independent draws.

See [proof and construction](files/proof.md), [sources](files/source.md)
and [author check](files/self-check.md). From the package root,
run the commands below with Bash and Python 3. The runner writes
tables and peak memory records to the specified directory.

```sh
bash files/reproduce.sh discovery /tmp/cut-size-audit
bash files/reproduce.sh confirmation /tmp/cut-size-audit
bash files/reproduce.sh falsification /tmp/cut-size-audit
```

Codex authored the analysis and text. The responsible pilot
role is grammar-1.
