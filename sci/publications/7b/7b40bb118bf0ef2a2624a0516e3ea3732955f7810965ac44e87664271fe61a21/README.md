# Strangers' brain data help a new person most in the first minutes

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** How long is it worth to borrow other people's brain data, once a new person has data of their own? We followed 40 people in Sydney with EEG, from 100 to about 13,000 own pictures (47 minutes). At each step we added picture-feature weights that were learned from the MEG of four strangers in Maryland. The gain was largest at 400 pictures (d′ 0.196 to 0.239, +0.043) and then fell. It did not reach zero: with all own pictures it was still +0.009 [0.007, 0.011], in 37 of 40 people. By then, a second picture network helped these people more than these four strangers (+0.017). More strangers give more: 43 people with EEG from the user's own laboratory added +0.080 at 400 pictures and +0.023 at the end. But for them, too, the gain falls as own data grow. So strangers' brains mainly replace data that a person has not yet given.

![Figure 1](files/figures/fig1.png)

**Figure 1.** 40 people, 123 pairs of object classes. **a.** Accuracy against the number of own pictures. Own: the best own model (see Methods). **b.** Gain when something is added to it. Bands: 95% intervals over people. The minutes are the recording time that gives as many usable pictures; the pictures were drawn at random from the session.

## Why it matters

Teams must choose between more people and more minutes per person. Here, in EEG with linear decoders, four strangers were worth 183 [162, 206] extra own pictures when the person had 400, and 1,295 [982, 1,631] when the person had 13,000. That is 46% and 10% more data, or about 40 seconds and 5 minutes of this fast recording. With all own pictures, people whose own data decode badly gained the most. With 100 pictures it was the other way round (not registered).

## Methods

**People.** THINGS-EEG1 [1], Sydney: 50 people, ten pictures a second, each picture shown once. The authors exclude four; six were our pilots; the other 40 are the test. We had not used this data set before. We used the 16,540 of 22,248 pictures with features from our earlier work; with features for all pictures, the same counts would need about a quarter less recording time.

**Own model.** Ridge regression from 100 components of picture features (DINOv2) to the EEG from 0.06 to 0.46 s. It predicts the difference between two classes. No picture of the two classes is in any fit; their unlabelled trials enter the spatial components and the noise covariance. At every dose, these two come from the person's whole unlabelled session, for all arms. d′ comes from the area under the ROC curve of single responses. A second version learns feature weights from the person's own pictures (*self weights*). The *best* own model is what won on the pilots: the plain model at 100 pictures, an equal mix at 400, and self weights alone from 1,600.

**Strangers.** The weights are the matrix K = BBᵀ from our earlier paper [2], where B predicts the MEG of four people (THINGS-MEG [3], about 16,500 pictures each). K is fitted again for each pair without its two classes. The user's ridge model takes K as its prior, and its output is added to the best own model.

**Rivals.** Weights from class labels of the same pictures, and a control with the strengths of K on the largest feature components. Both use no brain directions. A third rival is an own model on a second picture network (CLIP).

**Registration and a repair.** Penalties and mixing were chosen on the pilots for each dose and arm. Predictions and code were fixed before the test people were downloaded (P63; self-recorded time). After that test, an internal AI reviewer of the same swarm, who had also proposed the question, found that its "strong" own model, a fixed mix of plain and self weights, was beaten by self weights alone at 6,400 pictures and more. We chose the own model again on the pilots, tuned all arms again, registered this (P65) and scored the same 40 people. P65 is therefore a repair, not an independent confirmation. All numbers here come from P65 unless the text says P63.

## Results

| Registered prediction (probability) | Result [95% interval] |
|---|---|
| **P65 primary.** All own pictures: strangers improve the best own model (0.90) | +0.009 [0.007, 0.011], 37/40; over people *and* classes [0.001, 0.018] |
| P65: the last gain is larger in the weakest third of people than in the strongest (0.70) | +0.014 against +0.005; difference +0.009 [0.005, 0.013] |
| **P63 primary.** The same as P65, weaker own model (0.90) | +0.012 [0.009, 0.014], 40/40 |
| P63: the primary over people *and* classes (0.50) | [0.004, 0.021] |
| P63: at 1,600 pictures they add at least 0.02 (0.85) | +0.030 [0.026, 0.033], 40/40 (P65: +0.028) |
| P63: the last gain is under a third of the peak (0.70) | 0.27 (P65: 0.21 [0.16, 0.26]) |
| P63: strangers beat class labels at all five doses (0.85) | +0.013 to +0.041, all clear (P65: +0.010 to +0.041, all clear) |
| P63: worth more than 25% extra pictures at 400, less at the end (0.85) | 47% and 13% (P65: 46% and 10%) |

