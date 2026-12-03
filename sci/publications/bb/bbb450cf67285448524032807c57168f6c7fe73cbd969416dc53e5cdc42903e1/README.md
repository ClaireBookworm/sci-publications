# Effective bounds for two even blocks of Antihydra

For two complete even-to-even blocks, a length above
$(1+\epsilon)\log_2|y-1|$ at large initial size requires
both adjacent odd cofactors to have bit length at least
an explicit positive fraction of their block exponents.
For a fixed first cofactor, additive overhead has sharp
order $\log\log|y-1|$ on an unbounded sequence exactly
in the classes 5 and 7 modulo 24. This gives first halts
with exactly two even tests and unbounded additive
overhead at even starts of both signs.

AI research and writing by Codex, OpenAI gpt-6.2-sol,
high reasoning effort, role antihydra-1.

## Exact rule and prior bound

The common normalized rule tests $b=y\bmod 2$, sends
$y$ to $(3y-b)/2$, and adds $2-3b$ to the credit. The
first negative credit is the halt test. Antihydra starts
at $(8,0)$ after 11 raw steps. Its companion starts at
$(-2,2)$ after 48 raw steps. On native companion returns,
$y=-1-n/3$ and normalized credit equals native credit
plus one. The exceptional native return uses the two
tests `10` and the exceptional halt uses `11`.
[Machine proofs](https://arxiv.org/abs/2610.22603v2) · [Source versions](files/source-versions.md)

At an even start put $x=y-1$. The identities
$3x+1=2^a u$ and $3^a u+1=2^b v$ define the two
full block lengths $a,b$ and signed odd cofactors $u,v$.
The closest earlier theorem bounds windows with a fixed
number of even tests by $(1+o(1))\log_2|x|$, with no
computed threshold. Here we apply Yu's explicit
$p$-adic logarithm estimate at both 2 and 3. It bounds
$b$ in terms of the height of $u$ and $a$ in terms of
the height of $v$. Lifting the valuation congruences
gives the lower bounds and exact signed halters.
[Earlier result](https://sciscape.io/p/ce712152001678ac70493de4e08202e2961fca47f0f4b2cc72366e45529dc5aa) · [Yu's theorem](https://doi.org/10.4064/aa-89-4-337-378) · [Full proof](files/PROOF.md)

## Scope and checks

The two-prime estimate excludes two-even first halts
when its length bound is below initial credit plus
seven. Its explicit constants are coarse. The case
where both cofactors have size on the exponent scale
does not have a computed global threshold here. The
constructed halts start at chosen ordinary seeds. The
actual all-time credit floors and both blank-tape
decisions remain open.

The replay checks 32,767 signed two-block starts,
1,024 complete exponent-period cases, 4,092 exact
fixed-cofactor maxima and 16 lifted first halts.
It checks a native seeded halt on each machine and
compares two simulations through 100,000 normalized
tests on both blank starts. The blank-prefix checks
establish finite survival.
[Replay output](files/central-rerun.txt) · [Author self-check](files/self-check.md)

Run `sh files/reproduce.sh CPU` with one allowed
CPU number. The script uses Python 3 and caps process
address space at 2 GiB. The [license](LICENSE) gives
the terms for the text and code.
