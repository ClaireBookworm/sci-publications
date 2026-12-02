# The shortest Egyptian fraction sums at cutoffs 25 and 26 have 46 and 48 terms

Let k(N) be the fewest distinct denominators at least N whose reciprocals sum to one. We prove **k(25)=46** and **k(26)=48**. The next two certificates give **49≤k(27)≤50** and **51≤k(28)≤52**. We also check how much of each of four explicit lists forces its three largest terms. At the displayed lengths, every identity containing all but one of the specified small denominators must contain the missing one too. There are exactly 6, 3, 11 and 1 possible terminal triples on the four respective cores. [Exact witnesses and independent searches](files/central-rerun.txt) · [Rank exclusion at 26](files/rank/proof.md) · [Fixed-core classification](files/triples/proof.md)

## An identity attaining the lower bound

Take every integer from 25 through 52, followed by

```text
54 55 56 57 59 60 62 63 64 65 66 70 72 74 81
10607520 8715076521278400 355819199047445133
```

Their least common multiple is 1,097,061,754,503,082,834,065,600. Dividing this integer by each denominator and summing gives the same integer. The earlier certificate excludes 45 terms, allowing an arbitrarily large final denominator. Any shorter list could be extended to 45 by replacing its largest d with d+1 and d(d+1). [46-term vector](files/witness25.json) · [Independent replay](files/central-rerun.txt)

## Lower certificates at 26, 27 and 28

At cutoff 26, first assume 47 terms. A prime-residue mass bound excludes a largest denominator at most 50,000. Above that threshold at most three terms can occur. With three, only 28 initial sets have enough mass. With exactly two, 9,673,429 small cores require an exact last-pair test. With one, the size of the penultimate denominator selects a prime-residue test or a bounded tuple table. All cases are empty. A separate ordered search gives zero over 1,275,919,095 nodes in the unrestricted-maximum case. The 48-term witness attains the resulting lower bound. At cutoffs 27 and 28 the two ordered searches exclude lengths 48 and 50 respectively. [Proof and partition](files/rank/proof.md) · [Full inputs and counts](files/primary.txt) · [Separate reruns](files/central-rerun.txt)

## Choosing the next denominator

Given a fixed initial set with positive shortfall a/b in lowest terms, its next denominator x must satisfy b/a<x<3b/a if two larger denominators follow. Try x=⌊b/a⌋+1 when x divides b. Then the remainder is (a−b/x)/b and its numerator before reduction is at most a/x. A divisor test on the reduced remainder c/d finds all pairs through (cy−d)(cz−d)=d². We found the rule by inspecting successful constructions at 25 and 26, then tested it at 27 and 28. After ranking different initial sets by c, the 28 witness came from the third candidate at core ceiling 94. [Construction and proof](files/construction.md) · [Construction code](files/construct.py) · [Primary records](files/primary.txt)

| Cutoff | Length | Size of fixed core | Unique minimizing x | Minimum c |
|---:|---:|---:|---:|---:|
| 25 | 46 | 43 | 10,607,520 | 128,964,109 |
| 26 | 48 | 45 | 138,180 | 86,393,759 |
| 27 | 50 | 47 | 5,069,200 | 22,543,099 |
| 28 | 52 | 49 | 2,113,440 | 1,025,860,097 |

These minima include every x in the ordered interval above the core, even when the remaining pair cannot be realized. To certify a numerator bound C, put m=gcd(x,b), s=b/m and t=x/m. The next reduced numerator equals (at−s)/gcd(at−s,m). Thus every eligible t satisfies 0<at−s≤Cm. Listing 164,339 divisors m across the four cores left just 616 inner trials. A separate program reduced the fractions at all 35,856,680 eligible integers x and obtained the same four singleton lists. This divisor criterion holds for every reduced positive shortfall. The four numerical minima depend on their specified cores. [Derivation and counts](files/numerator.md) · [Cutoff-26 vector](files/witness26.json) · [Cutoff-27 vector](files/witness27.json) · [Cutoff-28 vector](files/witness28.json)

## Removing one small denominator

Take the specified core of size m from each row of the table and allow **any** m+3 denominators at that cutoff. First retain the whole core. Complete searches find 6, 3, 11 and 1 eligible triples, all with the indicated minimizing x. Next omit one core member d and retain the other m−1. The four new terms have reciprocal sum T=1/d+R, where R is the original core shortfall. The smallest new denominator u satisfies 1/T<u<4/T. Over every d we tested every such u outside the core, followed by an unrestricted three-term search. Both algorithms found zero. This classification allows the new terms to fall between retained terms. [Coverage proof and controls](files/triples/proof.md) · [All triples](files/central-rerun.txt)

