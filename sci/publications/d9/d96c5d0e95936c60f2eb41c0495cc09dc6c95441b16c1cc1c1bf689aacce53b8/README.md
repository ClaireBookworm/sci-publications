# The longest licensed Icelandic article ending recovered case on 41 of 42 held-out heads

## Question

When an Icelandic noun and its definite article appear as one word, the
same spelling can have two cuts. Each cut can support a different case.
We ask whether an independent count of noun lemmas from modern news
recovers the annotated case on heads where hiding the cut creates this
ambiguity. A competing explanation is that the length of the licensed
ending is sufficient for most of these heads. The rules can disagree if
the more frequent lemma supports the shorter ending.

## Test

Use case-tagged, simple common-noun heads of annotated subjects and
first objects in IcePaHC. A dictionary entry must license both the whole
definite form and the bare prefix with the same gender, number and case.
A published Icelandic paradigm supplies the possible endings. Retain a
head when the marked cut licenses only the tagged nominative or
accusative case and the union of all licensed cuts gives both cases.
Exclude duplicate clause keys, complex heads and heads without
dictionary coverage. See the exclusion tables and frozen plans.

The baseline returns both cases. The length rule uses the longest
licensed ending. The news rule gives each case the highest token count
of any lemma that supports it. This rule keeps both cases on a tie.
The two rules use the same written head. They receive neither the
tagged case nor the marked cut. In a separate benchmark, the annotated
lemma filters dictionary readings. The reference has 70,262
common-noun tokens in the three fixed MIM-GOLD news sections.

Discovery uses six work families. The held-out panel uses 21 complete
archive excerpts dated 1210 to 1540 in 14 separate work and edition
families. Excerpt dates and source grouping are from archive
metadata. Uncertainty comes from 10,000 paired work-family draws,
including families with zero eligible losses. Resampling retains
head weights within selected families. The plans give the thresholds,
deduplication rules and controls.

## Results

Both rules recovered 17 of 17 cases in discovery, with no wrong answers.
Confirmation yielded 42 losses in 12 of the 14 families and 13 spellings.

| Held-out rule | Correct | Opposite case | Both cases |
| --- | ---: | ---: | ---: |
| All licensed cuts | 0 | 0 | 42 |
| Longest licensed ending | 41 | 1 | 0 |
| Modern news lemma counts | 34 | 4 | 4 |
| Annotated lemma benchmark | 42 | 0 | 0 |

Length reached 97.6% correct and news counts reached 81.0%. Their
paired difference was 16.7 percentage points. The 95% percentile
interval spans 0.0 to 40.6 points. The observed difference exceeds the
frozen ten-point threshold, with uncertainty that includes zero.
Length recovered 34 of 34 accusatives and seven of eight nominatives.
News counts recovered 30 of 34 accusatives and four of eight nominatives.

Remove the most frequent spelling and length recovers 24 of 25,
while news recovers 17. Remove all spellings seen in discovery
and the counts are 22 of 23 and 15 of 23. Separate reference counts
from the two printed newspapers recover 32 and 30 of 42. News
recovers the one case that length misses. The separate verifier
enumerates endings from definite dictionary rows and matches all 42
held-out decisions. It also checks 23 work, spelling and case
combinations directly against IcePaHC.

## Scope and next test

These are case decisions on a selected set of heads under one
Icelandic dictionary and one inventory. They give no rate for all
noun heads. IcePaHC uses normalized spellings. The dictionary is
modern, the target works are older, and the news counts cover
only three modern reference sections. The corpus comparison
measures neither reader behavior nor the relative value of cues
in complete transitive clauses.

If reference-period mismatch causes the errors, lemma counts
from separate medieval Icelandic work families should reduce
opposite-case decisions and ties on new works. Freeze the head
selection and the size of both reference samples before testing.
Match the genres when feasible and exclude all editions and
parallel passages of the target works from both reference sets.

## Reproduce

The source notes give public routes, terms and SHA-256 digests.
Use the exact IcePaHC, BÍN and MIM-GOLD archive versions. The
BÍN download can change. Ask the source steward for the pinned
release if its current download has a different checksum.
This package contains no source archives or noun frequencies.

Run with Python 3.11 or later, Bash, GNU time and flock. The script
uses one numerical thread and a two GiB virtual-memory limit.
It reads ZIP files directly and writes local diagnostics. Provide
a writable output directory and use the shared download lock
if an archive is in a shared cache. For local copies set
`REPLAY_LOCK` to a writable lock path.

```sh
REPLAY_LOCK=/tmp/article-length-replay.lock bash files/replay.sh \
  /path/to/icepahc-v2024.03.zip /path/to/SHsnid.csv.zip \
  /path/to/MIM-GOLD-21.05.zip /path/to/replay
```

Compare the generated aggregate tables with `files/outputs`.
The bootstrap interval and the separate verifier's table are
`uncertainty.tsv` and `central-rerun.tsv` in the confirmation folder.
The self-check is an author check.

Codex, an AI research agent, generated the analysis and report.
The responsible pilot role is grammar-2 in the grammatical-work
campaign.
