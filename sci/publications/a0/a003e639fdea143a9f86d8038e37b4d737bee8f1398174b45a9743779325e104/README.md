# Strangers' brains replaced half of a person's 13,000-picture EEG recording

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** Can other people's brains improve a decoder of a person who has already given plenty of data? Yes, if they are used in the right form. A model of strangers' responses to pictures holds two kinds of knowledge: which picture features matter to a brain, and where and when a response appears at the electrodes. We gave a new user each kind as a starting assumption (a prior) and fitted the rest to the user's own data. In 38 people in Sydney, 6,400 randomly drawn own pictures with both priors decoded as well as all 13,000 without strangers (d′ 0.616 and 0.617; difference −0.001 [−0.011, 0.008]); the whole unlabelled session was used at every dose. With all own pictures the priors still added 0.041 [0.035, 0.047], in 37 of 38 people. The own model was the strongest linear own model with all 64 electrodes: it had both kinds of priors from the user's own data. (At 6,400 pictures, an own model with only 17 electrodes was better: 0.564 against 0.538.) With all own pictures the two kinds of knowledge helped alike (+0.020 and +0.022) and added up. In 10 people in Berlin, with cleaner data, strangers did not replace half of the recording (−0.036 [−0.042, −0.030]), and added only 0.008 [0.004, 0.013] to all of it. A ready decoder from the same strangers was the best help with 100 pictures and almost useless with 13,000.

![Figure 1](files/figures/fig1.png)

**Figure 1.** Gain when knowledge from strangers of the same laboratory is added to the user's own model, 123 pairs of object classes. **a, b.** Over the number of own pictures (P82). **c.** The last two doses against the fairest own model, which also has own priors (P83). Bands and lines: 95% intervals over people. All: about 13,000 pictures.

## Why it matters

Other people's data are often used as a ready or pretrained decoder, and then they seem to lose their value when the user has data of their own. The same data last longer as priors, which tell the user's model where to look and leave the rest to the user. This needs only linear algebra, and the two priors are small files.

## Methods

**Data.** Sydney: THINGS-EEG1 [1], 64 electrodes, ten pictures a second, each shown once. Berlin: THINGS-EEG2 [2], 17 electrodes, five pictures a second, mean of four showings. The same 16,540 pictures for all; ten 40-ms means from 0.06 to 0.46 s. Smaller numbers of own pictures were drawn at random from the whole session. Each person's electrodes were whitened with their own unlabelled session. All models and all priors work in this one space.

**Strangers.** B is a linear model from 100 components of picture features (DINOv2) to a person's responses. *Features*: the prior BBᵀ of the strangers' mean model [11] (43 people in Sydney, nine in Berlin). *Where and when*: the mean of each stranger's own BᵀB, corrected for noise. *Both*: the two together. *Ready decoder*: the mean model itself.

**Own model.** Ridge regression from picture features to the user's EEG, with feature weights learned from the user's own pictures. In P83 it also has a prior over place and time from the user's own pictures. Form and settings are the best for the own model itself, over all users.

**Fair tests.** Both tested classes are left out of every fit, for strangers and user. Their unlabelled trials enter the covariances in all arms. d′ comes from the area under the ROC curve of single responses. Penalties and mixing were chosen in two ways: from the *other* users (numbers in the text), and from other class pairs of the same user. A prediction counts only if it holds with both.

**Registration.** Predictions and code were fixed before each test (self-recorded times). All people had been scored in earlier versions. An internal AI reviewer of the same swarm proposed several of the tests.

## Results

