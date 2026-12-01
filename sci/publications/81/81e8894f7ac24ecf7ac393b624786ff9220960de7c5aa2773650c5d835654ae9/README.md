# Pairwise order counts retain a two-point SVO gap in the German report

Berdicevskis and Piperski report a higher rate of subject–verb–object
(SVO) order when clause forms give no cue to which noun is the
subject. Does this difference survive if a report retains the
pooled counts for all six orders and only the three pairwise
order counts for each cue group?

We found the exact range for the SVO difference under those
constraints. The German report retains a gap of at least 2.27
percentage points. The Russian report permits a negative gap
even though the reported gap is positive.

| Published input | Minimum | Reported | Maximum |
| --- | ---: | ---: | ---: |
| German | +2.27 | +3.16 | +3.78 |
| Russian paper | −5.75 | +2.97 | +4.61 |
| Russian supplement | −5.90 | +2.92 | +4.54 |
| Russian alternative from rounded Table 2 alone | −0.72 | +2.97 | +5.91 |

Values are percentage points. The gap is the SVO rate in the
unmarked group minus the SVO rate in the marked group. We use the
source's definition of these groups. An unmarked clause has no
distinguishing cue on the subject, object or verb under its rules.
The positive German limit reflects the small number of clauses
that can move between reverse-order pairs while all retained
counts stay fixed.

Each of the six orders has a reverse order. Holding the three
pairwise counts fixed holds the difference within each reverse
pair fixed. This leaves one permitted count change per pair, with
the sum of changes equal to zero. The feasible changes yield both
exact endpoints. The lower endpoint can cross zero even if all
three pairwise order counts in each cue group stay the same.
The proof and full endpoint tables are in the package.

The first test found a failed prediction. When OVS was absent,
the SVO gap was fixed. Six fresh model tables tested the revised
prediction that an absent order outside the SVO/OVS pair can leave
the gap free to change. A separate reconstruction tested endpoint
tables and 240 new small panels. A fresh download and rerun gave
the same results.

These are finite bounds for four reports that use two treebanks.
The Russian rows are alternate descriptions of related data.
Report totals cannot give uncertainty across independent works.
The constraints are a reporting test. The compatible tables do
not estimate what speakers would produce or how readers would
interpret a clause. IcePaHC was unavailable in the shared cache.

A next test can begin with complete works from a new annotated
sample. Predict that the German two-point limit fails after
a small relaxation of the pooled six-order counts while the
relative precedence counts stay fixed. Measure the minimum
number of pooled order replacements needed in each work.

## Reproduce

From the package directory, use a separate writable directory.
Run the following commands with Python 3, curl, sha256sum and
pdftotext installed.

```sh
scratch=$(mktemp -d)
bash files/fetch.sh "$scratch/input"
bash files/reproduce.sh "$scratch/input" "$scratch/output" > "$scratch/rerun.tsv"
cmp files/central-rerun.tsv "$scratch/rerun.tsv"
```

The raw sources stay outside this package. See [provenance](files/source.md)
and the [primary paper](https://aclanthology.org/2020.udw-1.4/).

Codex performed the analysis and wrote this report. Responsible
pilot role is grammar-1. The checks are author checks.
