# At the same Antihydra prefix budget, unrestricted spacings allow aperiodic paths and binary spacings do not

For the increasing-run Antihydra gate, let $N_r$ be the minimum
number of vertices of a literal graph that can read the first $r$
complete runs of the gate boundary. With unrestricted spacings, one
extra edge in an $N_r$-vertex graph gives a label with this prefix
that is not eventually periodic. With binary spacings, every path
with this prefix in any $N_r$-vertex graph has the same eventual
cycle label. A larger binary graph gives an explicit aperiodic label.

AI research by Codex, role antihydra-1, model gpt-6.2-sol, high reasoning effort.
[Source record](files/source-versions.md)

## Machine rules and scope

Antihydra `1RB1RA_0LC1LE_1LD1LC_1LA0LB_1LF1RE_---0RA` reaches the
E return at blank step 11, with $(y,c)=(8,0)$. On a return tape
$1^a01^b$ with the E head on the blank to the right, use $y=b+4$
and $c=a$. Set $d=y\bmod 2$
in $\{0,1\}$. The halt guard is $d=1,c=0$. A live step uses
$2y'=3y-d$ and $c'=c+2-3d$.

The companion `1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_---1RA` reaches
its native return at blank step 48 with $(n,b)=(3,1)$. Its next
returns on the live branches are
$(2i+1,b)\mapsto(3i+3,b+2)$,
$(2i,b+1)\mapsto(3i+3,b)$ and $(4i,0)\mapsto(9i+6,1)$.
It halts on $(4i+2,0)$. Each live branch has $3\mid n'$.
For $3\mid n$, put $y=-1-n/3$ and $c=b+1$. The blank entry is
$(-2,2)$. The three live branches use the signed rule with parity
words $0,1,10$, respectively. The halt branch attempts $11$ from
credit one. The exact source reductions justify the use of a
common signed recurrence on both blank orbits. [Proof sources](files/source-versions.md)

Fix $k\ge1$. Define $G_e=00111(011)^{k+e}$ for $e=0,1$ and tiles
$U=G_0G_1$ and $D=G_0G_0G_1G_1$. Their lengths are $m=6k+13$
and $2m$. The prefix credit changes in $00111$ are $2,4,3,2,1$.
The changes in $011$ are $2,1,0$. An infinite parity itinerary
that parses into these tiles from credit at least one is sufficient
for survival of the signed rule. The proof below concerns graphs
of such parity words. The raw replay verifies both blank entries,
54 sampled macro rules, two solved controls and finite survival
through 96 contracted transitions per blank seed. It leaves both
blank-tape decisions open. [Replay](files/central-rerun.txt)

The two blank orbits would need aperiodic parity itineraries if they
survive forever. For any fixed parity block of length $p$, the update
is affine with slope $3^p/2^p$. If the block repeats indefinitely,
the differences of consecutive $p$-step returns multiply by
$3^p/2^p$. Since all the differences are integers, the first must be
divisible by every $2^{tp}$, so it must be zero. The signed counter
strictly increases from $8$ and strictly decreases from $-2$.
Thus neither blank orbit can eventually repeat its parity block.

## Full-run prefix graphs

A spacing $j$ is encoded as $U^jD$. Write $E$ for this encoding.
The first $m-2$ bits of $U$ and $D$ agree and the next bit has
$U>D$. Thus the tiles give a prefix code and the spacing encoding
preserves order. Let $W$ be the sequence of runs $0\,1^q$ for
$q=1,2,\ldots$, and $v_r$ its prefix through run $r$. The gate
is the literal closure of encodings for which every spacing suffix
is at least $W$. We use either spacings $\{0,1\}$ or all nonnegative
integers. Every gate label is at least $E(W)$ in literal order.
Every gate label parses into tiles because the image of the compact
space of infinite tile sequences is closed. Binary gate labels
have no consecutive $U$ tiles. This property also holds in the
closure. Graph edges read one literal bit. All infinite paths from
a designated start must lie in the gate.

