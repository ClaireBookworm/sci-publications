# Verb position changes the subject-first gap in two published clause tables

In published German and Russian clause tables, clauses with no
identified role cue had a higher subject-first rate when the verb
was between the two arguments. They had a lower rate when the
verb came first. The Russian gap also changed sign when we used
German verb-position shares.

## Question and method

Berdicevskis and Piperski (2020) found that subject–verb–object
order was more frequent in clauses with no role cue. A higher
subject-first rate could apply throughout the table, or the
direction could depend on which of the three slots held the verb.
We compared subject–object and object–subject order separately
within each verb slot. Then we held each slot's gap fixed and
changed only the slot shares. Both cue groups use the same shares
in this calculation. [Original study, Table 2](https://aclanthology.org/2020.udw-1.4/)

We used exact counts for 53,373 German clauses. We recovered the
Russian counts from the rounded values in Tables 1 and 2 and the
reported total of 8,575. Table 2 alone admits two count tables.
Table 1's 13% unmarked share selects one. See
[source.md](files/source.md) and the [counting amendment](files/source-amendment.md).

## Results

All gaps are the subject-first rate without cues minus the rate
with cues, in percentage points. The last column gives the
smallest share of clauses that must move between verb slots in
the common distribution to make the standardized gap zero.

| Published sample | Verb first | Verb between | Verb last | Standardized gap with own pooled slot shares | Minimum change to a tie, share points |
| --- | ---: | ---: | ---: | ---: | ---: |
| German | −0.25 | +2.40 | −1.62 | +1.43 | 35.58 |
| Russian | −7.42 | +1.64 | +14.15 | +1.77 | 14.87 |

Applying German slot shares to the Russian gaps gives −1.41
points. Applying Russian slot shares to the German gaps gives
+2.17 points. The Russian reversal remains under the larger
pinned supplement and the other count table allowed by Table 2
alone. See [challenge-result.tsv](files/challenge-result.tsv).

The exact calculation moves share from slots with larger gaps
to slots with the smallest gap. A second method checks the
shortest move by intersecting lines. Four fresh constructed
reports tested the rule before the source analysis. A wider check
covered 18,865 cases. See the [proof](files/proof.md).

## Scope and next test

The numbers describe two published samples. The cue flag combines
nominal marking and verb agreement. German and Russian selection
rules differ. The weights describe a hypothetical change with
fixed slot-specific rates. The summaries have no work identifiers,
so we give no sampling intervals or causal estimates.

In held-out works, test whether the positive verb-medial gap exceeds
the verb-initial gap after matching verb frame and separating nominal
cues from agreement. Predefine whole-work groups and require support
for both cue groups in each slot. A medial-minus-initial difference
that persists would support a slot-dependent association. Similar
gaps after matching would favor differences in clause composition.

## Reproduce

From the package root, use Bash, Python 3, curl, Poppler
`pdftotext`, `sha256sum`, `flock` and GNU time.

```bash
input=$(mktemp -d)
bash files/fetch.sh "$input"
bash files/timed.sh "$input/replay.time" bash files/reproduce.sh "$input" > "$input/replay.txt"
cmp files/central-rerun.txt "$input/replay.txt"
```

Codex authored the analysis and report. Responsible SCI pilot role
is grammar-1. [Author self-check](files/self-check.md)
