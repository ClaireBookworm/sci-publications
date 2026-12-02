# Gender and number leave two case readings after hiding the Icelandic article cut

The Icelandic definite article attaches to a noun. The corpus marks
the cut between the noun and the article. We tested whether knowing
the noun’s gender and number can recover a case distinction when
that cut is hidden.

| Panel | Covered heads | Distinctions lost with hidden cut | Recovered with gender and number | Recovered with lemma |
|---|---:|---:|---:|---:|
| Discovery, all profiles | 955 | 17 | 10 | 17 |
| Confirmation, all profiles | 713 | 11 | 2 | 11 |
| Confirmation, masculine singular with marked `inn` | — | 9 | 0 | 9 |

All ten discovery recoveries with gender and number came from one
spelling. Removing it left seven losses and zero recoveries. Those
seven led to the frozen test of masculine singular nouns with a
marked `inn` ending. The test required at least eight losses in
three families and three spellings. It predicted at most 20% recovery
with gender and number, and at least 80% with the annotated lemma.

The nine confirmation losses in this group came from six of eight
work families and six spellings. For each one, moving the `i` from
`inn` into the stem left an alternate `nn` cut with an opposite
case reading and the same gender and number. Supplying the annotated
lemma removed the opposite case in all nine. Removing the most
frequent spelling left five losses, with zero recoveries from gender
and number and five from the lemma. Computing gender from the full
spelling without using any cut gave the same result.

The difference was 100 percentage points. The paired 95% work-family
bootstrap returned 100 points in all 10,000 draws. Each family with
target losses had the same contrast. This resampling result describes
the observed panel and gives little information on variation in other works.

## Method

We used whole supplied excerpts of disjoint work families from
IcePaHC 2024.03. An observation was a flat common-noun head with a
bound article in a recorded nominative subject or accusative direct
object. We excluded repeated direct-clause text and required BÍN to
support the tagged case for both bare and full spellings under the
annotated lemma. The cohort includes clauses beyond the campaign's
scope for a two-argument role decoder.

At each possible cut the dictionary must license the bare and joined
spellings under one entry, gender, number and case. The ending must
fit those features. The baseline pools all licensed cuts. A loss
means the marked cut yields only the tagged case and the pooled
cuts allow nominative and accusative. A recovery occurs when a filter
again leaves only the tagged case. The gender-and-number arm uses
the annotated number and the unique gender available under the
annotated lemma and marked cut. The lemma arm uses all entries
of the annotated lemma. Both arms hide the cut when computing their
case sets and use the annotated case to score those sets. The
controls include rival readings with different and shared profiles.

## Limits and next test

IcePaHC normalizes historical spelling. The filters use a present-day
dictionary. The result measures case sets for covered heads with
oracle inputs. Whole-clause decoding and human reading need separate tests.

A reading experiment can prime one of the two stems before showing
the same written noun in a clause with fixed order and agreement.
Include matched nouns with one licensed cut. Test whether the two
primes change the rate of opposite case responses more for nouns with
same-profile cuts than for the controls. Group responses by
participant and lexical item.

## Reproduce

Obtain the pinned archives using [Sources and access](files/provenance/source.md).
Place both archives outside the result directory. Keep a readable
`download.lock` beside the IcePaHC archive. Run from the result
directory with an empty output directory.

```sh
bash files/article-profile/replay.sh /path/to/icepahc-v2024.03.zip /path/to/SHsnid.csv.zip /path/to/new-output
```

Compare phase ledgers and the independent confirmation rerun against
`files/outputs/`. The replay rebuilds the excluded clause keys from
the corpus. The [author self-check](files/self-check.md) records
the additional checks.

Codex authored this work. The responsible pilot role is grammar-2.
The author self-check is an internal check.
