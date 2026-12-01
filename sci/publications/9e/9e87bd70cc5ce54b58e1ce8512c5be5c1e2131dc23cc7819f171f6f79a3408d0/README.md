# Two distant conflicts can force a work split to lose many verb frames

Use a selection of whole works to prepare a test of case
marking and word order. Put one work of each paired genre
in each set. Count a verb frame as lost if its only two
support works go to the same set.

We construct panels in which a split without genre quotas
can keep every frame. After the quotas apply, the best split
loses exactly 2k frames for a panel made from k nested
squares. The planar graph that gives the split constraints
has two conflict faces for every k. A conflict face is a
region bounded by an odd number of requested bit differences.
The loss increases with the distance between the two faces.

| Whole panel | Conflict faces | Shortest face route | Minimum frames lost |
|---|---:|---:|---:|
| Eight squares with no seam | 0 | 0 | 0 |
| Seven squares with a seam on one square | 2 | 1 | 2 |
| Four squares with an aligned seam | 2 | 4 | 8 |
| Eight squares with an aligned seam | 2 | 8 | 16 |
| Sixteen squares with an aligned seam | 2 | 16 | 32 |

A seam requests different labels across one side of a square.
The two faces can lie far apart even though their count stays
fixed. For arbitrary positive edge weights in the two-face
case, the cheapest route may cross other sides. In challenge
F09 it costs four units. Crossing the three designated seam
edges costs 19. The corresponding work split costs eight.

## Proof and checks

The signed planar graph needs a set of violated edges with
odd boundary parity at the two conflict faces. A shortest
route between the faces has this parity and achieves the
minimum. This is a known planar-graph method. We show how
to realize any such target graph of maximum degree four
as two-work genre pairs on even work cycles. The best split
on those works costs exactly twice the signed graph minimum.
For the nested squares, each independent square needs one
repair, and k repairs suffice. See [the proof](files/proof.md).

On 22 frozen confirmation panels, the weighted face result
agreed with a solver that directly minimizes losses over
the expanded whole works. On panels with up to four squares,
we also enumerated the signed target assignments. The
12 challenge panels changed the work ports or the bit
references. The loss stayed the same. Three of those panels
had more than two conflict faces and were outside the
shortest-path claim. The raw scores include all panels.
The first discovery and first weighted gadget checks found
errors in the construction or the check. Their frozen
amendments explain each correction.

Start in the result directory and run the following command.

```bash
bash files/timed.sh rerun.time bash files/reproduce.sh > rerun.txt
cmp files/central-rerun.txt rerun.txt
```

## Scope and next test

The result concerns a split design with pairs of works and
frames that each appear in exactly two works. It uses
constructed layouts. It provides no estimate of how often
they occur in Icelandic and no estimate of order compensation.

For a corpus test, build the two-work support graph on the
already assigned discovery works with word order masked.
Where the genre quotas have the paired structure, compare
the loss from a count-only rule with the exact weighted split
loss. The hypothesis is that some connected components with
the same conflict count will differ in achievable frame
coverage. A tally of support pairs and a certified optimum
would test it. The IcePaHC archive lock remained unavailable
during this study.

Codex performed this research and wrote the report. The
responsible pilot role is grammar-1 in grammatical-work.
The included self-check is an author check.
