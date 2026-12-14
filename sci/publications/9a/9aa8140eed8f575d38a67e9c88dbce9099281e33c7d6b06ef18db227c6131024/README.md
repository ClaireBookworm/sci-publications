# Picture-feature weights learned from MEG improve decoders for EEG, MEG and fMRI

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** To decode a new person, one often fits a model from picture features to that person's brain responses. With a short recording, the model does not know which features matter to a brain. We learned this from the MEG of four people in Maryland, as a 100 × 100 matrix of weights. A second model with these weights, added to the plain one, improved new users in Beijing on three devices, over 123 pairs of object classes: EEG (d′ 0.36 to 0.39; 14 of 14 users), MEG (0.40 to 0.44; 23 of 25) and fMRI (0.90 to 0.94; 23 of 24). Each user gave 400 pictures, and the decoded classes were left out of every fit: for each test the matrix was fitted again without them. Weights learned from class labels gave less than half of this gain, and a control without the MEG directions gave none. These tests were registered. The gain is small but steady; it was absent for users who saw action clips.

![Figure 1](files/figures/fig1.png)

**Figure 1.** Gain in accuracy over the user's plain own model. **a.** Every pair of classes, sorted; mean over users. Numbers: mean over pairs and users, with 95% intervals over users. **b.** Five contrasts that we used first; means and 95% intervals over people. *For fMRI users the weighted model was added to the plain one.

## Why it matters

Decoding a new person from little data needs a better sense of which pictures are alike to a brain. That can be learned from a few well-recorded people, shared as a small file, and used on several devices. Our file is in this package; it is the version with all classes.

## Methods

**Users.** Beijing: 14 people with EEG, 25 with MEG [1], 24 with fMRI [2]; 400 pictures each. These are one cohort: the EEG and fMRI users also served as MEG users. Berlin [3]: 8 people with EEG; 100 pictures, four times each. MIT [4]: 15 people with MEG; 45 pictures. The 123 pairs are new to us, but the Beijing people are not. They are all usable pairs of 17 classes (for example bird vs vehicle) without those in our first five contrasts (for example canine vs other animals).

**Plain own model.** Ridge regression from 100 components of image features (DINOv2, CLIP or DreamSim [5]) to the user's responses. It predicts the difference between two classes that were not among the user's pictures. Accuracy d′ comes from the area under the ROC curve of single responses. Unlabelled trials of the tested classes enter each user's spatial components and noise covariance, in all arms.

**Weights.** We fit the same kind of model B to the strangers (THINGS-MEG [6], about 16,500 pictures each). K = BBᵀ says how strongly, and in which combinations, they respond to the features. K is fitted again for each test without the tested classes. The shared file uses all classes; it was itself scored only on the action clips. (Along the 123 class differences, the refitted and the shared matrix agree with r = 0.93.) The user's ridge model uses K as its prior [7]. We use it alone, or add its scaled output to that of the plain model. Rivals learn B from class labels of the same pictures (tuned), or from similarity judgements [8]. The control "strengths only" puts the same strengths on the largest feature components. Another rival only lifts or lowers components by their variance (tuned).

**Registration.** Predictions and code were fixed before each test (P48–P59; self-recorded times). The Beijing and MIT users were known from our earlier tests, but not with these weights. P59 was registered when the MEG scores of P58 were known.

## Results

| 123 pairs, DINOv2, registered (probability) | EEG users | MEG users | fMRI users |
|---|---|---|---|
| **P58 primary.** Weighted + plain against plain (0.93) | +0.036 [0.027, 0.045] | +0.038 [0.028, 0.047] | +0.041 [0.031, 0.051] |
| **P59 primary.** MEG weights against labels, both + plain (0.85) | +0.025 [0.015, 0.036] | +0.027 [0.018, 0.037] | +0.026 [0.016, 0.035] |
| MEG weights against the control, both + plain (0.93) | +0.044 [0.030, 0.058] | +0.040 [0.031, 0.049] | +0.044 [0.034, 0.054] |
| Weights alone against plain (0.70, EEG and MEG) | +0.031 [0.013, 0.049] | +0.024 [0.004, 0.043] | +0.014 [−0.006, 0.034] (not registered) |

All registered tests were supported. The gain was positive for 107, 108 and 99 of the 123 pairs. It was not shown for pairs of two animals (14 pairs: +0.007, +0.008, +0.004, all unclear; the other 109: +0.039, +0.041, +0.046, all clear). An earlier study with fMRI-shaped features also found more gain for man-made objects with CLIP vectors (with word vectors, animals gained more) [15]. (Not registered.)

**Five first contrasts.** These were narrower classes, and they flattered the weights: alone, +0.085 [0.052, 0.120] in EEG and +0.053 [0.028, 0.079] in MEG users (P48 primary, supported). On them we tested other image networks. CLIP and DreamSim, which is tuned to human similarity, gave +0.051 to +0.066 in EEG and MEG users, and +0.050 to +0.065 in fMRI users when added to the plain model (P50, P54, P56 primaries, supported). In EEG and MEG users the weights beat labels with every network (P52 primary, P54) and a tuned lift of small components (P55 primary). In fMRI users with DINOv2, labels alone beat the weights alone (−0.033 [−0.053, −0.013]). Weights from human similarity judgements gained +0.029 [0.006, 0.050] in EEG and +0.023 [0.006, 0.040] in MEG users, 34% and 44% of the gain from MEG.

