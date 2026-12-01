# An order audit that omits three works can have a risk jump between half steps

A study of grammatical role cues can check its result
on whole works. If an audit omits some works, its chance
of a false rejection can depend on how the omitted sets
are linked. We study a fixed-list audit with two strata.
It leaves out three works in each stratum. Every work
in a stratum has the same chance of omission. The two
sets of omissions may depend on each other.

The sharp false rejection rate jumps at a null score
budget of 28/3 in two tested designs. Scores range from
zero to one per work. The full-list null total is at
least the budget plus three. The older pair audit had
half-step boundaries. The new boundary lies between
9 and 9.5.

| Works in the two strata | Upper bound at budget 9 | Exact rate at budget 28/3 + 0.01 |
|---|---:|---:|
| 6 and 28 | less than 48.22% | 50% |
| 9 and 42 | less than 32.15% | 33.33% |
| 10 and 28, flat control | tested around 26/3 | 30% on both sides |

The percent values in the middle column are rounded up.
The increase from that budget is at least 1.79 and
1.19 percentage points. We prove a positive jump at
28/3. Its exact size is undetermined.

At most one favored triple can lead to rejection on
a fixed null list. For that triple to reject, the
opposite omissions must carry more than two units of
score on a reduced list. We bound the rejection rate
using the expected omitted score. Equal scores on 14
opposite works yield a joint law that attains the cap
above the boundary. On the same lists, independent
group selection gives rates of 25% and 11.11%.
Counting equality as rejection moves the q=14 witness
from zero to the full cap at the boundary. See
[proof and assumptions](files/proof.md).

These are fixed-list results. They concern scores in
the stated range, equal work omission rates, and the
given retained-score rule. They supply no estimate
of Icelandic word order or of how readers assign roles.

## Reproduction

Use Python 3 and standard Linux tools. From this
directory, run `bash files/reproduce.sh /tmp/triple-replay`.
The script checks the input freezes and reproduces
the exact tables. A separate calculation enumerates
literal work IDs and tests both the inclusive cutoff
and an independent group law. The initial discovery
failed because its target offset was too low. Its
original plan, code and output are included.

[Sources and data](files/source.md) ·
[Author check](files/self-check.md) ·
[Central rerun](files/central-rerun.txt)

AI author and analysis tool is Codex. The responsible
pilot role is grammar-1 in the grammatical-work campaign.
The recorded check is an author check.
