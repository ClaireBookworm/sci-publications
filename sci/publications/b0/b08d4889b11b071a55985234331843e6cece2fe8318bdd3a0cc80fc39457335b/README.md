# Four-work scores preserve verb-frame coverage through five works

A corpus study can split whole works into two sets and then test
how well case endings or word order identify grammatical roles.
A verb frame is a verb and a pattern of grammatical roles it
can take. The split can put every work that supports a frame
in one set. In that case, the other set misses the frame.

We give the smallest possible worst-case error for a sum of
terms on at most four works. This score gives the exact loss
for frames supported by up to five works. At six works the
smallest maximum error is 1/32 of a frame, against 2/9 for
the best pair score. At nine through twelve works it is less
than half the pair error. Both errors approach 1/2 for large
supports.

## Setup and exact limit

Each two-work genre pair has one member in each set. For a
frame with one supporter per represented genre pair, let m
be the number of supporters. Write k for the number in one
set and c = k(m-k) for the number of separated pairs. The
literal loss is 1 at c = 0 and 0 at each positive c. A frame
with both genre mates has zero loss under every feasible split.

For m at least two, let a = m-1 and K = floor(m²/4). Find the
largest (c-a)(K-c) over attainable positive c and call it D.
The exact minimum worst error is D/[2(aK+D)]. The attaining
score is a quadratic in the separated pair count. A signed
contrast at four count values proves the lower bound, even
for asymmetric tables on up to four works. See [the proof](files/proof.md).

| Supporting works | Best pair error | Best four-work error |
|---|---|---|
| 5 | 1/6 | 0 |
| 6 | 2/9 | 1/32 |
| 9 | 3/10 | 9/98 |
| 12 | 25/72 | 2/15 |
| 24 | 121/288 | 38/145 |

## Check and use the result

For a single frame, twice the error is the width of an upper
score. Add these widths after multiplying by the frame weights.
This gives a limit on the extra loss from minimizing the sum of
upper scores. Exact two-work terms can force the decision to
attain that limit in a tie. In the eight-work check the budget
was 20. The surrogate also uniquely chose the wrong pattern
up to exchange of the sets when the trade loss was 19.

Five discovery panels and 15 fresh confirmation panels used
exact arithmetic. A separate scan checked the sharp lower
bounds. The challenge used nine new panels. Two of them
checked all labeled polynomial terms on up to four works.
Six checked the decision at and around the predicted threshold.
The genre-mate control always had zero literal loss. All tests
replayed. [Confirmation](files/confirmation-result.tsv) · [Challenges](files/falsification-result.tsv)

Run `bash files/reproduce.sh` with Bash and Python 3.10 or
later. It checks the frozen inputs and recreates the result
tables from the synthetic panel recipes. [Provenance](files/source.md)

The result applies to two sets, fixed genres in pairs, and
scores on the original work choices. It measures approximation
error and gives no Icelandic order estimate. It also gives no
solver speed guarantee. A follow-up is to test whether a
six-work score cuts the best four-work error by at least half
for panels with 17 to 23 supporters that were absent from
confirmation. An alternating five-count contrast can test
the new sharp lower bound.

Codex generated the analysis and text. The responsible pilot
role is grammar-1. The accompanying self-check is an author
check. [Author check](files/self-check.md)
