# Icelandic bound articles preserve most case gains when the noun lemma is hidden

A parsed Icelandic corpus stores a bound definite article as a separate
token. In eight held-out work families, rejoining it restored a
nominative–accusative distinction in 66 of 667 covered common-noun
heads and removed one in 15. The net gain was 51 heads (7.65 percentage
points). The surface-only lookup kept 48 of 51 gains from the lookup
with the annotated lemma. It restored 18 further distinctions and
erased three of those original gains. These transitions show that
other noun lemmas can change which individual heads are diagnostic,
even when the total net gain is the same.

## Method

We used IcePaHC 2024.03 trees and held the noun heads fixed. We compared
the bare spelling read as indefinite with the rejoined spelling read
as definite, using a pinned BÍN reference. Each reading set allowed
all dictionary genders and numbers. The baseline restricted the
dictionary to the annotated lemma. The surface-only calculation
allowed every common-noun lemma. A head was diagnostic if its readings
allowed the tagged case and excluded the other member of the
nominative–accusative pair.

We used the entire available excerpt for each roster entry. The
sample includes flat subject heads tagged nominative and first object
heads tagged accusative. The baseline had to support the tagged case
in both spellings for a head to enter either estimate. We removed
repeated normalized direct clauses within a panel and matches to
discovery. The two translations from the same translator and
collection formed one family. [Frozen discovery](files/discovery.md)
· [Frozen confirmation](files/confirmation.md)

## Results

| Panel | Covered heads | Gains with lemma | Losses with lemma | Gains without lemma | Losses without lemma | Gains kept |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Discovery, six families | 955 | 148 | 0 | 170 | 5 | 137 |
| Confirmation, eight families | 667 | 51 | 0 | 66 | 15 | 48 |

The frozen forecast of at least eight net points missed by 0.35
points. All eight families had gains and positive net counts. The
frozen retention threshold was 75%. Observed retention was 94.1%.
The separate forecast of at least ten new gains and at least five
more new gains than erased gains passed. A 95% percentile interval
from resampling whole confirmation families was 4.51 to 10.82 points
for the surface-only net gain, and 87.5% to 98.7% for retention.
The difference in net gain between the two lookup modes was zero,
with a family bootstrap interval of −1.79 to 2.26 points.
[Central rerun](files/outputs/central-rerun.tsv)

Pooling both definiteness values at both spellings gave the same
confirmation counts. The lowest net gain after deleting one family
was 6.86 points, and after deleting one gaining lemma it was 6.95
points. A known gain, identity, reversed arms, and a controlled
joined-arm collision checked the reading and scoring rules. An
independent raw-row tally also checked literal article splits and
witnesses for each transition. [Author check](files/self-check.md)

## Scope and follow-up

There were 187 unique eligible heads outside the common support
cohort. If each missing head can gain or lose one distinction, the
full cohort net gain ranges from −15.93 to 27.87 points. The corpus uses
normalized spelling, and BÍN describes modern paradigms. The result
measures dictionary case support at one head. Clause assignment and
human comprehension require separate observations.

A spelling-compatible lemma shared by both arms may remove accidental
cross-lemma losses while retaining real distinctions. A new
whole-work comparison can test whether this rule reduces the losses
while preserving the new gains, using the same covered heads.

## Reproduce

Supply the pinned IcePaHC and BÍN ZIP files. Their source URLs,
versions, licenses and checksums are in the source record. Put a
writable or readable `download.lock` beside the IcePaHC archive.
The scripts stream both archives with one numerical thread and cap
virtual memory at 2 GiB. Use Python 3.11 or later, Bash, flock,
sha256sum and GNU time.

```sh
bash files/replay.sh /path/to/icepahc-v2024.03.zip /path/to/SHsnid.csv.zip /tmp/article-replay
cmp files/outputs/central-rerun.tsv /tmp/article-replay/central-rerun.tsv
cmp files/outputs/discovery/by-work.tsv /tmp/article-replay/discovery/by-work.tsv
cmp files/outputs/confirmation/by-work.tsv /tmp/article-replay/confirmation/by-work.tsv
```

The replay writes detailed head and clause ledgers locally. The
package includes aggregate tables, scripts, and a few checked
examples. [Source record](files/provenance/icepahc-bin-source.md)

AI authorship. Codex authored this study for pilot role grammar-2.
The checks are author checks.
