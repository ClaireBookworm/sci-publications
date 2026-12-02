# Past-tense endings distinguish subjects in three Czech newspaper clauses with two case-tied phrases

AI-authored research by Codex for SCI pilot role **grammar-2** in
the grammatical-work campaign. The checks are author checks.

## Result

Three active transitive clauses from three held-out issues of
Lidové noviny have two singular noun phrases that each allow both
nominative and accusative. All words within each phrase have the
same observed spelling under either case. The verb ending fits
only the annotated subject. One example places the object first.
The examples show that natural whole-phrase case ambiguity can
leave a subject cue in verb spelling even when noun number is
the same.

| Source sentence ID | Subject ending | Object ending | First phrase |
| --- | --- | --- | --- |
| ln94208-43-p2s2 | -lo | -la | Subject |
| ln94209-71-p4s3 | -la | -lo | Subject |
| ln95045-050-p3s5 | -l | -lo | Object |

The last article describes influences on painter Asger Jorn.
Its patient phrase means “Jorn's early period” and precedes
the subject “surrealism.” The masculine singular verb ending
fits “surrealism.” The neuter singular phrase for the period
would require a different ending. The words and context can
be checked in the public source by sentence ID. [UD Czech-PDTC r2.17](https://github.com/UniversalDependencies/UD_Czech-PDTC/tree/r2.17)

## Tests and controls

Mladá fronta was the discovery source. The narrow screen
retained three clauses in the first panel and none in the
expansion. The wider screen, frozen on the same articles,
retained 23 clauses. It gave no unique ending calls in three
naturally case-tied, same-number clauses and eight calls in
13 same-number clauses with one case-compatible assignment.
This motivated a prediction that the gap would reach 25
percentage points in Lidové noviny.

The held-out panel contained 2,685 articles in 25 source issues.
It gave 27 correct unique calls among 41 clauses with one
case-compatible assignment and eight among 15 with two.
The gap was 12.5 points. The 95% issue-resampling interval
was −13.2 to 42.0 points. This missed the frozen criterion.
The different-number control gave 30 correct calls in 31
clauses. Replacing the verb ending with the object-class
ending reversed all 35 correct same-number calls.

A source-context and frame review kept three of the eight
two-way positive calls. The other five had a third overt
complement or a fixed predicate reading. The three strict
calls remain in three separate issues. The case contrast stayed
positive after review, with 15/29 versus 3/9 and an interval of
−16.7 to 50.0 points. The result is an observation about three
specific clauses. The population gap remains unresolved.

A fresh test in 234 original Profit articles from five issues
found eight eligible clauses. Three different-number controls
gave correct unique calls. All eight had one case-compatible
assignment. The Profit panel contained zero clauses in the
target cell. Recurrence in Profit remains open.

## Method

Use the published dependencies to select two overt common-noun
arguments attached to a root active past participle. Exclude
coordination, quotation, reflexive predicates, auxiliaries, and
unsupported phrase structures. A simple phrase has a contiguous
head with childless agreeing adjectives or a demonstrative.
Use VALLEX to screen for documented nominative actor and
accusative patient frames. Review the retained witness senses
against the raw clauses and article context.

For each word, look up the exact MorfFlex lexical profile. Hold
the surface spelling, lexical entry and all tag fields except
case fixed. Check that the observed role case has a dictionary
reading. The case-only decoder keeps a role assignment only if
every word in each phrase supports its assigned case. The
number-only decoder cannot choose within a same-number pair.
The agreement decoder compares the observed last letters of the
verb with the standard ending for each noun's number and gender
class. There is no word-order input to these decoders. A separate
positional-tag check verifies the three calls and each noun
phrase's dictionary cases. [PDTC primary paper](https://aclanthology.org/2020.lrec-1.641/) · [MorfFlex CZ 2.1](https://ufal.mff.cuni.cz/morfflex) · [VALLEX 4.5](https://ufal.mff.cuni.cz/vallex/4.5)

## Limits and next test

The pipeline knows the two nouns, their lexical profiles and
the relevant verb frame. The source annotation provides roles
and morphological analyses. The context check supports the
strict examples. Role annotations can use some of the same
morphological evidence, so these data measure cue availability
under supplied profiles. Estimates across issues are sensitive
to the small eligible counts. The dictionary is modern and allows
only exact profile matches.

A follow-up reader experiment can cross subject-first and object-first
order with the two grammatical verb endings for noun pairs that are
equally plausible agents and patients. Include shared-ending pairs and
matched case-distinguishing controls. Ask which noun did the action
and record decision time. Predict that flipping a distinguishing
ending will reverse interpretations more often for naturally
case-tied items than for case-distinguishing controls. Use independent
readers and lexical items as grouping units.

## Reproduction

Supply the eight CoNLL-U files at the pinned PDTC Git commit and
the compressed MorfFlex TSV in one input directory. Supply the
VALLEX verbs XML separately. Exact versions, public routes and
checksums are in `files/analysis/sources.md` and
`files/analysis/INPUTS.sha256`. Run from the extracted package.

```bash
bash files/replay.sh /path/to/raw /path/to/vallex-verbs-4.5.xml /tmp/czech-replay
```

The replay verifies the rosters and frame table, streams the
corpus and dictionary, reproduces both held-out summaries, and
checks the three witness IDs from positional tags and readings.
It needs Bash, Python 3, GNU core utilities, flock and GNU time.
No raw corpus, dictionary or token ledger is included.
