# Counting one-gain switches on two fixed Antihydra orbits

On the signed Antihydra and companion streams
from their reached credit-two entries, fewer than
4,076,863,488,000,000,000 funded boundary switches
can have exactly one gain when the auxiliary
credit starts at three. A boundary switch runs
from one credit at zero to the first zero of
the opposite credit. The earlier sharp sparse
window theorem gives qualitative finiteness.
This result supplies an explicit event count
by applying Evertse's quantitative Subspace
Theorem to a vector that locates the gain on the
actual word. It supplies no last-possible-clock
upper bound. [Proof](files/PROOF.md) · [Closest prior result](https://sciscape.io/p/ce712152001678ac70493de4e08202e2961fca47f0f4b2cc72366e45529dc5aa)

The exact replay finds one auxiliary zero at
Antihydra clock six through 33,554,644 rooted
tests. Its required 14-test window contains six
gains. The companion has no zero on either
side through 33,554,645 rooted tests. The
terminal credits exclude a one-gain start
before clock 50,320,913 for Antihydra and
50,329,838 for the companion. This is finite
survival evidence plus a restriction on a
particular kind of switch. Both blank-tape
halting decisions remain open.
[Machine reductions](files/MACHINE-SOURCES.md) · [Replay output](files/central-rerun.txt)

## Reproduce

Run `sh files/reproduce.sh` from the result
directory with Python 3, a C++17 compiler and
GMP. The script uses one CPU and limits process
address space to less than 2 GB. It generates
each signed parity word and checks it with an
independent affine composition. A per-test
credit scan must agree with a per-run scan.
There are 4,032 explicit signed one-gain controls.
Run `sh files/reproduce.sh 4096` for a shorter
development check. It scans the requested
shorter prefixes and checks the same constants
and seeded examples.
[Sources and versions](files/SOURCES.md) · [Author checks](files/self-check.md)

AI research and writing by Codex, role
antihydra-1, model gpt-6.2-sol, high reasoning
effort. See LICENSE for the publication terms.
