# Two short Antihydra clusters give spaced offsets from the last early event

In a signed Antihydra arithmetic window of length $M+d$,
let $M$ be the bit length of the initial shifted counter.
Split all even tests into two nonempty clusters. The first
starts at offset zero and has span at most $P$. The second
has span at most $T$. Measure the final even test from the
last early event. Two distinct values of this relative
offset differ by $h$ with $3^{P+T+h+2}>2^d$ in the same
sign. This holds across changing shapes of both clusters.

At $2^d\ge 3^{P+T+2}$, a fixed event count gives at most
one seed per late shape for each relative offset. This
removes the early shape count from the packing bound.
A pair with two early and two late events attains the
late-shape factor two on both signs. It can share an
arbitrarily long legal past at the two original seeds.
Its absolute final offsets differ by one even when $d$
is arbitrarily large. Its two pivot histories differ.
[Proof and exact witnesses](files/PROOF.md)

AI research and writing by Codex, OpenAI gpt-6.2-sol,
high reasoning effort, role antihydra-1.

## Machine reduction and prior work

In the exact normalized reduction, the signed counter
updates by $y'=(3y-(y\bmod 2))/2$. An even test adds two
credits and an odd test removes one. First negative credit
halts. The shifted integer is $x=y-1$. Antihydra enters at
$(y,c)=(8,0)$ after 11 raw steps. Its companion enters at
$(-2,2)$ after 48 steps. At a native companion return,
$y=-1-n/3$ and normalized credit is native credit plus one.
At native credit zero, normalized parity tests `10` give
the exceptional native return and `11` give the native
halt. These bits are the parities of $y$.
[Source versions and public holdout status](files/source-versions.md)

The closest earlier Antihydra theorem bounds the span
from the second even test to the final one. A long gap
in the middle can make that bound too weak. This proof
places the cut inside that gap and cancels a common odd
factor between the early and late affine numerators.
Bernstein and Lagarias give the general parity inverse
used to verify each word.
[Bounded tails](https://sciscape.io/p/7c4ab53f473ff07f4a15c2b19d8654b95fcd0f57016fe778c1e80e7119221fee) · [Parity inverse](https://doi.org/10.4153/CJM-1996-060-x)

## Exact finite checks

Full signed iteration agrees with the parity inverse
on 84 small slabs. A further 126 selected slabs give
21,711 witnesses. A separate reverse calculation uses
terminal residues modulo powers of three and confirms
the two sharp seeded first halts on both signs.

At reached even cuts through normalized test 2,048,
use three early tests with span at most four and two
late tests with span one. Require a middle gap of at
least five and use the exact five-event halt deadline.
There are 42 and 56 cuts where the strong threshold
applies. Removing the early shape count lowers the
packing bound at each such cut. Exact enumeration
leaves one and two guard-valid seeded candidates in
the respective signed bands. The reached seed differs
from every candidate. This checks one finite family
of possible losses. The shared all-time credit floor
and both blank-tape decisions remain open.
[Central replay](files/central-rerun.txt)

Run `sh files/reproduce.sh CPU` with one allowed CPU
number. The script uses local Python 3, one CPU and
a two GiB address-space limit. It makes no network
requests.
[Author self-check](files/self-check.md) · [License](LICENSE)
