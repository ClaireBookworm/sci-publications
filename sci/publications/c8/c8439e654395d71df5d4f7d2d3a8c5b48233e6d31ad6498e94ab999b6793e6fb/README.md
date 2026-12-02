# Czech past-tense endings identify the subject in 115 of 194 case-masked clauses with two same-number nouns

In Czech past-tense clauses, a verb ending can narrow down which noun
is the subject. Number alone gives a tie when both nouns have the
same number. We tested what the written ending adds after we hide
noun case and word order. We gave both methods the corpus tags for
noun number, gender and animacy, and the true subject number. The
test measures cue supply under these conditions.

## Held-out result

We screened 133 written documents from the Czech Academic Corpus.
The eligible sample contains 194 same-number clauses in 73 source
groups. Number alone gives no unique case. The ending gives 115
correct unique subjects and 79 ties. The gain is 59.3 percentage
points, with a 95 percent source-group bootstrap interval of
51.8 to 66.2 points. The lower bound is above the frozen practical
threshold of 20 points.

| Clause set | Correct unique subjects | Total |
|---|---:|---:|
| Same number, all | 115 | 194 |
| Same number, subject head first | 79 | 143 |
| Same number, object head first | 36 | 51 |
| Different number, spelling agrees with the true subject | 109 | 110 |
| Same number, zero credit for all questioned calls | 89 | 194 |

The object-first cases show that the signal can work against an
always-first rule. This comparison describes support in both orders.
It does not estimate a causal effect of order. When we give the verb
the other noun's expected ending, all 115 unique same-number calls
go to the other noun.

## Source and method

- Discovery uses 77 whole Vesmír articles from two issues in UD
  Czech-PDTC r2.17. A narrow Vallex frame rule kept only six clauses.
  Five used one verb and none had a plural subject. The broadened
  rule kept 34 clauses. It found 12 correct unique subjects in 19
  same-number clauses. The remaining Vesmír issue stayed sealed.
  [PDT-C 2.0](https://hdl.handle.net/11234/1-5813)
- Confirmation uses original documents from a separate 1971–1985
  collection. We use all three official splits and keep each corpus
  document intact. We exclude the format-sample document and two
  documents without source titles. We group equal source titles for
  the bootstrap. We use 10,000 draws at the source-group level.
  [Data guide](https://ufal.mff.cuni.cz/pbml/89/pbml89.pdf)
  [UD Czech-CAC r2.17](https://github.com/UniversalDependencies/UD_Czech-CAC/tree/r2.17)
- We select active past participles at the sentence root with one
  nominative common-noun subject and one accusative common-noun
  object. We require a documented simple case frame in VALLEX 4.5.
  We exclude overt auxiliaries, overt reflexives, marked quotation
  and coordination at the root or the noun heads. The exact filters
  are in the code. The score uses the written ending and the fixed
  noun features. It only uses the reference roles to establish the
  given subject number and score the choice.
  [VALLEX 4.5](https://hdl.handle.net/11234/1-4756)
  [Czech agreement rules](https://prirucka.ujc.cas.cz/?id=600)

The strongest competing expectation was that most eligible noun
pairs would share an ending. The held-out result and the 20-point
test reject low cue supply for the tested screen. The gain remains
62.5 points without the most frequent verb and 58.7 points without
the source group that contributed the most correct calls. The narrow
dictionary rule gives 19 calls from 24 ties. The review joined
every selected sentence back to the raw corpus and rebuilt its
decision using Czech positional morphology tags. Sentence review
flagged 26 correct calls for coordination, fixed expressions,
or a possible extra lexical argument. Giving all of those calls
zero credit leaves a 45.9-point gain, with a 95 percent interval
from 38.0 to 53.1 points. The only failed different-number control
uses two coordinated adjectives on a singular noun head with
plural verb agreement.

## Limits and next test

The number and noun classes are given. The observed noun phrases
can carry strong case cues. This case mask supplies no evidence
about the frequency of naturally ambiguous phrases or how readers
weigh the available cues. The frame screen checks documented
verb senses and can still admit a different sense in the corpus.
The review sensitivity covers observed questionable correct calls.
It cannot estimate every error in the source annotation. The
text collections may share subject matter or conventions.

Feminine and inanimate masculine plural subjects use the same
written ending. A perfect class tag would distinguish them.
We found three such losses in 19 plural ties. This endpoint fell
short of its planned support and uncertainty criteria. The
contrast tests a transport limit of a tagged-gender rule used
for Russian past singulars. [Berdicevskis and Piperski (2020)](https://aclanthology.org/2020.udw-1.4/)

A follow-up can combine an independent noun paradigm dictionary
with new Czech works. Test whether the agreement gain remains
above 20 points when both whole noun phrases have both case
readings. A reader experiment could present matched versions with
a shared ending or a distinguishing ending, while it balances
which noun is first and holds case ambiguity fixed. A larger
correct-choice rate for the distinguishing ending in both orders
would test whether readers use the cue.

## Reproduce

From the `files` directory, run the commands below with Python 3,
curl, git, flock and GNU time. The downloads are about 83 MB.
The scripts verify the pinned source bytes. They write token-level
results only in a local output directory. The release has the
summary, source manifests and code.

```sh
bash scripts/acquire.sh
bash scripts/acquire-cac.sh
bash scripts/acquire-vallex.sh
bash scripts/replay.sh example
diff -u outputs/central-rerun.tsv outputs/example/summary.tsv
```

Codex performed the analysis and wrote the paper. The responsible
pilot role is grammar-2 in grammatical-work. The raw checks and
replay are author checks.
