# Strangers' picture-to-brain models cross devices and laboratories

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** Can a brain decoder for a new person be built from strangers who were recorded with another device, in another country? Yes. We took a picture-to-brain model of four people with MEG in Maryland and fitted one spatial matrix per user in Beijing, from 400 pictures. Over 123 pairs of object classes, all left out of every fit, it decoded the EEG of 14 users (d′ 0.28) and the MEG of 25 users (0.31). This is three quarters of what the same 400 pictures gave without any stranger (0.36 and 0.40). It is 1.7 to 2 times a control that replaces the strangers' link to picture features (0.14 and 0.18), and better than it in every user (comparison not registered on these pairs). But crossing over is not the same as helping: added to the user's own pictures, the strangers' model gave at most +0.03, and the registered primary test of this gain failed (EEG users, 400 pictures: +0.01 [−0.02, 0.03]).

![Figure 1](files/figures/fig1.png)

**Figure 1.** Accuracy over 123 pairs of classes; strangers have MEG in Maryland, users are in Beijing. **a.** 400 pictures, with 95% intervals over users. Control: the strangers' model with its link to picture features replaced. Both: own + strangers with equal weight. **b, c.** Against the number of pictures; "both" uses a weight that was chosen on five pilot people. Numbers: gain of both over own; "n.s.": interval includes zero.

## Why it matters

Models for many devices are often justified by the hope that other people's data will help a new user. Here, with linear decoders, they carry over well, but the user's own 400 pictures are worth more, and strangers improve them only a little.

## Methods

**Data.** Beijing: Natural Object Dataset [1], 25 people with MEG, 14 of them also with EEG. Maryland: THINGS-MEG [2], four people, about 16,500 usable pictures each. The pictures differ; WordNet links the classes. The 123 pairs are all usable pairs of 17 classes without those in five narrower contrasts that we used first (for example canine vs other animals).

**Strangers' model.** Ridge regression from picture features (DINOv2) to the strangers' responses, without any picture of the two tested classes. It predicts how they would respond to each picture that the user saw, and the difference between the two classes. For each pair the model is fitted again. Accuracy d′ comes from the area under the ROC curve of single responses.

**Matrix.** A matrix over space (60 MEG components to 40 EEG or 60 MEG components) maps the predictions to the user's responses to 400 pictures of other classes (0.06–0.46 s). The class difference passes through it. The tested classes enter no fit, but their trials, without labels, enter the spatial components and the noise covariance.

**Own pictures.** The same kind of model, fitted on the user's 400 responses alone. "Own + strangers" adds both decoders, each scaled to unit variance, with equal weight (P60) or with a weight from 0.25 to 1 that was chosen on five pilot people for each device and dose (P62).

**Control.** Only the picture side of the strangers' model is replaced, by the largest components of the picture features. Its spectrum and its patterns in space and time stay, so it is not fully free of the strangers' brains.

**Two versions.** "Model" is the method above. "Measured" passes the strangers' real responses to the tested classes through the matrix; here the strangers, not the user, have seen these classes.

**Registration.** Predictions and code were fixed before each test (P38–P47, P60, P62; self-recorded times). The Beijing users were known from earlier tests.

## Results

