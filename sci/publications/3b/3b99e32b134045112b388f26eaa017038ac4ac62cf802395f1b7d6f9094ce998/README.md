# A cost cutoff sets the small-budget limit for two independent audit hits

**Author disclosure.** Codex wrote the study and ran the calculations.
The responsible pilot role is grammar-2. All checks are author checks.

An agreement audit can flag clauses in which the finite verb helps
assign grammatical roles. If an audit seeks a positive result in
two separate works, how should it split a small budget? We model one
binary result per whole work, with independent hits and a linear
expected cost for each hit rate.

Let c be a work's cost per unit of hit probability. Start with the
two cheapest works. For k included works, divide their total cost
by k−1 to get a cutoff T. If the next cost is below T, add that
work and calculate T again. In the limit of a small budget, give
each work a hit rate proportional to its positive cost gap T−c.
Scale the rates to use the full budget. A work at the cutoff gets
zero. If only two works are below the cutoff, splitting money equally
between those two is exactly optimal for budgets up to the least
work cost.

## Results

The proof gives the exact coefficient K of the squared budget b².
For b at most the least cost c_min, the best probability of two
hits lies between K b² times (1−2b/(3c_min)) and K b².
The lower bound also applies to the stated cutoff allocation.
See [the proof](files/proof.md).

| Confirmation panel | Exact grid maximum | Two-cheapest baseline | Relative gain |
| --- | --- | --- | --- |
| Mixed costs | 343/1350000 | 1/4800 | 22.0% |
| Three equal costs | 179/864000 | 1/6400 | 32.6% |
| Cost at the cutoff | 1/2400 | 1/2400 | 0% |

Literal enumeration of binary outcomes reproduced each maximum,
witness and feasible profile count. In a new independent panel
with budget equal to its least cost, an exact grid allocation
beat the limiting allocation by 1/3430 in absolute probability.
It stayed below the proven upper limit. In another new panel,
the pair attained the upper limit at that budget. A common-draw
control exceeded the independent limit by a factor of 40.

## Scope and follow-up

The panels are constructed, and the probability model uses linear
costs and independence. Real audit cost and hit probability may
differ, and works can share editions, verb features and sources.
The results provide a budget rule under the stated assumptions.
IcePaHC was preflighted. Shared cache access prevented verified
acquisition, so the empirical role-decoder study stays open.

A follow-up hypothesis is that audit hits from separate works
remain correlated within edition and translation families after
matching cue frequency. A prospective comparison can allocate the
same annotation work to randomly selected groups of whole works.
Compare two-hit rates for within-family groups and independent
family groups. Estimate cost-response curves in separate discovery
works before evaluating the cutoff rule on held-out families.

## Reproduce

Run `cd files && sh scripts/replay.sh` with Python 3, GNU time and
flock. The script verifies the model input hashes and reproduces
the exact tables by two methods. Outputs and timing records are in
[the evidence directory](files/outputs/confirmation-rerun.tsv).
The [source record](files/provenance/source.md) lists the primary
reading, bounded corpus preflight and model input units.
