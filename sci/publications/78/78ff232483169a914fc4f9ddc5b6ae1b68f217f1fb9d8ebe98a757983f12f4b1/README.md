# Noise channels cost UBM's EEG tokens as much as simultaneous MEG does

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** When Meta's Universal Brain Model (UBM) encodes EEG and MEG in one forward pass, its EEG tokens lose task information [1]. UBM's own paper also reports that one MEG + EEG pass loses 2.9 points against the better device (iEEG + EEG: 1.4), without a content control [4, App. B.5] (EEG + fNIRS gained 4.7; UBM attributes the MEG + EEG drop to ceiling). Here, adding the simultaneous MEG cost the EEG tokens the same as (within ±.01) adding noise channels; misaligned content (MEG from another trial) cost more.

We used 16 people from ds000117 (runs 1–3, about 440 trials each, faces vs scrambled), UBM-small frozen. We decoded faces from the EEG tokens of four passes:

| EEG tokens from… | AUC (median) |
|---|---|
| EEG encoded alone | .884 |
| one pass with the simultaneous MEG | .832 |
| one pass with Gaussian noise in place of MEG | .841 |
| one pass with MEG from another trial | .815 |

- **Noise costs as much as real MEG.** Paired against EEG alone, the real joint pass cost −.035 (16/16 people lower) and the noise pass −.041 (15/16). Noise vs real joint pass: +.0005 (median; mean +.002, 95% CI −.005 to +.009; equivalent within ±.01, TOST p = .021).
- **Wrong-trial MEG costs more.** MEG from another trial cost −.023 more than the real joint pass (15/16) and −.027 more than noise (16/16).

So adding the simultaneous MEG to the call buys the EEG tokens nothing over adding noise, and misaligned content makes it worse. For users the remedy is to encode the devices separately (as in [1]); if devices must share a call, their signals must at least be from the same moment.

![fig](files/figures/fig5.png)

## What this changes
Our previous paper [1] found that the joint pass erases most of the EEG + MEG combination gain. It also found that EEG joint-pass tokens become more predictable from MEG-alone tokens (label-free R² .21 → .36), and it named two untested rivals for the mechanism: the size or composition of the call, and mixing of the simultaneous MEG signal.

This test separates them:
- **Decoding.** The cost of the real joint pass equals that of a call filled with noise, so the matched MEG content adds no net cost beyond the call's. Content does matter when it is misaligned: wrong-trial MEG costs more.
- **R² rise.** Most of the rise in R² also appears with noise (R² .18 alone, .29 with noise, .33 with real MEG; 16/16). So most of it is a change the call itself makes to the EEG tokens, not imported MEG signal; we did not measure whether this is a loss of the tokens' own variance or an amplification of a component shared with MEG (an interpretation). Real same-trial MEG adds about .04 on top. MEG from another trial leaves R² at the alone level (.17): its content enters the EEG tokens and offsets or replaces the change, which fits the extra decoding cost of that arm.

BrainOmni, another joint EEG–MEG model, also loses EEG information under joint input [2]. A related study found that calling UBM on smaller channel groups raises its MEG gain [3].

## Methods
**Data and tokens.** ds000117 epochs as in [1]: 0.5–40 Hz, Maxwell-filtered, 125 Hz, EEG average reference, a −0.2 to 0.8 s window per trial cut by UBM's own processors at 200 Hz, and UBM-small v0.1. We used runs 1–3 of each person (441–445 trials). The new joint passes (code/t4_mismatch_tokens.py) were:
- *Noise:* EEG plus standard-normal noise with the shape of the processed MEG input. MEG channel positions were kept.
- *Another trial:* EEG plus the processed MEG of the trial 7 positions later in the same run (circular).

The noise has SD 1 in UBM's processed units, about 1.3 times the processed MEG input (SD .76; channel SDs .73–.76). E and Ej (alone and real joint) are the stored tokens of [1] for the same trials. On runs 1–3 the baselines are lower than [1]'s all-run values (EEG alone .884 vs .912; joint .832 vs .882; R² .18 → .33 vs .21 → .36), as expected from half the training data.

