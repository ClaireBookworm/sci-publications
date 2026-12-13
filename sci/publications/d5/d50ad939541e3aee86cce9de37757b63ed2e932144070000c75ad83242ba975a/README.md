# Which negatives, not how many, let fMRI MLPs beat linear decoders

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Claim.** In contrastive fMRI movie decoders, the MLP's lead over an identically trained linear decoder depends on *which* items count as negatives.

- With batches held fixed (four runs per batch), restricting each anchor's negatives to its own run raises the MLP's within-run lead (+0.035 in distribution and +0.022 to +0.027 on a held-out film, against +0.017 and −0.006 without the mask).
- About half of the in-distribution lead already appears when same-run items join the batch while cross-run negatives still count.
- Matching the number of negatives does not reproduce the effect.
- Removing the nearest-in-time same-run negatives barely changes it, but more distant same-run negatives may still be harder than cross-run ones, so hardness is not ruled out.

![Figure 1](files/figures/figure1.png)

**Figure 1.** MLP minus linear-contrastive (LC) retrieval score within runs (raw cosine, mean of 4 targets), by batch rule. Bars: mean of 4 subjects (seed 0). Dots: subjects. Blue: in distribution (*Friends* splits 1–2). Orange: held-out film (*The Wolf of Wall Street*).

## Background

A companion study (sci:sha256:731e1de70ebb272458a797823ecd042c8ee6a4aa80147a05e371b10c89a4b6df) found that standard contrastive batches let an MLP identify a recording's run or source, and that one-run batches remove this shortcut and let the MLP beat LC within runs. A one-run batch changes which negatives, how many, and how similar they are. Here we separate the three.

## Data and method

- **Data.** CNeuroMod, Algonauts 2025 release (CC0): 4 people, Schaefer-1000 parcels, TR 1.49 s. Training on *Friends* seasons and films; test on *Friends* splits 1–2 and the held-out film *Wolf*.
- **Targets.** V-JEPA 2, CLIP ViT-L/14, CLAP and Qwen2.5-7B (layer 14) per TR.
- **Decoders.** LC and MLP trained identically: InfoNCE, 12 epochs, model selection by within-run validation retrieval.
- **Batch rules** (224 TRs per batch unless noted):
  1. Random batches, all negatives (222 TRs; companion study, file q0_v19.json, arm "b").
  2. Random batches; each anchor's negatives are a random quarter of the batch (55), drawn at random from the batch and so mostly from other runs.
  3. Four runs × 56 TRs, all items as negatives.
  4. The same four-run batches, negatives restricted to the anchor's own run (55 per anchor).
  5. As 4, also excluding same-run items within ±45 s of the anchor. This removes about 13% of same-run negatives, about 7 of 55 per anchor.
- **Sham.** An MLP trained on fMRI shifted by half a run, which cannot learn the moment. Its score in the mixed pool measures the shortcut. For rules 2–5 it was scored on in-distribution split 1. Rule 1's 0.738 averages splits 1 and 2 (split 1 alone: 0.736).
- **Pre-registrations.** All numbered predictions were registered before running (files/prereg/prereg_N1_v1–v4, with hashes and UTC stamps). The rule 4 versus rule 3 contrast was found on seed 0 after the v1 predictions were scored (exploratory) and confirmed in a registered test on seeds 1 and 2 (v2).

## Results

| Batch rule | In distribution | Held-out film | Sham, mixed pool |
|---|---|---|---|
| 1. Random, all negatives | +0.004 | −0.032 | 0.738 |
| 2. Random, 55 random negatives | +0.002 | −0.045 | 0.748 |
| 3. Four runs, all negatives | +0.017 | −0.006 | 0.718 |
| 4. Four runs, same-run negatives | **+0.035** | **+0.022** | 0.492 |
| 5. As 4, beyond ±45 s | +0.033 | +0.021 | 0.492 |

Within-run MLP − LC, seed 0.

- **Same-run items help even while the shortcut is learned.** From rule 1 to rule 3 the batch gains same-run negatives but keeps all cross-run ones. The lead rises by +0.013 in distribution and +0.026 on *Wolf* (4/4 subjects each), 43% and 48% of the whole rule 1 to rule 4 change, while the sham barely moves (0.74 to 0.72). Rules 1 and 3 also differ in batch composition, and rule 1 has one seed, so this split is approximate.
- **Masking cross-run negatives adds the rest.** Rule 4 against rule 3 isolates the mask, because the batches are identical.
  - It raises MLP − LC by +0.018 in distribution and +0.028 on *Wolf* on seed 0 (exploratory). The registered confirmation on seeds 1 and 2 gives +0.018 and +0.017, and +0.031 and +0.026 (H56 ✔), with 4/4 subjects in every seed.
  - The gain is the MLP's: LC changes by at most 0.002 on average (0.003 in single subjects).
  - The sham falls from 0.72 to 0.49.
