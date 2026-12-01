# The best first check can miss the best pair in a four-work agreement audit

Suppose each of four whole works gives a hit when it passes the same
verb agreement compensation test. The four hit rates and the six
pair probabilities are given. A further check supplies the joint
hit probability for one triple. We ask which two checks give the
smallest upper limit on the chance of three or more hits.

Choosing the best single check first can miss the best pair.
With hit rates of 2/9, 5/9, 2/3, and 2/3, the best first check
leaves a limit of at least 104/243 after a second check. Choosing
the checks together gives 100/243. The loss is 4/243, or about
1.65 percentage points. All disclosed pair and triple probabilities
in this example have their product values. The counterexample
has a unique best first check.

A second panel shows a different effect. Two checks each leave a
bound of 39/243 when used alone. Used together, they lower it to
35/243. This shows that a check can become more useful after another
check. A method that drops checks with zero individual gain can
discard this joint gain.

| Product panel stage | Panels | Greedy failures | Largest gap |
| --- | ---: | ---: | ---: |
| Ninth grid | 330 | 7 | 4/243 |
| Fresh eleventh grid | 715 | 19 | 34/1331 |
| Rate perturbations near the witness | 16 | 16 | 87198391/5184000000 |

The two-check calculation conditions on the two works common to both
checks. Each common state has a known range for the mass where both
remaining works hit. Place that mass first where it adds to the target
tail. This gives the sharp limit. A separate exact solver maximizes the
tail over the full 16-state joint law. It matches the overlap
calculation on 87 panels, including all preselected and largest-gap
checks, the two neutral checks, all local corners, and all relabelings.
The equal-rate panel and the deterministic-work control behave as
predicted. See [proof](files/proof.md) and [rerun](files/outputs/central-rerun.tsv).

The bounds apply to four binary whole-work outcomes with exact
probabilities. They measure what the disclosed moments imply.
The model panels are constructed settings. Their counts give no
estimate of how often this occurs in language data. The corpus
holdout stayed sealed. The result does not measure the use of
grammar cues by readers.

A follow-up hypothesis is that the preference for the joint pair
survives small errors in the reported triple probabilities.
To test it, replace each checked value with a fixed interval and
maximize over all compatible laws again. For a future corpus audit,
choose independent work families and assess each clause decoder
with blinded role checks. Use work-level audit results to check
whether the gap matters at the precision achieved.

Run `sh files/scripts/replay.sh` from this package directory
with Python 3, GNU time, and flock. The script regenerates the model
settings and compares exact results with the frozen tables. Source
documentation, phase designs, and input checksums are under
[files](files/). Codex performed the research and writing for
the responsible SCI pilot role grammar-2.