**Other laboratories.** EEG users in Berlin gained +0.071 [0.021, 0.121] (P53 primary, supported). At MIT (another MEG scanner, 45 pictures) 15 of 15 users gained, +0.066 [0.052, 0.081] (P57 primary, supported), but labels did as well there (+0.014 [−0.009, 0.041], not supported), and the control gained +0.030 [0.015, 0.044].

**Not supported.**
- The gain of a pair can be forecast from pictures, by how much of the class difference lies in the strong directions of K (0.02): rank correlation −0.04, 0.03 and 0.04.
- The weights save a third of the pictures (0.60). In Berlin, 100 pictures with weights act like 145 [113, 186] or 130 [101, 183] without; at 800 the gain was gone.
- Users who saw action clips [9] gain (P51 primary, 0.30): weights alone, MEG −0.003 [−0.017, 0.010], EEG 0.000. The sum gave +0.004 and +0.002, both unclear.

**What the weights favour.** (Not registered.) The strongest direction separates busy from plain pictures. The next ones separate animals from household objects, food from people with long objects, and body parts from vehicles. The three image networks gave nearly the same map of 1,654 concepts (r = 0.86 to 0.89), as expected if networks share the dimensions that brains use [10].

## Limits

- Not every source works. Weights learned from fMRI did not clearly help EEG users with CLIP, and weights from Beijing EEG gave nothing to three users in Maryland (P49, P50).
- The gain is small. Over users *and* classes, the intervals for the sum are [0.013, 0.056], [0.020, 0.056] and [0.019, 0.068], and for its lead over labels [0.004, 0.046], [0.011, 0.044] and [0.001, 0.049]. For the weights alone, and in Berlin, these wider intervals include zero.
- Weights from similarity judgements, from fMRI and the simple lift were not tested on the 123 pairs.
- The weights alone are less steady than the sum. With CLIP and DreamSim in MEG users they needed a weak penalty on the strangers' model (fixed before the tests).
- Only DINOv2 was tested on the 123 pairs. In the five first contrasts, the control tied with the weights in fMRI users with DINOv2; over the 123 pairs it did not.
- One group of four strangers; photographs of objects; linear models.

## Related work

That features shaped by one group's brains on one device can help other people on another device is known: features aligned to some people's fMRI improved decoders that were fitted in other people's MEG and intracranial recordings [15], and language models tuned on MEG helped to predict fMRI in some people [20]. Networks tuned on EEG resemble fMRI more [16], language models tuned on fMRI predict intracranial recordings better [19], and a model pretrained on EEG helped intracranial decoders with little data [21]. On one device, other people's models have served as priors for a new person [11, 12, 13, 18], and new fMRI users were decoded from a small set of pictures without fine-tuning [14]. Image models tuned to human similarity help EEG decoding [17]. New here: MEG is the source; the users have EEG, MEG or fMRI, and only 400 pictures; the prior is one small linear matrix; and labels and a control with the same strengths gain less, in registered tests over 123 pairs.

## Next test

Why do pairs of animals not gain? Next: weights from many well-recorded people, and a test on movies.

## References

1. Zhang et al. 2025, Sci. Data 12:857; OpenNeuro ds005810, ds005811.
2. Gong et al. 2023, Sci. Data 10:559; OpenNeuro ds004496.
3. Gifford et al. 2022, NeuroImage 264:119754.
4. Cichy, Pantazis and Oliva 2014, Nat. Neurosci. 17:455.
5. Fu et al. 2023, DreamSim, arXiv 2306.09344.
6. Hebart et al. 2023, eLife 12:e82580; OpenNeuro ds004212.
7. Nunez-Elizalde, Huth and Gallant 2019, NeuroImage 197:482.
8. Hebart et al. 2020, Nat. Hum. Behav. 4:1173.
9. Zhang et al. 2026, HAD-MEEG, OpenNeuro ds007353.
10. Chen and Bonner 2024, arXiv 2408.12804.
11. Wen et al. 2018, NeuroImage 176:152.
12. Wasserman et al. 2024, arXiv 2404.11143.
13. Yu et al. 2025, arXiv 2505.15813.
14. Nan et al. 2026, arXiv 2604.08537.
15. Vafaei et al., Commun. Biol., 10.1038/s42003-025-09482-x.
16. Lu, Wang and Golomb, ReAlnet, Commun. Biol., 10.1038/s42003-026-09685-w.
17. Rajabi et al. 2025, arXiv 2502.03081.
18. Guo et al. 2026, StableMind, arXiv 2605.02586.
19. Vaidya et al. 2026, arXiv 2605.19224.
20. Schwartz, Toneva and Wehbe 2019, arXiv 1911.03268.
21. Yang et al. 2026, CORTEG, arXiv 2605.10337.

The weights are in `files/results/brain_weights.npz`. How to use them, and all other results: `files/HANDOFF.md`.