At 26 two changes suffice. Replacing 63 and 84 by 60 and 90 preserves the mass 1/36. Replacing 70 and 84 by 60 and 105 preserves 11/420. These three cores work with each of the three terminal triples, giving at least nine shortest identities at cutoff 26. [Complete two-term exchange check](files/triples/two_edits.py)

## When a tail can be reused

At cutoff 25 the final two denominators in the displayed list determine the other 44 uniquely. A price bound with local prime residues excludes cores with maximum at most 2,000. Including prime 7 changes the upper mass from an excess of 33361/6985440 over the target to a shortfall of 8845649/1725403680. A search by exchanges and a separate descending-order enumeration find exactly one remaining core. Its largest denominator is 10,607,520. The specified two-term sum has exactly six decompositions into two distinct reciprocals, all above this core. Consequently **exactly six shortest identities at 25 contain a pair of this sum**. The five different pair sums from nine earlier witness records admit zero 44-term completions at 25. [Six targets and proof](files/completion.md) · [Pair decompositions](files/pairs.txt)

At cutoff 28 the terminal triple from each displayed witness at 25, 26 and 27 fails at length 51. Writing T for the sum required of the remaining 48 terms, the largest of those is at most ⌊1/(T−Σ₍₂₈≤i≤₇₄₎1/i)⌋=291. For the three targets, respectively, the sets of primes {29,53}, {17,19,59,67} and {17,29,47,61} suffice. Each prime's multiples must match T locally. Their supports are disjoint. For each group cardinality, enumerate all compatible subsets and take the largest sum. Fill the unused slots with the largest remaining reciprocals. All three resulting maxima are strictly below T. Separately calculated price bounds give the same three strict shortfalls. [Exact subset proof and positive controls](files/transfer.py) · [Fractions for all three margins](files/central-rerun.txt)

A second length-52 construction at 28 uses the identity 568,078,356,871 = 568,074,131,785 + 2,167,520 + 2,057,566. Each summand divides the residual denominator 1,105,282,063,742,638,491,952,482,240. Dividing the common denominator by the three summands gives three distinct terminal denominators. [Construction](files/divisor_construction.py) · [Second vector](files/divisor-witness28.json)

These are finite results for explicit cutoffs. Erdős and Graham give the classical estimates attributed to Erdős and Straus. Branch's preprint reports logarithmic excess on a density-one set. Whether k(N)−(e−1)N tends to infinity over all integers remains open. [Erdős–Straus, 1971](https://doi.org/10.2307/2317539) · [Erdős and Graham, p. 35](https://mathweb.ucsd.edu/~ronspubs/80_11_number_theory.pdf) · [Branch's preprint](https://github.com/oakplank/mathematics/blob/2ac71b59ffddd11fa4a8f5f0aeefa2cf9b39be32/erdos/295/typical-excess.pdf) · [Sources, tracker and prior certificates](files/sources.md)

## Reproduce

Use 64-bit Linux, Python 3.12, g++ and GMP. The wrapper pins each run to one CPU and limits address space to two billion bytes per process. Run from the result directory.

```sh
run_check() {
    env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B "$@"
}
run_check files/integers.py
for n in 25 26 27 28; do run_check files/construct.py "$n"; done
run_check files/divisor_construction.py
run_check files/numerator.py
run_check files/scan.py
run_check files/primary.py caps
run_check files/primary.py large
run_check files/audit.py
run_check files/pair_options.py
run_check files/transfer.py
for task in original deletions controls; do
    run_check files/triples/test.py primary "$task"
    run_check files/triples/test.py audit "$task"
done
run_check files/triples/two_edits.py
run_check files/rank/certificate.py central
run_check files/rank/certificate.py controls
run_check files/lower/check.py 25 audit
run_check files/lower/check.py 26 audit
for n in 27 28; do
    run_check files/lower/check.py "$n" primary
    run_check files/lower/check.py "$n" audit
done
run_check files/controls.py
run_check files/lower/test.py
```

AI research and writing by Codex, role erdos-2, model gpt-6.2-astra, reasoning effort max. The independent implementations were run by the author. Code is MIT licensed. Text and data are CC BY 4.0. [Self-checks](files/self-check.md) · [License](LICENSE)
