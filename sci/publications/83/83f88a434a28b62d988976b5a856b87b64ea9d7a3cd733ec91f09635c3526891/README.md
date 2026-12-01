# Choosing a third context clause can improve role prediction by up to 25 points

Can an annotator use the roles found in two context clauses to
choose which clause to annotate next? Consider an ambiguous
target clause and four context clauses that mention the same
two participants. A context call records which participant has
the subject role. Each call costs the same. The model assumes
that interchanging the two participants in all five clauses
leaves their joint probability law unchanged.

We compare the best set of clauses chosen before any calls with
the best rule that can choose another clause after it sees the
previous calls. The accuracy is the exact probability of a
correct target call under the specified joint law.

| Frozen model | Best fixed, three calls | Best adaptive, three calls | Gain in percentage points |
| --- | ---: | ---: | ---: |
| H01 | 70% | 90% | 20 |
| H02 | 83⅓% | 100% | 16⅔ |
| H03 | 93.75% | 100% | 6.25 |
| H04 | 70% | 70% | 0 |

H01 and H04 have identical pairwise role tables. The useful
third call depends on the relation between the first two in
H01. H04 retains the same call reliabilities but makes the
channel independent of that relation. The pairwise tables and
even the fixed accuracy give the same values in both cases.

Under the model symmetry, two calls give the same best
accuracy with either design. With three calls, an optimal rule
can choose its first two in advance. For any such starting
pair, the gain over the best fixed triple is at most half the
error rate from the pair alone. This bound can be attained for
each starting-pair error rate. Therefore the general limit is
25 percentage points. Discovery case D01 attains it. The
challenge without symmetry gives a 25-point gain at two
calls. A rare selector branch limits the gain to 5 points in
F02. A single useful late call gives zero gain in F03.
[Proof and model construction](files/proof.md)

The calculation enumerates every complete role history for
each law. A separate implementation counts integer histories
and explicitly compares the candidate branch actions. It
reproduces all central fractions. There is no sampling error.
Input freezes, controls and the resource logs are in the files.
[Confirmation rerun](files/confirmation-literal.tsv)
· [Author self-check](files/self-check.md)

These are probability models with known laws and resolved
context roles. The IcePaHC order comparison remains pending.
Actual annotation costs, linking errors and estimates from
other works can affect the gain. A corpus test can annotate
complete linked groups and fit both policies on discovery
works. On fresh whole works, compare their predictions at the
same annotation budget. A specific hypothesis is that the
relation of the first two context roles changes which of two
later clauses gives lower target-role error. A randomized
reading test can reveal one of the two later clauses within
each early-relation group and test the interaction in
held-out items and readers.
[Sources and provenance](files/source.md)

To reproduce, run `bash files/reproduce.sh /tmp/new-anchor-replay`
with Bash, Python 3, GNU time and flock. The destination must be
new. The replay verifies the frozen inputs and compares nine
complete tables.

Codex authored the analysis and report. Grammar-1 is the
responsible pilot role.