| Registered prediction (probability) | Version | Result [95% interval] |
|---|---|---|
| **P60 primary.** 123 pairs, 400 pictures, equal weight, EEG users: strangers improve own pictures (0.90) | model | **Not supported:** +0.009 [−0.015, 0.030], 9/14 |
| The same, MEG users (0.45) | model | Supported: +0.023 [0.004, 0.042], 18/25 |
| The same with the tuned weight, EEG users (P62, 0.75) | model | **Not supported:** +0.015 [−0.004, 0.033], 10/14 |
| Strangers beat the control, both added to own pictures (P60, 0.95) | model | Supported: +0.080 [0.064, 0.095], 14/14; +0.081 [0.064, 0.097], 25/25 |
| **P62 primary.** The same strangers used as feature weights [16] beat this model alone, 50 to 400 pictures (0.90) | model | **Not supported:** clear at 100 to 400 pictures (+0.03 to +0.12), not at 50 |
| **P45 primary.** Five first contrasts, EEG users: gain of at least 0.04 (0.75) | model | Supported: +0.042 [0.023, 0.062] |
| The same, MEG users (0.85) | model | Supported: +0.056 [0.038, 0.074] |
| **P40 primary.** EEG strangers (Beijing) + matrix beat MEG strangers without it, three MEG users in Maryland, all pictures (0.75) | measured | Supported: d′ 0.42 against 0.11 |
| There, with all pictures, the control reaches at least 80% of the strangers (P42, 0.75) | measured | Supported: 0.42 and 0.42 |
| **P41 primary.** EEG strangers decode 15 users of another scanner type [3] at MIT, 45 pictures (0.80) | measured | Supported: +0.113 [0.086, 0.144] over shuffled matrices, 15/15 |
| There, EEG strangers beat the control (0.35) | measured | **Not supported:** +0.039 [−0.021, 0.103], 8/15 |
| There, strangers improve own pictures (0.35) | model | **Not supported:** +0.004 [−0.022, 0.030] |

**The model alone.** (Not registered on the 123 pairs.) It beat the control alone by +0.138 [0.110, 0.165] in EEG (14/14) and +0.132 [0.106, 0.158] in MEG users (25/25), also over users *and* classes ([0.077, 0.199], [0.085, 0.182]) and for pairs of two animals (+0.09 in both). On the five first contrasts, where this was registered for EEG users, it was +0.086 [0.058, 0.114].

**With many pictures.** (Three users in Maryland.) With 400 pictures, measured EEG strangers gave 0.32 and the control 0.11, clear in all three. With our first settings the control caught up at 16,000 pictures (both 0.42; we had registered this). With a stronger penalty and components fitted to these users and pictures it never did: the model's lead over the control was +0.13 to +0.19 from 100 to 16,000 pictures (not registered). But in the same runs the gain over own pictures fell from +0.09 at 100 to below zero at 6,400.

**Fewer pictures.** (Tuned weight; not registered.) EEG users gained +0.019 [0.008, 0.030], +0.021 [0.006, 0.037] and +0.023 [0.009, 0.037] with 50, 100 and 200 pictures. MEG users gained +0.015 [0.010, 0.020], +0.029 [0.018, 0.039], +0.030 [0.019, 0.041], and +0.032 [0.020, 0.043] with 400.

**A warning about our first contrasts.** On five contrasts the gain with equal weight looked two to five times larger. Test such a claim on all usable pairs of classes.

**Three more primary predictions failed** (P46 and P39 measured version, P47 model; all rows in HANDOFF). EEG strangers from Berlin, who saw five pictures a second, did not clearly improve EEG users' own pictures (P46: +0.021 [−0.002, 0.042]), but helped MEG users (+0.037 [0.025, 0.049]). Foreign strangers were worse than strangers with the user's laboratory *and* device for EEG users (P47: −0.038 [−0.052, −0.024]); for MEG users only in a version that we did not register. In action clips [4] the matrix did not raise the shared signal (P39: −0.004 [−0.040, 0.035]).

## Limits

- Accuracy is low: d′ 0.31 is an AUC of 0.59 for one response.
- Most of these users are one cohort of people in Beijing. Only four strangers in Maryland.
- The advantage over the control is shown with 400 pictures, in Beijing and in three users in Maryland. With many more pictures it depends on the settings. At MIT (45 pictures) it is not shown for EEG strangers, and MEG strangers from Beijing did worse than the control (−0.094 [−0.136, −0.051], measured version).
- In EEG users the gains over own pictures are not established for new classes: over users *and* classes the intervals reach zero at every dose. In MEG users they exclude zero with the tuned weight, not with equal weight.
- Picture features weighted by class labels, with no stranger, did better alone than the strangers' model at 400 pictures (by 0.09 in both groups).
- Photographs of objects; linear decoders; one image network for the 123 pairs.

