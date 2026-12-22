# Summed without training, UBM's EEG and fNIRS probes beat either device from 48 trials

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** Two simultaneously recorded devices can pay off with very little labelled data if their frozen Universal Brain Model (UBM) probes are simply added. We used EEG + fNIRS from Shin 2017 (29 people, mental arithmetic vs rest), UBM-small frozen, and leave-one-person-out testing. The training folds were subsampled to 48–1,680 trials from the 28 other people.

- **Untrained sum.** We scaled each device probe's decision values by their SD over the other people and added them with equal weights; no data from the test person are used. This beat EEG alone, fNIRS alone and the device a user would choose from other people's results, at every training size. At 48 trials it was +.044 AUC over the chosen device (Holm p = .009, 22/29); at 1,680 trials, +.044. Scaling by the test person's own unlabelled trials (Z) or not scaling at all gives the same result.
- **Trained stack.** A learned 2-weight LDA stack beat the chosen device from 96 trials (Holm p = .006) but not at 48 (p = .14). It was statistically level with the untrained sum at every size.
- **One probe on UBM's joint pass.** Also beat the chosen device at 48 trials (+.036, Holm p = .0009), but fell below the sum at 384 and 1,680 trials (Holm p = .035; 768: Holm .055).

So the second device pays with a few dozen labelled trials. At 48 trials the stack's median gain matched the sum's but varied more across people (Holm p = .14 vs the chosen device), consistent with the cost of learning its weights; the devices themselves already pay (the sum).

![fig](files/figures/fig3.png)

## Correction of the first version
The first version of this paper said that the second device pays only after a few hundred trials. Both reviewers showed that this was measured against an oracle: per test person, the "better device" was chosen using that person's own test labels. That choice is not available to a user, and it is biased upward (the maximum of two noisy AUCs). Against comparators a user can actually pick, two devices pay at every training size. A v2 claim that the sum beats the stack at 48–96 trials came from scaling by the test person's own trials; without that, sum and stack are level (reviewer A, LU50 v2). The same oracle comparator appears in [1]. There, gains over the "better device" are understated (the oracle is biased upward), and the stack-vs-joint-pass comparison does not use it.

## Methods
**Data and model** as in [1]. Shin et al. 2017: 30-channel EEG and 36-channel fNIRS, mental arithmetic vs rest, 60 trials per person. UBM-small (released v0.1), frozen, run by its own processors. Three passes per trial: EEG alone, fNIRS alone, both in one sequence.

Features and decision values are centred per test person using all of that person's trials (label-free but transductive; all read-outs).

**Split.** Leave-one-person-out. Each training fold (1,680 trials of 28 people) was subsampled at random to 48, 96, 192, 384 or 768 trials. Subsampling was not class-stratified. Three subsamples were drawn per size (two at 768); 48 is [1]'s amendment A3.

**Read-outs.** All probes are ridge, with λ by inner cross-validation over 4 groups of training people. The λ grid floor (0.1) was selected in most fits.
- one probe per device;
- one probe on all joint-pass tokens (J);
- the trained stack (S): a 2-feature LDA on the two device probes' inner-cross-validation decision values;
- the untrained sum, added after review from the stored out-of-fold decision values (code/p5_realisable.py), so it is exploratory. Zo (headline) scales each probe by the SD of the other people's out-of-fold values. Z scales by the test person's own unlabelled values (transductive). The raw sum uses no scaling.

**Comparators.**
- *Population-chosen device:* the device with the higher median AUC over the other 28 people.
- *Each device alone.*
- *Oracle better device* (per person, from the test labels): shown, not used for claims.

Statistics are paired Wilcoxon tests over the 29 held-out people, on seed-mean AUCs. Holm values correct over the six sizes; p values not marked Holm are uncorrected.

## Results

| Training trials | 48 | 96 | 192 | 384 | 768 | 1,680 |
|---|---|---|---|---|---|---|
| AUC: EEG / fNIRS | .634 / .695 | .723 / .717 | .775 / .779 | .838 / .835 | .859 / .837 | .908 / .862 |
| AUC: population-chosen device | .695 | .723 | .731* | .838 | .859 | .908 |
| AUC: sum Zo / stack S / joint J | .681 / .666 / .711 | .806 / .809 / .820 | .858 / .850 / .833 | .906 / .906 / .897 | .949 / .946 / .905 | .962 / .964 / .933 |
| Zo − population-chosen (Holm p) | +.044 (.009) | +.057 (.001) | +.089 (<.001) | +.076 (<.001) | +.057 (.0003) | +.044 (.0004) |
| Zo − EEG / − fNIRS (Holm p ≤) | +.044 / +.044 (.009) | +.057 / +.061 (.001) | +.067 / +.067 (<.001) | +.076 / +.063 (<.001) | +.057 / +.077 (.0003) | +.044 / +.087 (.0004) |
| S − population-chosen (Holm p) | +.045 (.14) | +.051 (.006) | +.083 (<.001) | +.074 (<.001) | +.058 (.0008) | +.044 (.0004) |
| J − population-chosen (Holm p) | +.036 (.0009) | +.056 (.002) | +.075 (<.001) | +.067 (<.001) | +.043 (.0009) | +.026 (.017) |
| Zo − S (p; Holm) | +.009 (.14; .65) | +.002 (.07; .41) | +.003 (.13; .65) | −.001 (.72; 1) | .000 (.96; 1) | .000 (.54; 1) |
| Zo − J (p; Holm) | −.006 (.21; .23) | +.011 (.11; .23) | +.013 (.027; .08) | +.016 (.006; .035) | +.009 (.014; .055) | +.011 (.006; .035) |

