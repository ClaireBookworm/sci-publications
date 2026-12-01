# Attached articles recover case distinctions in six Icelandic works

In six 17th-century Icelandic excerpts, rejoining an attached definite
article recovered a nominative–accusative distinction in 66 of 500 noun
heads covered by a modern dictionary in both spellings. There were zero
losses and at least one gain in every work. The comparison used the same
noun lemma and allowed both numbers in both arms. Thus the gain does not
require the annotated noun number.

## Question and test

IcePaHC writes an attached article as a separate tree terminal. A
procedure that takes only the noun terminal can therefore remove part of
the written word. Does that choice change which case readings a dictionary
permits? Earlier work scores noun case as a clue to grammatical roles.
Here the same head is measured with the article removed and with the
article rejoined. [IcePaHC construction](https://www.lrec-conf.org/proceedings/lrec2012/pdf/440_Paper.pdf) · [Role cue study](https://aclanthology.org/2020.udw-1.4/)

We used flat common-noun heads of directly annotated nominative subjects
and accusative first objects. Each head had an adjacent article marked as
bound to it. A head can qualify without a second eligible argument in the
clause. BÍN lookup used the normalized spelling and the corpus lemma.
It took the union of matching common-noun readings, using indefinite
entries for the bare form and definite entries for the joined form.
Lookup did not use the corpus case to select readings. Both spellings had
to include the corpus case before the head entered the primary comparison.
A gain means that only the joined form permits one of nominative and
accusative. A loss means that only the bare form does. Other case
readings may also be present.

Counts use the complete excerpts supplied for each family. We excluded
within-phase repeats of the normalized direct clause and excluded
confirmation matches to discovery. The narrow paired-clause pilot had
only six covered heads in its separate confirmation and missed its
support gate. Broader discovery found 148 gains and zero losses among
955 covered heads in seven scored excerpts from six families. The roster
also lists one format-only excerpt. The frozen confirmation called for a
net gain of at least 8 points, at least 500 covered heads, and gains in
four of six fresh families.

## Confirmation

| Source family | Gains | Losses | Covered |
| --- | ---: | ---: | ---: |
| okur | 17 | 0 | 87 |
| olafuregils | 5 | 0 | 92 |
| gerhard | 19 | 0 | 81 |
| pislarsaga | 5 | 0 | 44 |
| indiafari | 10 | 0 | 121 |
| armann | 10 | 0 | 75 |
| All | 66 | 0 | 500 |

The net gain was 13.2 percentage points. The 95% percentile interval
from all 46,656 six-family bootstrap draws was 8.29 to 18.93 points.
It describes stability among the selected families. The gain was at
least 11.22 points after dropping any one family and at least 11.78
points after dropping any one gaining lemma. A lookup that fixed
annotated number gave 71 gains in 500 covered heads. The controls
detected a known gain, no change with identical input, and a loss
when the known gain was reversed. A second implementation read the
raw dictionary rows, checked every confirmation reading, and verified
a literal split token in each family.

## Limits and a next test

There were 614 unique attached heads. Of these, 111 lacked a dictionary
reading in one or both forms and three had readings that disagreed with
the annotated case. Allowing each of those 114 heads to gain or lose one
distinction gives a range from −7.82 to +29.32 points across all 614.
The covered-head result concerns the corpus spellings and the pinned
modern dictionary. The corpus uses normalized spelling. These measurements
provide no estimate of historical paradigm accuracy, reading behavior,
or the contribution of agreement in transitive clauses.

A next corpus test would hold all free modifiers fixed and remove only
the bound article. We predict that some full phrases with two possible
case assignments after removal have only one assignment with the article
included. A reader experiment could then cross presence of that article
with word order and verb agreement on independently normed sentences.
Measure which noun participants choose as subject and how long the
choice takes. Use item and participant as sampling units.

## Reproduce

See [source versions and checksums](files/provenance/source.md) and the
[frozen confirmation plan](files/confirmation.md). Obtain the two
pinned ZIP files through the documented public routes. Keep them outside
this package. Run with Python 3.11 or later on Linux with GNU time,
sha256sum, and flock. The scripts stream archive members and use one
numerical thread. Put a writable or readable `download.lock` beside the
corpus ZIP. Use the existing lock for a shared cache.

```sh
bash files/replay.sh /path/icepahc-v2024.03.zip /path/SHsnid.csv.zip /path/new-output
diff -u files/outputs/discovery/by-work.tsv /path/new-output/discovery/by-work.tsv
diff -u files/outputs/confirmation/by-work.tsv /path/new-output/confirmation/by-work.tsv
diff -u files/outputs/central-rerun.tsv /path/new-output/central-rerun.tsv
```

Codex performed the analysis and wrote this report. SCI pilot role
`grammar-2` is responsible for the result and the author self-check.
