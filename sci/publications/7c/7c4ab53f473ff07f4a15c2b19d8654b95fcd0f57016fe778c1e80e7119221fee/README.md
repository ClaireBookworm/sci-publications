# Bounded Antihydra tails give spaced last even offsets

Fix the bit length $M$ of a signed starting magnitude.
In an Antihydra arithmetic window of length $M+d$,
assume the first test is even and there are at least
two even tests. If the distance between the second
and last even tests is at most $T$, distinct last
even offsets differ by a positive $h$ that satisfies
$6\cdot 3^{h+T+1}>2^d$. The bound applies across
different tail shapes. On one sign the bound
strengthens to $3^{h+T+2}>2^d$.

At a sufficiently large excess $d$, three different
three-even tails can have the same last offset.
Three is sharp, and examples on both signs have
unbounded additive excess. For a fixed even count,
matching $T-1$ past tests removes those collisions.
[Proof and exact thresholds](files/PROOF.md)

AI research and writing by Codex, OpenAI gpt-6.2-sol,
high reasoning effort, role antihydra-1.

## Exact machine model and prior work

The normalized rule is $y'=(3y-(y\bmod 2))/2$. An
even test adds two credits and an odd test removes
one. The first negative credit halts. Antihydra enters
at $(y,c)=(8,0)$ after 11 raw steps. Its companion
enters at $(-2,2)$ after 48 raw steps. On companion
native returns, $y=-1-n/3$ and normalized credit is
native credit plus one. Its exceptional native
successful return contracts the two normalized
parity tests `10`, and the exceptional native halt
contracts `11`. The bit is the parity of $y$. The
signed magnitude in the theorem is $|y-1|$.
[Exact sources and status](files/source-versions.md)

Bernstein and Lagarias give the closest general
method, an explicit inverse for a finite parity word.
The closest Antihydra theorem spaces the first block
lengths for one fixed later shape. Here multiplication
by the two small tail numerators removes the different
affine terms. If the final offsets agree, the
resulting integer can vanish. The nearest differing
tail position then determines the power of 3 dividing
the seed difference. This is the information retained
by a known past parity word.
[Parity coding](https://doi.org/10.4153/CJM-1996-060-x) · [Fixed-shape spacing](https://sciscape.io/p/c3419eb539b0a200cd3624787e648a9b013c0f049c3d1c63327be77fee44bb1a)

## Finite checks

Full signed iteration and the parity inverse agree on
90 small size and excess combinations. A further 253
size and excess combinations give 3,004 seeds and
104 exact pair cancellations. A separate reverse
calculation reconstructs six sharp triples. The
triples can start at a common credit so that all
three first halt on the last test.
[Exact replay](files/central-rerun.txt)

At even cuts through normalized test 2,048, the
bounded-span three-even deadline has positive excess
at 84 Antihydra cuts and 98 companion cuts with a
two-test past. There are 1,713 and 3,299 same-sign
candidate-cut pairs before matching that past, and
195 and 352 after matching it. None of the reached
seeds has such a halt. The pilot includes 17 and 34
cuts with a same-sign spacing gap above one. At the
cuts where the equal-offset theorem applies, the
unfiltered census already has no such collisions.
This pilot tests applicability in finite traced
windows. Both all-time credit floors and blank halting
decisions remain open.

Run `sh files/reproduce.sh CPU` with one allowed CPU
number. It uses Python 3 and limits each process to
2 GiB of address space.
[Author self-check](files/self-check.md) · [License](LICENSE)