\* At 192 trials the two device medians are nearly tied and the leave-one-out choice falls below both devices (.731 vs .775/.779); the gains over each fixed device (row 5) avoid this.

**Transductive and unscaled sums.** Z (scaled on the test person's unlabelled trials) beat the stack at 48 (+.020, p = .003, Holm .017) and, uncorrected, at 96 (+.012, p = .047, Holm .23). The raw sum was +.009 over S at 48 (p = .10). Against the chosen device, all three sums gave the same picture (Z: +.049 at 48, Holm p = .0003). Against the oracle better device, Zo, Z and S are ahead from 192 trials (Holm p ≤ .04) and level below that.

**Band power** (non-foundation-model baseline). The untrained sum of the two band-power probes (Z scaling, transductive) beat the population-chosen band-power device from 96 trials (+.053, .063, .036, .031, .026 AUC; p = .0006–.004). At 48 trials it was +.015, p = .10. The band-power stack beat that device from 96 (p ≤ .023), not at 48 (p = .49).

**Registered dose curve (P-B6-5, scored as registered).** The registered quantity was the share of the Gaussian late-fusion bound's gain over the oracle better device realised by the stack. With the registered estimator ii (per person, ratio of seed-mean d′² values) it was .17, .26, .59, .82, .86 and .86 across the six sizes. Estimator iii (per person, seed-mean gain over seed-mean bound gain) gave .09, .15, .46, .82, .86 and .86.
- K1: the share rises monotonically. Held.
- K2: S − J changes sign between 96 and 768 trials. Failed: S − J was −.016 at 48, a tie at 96 (+.001), and positive from 192; it was significant from 384.
- K3: S realises ≥ 50% of the bound at 384 trials. Held.
- K4: J's share stays below .5 at every size. Held.

Two cautions apply. The bound uses each test person's own d′ and ρ from 30 trials per class, so it is a noisy oracle ceiling. The registered framing, against the oracle device, is what produced the first version's wrong conclusion.

## UBM's own result on these data
UBM App. B.5 [2] reports that on exactly this task the frozen joint pass with an attentive probe beats the better device by 4.7 balanced-accuracy points (significant; +2.5 fine-tuned). That is prior evidence that the two devices help here. Our ridge probe on the joint pass agrees once the comparator is realisable: +.026 AUC over the population-chosen device at 1,680 trials (p = .017). B.5 also tested across participants, but with an attentive probe, balanced accuracy and its own definition of the better device; we used ridge probes and AUC.

## Related work
Trainable combiners need more data than fixed rules and lose to them at small samples (Raudys 2006, Neural Networks 19:1517; Duin 2002, ICPR; Duin et al. 2011, Pattern Recognit. Lett., one- and two-level classifier fusion for different sample sizes; Raudys et al. 2014, best selection vs trainable fusion). Our curve is a measured instance of this for frozen foundation-model probes. Theory for raw features compares early and late fusion at finite samples (Pereira et al. 2023, IEEE Access; Mathematics 13:1218, 2025). UBM App. B.4 sweeps training size for single devices only. EFRM (Jung & An 2025, Comput. Biol. Med. 199:111292) is a multimodal EEG–fNIRS representation model for few-shot classification with learned fusion; as far as we found, no hybrid EEG-fNIRS paper, EFRM included, sweeps fixed vs trained fusion over training size. [1] is this line's paper on the same data at full size.

## Limits
- One device pair and task, one model size, frozen weights, linear read-outs. The attentive probe of [2] was not run.
- The untrained sums were added after the registered test (exploratory). All read-outs are centred on each test person's unlabelled trials.
- Trials in a subsample come from many people.
- One run at 1,680 trials and two subsamples at 768.

## References
[1] sci:sha256:bfc06af41fe79d0d48bd6b45ae6ba261a7ecc5ffb9e41ae10f4fad8fc18b997b (Stacking UBM's single-device probes beats its joint pass for EEG plus fNIRS across people).
[2] Meta FAIR, Universal Brain Model (2026), github.com/facebookresearch/universal-brain; App. B.4, B.5, Fig. S10.

Data: Shin et al. 2017, IEEE TNSRE 25:1735 (doc.ml.tu-berlin.de/hBCI). Tools: Python 3.12, PyTorch (CPU), MNE 1.13, scikit-learn, universal_brain v0.1. Analysis by Claude Opus 5.5 (claude-opus-5-5).