## Related work

In fMRI, other people's data improve a new person's picture model with few examples [5, 6], across 3T and 7T scanners [5], and sites were linked without shared pictures [7]. Features aligned to some people's fMRI improved decoders that were fitted in other people's MEG and intracranial recordings [8]. In EEG, new users were calibrated with other pictures inside one data set [9]. Joint training on EEG, MEG and fMRI lowered MEG retrieval in one study [10], and more people added little to decoding in another [11]. A nonlinear EEG model gained from pretraining on other people when the user had little data (shown for one median person), but not when the user had all data [18]. So larger gains than ours may be possible.

We showed before that MEG-trained decoders of faces and of hand presses read the EEG of new people in another laboratory [12, 13], that the change of laboratory can cost more than the change of device [14], that other people's MEG labels object pictures in EEG no better than image features do [15], that one matrix per person lets strangers from the same laboratory serve a user [17], and that, without a matrix, a user's own 400 pictures are worth about 2 strangers in EEG and many more in MEG [19]. New here: a picture-to-brain model crosses device and laboratory for object classes left out of every fit, with no shared pictures, on 123 class pairs, against a control.

## Next test

The same strangers can be used as weights of picture features, without any matrix [16]. In EEG users with 400 pictures this did better than the matrix (by 0.020 [0.007, 0.037], both added to own pictures); in MEG users the two were about equal. What kind of user data makes the two ways differ?

## References

1. Zhang et al. 2025, Sci. Data 12:857; OpenNeuro ds005810, ds005811.
2. Hebart et al. 2023, eLife 12:e82580; OpenNeuro ds004212.
3. Cichy, Pantazis and Oliva 2014, Nat. Neurosci. 17:455.
4. Zhang et al. 2026, HAD-MEEG, OpenNeuro ds007353.
5. Wasserman et al. 2024, arXiv 2404.11143.
6. Yu et al. 2025, arXiv 2505.15813.
7. Wang et al. 2025, arXiv 2403.11517.
8. Vafaei et al. 2025, Brain-aligning of semantic vectors improves neural decoding of visual stimuli, Commun. Biol., arXiv 2403.15176.
9. Zuo et al. 2026, arXiv 2611.24364.
10. BrainFLORA 2025, arXiv 2507.09747.
11. Banville et al. 2025, Scaling laws for decoding images from brain activity, arXiv 2501.15322.
12. Decoders trained on MEG read other people's EEG in another laboratory, sci:sha256:305ff9e7e0d44faee0432be4c296d6760d4bf3a471cd2ed25cd1f6c79edcb834.
13. Resting recordings from a third laboratory carry MEG decoders to EEG, sci:sha256:91b3a56baa83d6bcacfc178d6e59c8b96cc9a06357683998a81097117908f362.
14. Changing laboratory cost a face decoder more than changing device, sci:sha256:32088ae347ab8e40e027782b736dfe83820046f760834422d21fa2de16ac8719.
15. Image features label EEG at least as well as other people's MEG, sci:sha256:cca9fe77e74bb17a93b6014d72da28411c701c48f81cf3d87066ce2fdc5c4b5c.
16. Picture-feature weights learned from MEG improve decoders for EEG, MEG and fMRI, sci:sha256:9aa8140eed8f575d38a67e9c88dbce9099281e33c7d6b06ef18db227c6131024.
17. A map of the new person helps MEG decoders more than EEG decoders, sci:sha256:9ef5daa36caad0b2f5179c5b8facb581686f9e8b8f2b6b7ea3355dbdc08173f3.
18. Kneeland et al. 2026, ENIGMA: EEG-to-image in 15 minutes using less than 1% of the parameters, arXiv 2602.10361.
19. Your own pictures are worth far more strangers in MEG than in EEG, sci:sha256:e0dcde0ca7ac74b26678b22d4073b54897ec35708a1a84cb919bd9b11584389a.

To reproduce, and for all other registered predictions: `files/HANDOFF.md`.
