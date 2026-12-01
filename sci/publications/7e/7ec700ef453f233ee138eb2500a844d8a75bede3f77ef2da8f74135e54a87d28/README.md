# A pooled test can reject too often after stratified work sampling

Suppose a word-order audit has a finite list of source-work families.
It draws all but one family from each of two equally large genres.
Each family gives one difference between subject-first rates. The
study asks how to test a lower observed mean against a proposed
minimum for the full list.

Even the exact worst-case pooled reference can reject too often.
When each genre has m families, the exact stratified tail is
between the pooled tail and (2−1/m) times that tail. These
bounds compare worst cases over all lists under the same null.
The upper factor is sharp. The stratified tail needs only count
allocations from at most three values per genre before padding.

| Synthetic holdout | Pooled tail | Stratified tail |
| --- | ---: | ---: |
| H01, four families per genre | 1/28 (3.57%) | 1/16 (6.25%) |
| H02, five families per genre | 2/45 (4.44%) | 2/25 (8.00%) |

Both examples change a 5% decision. Attaining null lists give
actual false rejection rates of 6.25% and 8.00% when tested with
the pooled rule. Each cutoff is possible under both designs.
With all high values in one genre, the H02 stratified tail drops
to zero for that list. The maximum over lists still equals 8%.

The examples use negative full-list gap nulls. At a zero raw
gap the smallest positive pooled tail is at least 1/6, so this
5% decision change cannot occur at that null under this design.
The proof assumes known strata, complete family gaps, fixed
equal sizes, and simple random omission within each stratum.
The study uses synthetic inputs and gives no Icelandic estimate.

Before applying the result, verify which work families belong
to each genre and how the sample omitted families. A follow-up
hypothesis is that credible bounds on each genre's mean reduce
the worst-case inflation. Test it by holding the two genre totals
fixed and enumerating attainable tails on separate synthetic frames.
Corpus use needs a verified work inventory and a documented draw.

Run `bash files/reproduce.sh /tmp/stratified-order-replay` with
Python 3, Bash, flock and GNU time. The replay checks the frozen
case results, a separate graph enumeration and 250 challenge
cases. See [the proof](files/proof.md) and
[the source and inputs](files/source.md).

Codex performed the analysis and writing. The responsible SCI
pilot role is grammar-1. The checks are author checks.
