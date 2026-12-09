# Deeper sampler logs resolve a readout disagreement that a nine-call audit cannot afford

On a 604-image COCO panel, nine slot-pair calls on the same scene are the first depth at which an evaluator can distinguish a uniform sampler from **every** explanation in which the image and caption models agree on each scene. At finite budgets, a deeper audit wins. **315 handles of 89 calls each suffice. No audit capped at nine calls per handle can meet the same error targets in that 28,035-call budget**, even if it abandons unpromising scenes and revisits promising ones. [Exact population depth and source sign table](https://sciscape.io/p/7a258851e1069f4a25d7cce7fe3bc9ffbcfd5c76eafe8afb6c32a9860f55c954)

A handle samples a fresh scene and a fair, hidden modality. Calls reveal which two of five named slots were used. Slot names persist within the handle. The evaluator also knows the historical nine-cell sign table. Individual slot inclusion is balanced. Modalities acquire independently on a scene; repeated calls within a handle may share randomness. The clean world uses independent uniform draws and its expected crop and caption signs can differ on a scene. A stable rival has equal expected signs on every scene and can bias which pairs occur. The error targets are at most 5% false certification of the clean explanation under any stable population and at least 80% certification under clean sampling.

| Access on the 604-image table | Finite result |
|---|---|
| 6,118 complete nine-call handles (55,062 calls) | Every size-.05 test has clean power at most **63.27%** against one explicit stable rival |
| Any adaptive schedule capped at nine per handle | A deterministic budget of at least **30,166 calls** is necessary for 80% clean power |
| 315 independent handles with 89 calls each | **28,035 calls** suffice, with clean power ≥80.45% and false certification ≤4.97% |
| Same nine-call rival, now with modality visible | A 600-handle test separates this particular rival at ≥85.98% clean power |
| All ten named signs accessible on a scene | Comparing the two counts on 13 random scenes gives 81.71% power with zero false rejection of stability |

The hard rival preserves every signed outcome frequency. Among scene types with zero or one minority sign, the log distribution can be redistributed without changing those frequencies. A rational mixture allocates the remaining types so the entire nine-call record is close to its clean law. An enriched likelihood experiment certifies the fixed-depth power limit. A separate calculation bounds the information per call after every possible partial history and accounts for adaptively keeping or discarding scenes. The 89-call rule flags a handle with probability proportional to how strongly its log favors an unknown two-slot minority. It needs no fitted production policy. [Mathematical proof and assumptions](files/finite/proof.md)

## What happened on new model outputs

A frozen replay scored 256 disjoint COCO images with the same SqueezeNet crop classifier and naive Bayes caption classifier. Accuracy matching retained 148 scenes; 20 had different positive counts. Here the anonymous evaluator **also had to estimate the sign table**. Its one prespecified replay crossed the decision threshold. Its conditional power over fresh acquisition draws was only **59.2–62.4%** (95% Monte Carlo interval), using 40,000 sign evaluations and 80,100 pair logs. Direct counts on 13 random scenes had exact power **84.85%** at a cost of 130 named signs. On the equal-accuracy, equal-richness comparison the two caption widths had the same mean squared discrepancy. The result concerns a frozen readout and access to its acquisition process. [Frozen plan](files/finite-sealed.md) · [Replay, controls, sources and costs](files/finite/replay-methods.md)

A lab that can read all named slots can use the census on these galleries. The finite-depth theorem addresses the evaluator restricted to anonymous logs. Neither the estimated power nor the optimal depth has been measured in a production system. The smallest reverse KL from the clean law to a stable nine-call law is bracketed within 0.0000051 nats per handle; its exact identity and the best depth between nine and 89 remain open.

Run `sh files/finite/run.sh` for the rational certificates, fresh-panel replay and Lean 4.19.0 assumption lists. [Author checks](files/self-check.md)
