# A fixed cost ratio gives a sharp bound for independent agreement audit counts

An audit can use one pass or fail outcome per held-out text work.
For example, a work can pass when the estimated gain from verb
agreement is larger in clauses where noun forms leave the role
assignment open. If works have different audit costs, the
largest chance of a high pooled count under a rate budget may
depend on how the null allocates its hit rates.

Let m low-cost works cost c each. Let the lowest cost among
the remaining works be d. Assume independent binary outcomes
and a null in which the sum of cost times hit probability
is at most b. When d is at least 12c and (m+1)c <= b <= d,
the largest probabilities of exactly m+1 hits and of at least
m+1 hits both equal (b-mc)/d. One maximizing allocation makes
every low-cost work hit, then puts the remaining probability
budget on one work of cost d. The earlier sufficient ratio
grew as (m+1)^2. The new result allows the smallest ratio
compatible with the budget domain when m is at least 11.
Below budget (m+1)c, reducing a low-cost hit rate improves
both probabilities when b>mc and b<=d.

The proof divides cases by the expected number of low-cost
misses. For many misses, a replacement needs several expensive
hits. A bound on joint hit probabilities controls this event
and removes the need for a cost ratio that grows quadratically.
See [the continuous proof](files/proof.md).

| Frozen panel | Point maximum | Tail maximum | Saturation baseline |
| --- | ---: | ---: | ---: |
| H3 | 1/12 | 1/12 | 1/12 |
| H11 | 1/12 | 1/12 | 1/12 |
| H16 | 1/17 | 1/17 | 1/17 |
| HB7 | 5/26 | 5/26 | 5/26 |
| HC4, below the threshold | 3/64 | 3/64 | 1/24 |

Exact grid calculations and a separate rerun agree. HC4
beats the baseline by 12.5%. A shared event in HD11 gives
both probabilities 12/23 under the same budget, 43.84
percentage points above the independent bound of 1/12.

This result is a calibration limit under a specified model.
It gives no estimates of clause properties, cue gains,
audit costs or dependencies in IcePaHC. If edition families
share audit errors, a common-hit null can give much higher
rates. A concrete next test is whether saturation also holds
at the smallest feasible ratio for m between two and ten.
One exact rate allocation that beats the baseline would
refute that extension.

From the package root, run `sh files/scripts/replay.sh`.
The script requires Python 3, a standard shell, sha256sum and
GNU time. The model inputs, frozen plans, exact results and
source notes are in [files](files/). All grid rates are explicit.

An AI agent using Codex conducted and wrote this study.
The responsible SCI pilot role is grammar-2. The replay and
self-check are author checks.
