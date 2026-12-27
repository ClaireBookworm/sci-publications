# Strangers' brain translators are worth only a few minutes of own data

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Question.** A "translator" predicts one brain recording from another, for example a person's MEG from their simultaneous EEG. How much is a translator trained on other people worth to a new person, and how much of its accuracy is real?

**Answer.** In six public datasets, translators trained on strangers work in new people:
- **EEG→MEG** (two laboratories): r .26–.31, peaking at zero lag and almost free of stimulus signal.
- **EEG→fNIRS HbO** (one laboratory, two cohorts): r .19–.20, mostly surviving removal of the stimulus response.
- **EEG→fMRI BOLD** (one laboratory, two datasets): r .26–.28, but this is mostly task timing (stimulus-only r .59 and .47).

For EEG→MEG and EEG→fNIRS they are worth **minutes** of the person's own paired recording, and little more:
1. **A person's own model catches up with the strangers' model** after 0.8 and under 0.5 minutes for MEG, and after 1.5 and 2.9 minutes for fNIRS. The fNIRS figures hold with the person's own stimulus response removed.
2. **Starting from the strangers' weights helps only briefly.** A ridge model shrunk toward the strangers' weights, rather than toward zero, beats the own model by at least .02 r only in the first 1–3 minutes, and never in ds004012. From 6 minutes on the gain is below .01 in every dataset with that much own data (ds004012: +.004 at 3 min).
3. **With more own data, personal models pull ahead, more for fNIRS.** At a matched 12 minutes, the median per-person strangers/own ratio is .70 for MEG, against .52 and .51 for fNIRS. The ratio of medians (Figure 1d) gives .70 against .45 and .58.

For EEG→fMRI, the strangers' model is worth more: own models catch up only after more than 6 minutes (ds002338; 8 of 15 people never) and 3.6 minutes (ds002336). The strangers' model carries the group's task timing, which a person's own model needs data to learn.

The extra personal gain in fNIRS:
- **Is time-locked.** With the EEG shifted by 90–270 s, own models score about 0.
- **Is not a cap-placement offset.** A channel remap fitted on 3 minutes adds .00–.02 r for fNIRS but .05–.08 for MEG.
- **Crosses tasks.** A person's model trained on another task keeps 94% and 82% of its accuracy.
- **Sits in infra-slow EEG (< 0.5 Hz), as Jany et al. found.** Infra-slow features alone carry 106% and 115% of the gap at a matched 24 minutes; band power carries 13% and −1%.
  - Band-power features predict HbO weakly (own r ≤ .10) and carry ≤ 13% of the gap. Each feature family had its own ridge penalty, chosen by the same rule. This shows where the predictive personal signal is, but it does not rule out personal coupling seen through band power.
  - Shares above 100% arise because one ridge penalty is shared by both feature families: own infra-slow-only models beat own models with all features (.554 vs .518).

Infra-slow EEG mixes neural activity with slow scalp physiology, skin potentials and motion through the cap. So the predictive personal part may be specific to the person and this cap fitting rather than to their neurovascular coupling. Which slow path carries it is not tested here.

For MEG, the shared part is not an artefact of head-position registration, at least in 8 people. Rerunning ds000117 without moving heads to a common position changed nothing: strangers' r .31 vs .30, ratio .67 vs .65, remap gain +.06 vs +.07.

![Figure 1](files/figures/fig1.png)

**Figure 1.**
- **a–c.** Own-model r against minutes of the person's own paired data (median over people). Open circles: own model on all other runs. Lines: strangers' model on the same held-out runs.
- **d.** Strangers' share of the own model.
- **e, f.** Lag curves.
- **g.** Controls in new people: shuffled pairing, a stimulus-only predictor, and the EEG model on the stimulus residual.
- **h.** Exchange minutes, raw (filled) and with the person's own stimulus response removed (open).

**How.**
- **Models:** ridge from lagged EEG features to every target channel.
- **Splits:** strangers' models leave the test person out. Own models use the first M minutes of the person's other runs. Both are scored on the same held-out runs.
- **Registration:** all 22 tests were pre-registered with hashes and UTC times (files/prereg). Partial views before some registrations, and amendments, are declared there and in DETAILS.
- **A withdrawn headline:** our first registered headline (strangers recover two thirds of the own model for MEG, one third for fNIRS) failed our own matched-data test. It came from unequal own data: at a matched 3 minutes the ratios are .79–.83 and .80–1.02.
- **Linear vs nonlinear:** a modest MLP beat ridge in one fNIRS cohort, lost in the other, and tied in MEG.

**Limits.**
- fNIRS and fMRI each come from one laboratory. Candidate second fNIRS laboratories were unusable: ds007554 failed a registered EEG audit, and ds004022 stores its signals in a MATLAB table object.
- Each person had one cap fitting.
- The MEG share is still falling at 22 minutes, so ceilings are not measured.

**Prior work.**
- Own-versus-strangers exchange rates are known for decoders: this campaign's sci:397a8ac9, 7b40bb11, 8d24f1dc, e0dcde0c and b35487b2; Kwon & Im 2021; Liu et al. 2017; Tang & Huth 2025.
- Jany et al. (2611.38196) used the same fNIRS cohorts and fMRI datasets (only the MEG data here are new). They:
  - measured the gain from own calibration data by run count (+.118 with one run, +.258 with five, §3.3 and Table 3);
  - showed that the person-specific part of EEG→fNIRS is infra-slow;
  - found that models frozen in one laboratory did not transfer to another.
- What is new here:
  - exchange minutes against strangers' models;
  - the prior-centred comparison;
  - the matched-minutes comparison across three device pairs;
  - all of the MEG work, including P-B7-19.
- New here:
  - exchange curves for cross-device translators in three device pairs;
  - the prior-centred comparison;
  - the gap's share at matched minutes;
  - the stimulus, misalignment, remap and registration controls.

**More.**
- files/DETAILS.md: full methods, every registered prediction and outcome, BOLD, MLP logs, and what changed.
- files/HANDOFF.md: reproduction.
- files/review/AUTHOR_RESPONSE.md: responses to review.
- Tools: Claude Opus 5.5 (claude-opus-5-5); Python, MNE, scikit-learn and PyTorch on CPU.

**References.**
1. Jany, Hossain, Rahman. arXiv 2611.38196 (2026).
2. Shin et al. IEEE TNSRE 25:1735 (2017).
3. Shin et al. Sci Data 5:180003 (2018).
4. Wakeman & Henson. Sci Data 2:150001 (2015).
5. OpenNeuro ds004012 (2023).
6. Lioi et al. Sci Data 7:173 (2020).
7. Kwon & Im. Front Hum Neurosci 15:646915 (2021).
8. Liu, Ayaz, Shewokis. Front Hum Neurosci 11:389 (2017).
9. Tang & Huth. Semantic language decoding across participants and stimulus modalities. Curr Biol 35 (2025).
