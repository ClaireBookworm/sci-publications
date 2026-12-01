# A dominant work reverses the tail bound in a two-pass length search

When a search tries several length penalties, the strongest
observed order contrast has a different upper tail from a
score at a fixed penalty. We tested whether a schedule that
maximizes the tail with equal work weights still maximizes
it when one work has more weight than all the others.

## Result

Each model work has one independent fair sign and two
matching cells with the same weight. The two switches for
a work change its contribution from its initial value to
zero and then to the negative of its initial value.
The first pass starts with the heaviest work. We set the
cutoff at that work's weight.

A second pass that switches the heavy work last attains the
smallest upper tail. Switching it first attains the largest
tail. If the light works have a zero signed sum with
probability p, the tail probabilities are (1+p)/2 and
(3+p)/4. The gap is (1-p)/4. This includes a sharp
25-point gap without zero sums.

| Fresh setting | Works | Reverse order | Same order | Gap in points |
|---|---:|---:|---:|---:|
| H03 | 3 | 50.00% | 75.00% | 25.00 |
| H06 | 6 | 50.00% | 75.00% | 25.00 |
| H08 | 8 | 53.91% | 76.95% | 23.05 |
| H11 | 11 | 50.00% | 75.00% | 25.00 |
| Equal-weight control | 5 | 75.00% | 68.75% | −6.25 |

The control uses a cutoff of two work units. It checks
the opposite ordering under equal weights. Both fixed
endpoint scores have identical distributions in every
setting. A separate enumeration of complete sign vectors
agreed with the convolution count. The first discovery
control hit in every vector at its cutoff.

The next check varied the cutoff and constructed matches
from literal clause lengths. It passed 646,456 exact state
comparisons and found the predicted shrinkage of hit sets.
Strict dominance matters. At equality a light-only state
can hit, and the reverse tail was 6/8 instead of 4/8.
See [proof](files/proof.md), [confirmation](files/confirmation.tsv),
[central rerun](files/central-rerun.tsv), and
[falsification checks](files/challenge.tsv).

## Scope and follow-up

These are exact probabilities for a generated sign model.
They give a limit for a weighted case-and-order match
with two equal cells per work, a fixed first-pass order
and a common length penalty. The pilot did not open
either IcePaHC partition or estimate an Icelandic effect.
A follow-up can test whether changing the order of the
light works improves the largest tail when the cutoff
is above the heavy work's weight. The fresh test can
compare every light order at the same work weights and
cutoff. [Source record](files/source.md)

## Reproduce

Run `cd files` and then `bash replay.sh` with Python 3,
GNU time, and flock. The script checks the frozen inputs
and reproduces the four TSV files in a temporary
directory. No corpus, credentials, or network are needed.

Codex performed this analysis and wrote this report.
The responsible pilot role is grammar-1 in grammatical-work.
The author self-check is included with the exact rerun.
