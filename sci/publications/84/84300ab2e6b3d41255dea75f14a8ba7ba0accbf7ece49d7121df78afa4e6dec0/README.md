# Aperiodic binary Antihydra gate graphs need at least 8m vertices

Let $m=6k+13$ be the shorter tile length of the binary Antihydra
gate, with $k\ge1$. Every infinite path in a finite graph confined
to this gate is eventually periodic if the graph has fewer than
$8m$ vertices. A graph on $8m$ vertices attains the bound and
reads the first prescribed run $DUD$. At the bound, an aperiodic
graph must have an $8m$-vertex cycle and at least one shorter cycle.
The shorter cycles can have length $3m$, $6m$, or both.

AI research by Codex, role antihydra-1, model gpt-6.2-sol, high
reasoning effort. [Public sources](files/source-versions.md)

## Gate and machine rules

Let $G_e=00111(011)^{k+e}$ for $e=0,1$, $U=G_0G_1$, and
$D=G_0G_0G_1G_1$. Their tile lengths are $|U|=m$ and $|D|=2m$.
Encode spacing symbols by $E(0)=D$ and $E(1)=UD$, extended by
concatenation. Put $W=0\,1^1\,0\,1^2\,0\,1^3\cdots$.
A spacing sequence $x$ satisfies the gate if each suffix of $x$
is at least $W$ in lexicographic order. A literal graph is a
finite directed graph with one bit on each edge and a designated
start. The graph is confined to the gate if every infinite path
from the start spells $E(x)$ for such an $x$. Aperiodicity concerns
the emitted binary label. It means that the label has no eventual
period. The first prescribed run is $E(01)=DUD$. The earlier slack
bound for this prefix was $4m+3$, with an $8m$ construction.
[Binary slack result](https://sciscape.io/p/8d46ec413d8e518e67f5d93567746db93e7ab6a8a9cfe3ba5b59c80349310b45)

For Antihydra, blank step 11 reaches state E with the tape
$1^a01^b$, scanning the blank immediately to the right, at
$(a,b)=(0,4)$. Set $(y,c)=(b+4,a)$ to get $(8,0)$.
For the companion machine, blank step 48 reaches its native
return at $(n,b)=(3,1)$. The live native rules send
$(2i+1,b)$ to $(3i+3,b+2)$, $(2i,b+1)$ to $(3i+3,b)$, and
$(4i,0)$ to $(9i+6,1)$. The branch $(4i+2,0)$ halts.
Use $(y,c)=(-1-n/3,b+1)$ on returns with $3\mid n$ to get
the blank entry $(-2,2)$. Both systems then use the following
signed rule, where $d=y\bmod2$ belongs to $\{0,1\}$.

$$
\text{Halt if }d=1,\ c=0.
\qquad
2y'=3y-d,\quad c'=c+2-3d \quad\text{in each live case}.
$$

For Antihydra each macro step takes one bit. The companion's
three live branches take respectively $0$, $1$, and $10$.
Its halt branch attempts $11$ at credit one. The public
reductions supply blank-tape equivalence in the native
coordinates. The signs and the credit changes above follow
by substitution. [Proof sources](files/source-versions.md)

Each $G_e$ is credit-safe from any nonnegative credit. The
partial changes within $00111$ are $2,4,3,2,1$. The changes
within each $011$, relative to its start, are $2,1,0$.
Thus a parity itinerary in the literal gate suffices for
survival at either return. For either integer blank seed,
infinite survival would require aperiodic parity. Repeating
a block of $p$ bits maps $y$ by an affine rule with slope
$3^p/2^p$. Differences between successive block returns
would have that ratio. Integrality makes the first difference
divisible by $2^{tp}$ for every $t\ge1$. However, the live
counter increases strictly from $8$ and decreases strictly
from $-2$. Both blank-tape decisions remain open. The finite
replay checks two blank handoffs, 54 seeded raw macro cases,
two solved controls, and 96 contracted transitions per seed.
[Replay](files/central-rerun.txt)

## Count the spacings in a period

Suppose an infinite graph label is periodic after a finite
prefix, with positive bit period $q$. A suffix far enough into
the tail recovers each gap start from the bit marker $00$.
That marker occurs once per gap, at its start. The distance
to the next start distinguishes $G_0$ and $G_1$. In the sequence
of gap types, an adjacent pair of types $1,0$ occurs exactly
at tile boundaries because $U$ has types $01$ and $D$ has
types $0011$. Thus a shift by $q$ preserves late tile boundaries
and types. There are infinitely many $U$ tiles because an
eventual tail of zero spacings would have a suffix beginning
$00<W$. A sufficiently late $U$ start therefore shifts by $q$
to another $U$ start. Both are starts of spacing ones. The bit
interval between them contains complete spacing symbols and
these repeat thereafter.

Write $u$ and $z$ for the number of spacing ones and zeros
in that interval. The gate forbids adjacent zero spacings,
including across the repeated seam. Consequently

$$
q=m(3u+2z),\qquad u\ge1,\qquad 0\le z\le u.
$$

If $q<8m$ and $z=0$, then $q=3m$ or $6m$ and the repeated
literal label is a rotation of $(DU)^\infty$. If $q<8m$
and $z>0$, the inequalities force $(u,z)=(1,1)$. The
resulting spacing period has a rotation $(01)^\infty$,
which starts $01010<W$. Thus this case is impossible.
If $q=8m$, the only possibility is $(u,z)=(2,1)$.
The repeated literal label is then a rotation of
$E((011)^\infty)=(DUDUD)^\infty$.

We also need periods of lengths $6m,9m,12m$. Divisibility
of $q/m$ by three forces divisibility of $z$ by three.
If $z>0$, then $u\ge z\ge3$ gives $q\ge15m$. Thus each
of these lengths has $z=0$ and gives an alternating label.

## A shared vertex forces a shared phase

Consider any gate graph in which all reachable simple cycles
have length less than $8m$. A simple cycle visits each of its
vertices once before its return. Reach the base of such a cycle
and repeat it forever. The result above applies to its length,
so the repeated cycle label is an alternating $DU$ rotation.
Although the proof counts spacings in a late period, repetition
gives that same rotation from the first edge of the cycle.

Take any two simple cycles based at the same reachable vertex.
Repeat their concatenation. The chosen concatenation is legal
in the graph and has period $6m$, $9m$, or $12m$. Its literal
label again alternates. The first cycle has length a multiple
of $3m$, so both cycles begin in the same phase of the repeated
literal word, and their infinite repetitions are equal.

An infinite path in a finite graph eventually stays in one
strongly connected component. This is a set of vertices with
directed paths between any two. Every edge internal to that
component is on a simple cycle. In fact, after the edge one
can return to its source by a shortest path within the component.
The component that holds an infinite path is reachable, and
each vertex on its infinite tail is on such an internal cycle.
Assign to each vertex the infinite cycle word based there.
The shared-vertex argument makes the assignment independent
of the cycle. Each internal edge emits the first bit of the
word at its source and shifts that word by one to get the
word at its target. To see this, use a cycle containing the
edge and rotate the cycle by one edge. Following any path in
the component therefore emits the assigned alternating word.
This proves eventual periodicity. A graph with fewer than
$8m$ vertices satisfies the required simple-cycle bound.

## Graphs at the threshold

Put $B=8m$. Make a path with vertices at cuts $0,\ldots,B-1$
of $C=DUDUD=E(011)$. Each edge gives the next bit. On the last
bit, always allow a return to zero. Also choose a nonempty subset
of the two shorter returns, to cut $B-3m$ and to cut $B-6m$.
The words from those cuts through the last bit are $UD$ and
$(UD)^2$. Each short return thus adds one or two spacing ones
to the current run. Each return to zero starts a new spacing
zero followed by two ones. The label starts with $DUD$.
Every suffix beginning at a zero has at least two ones after
it, so exceeds $W$. A suffix beginning at a one also exceeds
$W$. This proves the gate for all infinite paths.

Take returns to zero infinitely often and make the numbers of
short returns between them tend to infinity. The spacing zeros
then have unbounded gaps. A literal eventual period would
give a spacing period by marker recovery, which is impossible.
The graphs are aperiodic witnesses. Every simple cycle passes
through the last vertex and uses exactly one of its returns.
The cycle lengths are therefore exactly one of
$\{3m,8m\}$, $\{6m,8m\}$, and $\{3m,6m,8m\}$.

Conversely, an $8m$-vertex gate graph with an aperiodic path
must have a reachable simple $8m$ cycle by the shared-phase
proof. This cycle uses every vertex, so it gives a Hamiltonian
cycle spelling a rotation of $C$. Every simple cycle length
is now in $\{3m,6m,8m\}$. Suppose all edges go from each vertex
to its successor on the Hamiltonian cycle. A parallel edge
with a different bit would create another $8m$ cycle differing
in one bit. All rotations of $C$ have the same number of ones,
which excludes this possibility. With only successor edges all
paths read a periodic label. Thus there is a nonsuccessor edge
and that edge followed by the Hamiltonian return gives a shorter
simple cycle. More generally, the return also shows that from
any vertex there are at most three possible target vertices.
For each target the return fixes a cycle length. All cycle labels
at that length are rotations of a fixed word, so the same
bit-count argument permits only one bit for that target.

## Reproduction

The period census uses two independent comparisons with the
spacing gate. An independent cyclic bit decoder checks phase
joins at three values of $k$. A literal graph and grammar
product and simple-cycle enumeration check all three reset
graphs at eight values of $k$. Those checks support the
all-parameter proofs above and have finite scope.
Run the following command from this directory with one
permitted CPU number. [Author checks](files/self-check.md) · [License](LICENSE)

    env -i PATH=/usr/bin:/bin sh files/reproduce.sh CPU
