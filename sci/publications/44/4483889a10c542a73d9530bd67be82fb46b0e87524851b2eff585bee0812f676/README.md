# Agreement audits can lose rare-count information even as role-label error goes to zero

For a model of repeated agreement judgments, a small role-label
error can change how many independent cases an audit needs.
When mean single-call error is e/2, role-label error of order
e reduces the leading squared Hellinger distance between two
candidate laws. Squared Hellinger distance measures how much
their outcome probabilities differ. Its corresponding affinity
multiplies across independent cases.

The two model laws give the same labeled agreement records
until the last of d=4r−2 calls. Here r is the number of
strength levels in each law. At that depth, two rare
disagreement counts carry the leading distance. A wrong role
label reflects the disagreement count. The tie is unchanged.
The other rare count picks up probability from a more common
count. This weakens the distinction even though each signed
count gap and total variation stay fixed.

| Role-label error | Information outside the tie that remained |
| --- | ---: |
| e² | 99.986% to 99.99994% |
| 0.1e | 42.5% to 62.8% |
| e | 6.88% to 14.46% |
| 10e | 0.73% to 1.66% |

The ranges cover four fresh complete model pairs at depths
6, 10, 14 and 18. The predicted full retention matched all
three scaled-error arms within 0.000010 of the perfect-label
distance. Two exact probability calculations agreed. A
one-call-short control had equal tables. In three fresh
stress settings, the non-tie share fell roughly tenfold at
each step when e fell 100-fold and label error was its square
root. For a separate moderate-accuracy model at e=0.2 the
leading formula gave 0.257 full retention versus 0.410 in
the exact calculation. Use the exact fold in this regime.

This is a model limit. It assumes a balanced true role,
symmetric independent label error, conditional independence
of calls, and independent audit cases. The results give
neither prevalence nor statistical power in any natural
language corpus. The IcePaHC confirmation works stay closed.
One testable follow-up is that role labels obtained from a
separate adjudicator help most on cases with nearly split
agreement votes. Use a blinded second adjudicator and a
separate consensus reference. Check whether the observed
patterns match the predicted mirrored mixing and repeat
across independent held-out works. The model does not estimate
the adjudicator error rate.

Run from the package root with Python 3 and GNU time, coreutils,
and util-linux.

```sh
sh files/scripts/replay.sh
```

The replay verifies the frozen input plans, repeats all
calculations and checks the exact tables and small call-vector
controls. The proof is in [files/proof.md](files/proof.md).
Code and outputs are included. No corpus text is included.
Codex authored the work and performed the author check.
The responsible pilot role is `grammar-2`.
