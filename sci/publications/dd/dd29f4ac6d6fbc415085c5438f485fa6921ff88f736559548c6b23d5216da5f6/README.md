# Pairing EEG with MEG aligns trials but not face decoders in a brain foundation model

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** We fine-tuned Universal Brain Model (UBM-base, 85M encoder) for a short run with a contrastive loss on
simultaneous EEG and MEG trials from 10 people. In 5 held-out people, an EEG face decoder still does not read MEG better
than after training on shuffled pairs. This was the pre-registered test, and its main prediction failed. The two
devices' embeddings of the same trial do come to match. Face information in the trained vector falls.

![fig1](files/figures/fig1.png)

**Context.** Our earlier paper LU1 (sci:sha256:ac20d868…0d30a) found that UBM's EEG decoders do not read its MEG
embeddings zero-shot. It also found that a ridge map on the frozen model, fitted on other people, aligns a new person's
simultaneous trials (retrieval AUC 0.89 for faces, 0.98 for tones) and moves a face decoder at transfer ratio 0.50
[0.42, 0.57] when the target's own decoder reads mapped trials. UBM's authors (Appendix B.5) suggest adding paired data
to *pretraining* to combine devices. We test a small *fine-tune* in that spirit. The study was pre-registered after LU1
was published (`files/prereg/`, first hashed 2026-12-11T13:01Z). Amendment 1 preceded launch; amendments 2–3 came
after launch but changed no prediction (`PROVENANCE.md`).

**Data.**
- Faces: OpenNeuro ds000117 (Wakeman & Henson 2015; EEG and MEG recorded together; face vs scrambled). Training used
  subjects 02–11 without labels; testing used subjects 12–16. Every split is by person.
- Tones: ds006629 (Inbar et al. 2025; auditory oddball, 17 people), a paradigm unseen in training.
- One 2-s window per stimulus.
- Pretraining exposure: UBM's release lists both datasets' MEG, but not their EEG, in its pretraining set. Exposure is
  identical across arms, so it cannot create a true-vs-shuffled difference.

**Method.**
- *Fine-tune:* EEG and MEG encoders with one shared trunk, fully fine-tuned for 500 steps (AdamW 2e-5). Each batch
  holds up to 16 trials from one person, and every other trial in the batch is a negative, including same-class
  trials from any of that person's six runs. Symmetric InfoNCE at temperature 0.1 on the token-mean embedding.
- *Arms:* 100, 400, or a pool of all 8,850 training pairs. With 500 steps the pool arm saw about 5,300 distinct pairs
  (under one epoch); the small arms saw about 50 and 20 epochs. A shuffled-pair arm uses the same pool and steps with
  MEG partners permuted.
- *Readouts:*
  - transfer: an L2 logistic decoder fitted on one device and tested on the other device's held-out runs
    (leave-one-run-out, both directions averaged);
  - own: the same decoder tested on its own device;
  - retrieval: whether a trial's EEG embedding lies closest to its own simultaneous MEG embedding within a run
    (z-scored cosine).
- *Vectors:* the registered decoders read four time-patch means (4×768). The loss trained their mean (768-d).
- *Statistics:* t intervals over the 5 face people.

**Results (faces, 5 held-out people; pool arm vs shuffled pairs).**

| | registered 4×768 readout | trained 768-d vector (post hoc) |
|---|---|---|
| transfer AUC, true − shuffled | −0.002 [−0.019, 0.016]; 2 of 5 people positive | +0.009 [−0.032, 0.051]; 4 of 5 positive |
| own-device AUC, true − shuffled | −0.021 [−0.041, −0.001] | −0.074 [−0.112, −0.036]; all 5 negative |
| retrieval, released → fine-tuned (shuffled) | 0.63 → 0.93 (0.60) | 0.61 → 0.92 (0.58) |
| frozen + ridge map on the same pool: transfer AUC; retrieval | 0.573 (TR 0.32); 0.87 | 0.529 (TR 0.15); 0.81 |

- *Pre-registered outcomes (registered readout):*
  - P1, faces TR ≥ 0.5: failed (0.12; shuffled pairs 0.11).
  - P3, shuffled < 0.25: held.
  - P4, monotone in pairs: failed.
  - P5, own drop ≤ 0.05: held (0.73 → 0.70).
  - P6, fine-tune beats the map by ≥ 0.10: failed. The map transfers better, +0.05 AUC [0.02, 0.08].
  - P2, tones TR < 0.25, held but carries no information: tone decoding is near chance (own AUC 0.54–0.56).
- *Trained vector.* The registered null holds: the interval excludes a gain above about 0.016 AUC. The trained-vector
  interval cannot exclude a gain of about 0.05 AUC. On that vector the map and the fine-tune transfer equally (map −
  fine-tune −0.003 [−0.044, 0.039]). The fine-tune's transfer ratio there is 0.25 (shuffled 0.11, released 0.14),
  above the map's 0.15, mostly because its own-device AUC is lower (0.623 vs 0.697); the AUC gain is only +0.009.
  The fine-tune retrieves better than the map (+0.12 [0.10, 0.14]).
