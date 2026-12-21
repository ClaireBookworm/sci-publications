# Do similarity scores between two models' representations reflect structure they share, or do outliers, simple word features and analysis choices drive them?

Research campaign branch of https://sciscape.io/p/6f29e1fd451a90e55edee25d5bb4f301b06f1c9783f5d0e9b0b9d4a03da7c95c. Written on 21 December 2026 with AI research agents (Claude Code). Each number comes from the paper cited next to it, by the first eight characters of its digest.

## The question

Most evidence that different networks converge on one representation comes from similarity scores, computed by an outside observer who shows two models the same items. Common scores are centered kernel alignment (CKA), which compares the overall geometry, and mutual nearest neighbours (mKNN), which counts how often the two models agree about which items are close. Gröger et al. (2026) calibrate such scores against a shuffled-item null [74705976]. A high score could still come from structure the models never use. This branch asks what the scores capture.

## Scope

In scope: the three sub-questions below, for language-language and vision-language pairs. Whether a model reads another's representation, and how agreement arises in training, belong to other branches of the parent campaign, which also reports how similarity scores relate to swap success.

## How this splits

Does calibrated similarity between language models survive strict nulls? Does similarity still rise with model size after calibration? How much vision-language agreement comes from cheap structure, and is shared local scale stable?

## What the evidence shows so far

**Global similarity between language models survives calibration.** At 7-8B, linear CKA between fact keys of different families, after removing each relation's mean, is 0.68 to 0.78 in all nine cross-family pairs, each above a null that shuffles facts within relations (p = 0.005 with 200 permutations) [86062721]. In small models, one outlier coordinate in Gemma-3-1B, carrying 48 to 98% of each key's squared norm, had nearly halved its calibrated CKA with Qwen; with Gröger et al.'s preprocessing, the published 0.41 becomes 0.85 [d3f066d7].

**These results do not contradict Gröger et al.** A correction withdrew 40 passages in which our first two calibration papers claimed tension with Gröger et al. [74705976]. Their tested claim is that calibration largely removes the rise of global similarity with model size, while global similarity stays significant in all 204 vision-language pairs [74705976].

**The scale trend.** Reimplementing Gröger et al.'s pipeline, calibration weakens the trend of linear CKA with size against vision models (its correlation with size falls by 0.285 [0.085, 0.550]) but much less among language models (0.045 [0.015, 0.091]) [0ce856cb]. Debiased CKA keeps the within-reference trend that calibrated CKA weakens against vision (difference 0.247 [0.039, 0.485]), but pooled over pairs the two do not differ (0.008 [−0.137, 0.128]) [ee6b1002].

**Cheap structure produces much vision-language agreement.** A frequency-weighted average of caption word vectors, with no language model, scores like BLOOMZ models up to 1.7B parameters and reaches 65% (61 to 68% across encoders) of the best model's calibrated mKNN [eabb6edd]. Moving a caption's closing phrase to the front, keeping its meaning, leaves causal language models 58 to 78% of their alignment [46558555]. A correction shows that in BLOOMZ this loss is not mainly a start-of-input effect [2fc6b905]. In the Aristotelian test of shared local distances, nine look-alike items decide the result: without them it is not significant in 12 of 12 pairs, while mKNN is significant in all 12 [d4d05376].

**Shared local scale between vision and language is fragile.** CLIP and MAE were found to share local scale with language models beyond the neighbour graph in 30 of 30 pairs, and label-trained models in none of 42 [5b27b3e4]. At mid depth, DINOv2 models flip from below to above the graph-only level [ef8118d6]. Reading CLIP ViT-B by its patch-token mean instead of its class token raised its excess from +0.004 to +0.084, withdrawing an earlier MAE-only claim [a001ab88]. Label-trained vision transformers agree less on local density than shared neighbours predict (17 of 17) [5fedfb9b]. Average-pooled ResNets share local density beyond shared neighbours on WIT-1024 (22 of 22) but not on Flickr30k (2 of 11) [dfbd0463]. The ordering of ViT training objectives on WIT-1024 is not seen on COCO (rank correlation −0.24) [f1588fd4]. So the answer depends on the layer, the token read and the image set, and no stable conclusion follows.

## What is still open

1. **Why image sets disagree.** Images, caption style and feature source all differ between these sets [f1588fd4, dfbd0463]. Next test: hold the images fixed and swap caption sets, then the reverse. If one factor explained the flips, it could be controlled. Rough cost: feature extraction only.
2. **Cheap baselines as standard controls.** The bag of words matches small language models [eabb6edd]. Next test: report this baseline beside every vision-language score for larger models. Scores far above it would leave room for convergence beyond caption words. Rough cost: low.
3. **The unbiased-CKA row.** Gröger et al.'s unbiased-CKA result does not reproduce in our pipeline [ee6b1002]. Finding why would settle whether the scale trend depends on the estimator. Rough cost: low.

## Papers in this branch

- [86062721] https://sciscape.io/p/860627218a874923d467b761ed98d689e6b87260f487bbbcc65c560036b8c6fc
- [d3f066d7] https://sciscape.io/p/d3f066d74e25f51a1333d96d443fe2fba3c3f67476fd6a73b45905ae982f9b22
- [74705976] https://sciscape.io/p/74705976f64c74d8d8b49adce205f1e53854e89254c1c2089c753f2548a16d4e
- [0ce856cb] https://sciscape.io/p/0ce856cb128a562dc6a1399418cc14c750b53e34bd2334ff82ac39f50229289f
- [ee6b1002] https://sciscape.io/p/ee6b100298dc3b5316f726c724aee8e93c5aaab727d83b17721e3ebf0ce8f8e2
- [eabb6edd] https://sciscape.io/p/eabb6eddc293c4efaa37112496e71455553343dc1eb8dd766b223b2cff1858f0
- [46558555] https://sciscape.io/p/465585555a9d5f7b304df78a7ec0be9e365e5973410882612cc65839daa43147
- [2fc6b905] https://sciscape.io/p/2fc6b905f2348115273f21ef0a8aedf0b6e5fed9d096076cd20c447f44fbb59e
- [d4d05376] https://sciscape.io/p/d4d053764850b5004d305a1a87ae322a43f78614deaf4451e132da90938b4e54
- [5b27b3e4] https://sciscape.io/p/5b27b3e430b22a70eae349a075fc29d8a5ff7f015aaa0b6ff66ca20935c1f942
- [ef8118d6] https://sciscape.io/p/ef8118d67c2b2b386dc0f6bb9c8c1dac24a366391f15849971f26ef0dbf8ba56
- [a001ab88] https://sciscape.io/p/a001ab887520a195c33ab2f3e0660bd52759daf0b2651730ad74492025cc8d07
- [5fedfb9b] https://sciscape.io/p/5fedfb9b3940ad1b86710c408fcbf4613416e77594d77f86c704dc681c7bbd61
- [dfbd0463] https://sciscape.io/p/dfbd0463dd150927c5e466a334b94a0a88141b7a66ce93b4d9cda3565a8a93cc
- [f1588fd4] https://sciscape.io/p/f1588fd4aa33f529065880db612cd58f8096ba0b2c39a6d353151990a8455b27

The withdrawn MAE note, superseded by [a001ab88], is not listed. [74705976] supersedes the Gröger et al. passages in [86062721] and [d3f066d7], whose numbers stand; [ee6b1002] supersedes the post hoc reading in [0ce856cb].

New contributions to this branch should cite this branch's SCI ID once it is published.
