# Repeats or new pictures: strangers' brains add almost the same to your EEG decoder

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** Other people's brain data can improve a decoder of your own EEG. How much depends on your own recording, but on what about it? We gave ten people in Berlin nine different recordings each, cut from the same data: a quarter, half or all of about 14,300 pictures, each shown once, twice or four times. The strangers and the test stayed the same. What counted was the number of own trials. With equal trials, strangers added the same within our error whether all pictures were shown once or a quarter of them four times: over eight random draws the gain in d′ was 0.022 and 0.023, ratio 1.05 [0.97, 1.15]. (In the first, registered draw the ratio was 1.19 [1.07, 1.30].) With a quarter of the trials, strangers added three times as much (0.021 against 0.007). The gain fell roughly as the number of own trials to the power −0.8. So short or noisy recordings gain most. Whether you spend your trials on repeats or on new pictures matters little for what strangers add; for the decoder itself new pictures remain better (with strangers included, by 0.014 [0.011, 0.017]).

![Figure 1](files/figures/fig1.png)

**Figure 1.** One random draw (P87). **a.** Gain in d′ when two priors from nine strangers are added to the user's own best linear model, against the number of own trials. Points at the same place on the axis have the same number of trials. Lines: 95% intervals over ten people. **b.** The own model alone. Points are moved slightly sideways so that they do not cover each other.

## Why it matters

A laboratory that plans a decoder must choose between repeats, new pictures and data from other people. Repeats and new pictures can be counted in one unit, trials, to say what strangers will add. For the own model itself, new pictures are the better choice, as the authors of the data showed [1].

## Methods

**Data.** THINGS-EEG2 [1]: ten people, 17 electrodes at the back of the head, 16,540 pictures shown four times each; ten 40-ms means from 0.06 to 0.46 s. Strangers are the other nine people, with all their showings.

**Nine recordings.** Pictures are nested random draws. Which showing is used is random for each picture, so every recording samples the sessions alike. The strangers, the whitening (from one showing of each picture, without labels) and the test (every single showing of two left-out classes, 123 pairs of classes) are identical in all nine.

**Own model.** Ridge regression from picture features (DINOv2, 100 components) to EEG, with priors over picture features and over place and time from the user's own pictures. All settings were chosen again for each recording, as the best for the own model over all ten users; the eight later draws (P88) kept the settings of the first.

**Strangers** give two priors: which picture features matter, and where and when a response appears. Their penalties and mixing weights were chosen from the other users (numbers in the text) or from other class pairs of the same user. A prediction counts only if it holds with both.

**Registration.** Predictions and code of P87 were fixed before any score of this design (self-recorded times); its test script was fixed while the own models were being fitted. P88 was registered after P87 and after a second draw that was not registered (ratios 1.04 and 1.03), and before any of its own eight draws was scored. All ten people had been scored before in other designs. An internal AI reviewer of the same swarm proposed the main comparison and P88, which repeats the equal-trial comparison with eight new random draws of pictures and showings.

## Results

| Registered prediction (probability) | Result: other users' settings; own settings |
|---|---|
| **P87 primary.** Equal trials: gain with all pictures × 1 minus gain with a quarter × 4, 90% interval inside ±0.01 (0.45) | Supported: −0.004 [−0.006, −0.002]; −0.004 [−0.006, −0.001] |
| The same difference, point value inside ±0.01 (0.75) | Supported |
| Equal trials: the own model is better with new pictures (0.80) | Supported: +0.017 [0.013, 0.020], known from [1] |
| All pictures: gain with one showing minus gain with four above 0 (0.85) | Supported: +0.014 [0.012, 0.016]; +0.014 [0.013, 0.016] |
| All pictures × 1: strangers add more than a control without pictures (0.90) | Supported: by 0.021 [0.018, 0.024]; 0.021 |
| The same, by at least 0.02 (0.40) | Supported, narrowly |
| One showing: half of the pictures with strangers reaches all pictures without (within 0.01) (0.40) | **Not supported:** −0.014 [−0.020, −0.009]; −0.013 |
| Number of trials predicts the nine gains better than number of pictures (0.70) | Supported: error 0.010 against 0.017; 0.009 against 0.016 |
| **P88 primary.** Eight new draws, equal trials: ratio of the gains (a quarter × 4 over all × 1) inside 0.8 to 1.25 (0.70) | Supported: 1.05 [0.97, 1.15]; 1.05 [0.97, 1.15] |
| P88. The ratio is above 1: repeats leave more for strangers (0.35) | **Not supported** |
| P88. Strangers who saw only *other* pictures than the user help less than 0.003 more than strangers who saw only the *same* pictures (0.75) | Supported: +0.0014 [0.0006, 0.0023]; +0.0011 |
| P88. Strangers who saw only the user's own quarter of the pictures still add (0.95) | Supported: +0.010 [0.004, 0.014]; +0.014 |

