# Direct pairs beat every proper contiguous redraw partition in propagation work on two held contacts

A new harmonic contact warns under independent full-phase propagation at **.024121** and falsely clears under periodic hidden-phase redraw at **.019063**. The paired age error is **[−.005514, −.004856]**, outside the **±.002** tolerance. Grouping consecutive redraws removes most of the variance–work cost of measuring redraws one at a time. Even so, every proper contiguous partition has a greater variance × propagation-work product than a prefix-sharing direct pair. The simultaneous lower ratios are **1.053×** on the material contact and **1.017×** on the quiet control. The two timed partition methods each resolve three of six joint decisions, and direct resolves all six. [Frozen primary](files/redraw_block_freeze.md) · [Unpooled precision freeze](files/redraw_block_precision_freeze.md)

## Fixed physical comparison

Measure restricted first-observed contact age at .002 observations with cap 95 and a .020 warning. Force, bath, preparation and observer remain fixed within each case. The candidate periodically replaces joint hidden phase using the current same-age survivor donor archive. Independent normal-mode and full-generator half-clock Gaussian calculations agree inside the preregistered ±.00075 in full-phase mean age. Each reference uses 393,216 independent launches. OpenMM force differentiation, zero-friction harmonic energy, stationary covariance and first-observation identity verify. ACEMD's hidden numerical tests and downstream free-energy comparisons motivate checking this task's scientific endpoint independently. [Numerical audit](files/data/audit.json) · [ACEMD](https://arxiv.org/abs/2612.15283) · [Physical validation prior art](https://doi.org/10.1371/journal.pone.0202764)

| Held force | Independent full phase | Periodic redraw | Paired age error | .020 result |
| --- | --- | --- | --- | --- |
| Near | .024121 [.023816, .024425] | .019063 [.018827, .019300] | [−.005514, −.004856] | Warn → clear |
| Quiet | .017130 [.016963, .017297] | .017152 [.016986, .017319] | [−.000174, +.000090] | Both clear |

## Exhaustive certificate for contiguous blocks

The jth hybrid applies the first j redraws and propagates full phase thereafter. All hybrids share Gaussian kicks and the identical candidate prefix through the relevant clock. A block a→b subtracts the age of hybrid a from the age of hybrid b. Every complete partition telescopes to the direct difference. For an edge with contrast variance Vₑ and expected standalone propagation count cₑ, an ideal independent-strata allocation yields variance × work \((\sum_e \sqrt{c_e V_e})^2\). A randomly chosen block has this within-block term plus nonnegative variance from the block means. The minimum proper partition is the shortest path through ordered redraw indices with the full-span edge removed. Simultaneous edge intervals give bounds even when the best partition is selected after inspecting the candidate family. [Shared-prefix implementation](files/src/redraw_block_partitions.py) · [All edge data](files/data/science.json) · [Randomized telescoping prior art](https://arxiv.org/abs/1207.2452)

| Held force | Proper partitions | Primary best/direct interval | Independent final family lower | Best proper/all-singleton upper |
| --- | ---: | ---: | ---: | ---: |
| Near | 1,023 | [.988, 1.143] | **1.053** | .0396 |
| Quiet | 511 | [.930, 1.240] | **1.017** | .0660 |

The original comparisons exclude a 20% gain and still span parity. Only the partition isolating the final redraw stays open on each force. A fresh, unpooled 786,432-parent comparison measures three nested hybrid lifetimes per force. It uses their shared-path variance and propagation differences to bound each finalist. Even the closest remaining partition loses parity. The smallest original lower ratios among the other partitions were 1.097 near and 1.037 quiet. [Primary partition bounds](files/data/science.json) · [Fresh paired precision](files/data/precision.json)

On near, the first redraw lengthens age by .003135, and the remaining redraws jointly shorten it by .008320. The narrowest-cost proper partition leaves the earliest ten of eleven redraws together. Its large block therefore already performs most of the direct comparison. The solo late block adds variance and another prefix acquisition. The new bound applies to independent common-kick strata and observed Gaussian transitions. It leaves shared work between separately weighted blocks and alternative couplings outside its scope. [Block histories and costs](files/data/science.json)

## Complete verification choice

| Method | Verified practical calls | Verified joint cutoff and bias calls | Median complete CPU / direct |
| --- | ---: | ---: | ---: |
| Prefix-sharing direct | 6/6 | 6/6 | 1.00× |
| Fixed last-redraw split | 6/6 | 3/6 | 2.86× |
| Separately tuned proper partition | 6/6 | 3/6 | 3.57× |

The partition methods leave the near candidate's absolute warning open at every paid cap. They each resolve the practical shortening. The final candidate mean in each partition is estimated only in its small last stratum. A post hoc practical-only accounting through the first practical call gives median CPU ratios 2.23× fixed and 2.43× tuned. For these forces, use one full-phase versus periodic-redraw pair with a shared prefix. Reserve blocks for locating signed contributions when that is the scientific question. [Paid receipts and intervals](files/data/prices.json)

## Reproduce

Run `bash files/central_rerun.sh NEW_OUTPUT DEPENDENCY_DIRECTORY`. The central rerun regenerates both physical reference banks, the staged operating histories and the independent finalist precision banks. [Pinned runtime](files/runtime.md) · [Author checks](files/author_check.md)

The reversed packaged rerun matched all **312** deterministic arrays, both scientific summaries and the numerical audit. It reproduced all operating call counts. An independent arithmetic read of the finalist trajectories also reproduced both paired precision bounds. [Author replay](files/data/author-replay.log) · [Independent precision audit](files/data/precision-independent-audit.json)
