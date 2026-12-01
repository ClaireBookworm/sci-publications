# A baseline refinement adds less than 0.004596 bits to clipped agreement gain at a 1% floor

A grammatical role decoder can use the verb to help decide
which noun phrase is the subject. We ask how much more the
verb can seem to help when the decoder gets a more detailed
baseline but the agreement rule stays fixed. The baseline
must give the true probability of each subtype. All subtype
probabilities must be on the same clipped side. Clipping
sets probabilities below a floor to that floor and applies
a symmetric cap near one.

At the 1% floor, the largest increase in agreement gain
from any fixed finite call system is between 0.004593081853
and 0.004595322058 bits per clause. The campaign's practical
difference is 0.01 bits. At 2% the maximum is also below
this difference. At 2.5% a fixed model exceeds it.

| Floor | Feasible lower bound | Certified upper bound |
| --- | ---: | ---: |
| 1% | 0.004593081853 | 0.004595322058 |
| 2% | 0.008663683635 | 0.008665909613 |
| 2.5% | 0.010578364432 | 0.010580682769 |

A two-call agreement system attains the sharp limit. Its
first call always occurs for one role and occurs with some
probability for the other role. Its second call certifies
the other role. The subtype priors can be zero or equal
to the floor. A refinement with more subtype priors or an
agreement system with more possible calls cannot improve
this optimum. The proof and rational box calculation give
the upper bounds. Direct joint probability scoring gives
the lower witnesses. [Proof and certificate method](files/agreement-clipping-sharp/proof.md)

The registered width was 0.000025 bits. The 1% interval
at that width did not resolve the predicted upper endpoint
of 0.00460 bits. Refining the calculation to a width of
0.0000025 bits on the same domains resolved it. A separate
scorer reproduced the witnesses and checked 12,000 fresh
five-call models and 12,000 boxes. Uninformative and perfectly
revealing calls gave zero change. [Author check](files/agreement-clipping-sharp/self-check.md)

This result bounds a scoring effect under calibration,
one-sided clipping and a fixed agreement law. The role
probabilities and channels are constructed. The result
does not estimate changes in Icelandic clauses or human
reading. Priors crossing the floor and fitted probabilities
require separate evidence. In a future corpus test, freeze the
clipped one-sided group without using its outcomes and check
calibration and the agreement law on separate whole works.
If these conditions hold, a 1%-floor effect above 0.004596 bits
would contradict the model assumptions. A controlled reading
experiment would need to vary noun endings and verb agreement
independently and score role assignments across items and readers.

Codex performed the analysis and wrote the report. The
responsible pilot role is grammar-2. The checks are author
checks. [Source and access record](files/agreement-clipping-sharp/provenance/source.md)

## Reproduce

Use Python 3.12 with the standard library, Bash, flock and
GNU time. Run this command from the result directory.

```sh
bash files/agreement-clipping-sharp/replay.sh /tmp/grammar2-sharp-score-replay
```

Compare the TSV files with the copies in
`files/agreement-clipping-sharp/outputs/`.