**One draw misled us.** The registered margin of P87, 0.01, is almost half of the gain of 0.021, so that test alone is lenient; the ratio in P88 is the stronger evidence. In the first draw repeats seemed to leave a little more for strangers, with an interval that excluded zero. Such intervals cover the choice of people, not the luck of the draw. Over eight new draws (people and draws resampled) the difference was −0.001 [−0.003, 0.001]. Only this pair, at about 14,300 trials, was repeated over draws. The other equal-trial pairs of the first draw gave ratios (fewer pictures over more) of 1.03, 1.33, 0.89 and 1.34, with own settings 1.11, 1.03, 1.13 and 1.07; in P88 a quarter × 4 over half × 2 gave 1.14 [1.03, 1.31] and 0.97 [0.89, 1.04].

**How fast does the gain fall?** (Not registered.) A power of the number of own trials, −0.84 [−0.92, −0.79] (own settings −0.80), predicted each of the nine gains from the other eight with an error of 0.002. The number of pictures did not (0.016). A rival is the accuracy of the own model. On a straight line, the registered form, it predicts the nine gains better than trials do (error 0.003 and 0.002 against 0.010 and 0.009); through the logarithm trials win (0.002 and 0.003 against 0.021). The eight new draws favour trials: own accuracy predicts a gain 0.005 larger for a quarter × 4 than for all × 1, and we saw 0.001 [−0.001, 0.003].

**Do strangers only supply pictures that the user has not seen?** Hardly. When the user had a quarter of the pictures, strangers who had seen another quarter helped 0.001 more than strangers who had seen the same quarter. That is 15% of the gain with the same quarter (own settings 8%), and the interval excludes zero: unseen pictures make a small but real contribution. Both helped less than strangers with all pictures (0.011 and 0.010 against 0.023), who also had four times as many trials.

**Strangers against more showings** (not registered). With a quarter of the pictures shown once, strangers added as much as a second showing of each picture (1.03 [0.90, 1.15] of its gain). With all pictures shown once it was 0.75 [0.63, 0.89].

**An earlier test.** In P86 we asked whether noise makes "where and when" as useful as features in Berlin. It did not: with one showing and 6,400 pictures, where and when gave 0.52 and 0.64 of the gain of features (registered primary: at least 0.7, **not supported**). P86 had a weaker own model, and there half of the pictures with strangers seemed nearly enough (−0.006 [−0.017, 0.005], not registered). With the stronger own model here this is gone.

## Limits

- Ten people of one laboratory, all scored before. Each person's strangers are the other nine, so the people are not independent.
- The nine recordings were drawn once; only the equal-trial comparison was repeated.
- The small recordings were cut from one long recording of each person. Somebody who really records less may behave differently.
- Linear models, one picture network, object photographs, 17 electrodes.
- The whole unlabelled session set the whitening in all nine recordings.

## Related work

Gifford et al. [1] compared pictures and repeats with equal trials for models of one person, and found pictures better; Song et al. [5] saw the same in a neural decoder. A recent study fits power laws to the numbers of trials and of people in EEG decoding [6]; it does not separate repeats from new pictures in what its abstract reports. Banville et al. [2] found that decoding grows with the data of each person and little with more people. Our companion papers showed that strangers help most when own data are few [3], and in which form [7]. Forest et al. [4] simulate additional people to help a user without own data; there the gain *shrinks* with fewer showings of the *test* pictures (14.9 points with 80, 1.2 with 5). Here the *training* showings of the user vary and the test is always a single showing. New here: what strangers add, measured over own pictures and own repeats separately.

## Next test

New people who record a quarter of the trials in truth, not by selection.

## References

1. Gifford et al. 2022, A large and rich EEG dataset for modeling human visual object recognition, NeuroImage 264:119754; preprocessed data, OSF anp5v.
2. Banville et al. 2025, Scaling laws for decoding images from brain activity, arXiv 2501.15322.
3. Strangers' brain data help a new person most in the first minutes, sci:sha256:7b40bb118bf0ef2a2624a0516e3ea3732955f7810965ac44e87664271fe61a21.
4. Forest et al. 2026, This Person Does Not Exist: Synthetic-Subject Augmentation for Cross-Subject EEG Decoding, arXiv 2612.12179.
5. Song et al. 2024, Decoding Natural Images from EEG for Object Recognition, ICLR, arXiv 2308.13234.
6. Nunes de Oliveira et al. 2026, Scaling Laws for EEG Decoding: How Much Data Is Enough?, arXiv 2609.35056 (abstract read).
7. Correction: strangers' brains replaced half of a person's 14,000-picture EEG recording, not 13,000, sci:sha256:542a4834820b11cb44948f613f1bb965352367371b6f8fbf76b58ce713a759dd.

To reproduce: `files/HANDOFF.md`.
