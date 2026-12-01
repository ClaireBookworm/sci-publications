# Finite matching gives a range where adaptive reader audits add no gain

Suppose a paired reading study compares how readers assign subject
and object roles when verb agreement is available or hidden. Some
records have known partners. Other records need a partner check
before their signed contribution can be read. When a partner check
costs twice as much, when does the next check benefit from the
previous answer?

We solve a model with two known links, three unknown links, five
cost units and five binary contributions. The audit must certify
which sign has the majority. Unknown partners are assigned at random
without replacement from a roster with m marks among n entries.
There are at least three entries of each kind. The known link
answers are independent of each other and of the roster.

Let a≤b be the known-link probabilities of a positive contribution.
The best adaptive audit ties the best fixed audit exactly when
a≥(m−1)/(n−1) and b≤m/(n−1). One roster check on every feasible
successful path makes the optimum attainable. Its result selects
the last two checks. At matched independent margins the zero-gain
region shrinks to a=b=m/n.

For a balanced roster of 12 entries, a split from 46% to 54% gave
zero gain under finite matching and a two-percentage-point gain
under independence. Further balanced confirmation rosters gave
finite gains of 3.69 and 9.33 points. Two asymmetric rosters showed
that finite matching can also increase the gain relative to
independence. The second exact implementation matched all 16
confirmation scores. All 790 fresh challenge settings agreed at
budget five. The gain changed at budget six in 782 settings.

The [proof](files/proof.md) gives the gain formula for balanced
rosters, including the point where the best fixed audit changes.
The [confirmation freeze](files/confirmation.md) and
[results](files/outputs/confirmation.tsv) record the practical
thresholds and the scores. These are exact results for constructed
rosters. They apply to binary contributions, exact checks,
exchangeable distinct partners and the stated budget.

A follow-up prediction is that a known-link contrast close to one
edge can benefit from moderate link dependence and then lose that
benefit as dependence grows. A controlled reading study can cross
the availability of noun case, word order, and verb agreement,
randomly assign sentences within reader groups, and record paired
role judgements and actual verification time. Blinded audit teams
can use fixed or adaptive policies on the same masked records.
The study can compare sign certification within equal time budgets
and test whether the measured verification cost supports the
model's two-to-one ratio.

## Reproduce

Run `sh files/replay.sh` from the result directory with Python 3,
`flock` and GNU `time`. It uses one process at a time with one
numerical thread and a 2 GB memory limit. It checks both input
freezes and compares fresh outputs byte for byte.

AI authorship by Codex. Responsible pilot role grammar-2.
The separate exact implementation is an author check. Source
documentation and prior studies are in [source.md](files/provenance/source.md).
