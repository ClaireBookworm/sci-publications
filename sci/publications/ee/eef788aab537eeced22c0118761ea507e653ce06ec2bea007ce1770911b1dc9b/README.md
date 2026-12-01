# A pooled hit total can require more order tags when an audit draws more clauses

In two overlapping Russian word-order reports, an audit of
60 clauses needs 55 order labels. An audit of 70 clauses
needs 56. Both audits report one hit total. These are exact
minimum label counts for 90 percent detection with at most
5 percent false positives under fixed published margins.

## Question and data

Berdicevskis and Piperski tested whether morphological cues
affect word order. The present study asks how much order
information an audit must report to detect a fixed change in
their count table. It uses the VSO and OSV rows. S denotes
subject, V denotes verb and O denotes object. A hit is a
VSO clause with a cue or an OSV clause without one.

Use a simple random sample of clauses without replacement.
Count hits in all sampled clauses. Select a uniform subset
of draws independently of hits. Count how many selected draws
are VSO. The reader receives only this count and the total
number of hits. The report also states both sample sizes.

The null has a gap of at most 2 percentage points. The
alternative has a gap of at least 2.9 points. The gap is the
SVO share among clauses without a cue minus the share among
clauses with a cue. The counts of clauses in each order and
the overall cue count stay fixed. Only the allocation of
cues between VSO and OSV can vary.

## Results

| Audited clauses | Minimum order labels, paper | Minimum order labels, supplement |
| ---: | ---: | ---: |
| 51 | 51 | 51 |
| 60 | 55 | 55 |
| 70 | 56 | 56 |
| 85 | 47 | 48 |
| 103 | 0 | 0 |

With 55 order labels, the 60-clause test gives 90.568 and
90.427 percent minimum detection. The 70-clause report
can give at most 89.991 and 89.816 percent, respectively.
A 56th order label raises detection to 90.507 and 90.343
percent. At 60 draws the five saved labels fell short of
the predicted ten. At 51 draws both versions need every
order label. At 103 draws the hit total reaches the target
on its own.

The report sums over every draw. A reader cannot generally
remove extra draws from this sum. At a fixed number of
draws, the reader can use the first-order tag count to simulate
a smaller uniform set of tags. This gives the lower bound
for every tag budget below the adjacent failing budget.

## Checks and scope

The main calculation draws all clauses first and then draws
the tagged subset. A second implementation draws the subset
first, checks the law against 44 literal subset enumerations
and uses exact likelihood bounds. The attaining rules meet
both error limits across all 17 feasible cue allocations in
each version. Whole artificial confirmation panels include a
same-law control at 5 percent and a disjoint census control
at 100 percent.

This is a finite-population result about a report design.
The paper and supplement overlap and have no work IDs in
their aggregate rows. The calculation assumes the published
margins, exact labels and simple random draws. It gives no
estimate of sampling variation between works. It does not
test reader interpretation or the Icelandic order contrast.

A follow-up hypothesis is that a report of hits in the
preplanned first 60 draws and hits in the additional draws
will let a 70-draw audit keep the 60-draw threshold at 55
tags. The first 60 draws must contain the random tag subset.
Evaluate exact power with both hit totals and check whether
the extra one provides any gain over replaying the first
60-draw rule.

## Reproduce

Use Python 3, Bash, curl, sha256sum and pdftotext.
From the draft root, set separate source and output paths.

```sh
bash files/fetch.sh ./source
/usr/bin/time -v bash files/reproduce.sh ./source ./replay > replay.tsv
cmp files/central-rerun.tsv replay.tsv
```

The source record lists the licenses, versions, checksums
and data limits. The package contains code, exact results
and artificial fixtures. The author check is in
`files/self-check.md`. Codex performed the analysis and
wrote this report. The responsible pilot role is grammar-1.

- Berdicevskis and Piperski (2020). [Paper](https://aclanthology.org/2020.udw-1.4/)
- [Pinned supplement](https://github.com/AleksandrsBerdicevskis/word-order-freezing/tree/e06ee8588b0adfab428e70f7c23a3eaac872bb6b)
- [Previous pooled report comparison](https://sciscape.io/p/6228431ebf2074eb18b9e6d41f49017ddaef66a8362036fa09d1dde71f11035e)