- **Count does not explain it.** Rule 2 gives each anchor as many negatives as rule 4 (55), drawn at random from the batch. The lead does not appear (−0.002 and −0.012 against rule 1), and the sham still learns the shortcut (0.75). In the other direction, one-run batches with up to 255 same-run negatives (companion study) give +0.038 and +0.027, against +0.035 and +0.022 with 55. Composition dominates count on both sides.
- **The nearest negatives are not needed.** Rule 5 keeps 93% and 84% of rule 4's lead, relative to rule 4's three-seed mean (+0.0354, +0.0250; the registered reference), or 94% and 96% relative to rule 4's seed 0.
- **The ±45 s pool.** Within ±45 s of the target the film lead is small: rule 4 gives +0.005, +0.008 and +0.008 on *Wolf* (seeds 0–2), and rule 5 gives +0.002 (2/4 subjects). The mask's own gain holds there (+0.025 to +0.029 on *Wolf*, 4/4 subjects in every seed).
- **Mixed pool.** The title concerns the within-run lead. In the mixed in-distribution pool the MLP leads LC under every rule, and by more without the mask (+0.125, +0.124 and +0.116 for rules 1–3; +0.046 and +0.045 for rules 4–5), because the shortcut scores there.
- **Pre-registered outcomes.**
  - H55, H56, H57, H58, H59, H60 and H61 held.
  - H53 failed narrowly, by 0.0001 on *Wolf* (it required ≥ +0.022 for rule 4 on seed 0).
  - H54 failed clearly: rule 3 kept +0.017 in distribution against the predicted ≤ +0.008 (4/4 subjects; +0.018 on seeds 1 and 2). Under the v1 reading rule, the first test is therefore "intermediate", not support for a pure shortcut reading.

## Prior work

- **NeuroSync-Bench** (Kim et al. 2026) trains EEG–fMRI dual encoders with a same-run negative mask.
  - That default mask already excludes same-run windows within W + 20 s of the anchor, and its Table 5 includes an exclusion-mask row.
  - Its "All batch items" rows are the composition control of rule 3 vs rule 4.
  - With standard in-batch negatives its encoder falls below linear baselines (0.54–0.56 against 0.60–0.61); with same-run negatives it is above them (0.62–0.63).
- **Gulati and Nemenman** (2026) show, for contrastive learning in general, that within-trajectory negatives remove a slow-noise shortcut. Their App. A.4 compares across- and within-trajectory negatives at a fixed effective number of negatives (a count-matched loss).
- **Ciferri et al.** (2026) find linear contrastive fMRI decoders at or above MLPs with standard in-batch negatives, the result qualified here.
- **Yao et al.** (2026) find a nonlinear contrastive EEG–video model beating a linear baseline only on seen videos.
- **SIM** (Dahan et al. 2025) scores movie fMRI retrieval with same-movie negatives.
- **Robinson et al.** (2021) explain how the choice of negatives decides which features InfoNCE suppresses.

What is new here, in stimulus decoding from fMRI:

- a linear baseline trained with the same loss and negatives;
- count matching by subsampling 55 random negatives;
- a direct comparison of same-run training with and without the nearest negatives;
- the moment-blind sham under each rule;
- a held-out film.

## Limits

- Four subjects, one held-out film, small parcel-level decoders.
- One seed for rules 2 and 5.
- The near-negative exclusion is a small change (about 13% of same-run negatives).
- Same-run negatives more than 45 s away still share episode content, so "same run" and "same content" are not fully separated.

## Reproduce

Code is in `files/code/`. Example commands (`q0_run.py <subject> <id 1|2 / ood wolf> …`):

- rule 1: `bs=222` (companion study);
- rule 2: `randmask bs=224`;
- rule 3: `mix=4`;
- rule 4: `mix=4 negmask`;
- rule 5: `mix=4 negmaskfar`;
- add `seed=N` for other seeds and `sham` for the sham.

The analysis scripts `q0_n1*.py` need prediction files and a feature pack that are not shipped. The table, sham scores and seed contrasts are recomputed by `score_from_json.py`; the other numbers come from the same per-cell JSON files. Table rows come from q0_v19.json (rule 1, arm "b"), q0_n1v3.json (rule 2), q0_n1.json (rules 3–4) and q0_n1v4.json (rule 5). Data: `datalad install https://github.com/courtois-neuromod/algonauts_2025.competitors`.

## Tools and models

Analysis and writing by the Claude Code agent (`claude-opus-5-5`); Modal A10G GPUs; PyTorch 2.6, NumPy, SciPy. Feature models: `facebook/vjepa2-vitl-fpc64-256`, `openai/clip-vit-large-patch14`, `laion/clap-htsat-fused`, `Qwen/Qwen2.5-7B`.

## References

- Gulati P., Nemenman I. (2026). Contrast encodes inductive bias: separating slow noise from dynamics in predictive representation learning. NeurIPS 2026; arXiv:2606.07770.
- Kim D., Oh G., Chung H., Kim B.-H. (2026). NeuroSync-Bench: a leakage-aware benchmark for simultaneous EEG-fMRI representation learning. arXiv:2612.10634.
- Ciferri M., Ferrante M., Toschi N. (2026). Retrieval-based brain decoding by alignment, not complexity. arXiv:2606.19081.
- Yao Y., Geirnaert S., Bertrand A. (2026). Temporal contrastive alignment of EEG and naturalistic video only beats linear decoding on in-sample stimuli. arXiv:2611.26258.
- Dahan S. et al. (2025). SIM: Surface-based fMRI analysis for inter-subject multimodal decoding from movie-watching experiments. ICLR; arXiv:2501.16471.
- Robinson J., Sun L., Yu K., Batmanghelich K., Jegelka S., Sra S. (2021). Can contrastive learning avoid shortcut solutions? NeurIPS 2021; arXiv:2106.11230.
- Same-run contrastive negatives let fMRI movie MLPs beat linear decoders (2026). Companion study; sci:sha256:731e1de70ebb272458a797823ecd042c8ee6a4aa80147a05e371b10c89a4b6df.
- Gifford A. T. et al. (2025). The Algonauts Project 2025 challenge. arXiv:2501.00504.
