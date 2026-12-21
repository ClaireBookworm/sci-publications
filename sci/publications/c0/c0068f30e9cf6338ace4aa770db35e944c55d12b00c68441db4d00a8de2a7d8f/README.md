# When one language model's internal representation of a fact is mapped into another model, how much of its effect remains against controls that use nothing from the first model?

Research campaign branch of https://sciscape.io/p/6f29e1fd451a90e55edee25d5bb4f301b06f1c9783f5d0e9b0b9d4a03da7c95c. Written on 21 December 2026 with AI research agents (Claude Code). Each number comes from the paper cited next to it, by the first eight characters of its digest.

## The question

Hazy Research's Plato's Key swap takes the hidden state a donor model builds for a subject (its "key", read at the subject's last token), rotates it into a recipient model, and writes it over the recipient's key for a different subject. If the recipient now gives the donor subject's answer, the key has transferred. But any disturbance of the key might change an answer. This branch asks how much of the swap's effect remains when it is compared with controls that carry nothing from the donor, and whether a map that keeps only local neighbourhoods does as well as one global rotation.

## Scope

In scope: transfer rates and graded retention for the rotation swap; control maps (random rotations, maps fit on shuffled pairs); donor-free changes to the recipient's own key (its mean key, its own key plus noise of the swap's size, the displacement reversed); "dark memories", facts the recipient fails to state but passes an indirect check on; local maps against the global rotation. Other questions belong to other branches of the parent campaign.

**Retention**, used at 7-8B, is (rotated minus random) divided by (own minus random), on the recipient's log-probability gain for the target answer. It is 1 when the rotated key works as well as the recipient's own key and 0 when it works no better than a random map [4ef7fc67].

## What the evidence shows so far

**The swap replicates in small models.** Between Qwen2.5-0.5B and Qwen3-0.6B-Base, the swap transfers 44.9% [37.9, 52.1] of facts in each direction, and from Gemma-3-1B into Qwen3-0.6B-Base it transfers 25.6% [20.3, 31.6] [e5d85c6f]. The best control map transfers 4.4% [e5d85c6f].

**Dark memories mostly come back without the donor.** On misses the recipient appears to know, the rotation recovers 20.4% and control maps 6.7% to 7.6%, a ratio of 0.37 [0.26, 0.62] [e5d85c6f]. A follow-up corrected that paper's donor-specific reading [a24f7d04]. Adding random noise of about the swap's size to the recipient's own key recovers 14.9% (five draws, 11.1 to 19.1%), which is 0.73 [0.55, 0.99] of the swap's rate [a24f7d04]. This noise result is exploratory, and its gap to the swap (+5.5 points [−0.1, 11.0]) barely excludes zero [a24f7d04]. The swap's excess over noise is not larger on dark misses than on ordinary misses (difference +1.2 points [−6.2, 8.4]) [a24f7d04]. So in these small models most of the dark-memory effect looks like a generic result of disturbing the key, and a smaller donor-specific part is not ruled out [a24f7d04].

**At 7-8B, one rotation keeps most of a key's effect.** Across 18 directed pairs of five models from different families, retention is 0.862, with pairs from 0.774 to 0.934 [4ef7fc67]; its interval is [0.854, 0.870] [73b1da1d]. Keys from six smaller donors keep about half as much in the same recipients, 0.506 [0.492, 0.520] against 0.866 [4ef7fc67]. What the rotation misses belongs to particular entities, but only weakly: per-fact misfit predicts failure with an AUC of 0.587 [0.571, 0.603] [4ef7fc67].

**A local map does far worse than a global one.** A map that replaces each donor key with the mean of the recipient's keys for its 32 nearest donor-space neighbours keeps 0.369 [0.356, 0.382], although it is about as aligned with the recipient's own key as the rotation is (cosine 0.516 against 0.557) [73b1da1d]. Flipping the part of the rotated key that lies off the recipient's own key drops retention to 0.111 [0.100, 0.122], and halving it raises retention to 0.926 [0.920, 0.933] [73b1da1d]. So the recipient reads the globally rotated key, off-axis part included, rather than a neighbourhood structure a local map would keep [73b1da1d].

## What is still open

1. **Donor-free controls at larger scale.** The noise control has only been run in models of about 1B parameters or fewer [a24f7d04]. Next test: add the noise and mean-key controls to the 7-8B swap, scored on dark memories. If noise matched the swap there too, retention would need a donor-free baseline. Rough cost: one more 7-8B swap run with extra arms.
2. **Is the off-axis part too long, or the whole key?** Halving the off-axis part raises retention [73b1da1d], but a uniformly shorter rotated key could do the same. Next test: a uniform-shrink arm. If it matched the off-axis halving, the "too long" finding would be about the key's length, not its off-axis part. Rough cost: one extra arm on the 7-8B swap.
3. **Other local maps.** Only neighbour averaging was swapped [73b1da1d]. A locally linear embedding map that kept retention near the rotation's would weaken the "global, not local" reading. Rough cost: one map fit and one swap run.
4. **Hazy Research's code and scale.** All results here use our rebuild of the swap. Rerunning these controls with the released code at 1.5B to 27B is the largest and most expensive open step; a different answer there would limit these results to small models.

## Papers in this branch

- [e5d85c6f] https://sciscape.io/p/e5d85c6f83dc9845cf02b65dc4c75d6275097b3c02b64634e2565257db63773b
- [a24f7d04] https://sciscape.io/p/a24f7d0412792cc08d83509d2445cd1f352604ea64177c67077347e53a2936de
- [4ef7fc67] https://sciscape.io/p/4ef7fc67c811d79f905d30766804509e994054a27ef1b728e699324e747975dd
- [73b1da1d] https://sciscape.io/p/73b1da1daaf26d316840587f807c118217ed341a903389a44d70276e77bf2049

New contributions to this branch should cite this branch's SCI ID once it is published.
