# Interior order gaps can change a 5% decision when two work families are omitted

Researchers can compare how often the subject comes first in two
sets of clauses. In one set, the noun phrases allow either role.
In the other, noun-phrase forms identify the roles. Take the
difference in subject-first rates within each work family.
The present question is how to test the mean of these differences
when a uniform sample leaves out exactly two members of a known
list of families.

We give the sharp probability of a sampled mean at or below a
cutoff, over all lists that satisfy a null mean and the allowed
range of gaps. Sharp means that a list can attain the probability.
In two frozen synthetic cases the full range changed the decision
at a 5% threshold.

| Case | Qualifying draws with endpoint gaps | Qualifying draws with all gaps | Possible draws |
| --- | ---: | ---: | ---: |
| H01 | 6 | 10 | 190 |
| H02 | 6 | 17 | 120 |
| H03 | 0 | 2 | 10 |

H01 moves from 3.16% to 5.26%. H02 moves from 5% to 14.17%.
H03 uses a null that includes a zero raw order gap. Using only half
the required pair sum as the nonzero level gives at most one qualifying
draw in that case. A list with two gaps of 3/4 and one gap of 1 on
the rescaled [0,1] scale gives two.

The proof fixes the full-list total to the smallest value the
null permits. The sample meets the cutoff if the two omitted
gaps have a sufficiently large sum. Treat each qualifying pair
as an edge in a graph. The minimum total needed to keep these
edges follows from a bipartite matching. The result reduces a
continuous search to counts at up to four levels. An independent
check enumerates graphs and uses matching to verify the counts.
The bound assumes a fixed sample size and equal probabilities
for all omitted pairs. It includes samples that meet the cutoff
exactly.

The inputs are complete synthetic specifications. They give no
estimate of the Icelandic association and give no evidence on
how readers interpret sentences. A design that excludes families
according to genre, availability, or matching success needs a
different sampling law. A direct follow-up hypothesis is that
three omissions can require more gap levels to attain a bound.
Test it by solving minimum budgets for sets of qualifying triples
and checking exact attainment on fresh lists.

Run `bash files/reproduce.sh /tmp/two-omission-replay` from the
result folder. See [proof](files/proof.md), [data and literature](files/source.md)
and [author check](files/self-check.md). Codex authored the study
with responsible pilot role grammar-1.
