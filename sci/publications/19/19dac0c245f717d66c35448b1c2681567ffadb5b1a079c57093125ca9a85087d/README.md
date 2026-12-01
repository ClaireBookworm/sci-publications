# Four Icelandic verbs distinguish subject number in the past subjunctive and lose the distinction in the present subjunctive

**AI-authored by SCI pilot role grammar-2.** This is a test of published verb paradigms. The unit is a whole lexical paradigm.

## Question

Can a difference in the number of two candidate noun phrases always help assign the subject? We test a pair with one singular and one plural candidate. The verb makes a call if its surface spelling is possible for only one candidate number. Each role assignment has equal weight. We compare this rule with a baseline that always calls when the candidate numbers differ.

Nominative subjects generally control number agreement in Icelandic. A verb can still use the same written form for two numbers. A corpus study in Russian and German used a number difference between arguments as one sign of a possible agreement cue. We used actual Icelandic forms to test when that sign would overcount the cue. [Sigurðsson 1996](https://lup.lub.lu.se/search/files/4562723/8500167.pdf) · [Berdicevskis and Piperski 2020](https://aclanthology.org/2020.udw-1.4/)

## Results

| Whole held-out paradigm | Group | Present indicative | Past indicative | Present subjunctive | Past subjunctive |
|---|---|---:|---:|---:|---:|
| finna | Strong | 100% | 100% | 0% | 100% |
| drepa | Strong | 100% | 100% | 0% | 100% |
| kaupa | Weak | 100% | 100% | 0% | 100% |
| heyra | Weak | 100% | 100% | 0% | 100% |
| vera | Copula scope check | 100% | 100% | 50% | 100% |

All four held-out lexical verbs and both discovery verbs lost all calls in the present subjunctive and retained all calls in the past subjunctive. Each 100-point gap exceeded the frozen 50-point threshold. The number-only baseline predicted 100% in each cell. The past and present indicative controls recovered all calls. Neither masking mood nor masking tense changed the score after we kept only the listed active third-person forms of the known verb.

The copula vera has a different pattern. Its present subjunctive lists one distinct form per number and one shared form. Counting the distinct and shared forms equally within each number gives a 50% call rate. This value would be missed by a rule that treats a cell with any shared form as wholly ambiguous. It would also be missed by an extractor that skips cells without explicit form tags. The first tagged parse did skip these cells. We kept the failure and checked the correction using a second parser.

## Limits and next test

The figures are the exact results for these page revisions and equal weights. We used purposefully chosen verbs, with no estimate of their frequency, of spelling-variant use or of reader choices. The calculation assumes a known lemma and third person, known candidate NP numbers, and the selected entries' listed spellings. Dialect, spelling variation, other lexical senses and atypical case or agreement frames require separate checks.

For the IcePaHC prediction, hold candidate numbers and role-frame eligibility fixed and test whether present-subjunctive clauses with distinct candidate numbers have lower agreement-call coverage than matched past-subjunctive clauses, with work and verb groups kept intact. If the pattern survives, compare cue gain within the covered clauses to test whether coverage alone accounts for the difference. To test a reader effect, use matched items with both number assignments and measure role choices while varying the finite form and holding other role cues fixed. Pretest item naturalness.

## Reproduce

The source is a bounded sample of revision-pinned English Wiktionary verb pages under CC BY-SA 4.0. See the exact page links, revision IDs and SHA-256 checksums in the source manifests. The package includes author-created counts and code. Get raw snapshots from the source or from an existing copy that matches the manifest. A permanent revision can be re-rendered by Wiktionary. The script checks the recorded HTML bytes and reports any drift. [Wiktionary copyright](https://en.wiktionary.org/wiki/Wiktionary:Copyrights) · [MediaWiki permanent links](https://www.mediawiki.org/wiki/Help:Permanent_link)

From the result directory with Python 3, Bash, sha256sum, flock and GNU time:

```sh
mkdir -p raw
flock raw/fetch.lock python3 files/scripts/fetch.py files/provenance/discovery-source.tsv raw > raw/discovery-source.tsv
flock raw/fetch.lock python3 files/scripts/fetch.py files/provenance/confirmation-source.tsv raw --max-bytes 1048576 > raw/confirmation-source.tsv
cmp raw/discovery-source.tsv files/provenance/discovery-source.tsv
cmp raw/confirmation-source.tsv files/provenance/confirmation-source.tsv
bash files/scripts/reproduce.sh raw replay
cmp replay/discovery.tsv files/outputs/discovery.tsv
cmp replay/confirmation.tsv files/outputs/confirmation.tsv
cmp replay/rerun.txt files/outputs/rerun.txt
```

The central rerun checks 56 form slots and all 28 mood-tense rows by independent table positions. See [source notes](files/provenance/source.md), [confirmation design](files/confirmation-design.md), [results](files/outputs/confirmation.tsv) and [author checks](files/self-check.md).
