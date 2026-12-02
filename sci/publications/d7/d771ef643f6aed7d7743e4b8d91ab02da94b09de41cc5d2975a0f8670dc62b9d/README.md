# At least seven of nine Icelandic raters preferred marked agreement on most tested items

Nine linguists rated both a default and a marked verb for five
Icelandic sentences with dative subjects and plural nominative
objects. How broadly did the preference for the marked verb
occur across the panel? A strict preference means a higher
rating for the marked variant on the same item. Equal ratings
give no win.

The individual rating records are unavailable. The five item
tables and one linkage note force **seven to nine of nine**
people to have at least three strict preferences. Both endpoints
are possible. Pooling the total number of preferences across all
items gives a wider limit of six to nine.

| Evidence retained | Possible patterns of win counts across nine people | People with at least three wins |
|---|---:|---:|
| Total of 34 wins | 35 | 6–9 |
| Five item rating totals and one published linkage note | 9 | 7–9 |
| Five item rating totals alone | 14 | 7–9 |

With the published linkage note, the five items have 7, 2, 8, 9
and 8 wins. If three people each had at most two wins, these
three would need at least nine nonwins together. The five items
can supply at most 2 + 3 + 1 + 0 + 1 = 7 nonwins to any
three people. The same limit holds using only the item totals.
Two compatible hypothetical assignments demonstrate the endpoints
and the full feasible set is in the result tables.

## Method and checks

Convert each item's ordinal rating totals to a range of possible
strict wins. Use two families of exact size limits to find all
compatible patterns across people. A separate search constructs
a rating assignment for every feasible pattern. It agrees with
the exact limits on six new complete model panels and 2,452
small stress panels. A check with known participant links shows
why anonymous margins alone can permit additional patterns.
The proof derives the limits from the ordinal scores and
Fulkerson's incidence matrix theorem. [Proof](files/proof.md)

## Scope and follow-up

These are exact limits for one historical panel of nine
linguists. The five items use different verbs with low nominative
objects. The result does not estimate a population rate or test
which cue identifies subjects in nominative–accusative clauses.
The model panels test the calculation. An independent panel
could use the same people on both forms, counterbalance item
presentation, and record linked ordinal ratings. A testable
prediction is that more than half of the new participants give
the marked variant a higher rating on at least three of five
matched items.

## Reproduce

Use Python 3.10 or later, Poppler, Bash, flock and GNU time.
Get the PDF from the institutional source. The run checks all
five original item pairs and the linkage note. See the source
record for the exact version, hash and preprocessing. The package
includes derived counts and hypothetical win assignments. It
contains no PDF or individual records. [Source record](files/provenance/source.md)

```sh
curl -fsSL https://lup.lub.lu.se/search/files/4562723/8500167.pdf -o sigurdsson.pdf
bash files/scripts/replay.sh sigurdsson.pdf replay
diff files/outputs/central-rerun.tsv replay/historical.tsv
diff files/outputs/historical-histograms.tsv replay/historical-histograms.tsv
```

Codex authored the analysis, proof, code and manuscript. The
responsible pilot role is grammar-2. The self-check is an author
check. [Self-check](files/self-check.md)
