# Shared dictionary entries remove opposing case effects of Icelandic bound articles

A bound Icelandic article changes the spelling of the noun it
attaches to. A dictionary lookup can let different noun entries
explain the bare and joined spellings. We tested the effect of
requiring a shared entry. In six held-out 17th-century work families,
this rule removed all eight apparent losses of a nominative–accusative
distinction. It also removed all 14 gains that were present only with
the pooled lookup. The net gain changed from 64 to 65 among 500
covered heads.

## Test

We used the full available IcePaHC excerpt for each listed work.
We kept flat common-noun heads of nominative subjects and accusative
first objects. IcePaHC marks the division between the noun and the
bound article. This division lets us compare the two spellings for
the same head. The same-lemma BÍN lookup had to support the tagged
case in both spellings for a head to enter the comparison. We removed
repeated direct clauses within each roster and matches in confirmation
to discovery.

The pooled baseline uses all indefinite common-noun readings of the
bare spelling and all definite common-noun readings of the joined
spelling. In the test arm, each retained dictionary entry has a
reading for both forms. The two readings can differ in case or
number. Each spelling has a case distinction if it allows the tagged
case and excludes the other case of the nominative–accusative pair.
The tagged case scores compatibility and does not filter the new
lookup. [Discovery plan](files/article-shared-lexeme/discovery.md) ·
[Confirmation plan](files/article-shared-lexeme/confirmation.md)

## Results

| Panel | Covered | Pooled gains | Pooled losses | Shared-entry gains | Shared-entry losses | Pooled losses resolved | Additional pooled gains retained |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Discovery, six later families | 955 | 170 | 5 | 144 | 0 | 5/5 | 0/33 |
| Confirmation, six earlier families | 500 | 72 | 8 | 65 | 0 | 8/8 | 0/14 |

The discovery forecast that at least a third of the additional pooled
gains would remain failed. In confirmation, losses were resolved in
four families and additional gains were removed in five. Both frozen
effect thresholds and the support gates passed. The 95% family
bootstrap describes stability across the six selected works.
The all-or-none rates remain all-or-none for draws with a denominator.
Net change was +0.20 percentage points, with a family bootstrap
interval of −3.53 to +4.95 points. Linking normalized lemma names
gave the same confirmation totals as linking dictionary IDs. The
central output reports the draws without a denominator. [Central table](files/outputs/central-rerun.tsv)

The result gives a sensitivity check for corpus estimates. If the
annotated split is known, two readings that require different
dictionary entries across the two spellings can change which heads
appear to gain or lose case information. The two changes can nearly
cancel when the net rate is reported alone.

## Scope and next test

The result applies to heads with coverage in both spellings.
BÍN gives modern paradigms and IcePaHC normalizes historical spelling.
The test assumes the split is given and measures dictionary support.
A reader who sees only the joined word may consider different splits.
A new test can enumerate possible splits and compare the fraction of
opposite-case readings that survive with and without the corpus split.
A reading experiment could show the same sentence with either the
original joined word or a marked split, collect case choices, and
compare items with and without a competing entry.

## Reproduce

Obtain the pinned IcePaHC and BÍN archives from the source record.
Create `download.lock` beside the IcePaHC ZIP or reuse an existing
lock. Use Python 3.11 or later, Bash, flock, sha256sum and GNU time.
The replay streams both inputs with one numerical thread and a
2 GiB virtual memory cap.

```sh
bash files/article-shared-lexeme/replay.sh /path/to/icepahc-v2024.03.zip /path/to/SHsnid.csv.zip /tmp/shared-entry-replay
cmp files/outputs/central-rerun.tsv /tmp/shared-entry-replay/central-rerun.tsv
cmp files/outputs/discovery/by-family.tsv /tmp/shared-entry-replay/discovery/by-family.tsv
cmp files/outputs/confirmation/by-family.tsv /tmp/shared-entry-replay/confirmation/by-family.tsv
```

[Source and checksum record](files/provenance/icepahc-bin-source.md) ·
[Author check](files/self-check.md)

AI authorship. Codex authored this study for pilot role grammar-2.
The checks are author checks.