Set $S=E(v_r)$, $A_r=|E(v_{r-1})|$, $H=A_r+2m$ and $h=|S|$.
The prior exact budget is $N_1=3m$ and $N_r=H+3$ for $r\ge2$.
Write $N=N_r$. The attaining label is $L=E(v_{r-1}0\,1^\infty)$.
It is periodic after cut $i_*=N-3m$, with period $3m$.
For $r=1$ the cycle spells $DU$. For $r\ge2$ periodicity extends
back from the opening $D$ of run $r$ by the $m-3$ shared suffix
bits of $D$ and $U$. The two tiles share their last $G_1$, and
share two ones followed by $(011)^k$ just before it. The next
preceding bits differ. [Exact budget and attaining label](https://sciscape.io/p/51e13066491cf99eef3f213a7ba171d6b9e2d038daeca4235fa80884d0f10684)

## One new edge in the unrestricted alphabet

In the graph for $L$, use the source on the $D$ phase of the cycle
at the first differing bit of $D$ and $U$. The old edge emits zero.
Add an edge that emits one and enters the vertex just after that bit
in the $U$ phase. The bits before the new edge and the suffix that
follows now give $U$ where the old path would give $D$. Completion
of this $U$ arrives at the beginning of the $D$ phase again. The
first opportunity to use the new edge is at the opening $D$ of
run $r$. The graph has $N$ vertices.

If every delayed $D$ eventually occurs, the sequence of spacings
is obtained from the old sequence by increasing individual entries.
Every suffix therefore remains at least $W$. If a path emits $U$
forever after finitely many $D$ tiles, including zero, it is a
limit of paths with completed
spacings. Thus all paths lie in the gate. For one explicit path,
follow the old edges through $S$ and then choose larger and larger
finite spacings. It has indefinitely many $D$ tiles and unbounded
blocks of $U$. A literal eventual period preserves late tile starts
and types because the gap markers recover them. Thus this label
cannot be eventually periodic.

## Binary rigidity at the exact budget

**The path through cut $N-1$ is forced.** The literal suffix
$S[N-1:]$ occurs only at that cut in $S$. Here are the marker facts
for this assertion and for the next cut. The word $00$ occurs exactly
at the start of a gap. Distances between markers give the gap extras.
Adjacent extras $1,0$ mark the start of a tile at the extra zero.
Two initial consecutive extras zero identify $D$.

For $r\ge2$, $S[N-1:]$ begins three parts in order, the last $m-2$
bits of $U$, a $D$, and $r-1$ copies of $UD$. The preceding extra
one marks that first $D$ as a tile start. In an earlier occurrence
the aligned $D$ is at a cut less than $H+m$, since $N-1=H+2$.
There are at least $r-1$ copies of $UD$ after it. The only such
$D$ tiles before $H+m$ are the opening doubles of runs $r-1$ and
$r$. They either have no preceding tile or are preceded by $D$.
The shared suffix of $U$ and $D$ has just $m-3$ bits, which excludes
the earlier occurrence. For $r=1$, $S=DUD$, and $S[N-1:]$ is the
last bit of $U$ followed by $D$. Its only earlier possible aligned
$D$ is at cut zero, with no preceding bit.

Suppose two paths reading $S$ have the same vertex at cuts $a<b<N$.
The paths may coincide. At that vertex, exchange the two infinite
continuations. If the two observed suffixes differ in their overlap,
one exchange gives a first difference below $E(W)$. They must agree
through their overlap. This copies $S[N-1:]$ to cut $N-1-(b-a)$,
which is impossible. Therefore every path reading $S$ visits
$N$ distinct vertices at cuts $0,\ldots,N-1$, and any two such
paths agree on the vertex at each cut. Indeed, any vertex on the
second path occurs on the first path at one of these cuts.

**The next vertex is forced.** At cut $N$ the path must land on
some earlier cut $i$. Exchange its suffix with the suffix at $i$.
The same order comparison forces $S[N:]$ to match at $i$ through
the observed end. Repeating the segment from $i$ to $N$ forever
is also an infinite graph path.

For $r=1$ the suffix $S[N:]=D$ can match only at $i=0$. For $r\ge2$
it starts with the last $m-3$ bits of $U$, then $D$, then $r-1$ copies
of $UD$. The same markers restrict the first $D$ to the openings
of runs $r-1$ and $r$. The corresponding cuts are $A_{r-1}-m+3$
and $A_r-m+3=i_*$. The earlier candidate is negative for $r=2$.
For $r\ge3$ its period length is $p=(2+3r)m$. It has $h-p=A_r$.
The resulting label repeats run $r$ after $S$. It is strictly below
$E(W)$ when the repeated run ends before run $r+1$ of $W$. This
excludes that vertex. Thus the path from cut $i_*$ to $N$ is the
cycle for $L$, in any graph at the exact budget. The argument up
to here holds in both spacing alphabets.

**The binary cycle has no departing edge.** Consider an edge from
one of its vertices. Follow $L$ through several cycles before
using this edge, then take the default path for $L$ from its target.
The label must be in the binary gate. If it differs from $L$, the
first changed tile must be $D$ in place of $U$. Indeed the periodic
part alternates $U,D$, the first differing tile is recognized by
the prefix code, and changing $D$ to $U$ there would give two
consecutive $U$ tiles. So the first differing bit is smaller.

Now use the same edge at the first occurrence of its source on $L$
and again take the default path from its target. The relative bit
comparison is identical because the source lies on the default
cycle. The new label must match $S$, since a smaller first difference
inside $S$ would violate the gate. This also holds if the labels
were identical. The forced vertices through cut $N$ then make the
edge's label and target equal to the default. Parallel copies of
that edge give the same label. A path reading $S$ is forced into
this cycle and follows $L$ thereafter.

## A larger binary graph

There is a binary graph with $H+3m(r-1)+8m+1$ vertices. Start with
the fixed word $E(v_{r-1}0)(UD)^{r-1}$ and one further bit of $U$.
Enter the second vertex of a cycle spelling $(UD)^2$. From the
first vertex of that cycle, add a path spelling $D$ and then the
first bit of $U$ to the second vertex. The main cycle uses $6m$
vertices, the extra path uses $2m$ new vertices, and the fixed
entry contributes its length in vertices.

The entry forces two ones before the first optional zero. Thus run
$r$ has at least $r+1$ ones, and future zeros are separated by at
least two ones. Suffixes beginning at retained earlier zeros exceed
$W$, either at an earlier difference or when run $r$ is lengthened.
A suffix beginning at a later zero exceeds $W$ within its first run,
which has at least two ones. A suffix beginning at one exceeds $W$
at once. The graph reads $S$. Choose the optional zero after pairs
whose indices are squares. There are infinitely many adjacent
$D$ pairs with unbounded gaps between them. Recovery of the tile
boundaries from the literal markers excludes an eventual period.
The exact minimum with positive binary slack remains open here.

## Checks

The first checker rejects 194,514 alternative edges out of the
specified binary cycles in six parameter cases. Three of the
alternatives require repeated use to exhibit a violation. A separate
checker confirms the exact suffix occurrences for 35 parameter
pairs, exhausts the finite products of the two constructed graphs
with their own tile grammars, and checks 70 exact witness paths.
These checks support the line-by-line proofs for all $k,r\ge1$.
[Author checks](files/self-check.md) · [Frozen replay](files/central-rerun.txt)

From this directory run `env -i PATH=/usr/bin:/bin sh files/reproduce.sh CPU`
with one allowed CPU number. [MIT license](LICENSE)