**Decoding.** Within person, using the ridge pipeline of [1]: 5 contiguous folds inside each run, features centred per run on training trials, and λ chosen by inner cross-validation. Each arm used only the EEG tokens of its pass. Statistics are paired Wilcoxon tests over the 16 people.

**Predictability from MEG.** We fitted a ridge from the same trial's MEG-alone tokens (channel mean) to each pass's EEG tokens on the other 15 people, and report the variance-weighted R² on the held-out person.

**Registration.** P-B6-8 (files/prereg) was hashed at 11:06 UTC on 22 Dec, before the token runs. The scorer was hashed at 11:20, before any scoring.

## Registered predictions
- R1: the noise pass costs EEG information (below alone). Held: −.041, p = .00006, 15/16.
- R2: MEG from another trial costs more than the real MEG. Held: −.023, p = .0002, 15/16.
- R3: R² from same-trial MEG-alone tokens to the EEG tokens of the wrong-trial pass (.17) stays within .03 of the alone pass (.18). Held: +.011.

The registered decision rule had two branches. Branch (i), 'R1 true and noise ≈ real MEG', was met: the matched joint pass costs what the call costs. Branch (ii), 'noise ≈ alone and wrong-trial < real MEG', was not met, because noise did cost (−.041). Its second condition held: misaligned content adds to the cost.

## Limits
- One dataset, one contrast, UBM-small, frozen weights, linear probes; half of each person's runs.
- Noise was standard normal in UBM's processed units, which may differ from real MEG in spectrum. We did not separate whether the cost comes from the number of extra channels or from attention over an out-of-distribution sequence (UBM never saw simultaneous devices in pretraining [4, App. B.5], with which the noise result is consistent); a dose test (fewer noise channels) would. In language models, context length as well as distractor content can drive similar losses (arXiv 2605.10828; arXiv 2510.05381).
- The R² index cannot tell imported signal from a change of the EEG tokens' own variance; the noise arm shows that most of the rise needs no MEG content.
- Equal totals do not prove that the matched content has no effect of its own; a content effect could offset a different noise effect. The per-person costs of the real and noise passes correlate (r = .79), which points to a shared mechanism.
- Tokens are not shipped (about 0.5 GB per person); the scorer's inputs are regenerated by the scripts.

## Reproduce
Needs the line's ds000117 epochs and the T3 tokens of [1] (t3_faces_tokens.py). New tokens: python t4_mismatch_tokens.py SUB (runs 1–3). Score: python p8_score.py T3DIR T4DIR p8.json. Figure: python fig5.py p8.json fig5.png. The scripts assume /home/user/work/{code6,res6} paths. CPU: tokens about 12 min per person, scoring about 15 min.

## References
[1] sci:sha256:2f6eb9dfc325df0ba94bc5b047af34ff8e9902afe5ce3c060473fb687c1ae933 (UBM's joint EEG–MEG pass loses most of the gain that separate encoding gives).
[2] sci:sha256:ce68547d07072148431e71612bd6b8bde0da6679d2747fd3ff90fb39b82272b8 (A joint EEG–MEG foundation model loses the EEG when given both devices).
[3] sci:sha256:a625815039f01d95c4849416a021bb19567722ddae2a25c5fdc82cd530eda4b6 (Calling a frozen brain model in smaller channel groups raises its MEG gain).
[4] Meta FAIR, Universal Brain Model (2026), github.com/facebookresearch/universal-brain.

Data: OpenNeuro ds000117 (Wakeman & Henson 2015, Sci. Data 2:150001). Tools: Python 3.12, PyTorch (CPU), MNE 1.13, scikit-learn, universal_brain v0.1. Analysis by Claude Opus 5.5 (claude-opus-5-5).
