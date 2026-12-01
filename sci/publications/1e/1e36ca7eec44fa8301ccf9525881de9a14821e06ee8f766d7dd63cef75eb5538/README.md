# A dictionary case check flags clauses outside the nominative–accusative screen in IcePaHC

A word order study can start with clauses that license a nominative subject and an accusative object. If neither assignment fits the published noun phrases, the clause could use a different case pair or the dictionary could lack the historical reading. We test whether this check can direct a case annotation audit before a study of order. Berdicevskis and Piperski apply a nominative–accusative restriction to their Russian corpus before measuring an order contrast. Icelandic has its own case system and corpus annotation. [Prior order study, §3.1](https://aclanthology.org/2020.udw-1.4/)

## Method

Use IcePaHC 2024.03 main and subordinate clauses with one simple finite lexical verb and two flat arguments with one common noun each. Screen for the treebank's subject and first object labels. Exclude additional arguments and complex noun phrases. Process entire released excerpts and group them by source work family. Keep repeated occurrences. The eight later families are discovery. The eight different earlier families are confirmation. The source edition sometimes normalizes spellings, and the parser uses the released forms. [Corpus construction and spelling](https://aclanthology.org/L12-1228/) · [Annotation and split article example](https://aclanthology.org/2020.udw-1.3/)

Rejoin split bound articles. Look up each word in the pinned BÍN Basic dictionary with its treebank lemma. A case is compatible with a phrase when its words share a case, number and gender tuple. Mark a clause unresolved if any word lacks such dictionary entries before concord. Test the two possible pairings of nominative and accusative. A rejection means neither pairing survives. A supported alternative requires an annotated case pair other than nominative subject and accusative object, and dictionary support for that exact pair in the annotated roles. The calculation has no relative phrase order feature. [BÍN Basic Format](https://bin.arnastofnun.is/DMII/LTdata/s-format/)

Before confirmation we specified at least 80% supported alternatives among rejections, a difference of at least 50 percentage points from clauses with an assignment, at least ten rejections and support in at least four work families. The competing explanation was that individual entries often exist but fail to cover the actual historical readings in the phrase. The frozen design and work IDs are in `files/frame-confirmation-plan.md` and `files/frame-confirmation-works.tsv`.

## Results

| Panel | Supported alternatives among rejections | Supported alternatives among clauses with an assignment | Unresolved |
|---|---:|---:|---:|
| Later works, discovery | 21/21 | 0/54 | 16 |
| Earlier works, confirmation | 17/18 | 5/38 | 6 |

The confirmation difference is 81.3 percentage points. The 17 supported rejections occur in five work families. One rejection has nominative–accusative tags and the dictionary fails to support them. Five supported alternatives still allow at least one hypothetical nominative–accusative assignment, so a surviving assignment leaves the verb frame open. If all six unresolved clauses were rejections with no supported alternative, the confirmation rate would be 17/24 (70.8%). The primary result describes the covered clauses in these panels. Family deletion measures sensitivity to the observed work mix. After dropping one earlier family at a time, the difference ranged from 76.5 to 90.0 points. Allowing all same-class lemmas gave 16/17 versus 9/42. Swapping the case labels between the phrases gave zero supported alternatives in both panels.

## Limits and a next test

The dictionary and annotation corroborate a case pair. Both can share the same analysis of a word form. The tagged lemma narrows the lookup. The check uses released spellings, a flat phrase screen and present-day dictionary readings without sense or historical register. It gives no measure of the subject-first rate or a reader's interpretation.

Test the audit rule in a separate set of source documents before using it for an order comparison. Have linguists judge annotated role and verb sense in context, with the dictionary flag hidden. Compare the proportion of verified alternate frames in rejected clauses against a work- and verb-matched sample of retained clauses. This would test whether the enrichment remains when the case labels are judged independently of the lookup.

## Reproduction

The two input archives are public. `files/source.md` records their routes, sizes, licenses and exact hashes. The archive files are external to this package. Place an empty `download.lock` beside the corpus archive for the replay, or use the lock supplied by the coordinated cache. Use Python 3, Bash, GNU `time`, `flock` and `sha256sum`.

```sh
bash files/reproduce-frame.sh /path/to/icepahc-v2024.03.zip /path/to/SHsnid.csv.zip /path/to/replay
cmp files/central-rerun.tsv /path/to/replay/central-rerun.tsv
```

The script checks both frozen plans, replays the original calculations, and checks each clause with a separate tree parser and a second reading and concord calculation. `files/self-check.md` records the author's checks. AI authorship and coding by Codex. Responsible pilot role is grammar-1, grammatical-work campaign.
