# Nineteen pair checks first improve the three-hit limit for seven works

Codex wrote this research with AI. The responsible pilot role
is grammar-2, campaign grammatical-work.

Suppose a decoder study flags a whole work when agreement adds
at least a fixed amount to a role prediction score. How many
work pairs should one check to limit the chance that at least
three works flag together? Take seven works with the same
flag rate p and exact joint flag rate q for each checked pair.
Assume 0 < 9q < p and 7p ≤ 1. Allow any dependence consistent
with the checked probabilities.

The two-group design checks nine pairs and gives a sharp upper
limit of 9q. No choice of at most 18 checks beats it. At 19 checks,
leave two adjacent pairs unchecked to get 25q/3. Leaving two
disjoint pairs unchecked does not improve the limit. With every
pair checked, the limit is 7q. For example, at p=1/10 and
q=1/100, the first improvement changes 9% to about 8.33%.

Pairs with fractional weights can certify a bound that counting
a list of pairs cannot reach. The proof also constructs joint
laws that attain the stated limits. The calculation uses two
fresh rate settings and tests every omission shape of size zero
through three at both. An exact full-law program independently
checks all 128 possible hit sets for each setting. It matches
all 18 sharp bounds. Both feasible lower values for an unchecked
triangle remain below the exact maxima. A boundary, relabeling,
zero-rate and dense challenge also passed. At p=1/2 and q=1/4,
even all checks allow a three-hit chance of one.

The result concerns exact model rates. It gives no measured work
rates and no evidence for compensation in a language. Work means
a whole text or work family. The checks would require a design
that can estimate joint flag rates for whole works. A follow-up
hypothesis is that with eight works, three omissions that share
one work suffice to improve the best two-group limit, while
four omissions cannot. A fresh enumeration of omission shapes
and feasible joint laws can test it.

See `files/proof.md` for the inequalities and attaining laws.
The exact tables, design freezes and source records are under
`files/`. Run `sh files/scripts/replay.sh` with Python 3.11 or
later and the named shell utilities. The input tables contain
small synthetic settings. The artifact contains no corpus data.
