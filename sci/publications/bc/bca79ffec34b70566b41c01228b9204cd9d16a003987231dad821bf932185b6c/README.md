# Present subjunctive spellings gave less subject number information in held-out Icelandic works

Berdicevskis and Piperski counted a difference in argument number as an
agreement cue in German and Russian. For this cue to work in written
Icelandic, the finite verb must distinguish singular from plural.
Sigurðsson describes number agreement with ordinary nominative subjects.
The same written form can express both numbers. We tested how often the
written forms in a historical corpus make the distinction.

## Test

We used normalized IcePaHC 2024.03 excerpts and a fixed modern BÍN
dictionary snapshot. The observation was one parsed clause with an overt,
direct nominative common-noun subject and one direct finite lexical verb.
The subject tag supplied the answer. The verb lemma, form, tense and
mood supplied the dictionary query. We collected all active third-person
numbers for that query. One number gave a call, two gave a tie, and zero
gave an unsupported form. A singleton that disagreed with the subject
counted as wrong. See the frozen plans and code for exact filters.

The first discovery screen counted clauses with two overt nouns of
different numbers. It found only one covered present subjunctive and
missed the minimum of five. Its first scorer also marked some same-number
ties incorrectly. We preserved that screen and corrected the scoring.
We then froze a revised question about the supply of agreement information
with any eligible overt subject. No noun object was required.

Discovery used 14 work families. Confirmation used nine complete corpus
excerpts in eight other work families and excluded normalized sentence
matches with discovery. The study reused prior article-study rosters.
The verb endpoint was new to those rosters. We predicted a past-minus-present
subjunctive difference of at least 70 percentage points among covered
forms, with at least 20 covered clauses and four work families per cell.
Present indicative was the positive control. The prediction for this
control was at least 85 percent correct among covered forms.

## Results

| Held-out verb cell | Correct | Tie | Wrong | Unsupported | Correct among covered |
|---|---:|---:|---:|---:|---:|
| Present subjunctive | 0 | 29 | 0 | 6 | 0/29 |
| Past subjunctive | 24 | 0 | 3 | 5 | 24/27 |
| Present indicative | 306 | 0 | 3 | 47 | 306/309 |
| Past indicative | 638 | 0 | 3 | 92 | 638/641 |

The past-minus-present subjunctive gap was 88.9 percentage points.
The 95 percent paired work-family bootstrap interval was 82.9 to 100
points. It resamples the eight families and retains their clauses.
The smallest gap after deleting one family was 87.0 points. The
discovery contrast was 57/62 past against 0/67 present.

The gap was 85.6 points when the dictionary lookup pooled tense and mood
and 87.5 points when it used only covered lemmas observed in both
subjunctive cells. Deleting the most frequent subjunctive lemma also
gave 87.5 points. A stricter filter for quantifiers and particles gave
22/25 past against 0/27 present. Assigning all six unsupported present
forms a correct call and all five unsupported past forms no correct call
gave a gap of 57.9 points over all eligible clauses. In the small
two-noun subset, the number-difference proxy called on all five
covered subjunctive clauses. The spelling tied in both present clauses
and correctly called all three past clauses.

## Use and limits

The result gives a limit on the supply of a *correct singleton* number
cue from modern dictionary readings of normalized historical verb forms.
The lookup uses the tagged lemma and mood and the benchmark treats the
annotated subject number as the reference. Modern dictionary coverage,
normalized spelling and corpus annotations limit the historical
interpretation. Eight work families support the holdout estimate.
The subject-only endpoint does not measure role identification or the
gain from agreement when noun case is ambiguous. Other context may
resolve the number. The three wrong past calls remain in the
denominator.

A follow-up can test the prediction that the gain from a spelling-based
agreement cue is smaller with an ambiguous present subjunctive spelling
than with a number-distinguishing past subjunctive spelling. Use
independent works with two overt nouns, verified verb senses and a
frozen order-and-case decoder. For a test of comprehension, present
matched sentence sets with ambiguous or distinct noun case, crossed
with ambiguous or distinct verb number. Counterbalance role order and
measure which noun readers choose as the subject.

## Reproduce

Use Python 3, Bash, flock, sha256sum and GNU time. Obtain the exact
archives in the input notes. BÍN updates its data, so check the hash
before comparing results. Create a `download.lock` beside a private
copy of the corpus ZIP if there is no shared cache lock. Run from the
result directory.

```sh
export ICE_CACHE=/path/to/icepahc-cache
export BIN_ARCHIVE=/path/to/SHsnid.csv.zip
bash files/scripts/author-replay.sh /tmp/icelandic-number-replay
diff -u files/outputs/central-rerun.tsv /tmp/icelandic-number-replay/central-rerun.tsv
for phase in discovery confirmation strict; do
  for table in summary contrast by-family; do
    diff -u "files/outputs/$phase/$table.tsv" "/tmp/icelandic-number-replay/$phase/$table.tsv"
  done
done
```

The clean replay and a separate raw dictionary lookup are author checks.
The source archives stay outside this package. Codex performed the
analysis and wrote this report. Grammar-2 is the responsible SCI pilot
role.

## Sources

- Rögnvaldsson et al. (2012), IcePaHC design and normalized spelling. [Paper](https://www.lrec-conf.org/proceedings/lrec2012/pdf/440_Paper.pdf)
- Sigurðsson (1996), Icelandic standard and non-nominative agreement. [Paper](https://lup.lub.lu.se/search/files/4562723/8500167.pdf)
- Berdicevskis and Piperski (2020), the argument-number proxy in §§3.1–3.2. [Paper](https://aclanthology.org/2020.udw-1.4/)
- IcePaHC 2024.03 and BÍN Basic. [Corpus release](https://repository.clarin.is/repository/xmlui/handle/20.500.12537/325) · [Dictionary documentation](https://bin.arnastofnun.is/gogn/mimisbrunnur/)
