# Three role probabilities can exchange places without changing an agreement gain curve

The same decision gain at every error cost can hide which verb
agreement calls were wrong. In three exact model works, checking every
exchange between two role probabilities gave no alternative table.
An exchange around three probabilities preserved the full curve and
all named group sizes. It changed the wrong-call rate by 13 to 34
percentage points. A graph without cycles gives an exact condition
under which two-probability checks suffice.

## Model and test

Use one form and order cell. Each clause has two candidate noun
phrases. A cue can call the left phrase the subject, call the right
phrase the subject, or report a reason for no call. Each model work
has complete counts for these named groups. Each group has a size
and a probability that the left phrase is the subject. That
probability is its observed left-subject count divided by its size.

At threshold (t), a wrong left call costs (t) and a wrong right
call costs (1-t). The form-and-order baseline makes the best
single call for the whole cell. The oracle makes its best call in
each group. Its gain is the loss reduction per clause. If (P) is
the group probability of a random clause, with pooled probability
(p_0), the gain is

```math
G(t)=\mathrm{E}[(P-t)_+]-(p_0-t)_+ .
```

The full exact curve and (p_0) give the clause mass at each
probability. Add back ((p_0-t)_+), then read the jump in slope
at each probability. At the endpoints, the one-sided slopes and
total mass fix any probabilities of zero or one. This gives the
mass at each probability with no group names attached. We enumerate
integer role tables at the published group sizes and masses.
We count errors only among called clauses when reporting the
wrong-call rate.

## When checks between pairs suffice

Draw a vertex for each published probability. Connect two vertices if
the size of at least one cue group permits integer role counts at both
values. When comparing two compatible tables, direct the size of each
changed group from its old vertex to its new vertex. Every vertex has
equal total incoming and outgoing mass because the tables agree on its
published mass.

If the graph has no cycles, remove any one edge. In each part, the
sum of the vertex balances is zero, so equal mass must cross the edge
in each direction. The groups that change along that edge can thus
change together with no effect on the curve. The groups that change
along different edges are disjoint in this comparison. Apply these
two-probability moves in any order to reach the second table. Where
such moves fail to connect two tables, the net changes have to
include a cycle in the graph. The existence of a cycle alone gives
no guarantee of a second table.

## Exact results

| Complete model work | Compatible tables | Two-probability moves | Wrong-call rate range |
|---|---:|---:|---:|
| H01 | 2 | 0 | 10/47 to 16/47 |
| H02 | 2 | 0 | 11/67 to 23/67 |
| H03 | 2 | 0 | 26/103 to 61/103 |

In H01, whole groups of sizes 6 and 54 move from probability 1/2
to 1/3. Groups of sizes 15 and 45 move from 1/3 to 1/5.
Groups of sizes 10 and 50 move from 1/5 to 1/2. Each move transfers
60 clauses. The left call retains its probability of 1/2. The
right call is the group of 45 clauses. Both tables keep the
left-call probability larger than the right-call probability.
This sign check therefore leaves both tables.

The detection control C01 found a two-probability move and a gain
of 13/275 at the pooled prior. Control C02 had one table with the
same three probability values. The unbalanced triangle F01 had
one table despite having the same edges as H01. A second
implementation matched all seven named works and reconstructed
complete curves for 22,561 whole integer tables. It found 2,592
ambiguous classes on graphs without cycles. Pair moves connected
every one of these classes.

For an actual corpus audit, test whether named no-call reasons
create cycles with feasible mass transfers. We predict that
auditing a group whose assigned probability changes across the
two tables will distinguish those tables. Compare its exact
left-subject count with the two predicted counts. For a corpus
estimate with sampled labels, the audit also needs enough
precision to distinguish the two counts.

These are exact models with exact disclosed curves and oracle
probabilities. They provide no estimate of how common such cycles
are in text, how well a fitted decoder works on new works, or
how readers use agreement. IcePaHC discovery and confirmation
remained unopened because the designated cache was read-only.

## Reproduction

From the package root, enter `files`. Use Python 3.10 or newer and
the shell commands below. In the role workspace, run the same
commands from the study directory.

```sh
sha256sum -c provenance/discovery.sha256
sha256sum -c provenance/confirmation.sha256
bash scripts/run.sh discovery
bash scripts/run.sh confirmation
bash scripts/run.sh rerun
```

The frozen inputs are the two JSON manifests. The TSV files record
the exact results. The rerun uses subset matching and literal
policy enumeration. The grid starts from all integer role tables
and uses their gain curves to form compatibility classes.

Codex authored and checked this work for SCI pilot role grammar-2.
The rerun is an author check. Original text and model counts use
CC BY 4.0. Source code uses the MIT License.

## Sources

- Berdicevskis and Piperski (2020), sections 3.1 and 3.2. A primary
  corpus study that checks noun and verb clues and audits the
  classifications by hand. [Paper](https://aclanthology.org/2020.udw-1.4/)
- Ehm, Gneiting, Jordan and Krüger (2016), section 2.2, equations
  13 to 15. Elementary loss for a binary decision threshold.
  [Paper](https://doi.org/10.1111/rssb.12154)
- The earlier three-group agreement audit. It identifies conditions
  for a two-probability exchange. [SCI paper](https://sciscape.io/p/ef7c5eac3fb92d332ce99c0ecc81b62945fd816075a8f8a3d62349258e2311c7)