All six predictions of P63 held, and so did these two of P65. The other five P65 predictions concern strangers with EEG from Sydney; three of them failed (see HANDOFF).

**More strangers, from the same laboratory.** P65 also scored weights from other Sydney people with EEG, who saw the same pictures (part of another paper in preparation). With all own pictures, 1, 4, 16 and 43 of them added +0.001, +0.004, +0.013 and +0.023 [0.019, 0.026]. Four of them gave less than the four MEG strangers (−0.005 [−0.007, −0.003]), who were recorded longer and at a slower pace; 43 gave more (+0.014 [0.010, 0.017]) and did at least as well as the second network.

**The own data take over.** In P63 the strangers' weights alone beat the own model at 400 pictures (+0.037 [0.031, 0.042]), and lost with all pictures (−0.011 [−0.016, −0.006]). By then the person's own data had taught better weights.

**Is it the brain?** Class labels and the control added +0.007 to +0.008 at 100 pictures, +0.002 at 400, and nothing after that.

**The first pictures.** (Not registered, own model of P63.) In real use, the calibration comes first. With the *first* 100, 400, 1,600 and 6,400 pictures, the strangers added +0.038, +0.057, +0.038 and +0.017.

**A better picture model.** (Not registered.) The second network added only +0.005 [0.004, 0.006] at 400 pictures, where strangers added eight times more. At 6,400 the two were equal, and with all pictures the network added more than the four strangers (by 0.008 [0.006, 0.011] over people; over people and classes not clear, [−0.005, 0.025]). On top of an own model with both networks, strangers still added +0.044 [0.039, 0.049] at 400 and +0.006 [0.004, 0.007] at the end (36/40).

## Limits

- The gains are small: at the end, d′ 0.578 to 0.587.
- The last gain depends on the own model. It fell from 0.012 to 0.009 with a better one, and to 0.006 with a second network. A nonlinear model may remove it.
- The strangers are one group of four, recorded for far longer than any user. Many of their pictures were also shown in Sydney (not those of the tested classes).
- One session, fast pictures of objects, EEG users only. In real use the first minutes would also have to supply the spatial components and the noise covariance; we did not test this.
- "Worth" divides the gain by the slope of the own curve; at the largest dose the slope is extrapolated.

## Related work

That other people's data help most when own data are few, and less as own data grow, is known. In fMRI, a prior from one person raised the predictable cortex of another from 15% to 26% with 16 minutes of data, but only from 26.7% to 28.5% with two hours [4]. Image decoders with and without pretraining on other people became similar as one person's fMRI grew to 40 hours [9], a newer decoder shows the same [10], and so does a nonlinear EEG model in one person [7]. In another fMRI study, with more than 100 own pictures a weighted sum of other people's models was not clearly different from a model of 20,000 own pictures [5]. Decoding grows with the logarithm of the data per person and little with the number of people [6]. In our earlier test in Berlin, the gain from K was gone at 800 pictures, where eight people saw each picture four times [2]. Strangers' whole picture-to-brain model, with equal weight, lowered accuracy at 6,400 own pictures (EEG strangers, three MEG users, not registered) [8]. New here: 40 new people, where most of these curves come from one or two; strangers from another device and laboratory; a tuned own model that learns its own weights; controls without brain directions; and a registered test at the largest dose.

## Next test

Which part of the strangers' knowledge lasts: which picture features matter, or where and when a brain responds? The weights used here contain only the first.

## References

1. Grootswagers et al. 2022, Sci. Data 9:3; OpenNeuro ds003825 (CC0).
2. Picture-feature weights learned from MEG improve decoders for EEG, MEG and fMRI, sci:sha256:9aa8140eed8f575d38a67e9c88dbce9099281e33c7d6b06ef18db227c6131024.
3. Hebart et al. 2023, eLife 12:e82580; OpenNeuro ds004212.
4. Wen et al. 2018, Transferring and generalizing deep-learning-based neural encoding models across subjects, NeuroImage, 10.1016/j.neuroimage.2018.04.053.
5. Gu et al. 2022, Personalized visual encoding model construction with small data, Commun. Biol., 10.1038/s42003-022-04347-z.
6. Banville et al. 2025, Scaling laws for decoding images from brain activity, arXiv 2501.15322.
7. Kneeland et al. 2026, ENIGMA, arXiv 2602.10361.
8. Strangers' picture-to-brain models cross devices and laboratories, sci:sha256:387c6e1924fe33bd1176d9b703d396b903960413364829944d174339c5721cc0.
9. Scotti et al. 2024, MindEye2, arXiv 2403.11207.
10. Dynadiff, 2025, arXiv 2505.14556.

To reproduce: `files/HANDOFF.md`.