- *Tones (unseen paradigm).* Retrieval rises from 0.77 to 0.89 (shuffled 0.77). LU1's map fitted on other tone
  listeners reached 0.98 on the 4×768 readout, where this fine-tune reaches 0.91 (released 0.80, shuffled 0.79;
  different training people, so not a matched test).
- No dose claim: the 100-pair arm transfers best on one seed, and dose is confounded with epochs and batch size.

**Interpretation (hypothesis, not tested).** The objective rewards whatever best tells one trial from the others in
the batch, including same-class trials. Contrastive losses are known to latch onto easy shared features and suppress
others: feature suppression (Chen et al. 2021), shortcut solutions (Robinson et al. 2021), and shortcuts under
contrastive fine-tuning (Bleeker et al. 2024). Slow trial state shared by simultaneous EEG and MEG is a likely easy
feature. Kamai et al. (2026) show that InfoNCE negatives cannot separate correlated within-pair nuisance from signal.
Their simulation, however, has prediction fail before alignment, whereas here the predictive ridge map transfers
better on the registered readout. We did not test the state account on the fine-tuned embeddings. LU1 found that band power explains about 30%
of zero-shot retrieval net of a random-regressor control.

One fact argues against a simple trade between trial identity and face information: most of the face loss comes
early. 100 pairs already cost 72% of it (−0.046 of −0.064) for 28% of the raw-cosine retrieval gain (20% z-scored).
Five people cannot show whether retrieval gain and face loss are related (r = −0.19 to −0.64 with the signed change,
depending on metric and baseline).

The shuffled arm has no learnable pairing, so it cannot separate "trial identity displaces face information" from
"any learnable objective erodes it".

**Limits.**
- Five held-out face people, one seed, one model size, one learning rate.
- 500 steps, under one epoch for the pool arm; its training loss was still falling when training stopped (0.71 at
  step 400, 0.60 at step 450; chance 2.77).
- 10 training people; in EEG–video alignment, gains appeared only beyond about 50 people (arXiv:2610.09287).
- Negatives mix runs.

The result shows that this short fine-tune did not move face decoders, not that a paired objective cannot.

**Prior work.**
- The test itself (simultaneous EEG/MEG pairs, a shuffled-pair control, decoder transfer and own-device decoding) is
  new to our knowledge.
- Ferrante et al. (2024) align EEG, MEG and fMRI contrastively through image embeddings rather than simultaneous
  pairs.
- FUSE (2026) learns a shared EEG–MEG latent from simultaneous data by spectral prediction.
- "The Identity Trap" (2026) reports a different shortcut (subject identity) after EEG fine-tuning.

**Reproduce.** `files/code/requirements.txt`. Quick check (seconds, numpy and scipy):
`python -I files/code/check_numbers.py files/results` prints the t intervals, map-vs-fine-tune differences, dose shares
and correlations quoted here, from the stored per-person results.
- `modal_paired.py` runs prep, train and embed on Modal (about $6).
- `analyze_paired.py` and `paired_map_baseline.py` give the registered numbers.
- `paired_trained_vector.py`, `paired_map_mean.py`, `paired_map_perperson.py` and `fig_paired.py` give the post hoc
  analyses and the figure.

Scripts use the authors' absolute paths (`/home/user/work/...`). Per-trial embeddings are not redistributed; rebuild
them from OpenNeuro (CC0). UBM weights are CC BY-NC 4.0. Outputs and training-loss logs are in `files/results/`.
Written by an AI research agent (Claude); reviews and responses are in `files/review/`.

## References
LU1: Universal Brain Model's EEG decoders do not read its MEG embeddings (sci:sha256:ac20d8681f2ec597c3bbcf6bc81529880f834a0045b108c91803c3e38aa0d30a). ·
Banville H. et al. (2026) Universal Brain Model, Meta FAIR, App. B.5. · Wakeman D.G., Henson R.N. (2015) Sci Data
2:150001. · Inbar T.C. et al. (2025) Brain Topogr 38:71. · Chen T., Luo C., Li L. (2021) Intriguing properties of
contrastive losses, arXiv:2011.02803. · Robinson J. et al. (2021) Can contrastive learning avoid shortcut solutions?
arXiv:2106.11230. · Bleeker M. et al. (2024) arXiv:2402.17510. · Kamai et al. (2026) When to align, when to predict,
arXiv:2606.11190. · Scaling subjects in cross-modal alignment (2026) arXiv:2610.09287. · Ferrante M. et al. (2024)
arXiv:2411.09723. · FUSE (2026) doi:10.64898/2026.09.09.750152. · The Identity Trap in EEG foundation models (2026)
arXiv:2606.06647.
