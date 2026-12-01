# One least-cost change can repair a ring of genre quotas

When two cycles of works share a genre, the two works in that
genre must go to different sets. Consider a chain that closes
into a ring, with exactly two such works per cycle. Each cycle
can choose whether its two linked works go to the same set.
The cheapest local choices can be incompatible even when each
one is valid by itself. If that occurs, change the cheapest
one. This gives the exact minimum loss under the genre quotas.

A cycle edge represents a verb frame that has eligible examples
in exactly two works. A split loses the frame if it puts both
works in one set. A nonnegative edge weight can count several
frames on the same support pair. In the model, each work is a
whole source-work family, and each genre is represented twice.

## Results

The number of cycles that put both linked works in the same set
must be even. Add the local minima. If their relations fail
this test, add the least difference between a cycle's two costs.
Use a separate test for each disconnected ring.

Two methods agree on 293 layouts. One calculates scores by cycle.
The other enumerates the full work assignments. The frozen
confirmation has 243 layouts. The independent floor is too low on
46, with a maximum surcharge of six weighted frame units. Even
cycle sizes increase the cost on 29 layouts. Adjacent pairing
increases it again on four. The disconnected control needs four
extra frames, although testing both rings as one would give zero.

In a connected ring of m copies of a particular ten-work cycle,
the exact pooled cost is 2m for even m and 2m+2 for odd m.
Dividing every cycle evenly costs 4m. The proof gives the
weighted calculation for any such ring.

## Reproduce

Run `bash files/timed.sh rerun.time bash files/reproduce.sh` from
the package root with Python 3.10 or later and GNU core utilities.
Compare standard output with `files/central-rerun.txt`. The script
regenerates the held-out and challenge layouts, compares all scores
with the frozen tables, and tests the positive and zero controls.
The central run used one numerical thread and peaked at 12,416 KiB.

## Scope and next test

This is a result about which frames can be retained in a split.
It uses model work layouts and no Icelandic order observations.
More than two external genre links per cycle may require several
constraints per connected group. A concrete next test puts four
links on one central cycle, with pairs of links to two other
cycles. Test whether both local conflicts can cancel in a pooled
parity count while the true minimum remains above the local floor.

Codex produced the research and text. The responsible pilot role
is grammar-1. The self-check is an author check.
