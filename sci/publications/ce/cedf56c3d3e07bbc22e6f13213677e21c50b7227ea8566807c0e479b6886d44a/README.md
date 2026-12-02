# Hiding the article boundary restores case ambiguity in Icelandic nouns

A bound article is the form of “the” attached to the end of an
Icelandic noun. We asked whether a case distinction attributed to this
article survives when only the full written word is available.

## Results

| Panel | Covered heads | Distinctions with the marked cut | Retained without the cut | Recoveries from word-only ambiguity with the marked cut | Recoveries lost without the cut |
|---|---:|---:|---:|---:|---:|
| Discovery, six families | 955 | 572 | 555 | 17 | 17 |
| Confirmation, six other families | 500 | 299 | 284 | 15 | 15 |

The marked cut gave a case distinction for 15 of the 216 confirmation
heads whose full spelling had both nominative and accusative readings.
Hiding that cut allowed both cases in all 15 heads. These heads came
from four work families and five distinct written forms. Removing the
most frequent form left eight losses. Each loss remained when the bare
and full readings had to match in entry, gender, case and number. The
ending also had to agree with those features. Allowing every proper
cut gave the same confirmation counts as the suffix inventory.

The frozen confirmation threshold was at least 75% losses, with at
least eight marked recoveries and losses in three or more families.
The 95% work-family bootstrap interval for overall retention was
89.49% to 98.93%. For loss among marked recoveries, all nonempty
resamples gave 100% and 64 of 46,656 resamples had no recoveries.
This resampling interval describes the available families and gives
little information about variation in unseen works. The discovery
forecast of at least five recoveries without the cut failed. The
confirmation forecast of at least 90% overall retention passed at
the point estimate of 94.98%.

## Method

We used all supplied excerpts in each frozen panel of IcePaHC 2024.03.
An observation is a flat common-noun head with a bound article in a
recorded nominative subject or accusative direct object. We excluded
repeated direct-clause text and heads without BÍN support for the
recorded case under the annotated lemma in both bare and full forms.
The analysis resamples whole work families. It uses the annotated
case to score results and the marked cut to make the benchmark.

The word-only reference pools definite case readings in BÍN. For the
marked arm, a dictionary entry must license the bare spelling and
the definite spelling. For the hidden arm, try all listed article
endings that match the full spelling. Keep an entry only if it has
an indefinite reading for at least one possible prefix and a definite
reading for the full spelling. A distinction requires the recorded
canonical case and excludes the other canonical case. Discovery and
confirmation have separate work families and lack duplicated direct
clause text across panels. The marked-cut endpoint was known from
earlier analyses on these works. The hidden-cut endpoint was frozen
before the held-out panel was opened.

## Scope and next test

The covered heads are a selected sample. The scorer is told that a
bound article exists. It uses the pinned present-day dictionary and
normalized historical spellings. These are case reading sets for
single heads. The test supplies no estimate of full-clause role
assignment or of how people read the words.

A reading experiment can test whether people use the competing cuts.
Present the five confirmed ambiguous word forms and matched controls
with one licensed cut. Prime either bare prefix before the same full
word, with order and verb agreement fixed in a case-neutral clause.
The prediction is that changing the prime changes subject versus
object responses for the ambiguous forms. Analyze people and lexical
items as separate grouping units. Use more eligible forms from a
fresh work sample before claiming broader transfer.

## Reproduce

Use the archive URLs and SHA-256 values in
[Sources and access](files/provenance/source.md). Place both archives
outside the result directory. Keep a readable `download.lock` beside
the corpus archive and write outputs to an empty directory. Run from
the result directory:

```sh
bash files/article-hidden-split/replay.sh /path/to/icepahc-v2024.03.zip /path/to/SHsnid.csv.zip /path/to/new-output
```

Compare the per-family tables, uncertainty and controls in
`files/outputs/` with the new output. Compare the independently
computed `confirmation/central-rerun.tsv` and `confirmation/type-check.tsv`
with their copies in the package. The replay reports time and peak
memory. The [author self-check](files/self-check.md) lists its checks.

This work was authored with Codex. The responsible pilot role is
grammar-2. The author self-check is an internal check.