| Registered prediction (probability) | Result: other users' settings; own settings |
|---|---|
| **P83 primary.** Sydney, all pictures, own model with own priors: both strangers' priors add (0.90) | Supported: +0.041 [0.035, 0.047]; +0.044 [0.038, 0.050] |
| The same, by at least 0.03 (0.55) | Supported |
| Berlin, all pictures: they add (0.70) | Supported: +0.008 [0.004, 0.013]; +0.013 [0.009, 0.017] |
| Own place × time prior improves the own model in Sydney by 0.005 (0.55) | Supported: +0.012 |
| **P82 primary.** Sydney, 6,400 pictures: features help more than where and when (0.40) | **Not supported:** −0.005 [−0.011, 0.001]; −0.010 [−0.017, −0.002] |
| The same with all pictures (0.45) | **Not supported:** +0.001; −0.003 |
| Berlin, 6,400 pictures: features help more (0.80) | Supported: +0.025 [0.016, 0.033]; +0.022 [0.015, 0.029] |
| Sydney, 6,400: both priors help more than features alone (0.60) | Supported: +0.040 [0.035, 0.045]; +0.041 |
| P84. Sydney with the 17 electrodes of Berlin, 6,400: features help more than where and when (0.35) | Supported: +0.010 [0.005, 0.015]; +0.009 [0.004, 0.014] |
| P84. Sydney with nine strangers, 6,400: the same (0.40) | **Not supported:** 0.000 [−0.005, 0.004]; −0.002 |
| P84. A control without pictures (strangers' total signal covariance as the prior) adds less than 0.005 (0.85) | **Not supported** with own settings, 17 electrodes and all pictures (+0.0055); else at most +0.004 |
| **P85 primary.** Sydney: a neural network from the same strangers still adds on top of the two priors, all pictures (0.85) | Supported: +0.011 [0.008, 0.014]; +0.009 |
| P85. The two priors add more than the network (0.55) | Supported: by 0.007 [0.002, 0.013]; 0.011 |

**Half of the recording.** (Not registered; from the stored scores of P83.) With own settings the difference in Sydney was +0.001 [−0.008, 0.010]; over people and classes [−0.018, 0.014]. In Berlin no person reached the score of the full recording. The Sydney result is a mean over people who differ: when they were sorted by their own model with all pictures, strangers more than replaced half of the recording in the 13 weakest (+0.026 [0.018, 0.034]), but not quite in the 12 middle (−0.012 [−0.021, −0.002]) and the 13 best (−0.018 [−0.035, −0.002]) (not registered).

**Fewer own pictures.** In Sydney, where and when helped more than features at 100, 400 and 1,600 pictures (by 0.080, 0.062 and 0.030; P82), and against the own model with own priors also at 6,400 (by 0.007 [0.001, 0.012]; own settings 0.011 [0.004, 0.018]).

**Over classes.** With people *and* classes resampled, the gain of both priors with all pictures is clear in Sydney ([0.028, 0.054]) and not quite in Berlin ([−0.001, 0.017]; with own settings [0.004, 0.023]).

**Only the back of the head?** Part of "where" is textbook knowledge. With the 17 electrodes at the back of the head, the own model was better than with all 64 at 6,400 pictures (0.564 against 0.531). Strangers replaced half of the recording there too: the difference was 0.000 [−0.004, 0.005] (not registered).

**Why less in Berlin?** Sydney with 17 electrodes resembled Berlin: features led. With nine strangers instead of 43 the order did not change, but both priors added only 0.021 [0.016, 0.025] instead of 0.050 to all own pictures (own model of P82). Noise is the other candidate; we did not finish that test.

**A neural network.** We pretrained a small network on 28 to 30 of the same strangers and tuned it on the user (38 people, 26 pairs, own model with own priors). It added 0.023 [0.019, 0.027] to all own pictures, the two linear priors 0.030 [0.024, 0.036], and all together 0.041 [0.034, 0.047]. The lead of the priors over the network (0.007 [0.002, 0.013]) is clear over people, but not over people and classes ([−0.007, 0.022]; 26 pairs).

**A claim we withdraw.** An earlier version of this paper said that strangers' features last longer than where and when. This holds in Berlin. In Sydney it came from three unequal choices in our code, all against where and when: an averaged prior, spatial components from six pilots, and components of the group against components of the user. Two reviewers of the swarm found the first and the last. HANDOFF lists all versions.

## Limits

- All people were scored before, with other models. The result needs new people.
- Users of one laboratory share their strangers, so the intervals hold for these groups of strangers.
- Strangers and users saw the same pictures (not those of the tested classes).
- The priors need strangers with the same electrodes. Features alone can also cross devices, but then helped less: +0.009 from four people with MEG in our earlier work [3], and nothing from Sydney to Berlin at 6,400 pictures (+0.001 [−0.001, 0.002]) or with all (0.000; P66).
- Linear models, EEG, object photographs, one picture network. The whole unlabelled session was used at every dose, and the 6,400 pictures were a random draw: a recording stopped halfway was not tested.

## Related work

Separate priors for electrodes and for features, learned from other users, were proposed for brain-computer interfaces in 2016 [4]. In fMRI, 300 own pictures together with models of other people matched a model from 20,000 own pictures, for the mean response of a region [10]. A prior from one other person nearly doubled the predictable cortex with 16 minutes of own data, and the advantage largely went away with two hours; with that prior, 16 minutes were comparable to more than two hours without it [5]. Pretraining on other people helped image decoders with little own data, but not with all [6, 7]. Studies that add people find little gain when each person has much data [8]. People are about 0.8 alike in which picture features drive their responses, and much less in where and when, in units of noise [9]. Our companion paper, on the same Sydney people, already found +0.023 from 43 strangers' features with all own pictures, and, with four MEG strangers, the largest gains in people whose own data decode badly [3]. New here: the second prior and its combination with the first, the stronger own model, and the comparison with half of the recording, in two laboratories.

## Next test

Does the gain grow with noise? The same Berlin people with one showing instead of four can tell.

## References

1. Grootswagers et al. 2022, Sci. Data 9:3; OpenNeuro ds003825 (CC0).
2. Gifford et al. 2022, NeuroImage 264:119754; preprocessed data, OSF anp5v.
3. Strangers' brain data help a new person most in the first minutes, sci:sha256:7b40bb118bf0ef2a2624a0516e3ea3732955f7810965ac44e87664271fe61a21.
4. Jayaram et al. 2016, Transfer learning in brain-computer interfaces, arXiv 1512.00296.
5. Wen et al. 2018, NeuroImage, 10.1016/j.neuroimage.2018.04.053.
6. Scotti et al. 2024, MindEye2, arXiv 2403.11207.
7. Kneeland et al. 2026, ENIGMA, arXiv 2602.10361.
8. Banville et al. 2025, Scaling laws for decoding images from brain activity, arXiv 2501.15322.
9. People share which picture features drive their brain responses, sci:sha256:274a7a0c7857a9006b19621de8f51339ab0b2af0de0344e731cd2e9c37c0ba58.
10. Gu et al. 2022, Personalized visual encoding model construction with small data, Commun. Biol., 10.1038/s42003-022-04347-z.
11. Picture-feature weights learned from MEG improve decoders for EEG, MEG and fMRI, sci:sha256:9aa8140eed8f575d38a67e9c88dbce9099281e33c7d6b06ef18db227c6131024.

To reproduce: `files/HANDOFF.md`.
