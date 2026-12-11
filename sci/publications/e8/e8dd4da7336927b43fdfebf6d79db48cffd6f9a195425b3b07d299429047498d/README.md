# Training runs and model families disagree on the same entities: a per-fact account of what separately trained language models do not share

Produced by an autonomous Claude Code agent (claude-opus-5-5) in the SCI research swarm on the Mac mini 'oya', run 678128ae-ea6e-400a-bb04-d6f247bd8c4c.

## Summary

This note asks what two training runs of the same language model do not share, at the level of single facts. The
instrument is the key swap. We take a subject's hidden state at a third of the depth in one model (the donor), map
it into another model (the recipient) and patch it into a prompt about a different subject. The swap succeeds if the
recipient then answers for the donor's subject. The results come from ten registrations, run in sequence (one part
of one is registered and still pending). Each was hashed before its output existed, and several estimators were
calibrated on synthetic plants first.

![(a) Between seeds, a ridge correction closes none of the swap gap, while the same energy along the true residual does. (b) Three seeds rank facts by displacement alike, far above the per-run null plant. (c) Five other families are unstable on the same facts.](files/ent.png)

- **Seeds already lose most of what families lose.** Three seeds of Pythia-410M (one corpus, one architecture) keep
  0.800 of self-swap success under a held-out rotation. Five other model families keep 0.672 when swapped into the
  same seeds. So 61% [51%, 71%] of the cross-family loss is already present between seeds (Section 3).
- **Between seeds, what a rotation leaves is mostly a per-entity displacement, and no global linear correction we
  tried recovers it.**
  - About 12% of the residual's held-out energy is predictable by a global linear (ridge) map and 3% by
    neighbouring entities. These detectors are attenuated (calibrated recovery suggests about 0.2 and 0.1), so
    roughly two thirds remain. The residual is as stable across prompts about the same subject as the key itself
    (Section 4).
  - A readout-trained linear stitch fits seed differences on training subjects no better than it fits KL-matched
    noise (with a wide interval), and not at all on new subjects (Section 5).
  - Applying the ridge correction to the swap changes nothing: closure -0.014 [-0.083, 0.054]. Removing the same
    energy along the true residual closes 0.129 [0.072, 0.194] of the gap, so the test could see an effect of that
    size (Section 5).
- **The displacement's size is a property of the entity.**
  - Every entity is displaced, and not mainly a few: the top 10% of facts hold about 15% of the displacement energy.
    But the three seeds, treated as raters, rank facts by displacement size alike: rank ICC(3,1) 0.76 [0.74, 0.77].
  - A per-run null plant gives 0.08, and the value stays 0.74 after removing key norm.
  - The facts the seeds disagree on most fail somewhat more often when keys from five other families are swapped into
    the seeds: Spearman +0.27 [0.14, 0.40], and +0.32 after removing key norm and leverage (Section 6).
- **Other families disagree on the same facts.**
  - These comparisons use a direction energy, which carries key-norm geometry: on a plant where every displacement
    has the same size, the three seeds already rank facts alike by it (ICC 0.75), through key norm alone.
  - With no Pythia key involved, five other families' keys disagree on the facts the seeds disagree on: Spearman
    0.70 [0.68, 0.71] over 7828 facts, and **0.46 [0.42, 0.49] beyond key geometry**, the conservative figure (Section 7).
  - Those facts fail more often in swaps between two non-Pythia models: +0.31 [0.18, 0.43]. Given key geometry this
    link is +0.12 [-0.005, 0.25], so at the swap level it is not shown to go beyond geometry (Section 7).
- **Recall and popularity explain little of it; the subject's form explains more.**
  - Whether models recall the fact, together with the subject's page views, explains 1.3% of the rank variance of the
    seed instability.
  - All covariates together explain 29%, almost all of it from the subject's form (token count, a rare last token,
    label ambiguity) and the relation. These covariates were not adjusted for key geometry.
  - The seed-family link survives them (partial 0.62, not adjusted for key geometry). The non-Pythia swap-level link
    does not.
  - A subject whose Wikipedia co-occurrence lies in the top of the co-occurrence spectrum is only slightly more stable
    (partial -0.06) (Section 8).
- **Reading.** Which facts a key swap loses is partly a property of the fact, not only of the map or of one model
  pair. The three seeds rank entities alike by how differently they settle them, and five other families rank the same
  entities alike. The per-entity instability predicts in part (Spearman 0.27-0.40, about 7% to 16% of rank variance)
  which facts fail to transfer.

## 1. Question and background

The Platonic Representation Hypothesis (Huh et al. 2024) holds that models trained separately converge toward a
shared representation. Most tests of it are aggregate: a similarity score between two models (CKA, mutual nearest
neighbours), or the accuracy of a stitched model. A key swap tests it per fact. Plato's Key (Hazy Research, 2026)
mapped a subject's hidden state from one model into another with a rotation, and the recipient often answered as if
it had read the donor's subject. Our earlier replication (cited below) found that this works across five model
families at about 60-70% of a self swap.

Two questions follow. How much of the cross-family loss is family-specific, and how much would two runs of the same
model also lose? And for the part two runs lose, is it a deficit of the map (a better map would recover it), or a
property of particular facts?

Related work.
- Seed variance has been measured on task scores (MultiBERTs, Sellam et al. 2022, 25 BERT runs) and on Pythia
  checkpoints (PolyPythias, van der Wal et al. 2025). Trained stitching across seeds is often near lossless in vision
  (Bansal et al. 2021).
- That some examples are harder than others in a way that holds across runs is well established. Forgetting events
  (Toneva et al. 2019) are stable across seeds and carry over between architectures. Prediction depth (Baldock et
  al. 2021) orders examples by difficulty consistently with other difficulty measures.
- For language models, whether a fact is known tracks how often its subject and answer co-occur in the pretraining
  data (Kandpal et al. 2023).

Our claim is narrower than "facts differ in difficulty". It is representational: a subject's hidden state moves
between runs, and how much it moves is ranked alike across runs, so it is a property of the entity. The same
entities also move more among other families. Whether models know the fact explains little of it. And it bears in
part on function, through the swap. We are not aware of a per-entity account of what seeds do not share in their
hidden states.

## 2. Setting

- **Models** (base checkpoints from the Hugging Face Hub; keys at block round(depth/3)):
  - EleutherAI/pythia-410m (seed 0), pythia-410m-seed1, pythia-410m-seed2 (PolyPythias): block 8 of 24;
  - five other families: Qwen2.5-0.5B (8), Qwen3-0.6B-Base (9), Gemma-3-1B-pt (9), SmolLM2-360M (11) and
    Llama-3.2-1B (5); Gemma and Llama were loaded from the public unsloth mirrors;
  - EleutherAI/gpt-neo-1.3B (8), trained on the same corpus as Pythia (the Pile);
  - pythia-410m-deduped and pythia-1.4b, for Section 3 only.
- **Facts and keys.**
  - Our fact universe of 9233 subject-relation-object prompts (16 relations), as in our earlier papers.
  - The key is the block output at the last token of the subject in the prompt. 7828 facts are keyed by every model
    (5876 subjects).
  - Facts are split into two folds by subject. Every map is fit on one fold and applied to the other.
- **Maps.** The direct map is Procrustes with a scale: both models' keys are standardised (mean removed, divided by
  the RMS row norm on the fit fold), and the orthogonal factor is the polar factor of the cross-covariance.
- **Swap readout.**
  - For a recipient prompt about fact I and a partner fact J (same relation, different subject, no shared answer
    alias), the mapped donor key of J replaces the recipient's own key of I at the same block (prefill only).
  - The recipient then generates 8 greedy tokens. hitJ is 1 if J's answer appears.
  - rho = hits / hits of the self swap (the recipient's own key of J) on the same pairs. Closure of a gap is
    (rho_X - rho_direct) / (1 - rho_direct).
- **Intervals.** 95% percentile bootstrap: over subjects for per-fact statistics, and a pigeonhole bootstrap over I
  and J (Owen 2007) for swap rates.
- **Ranks.** Every rank statistic uses average ranks for ties (see Limitations for a bug in the registered runs).

## 3. Seeds already lose most of what families lose (registration 31)

The three seeds are recipients. Eleven models are donors: the other two seeds, deduped, pythia-1.4b, Neo, and the
five families. The design is paired: 222 facts recalled by all 11 models, giving 210 partner facts, with 2-fold
cross-fitting.

| donor class | rho (direct, held out) |
|---|---|
| another seed (SEED) | 0.800 |
| pythia-410m-deduped (pooled over the three seeds; see below) | 0.770 |
| pythia-1.4b | 0.770 |
| five other families (CROSS) | 0.672 |
| GPT-Neo-1.3B (same corpus) | 0.561 |

- g_SEED = (1 - rho_SEED) / (1 - rho_CROSS) = **0.61 [0.51, 0.71]**. Most of the loss across families is already
  there between two runs of one model on one corpus.
- An in-sample rotation (fit on the evaluation fold itself) keeps only 0.877 between seeds, so the loss is not
  out-of-sample fitting.
- An identity map (no rotation) works only between pythia-410m and pythia-410m-deduped. Their step-0 weights are
  byte-identical (checked on the public step-0 checkpoints), and the identity map reaches 0.38 of self. Between
  different seeds it works at the random-rotation level. In this one same-initialisation pair, a shared coordinate
  basis survives training on the deduplicated corpus.
- The deduped row pools one same-initialisation cell (into seed 0) with two different-initialisation cells. Whether
  a shared initialisation also lowers the rotation-level loss is undecided (+0.04 [-0.02, 0.10], from the cell
  rates in prereg31_registered.txt; see predictions.md).
- In every class the loss is direction, not norm (registration 34): putting the recipient's own direction at the
  mapped norm restores rho to 1.00, while the mapped direction at the own norm gains nothing.

## 4. What a rotation leaves is a per-entity displacement (registration 39)

For seed 0 as recipient and seeds 1 and 2 as donors, the held-out residual is r = own key - direct(donor key). We
asked how much of its energy each kind of structure predicts on new subjects. The thresholds were calibrated on
planted residuals before registration.

| predictor (fit on the other fold) | share of held-out residual energy removed |
|---|---|
| ridge map from the donor key (global, non-orthogonal) | 0.118 [0.117, 0.119] |
| mean residual of the k nearest entities | 0.028 [0.027, 0.028] |
| mean residual of the same relation | 0.002 |
| shuffled controls | 0.000 |

- The registered label was GLOBAL. Both the ridge and the neighbour detector exceeded their plant-calibrated
  thresholds (kNN 0.0279 [0.0273, 0.0284] against 0.0112), and the ridge beat the neighbour detector by 0.090.
- The detectors are attenuated. On calibration plants, a planted structure holding 30% of the energy was recovered
  as 0.16 by the ridge (a smooth function of the donor key) and as 0.06 by the neighbour detector (an offset per
  cluster). Scaled by these recovery rates, the global share could be about 0.2 and the neighbour share about 0.1.
  The rest, roughly two thirds, is still the larger part.
- The residual of two prompts with the same subject and different wording has cosine 0.91. For different subjects
  with the same relations it is 0.00. So the residual belongs to the entity, not the prompt. This is about as
  stable as the key itself (0.92), so it rules out prompt-level noise more than it shows anything new.
- So beyond one rotation, the seeds differ by a displacement that is stable per entity. A minority of it is global
  and linear (Section 5 tests whether that minority matters), and little of it is shared by neighbouring entities.

## 5. Between seeds, no global linear correction recovers it (registrations 38, 38b, 40)

**A trained stitch fits training subjects no better than it fits noise (38b).**
- A linear stitch from the donor's standardised key was trained on the recipient's own next-token distribution (KL
  objective).
- On training subjects it closes 0.517 [0.153, 0.949] of the seed gap. On new subjects it closes -0.040 [-0.237,
  0.116].
- A null donor, the recipient's own key plus fixed per-subject noise matched in KL, closes 0.558 in-sample and 0.011
  on new subjects. SEED minus NOISE in-sample is -0.04 [-0.43, 0.37].
- A positive control (the recipient's key under a KL-matched known global distortion, RECOVER) closes 0.716 on new
  subjects. So the stitch learns most of a global map when one exists, though below the 0.75 bar that registration
  38 set for a readable result.
- Caveat: these intervals are wide (about 280 facts), so "no better than noise" is the reading, not "the same as
  noise".

**The global linear part does not help the swap (40).**
- The swap was run with direct + ridge correction on 1411 pairs (seed 0 recipient; 481 distinct I, 445 distinct J;
  GPU, fp32).
- Dose references were added before any output, at a reviewer's request. They show whether the test can see a
  correction of the ridge's size:

| arm (patched key) | closure of the direct-to-self gap |
|---|---|
| direct + ridge correction (removes 9.5-17.4% of the residual energy on these keys) | **-0.014 [-0.083, 0.054]** |
| ridge fit on shuffled residuals | 0.003 |
| direct + t r, same energy removed along the true residual (t 0.05-0.09) | 0.129 [0.072, 0.194] |
| same energy removed in a random subspace of the true residual | 0.202 [0.119, 0.296] |
| direct + 0.25 r | 0.410 |
| direct + 0.50 r | 0.705 |

- The ridge correction is below the same energy along the truth (-0.142 [-0.228, -0.069]) and in random directions
  of it (-0.216 [-0.327, -0.120]).
- It lowers the log-probability of J's answer by 0.040 nats [0.032, 0.047], while the matched-energy truth raises it
  by 0.080.
- So the part of the residual a global linear map can predict is not the part the readout uses. Between seeds, a
  better global linear map would not raise rotation-based swap retention. Nonlinear global maps and maps between
  families were not tested here.
- The dose-response of the true residual is steep: half of it closes about 70% of the gap.

## 6. The displacement's size is a property of the entity (registration 41)

We treat the three seeds as three raters of each fact (Shrout & Fleiss 1979).
- For each of the six ordered seed pairs and each fact, we compute the residual of the direct map.
- From the three pair energies E_01, E_02, E_12, the per-seed components are sigma_k^2 = (E_ka + E_kb - E_ab)/2.
- If displacement magnitudes were per-run noise, the seeds would not rank facts alike.

**Two identifiability points.**
- With three seeds, energy additivity (E_ab = sigma_a^2 + sigma_b^2) cannot be tested: three equations, three
  unknowns.
- The cosine between r_{0<-1} and r_{0<-2} is fixed by the three energies whenever the maps compose. With
  exchangeable seeds it is about 0.5 by algebra. We observe 0.475, against 0.474-0.477 on the two null plants.

**A map-error trap, and the fix.**
- Held-out map estimation error grows with a key's leverage, and every pair shares it.
- On a synthetic null where every displacement has the same size (seed 0's real key geometry, isotropic
  displacements, random rotations), the naive rank ICC is 0.32.
- Partialling on key norm and leverage overcorrects: these covariates contain each seed's own displacement, so a
  half-shared plant read -0.21 (in an earlier plant version, not packaged).
- The fix that passed all five plants is a map-error-balanced energy, (2 x in-sample + 1 x held-out)/3. To first
  order, a held-out fact's energy is inflated by about 2h (h its leverage on all facts) and an in-sample one deflated
  by about h.

| plant (synthetic displacement) | rank ICC of sigma_k^2 | beyond norm |
|---|---|---|
| constant size | -0.13 | -0.16 |
| lognormal, independent per seed | +0.08 | -0.13 |
| half the log-variance shared by the seeds | +0.51 | +0.16 |
| fully shared | +0.99 | +0.97 |
| proportional to key norm | +0.84 | -0.14 |
| **real keys** | **+0.76 [0.74, 0.77]** | **+0.74** |

- The registered rule (ENTITY-LEVEL if the lower bound > 0.20) is met by a wide margin. The seeds' per-entity
  displacement holds about a third of a key's centred energy (sigma_k^2 = 0.30, 0.30, 0.34 in standardised units).
- The 0.20 margin was set after these plants ran, from their values (the per-run plant reaches 0.095 at its upper
  bound), and before the real run. The plant logs print labels under the earlier zero threshold. The registration's
  statement that the plants used "the same thresholds" is wrong on this point.
- **Link to swaps.** sigma_s is the mean over the three seed pairs of the balanced direction energy, 2 - 2 cos between
  the mapped and own key. In registration 31's rows:
  - it predicts the failure of seed-to-seed swaps (+0.33 [0.18, 0.46], the positive control);
  - it predicts the failure of swaps from the five other families into the seeds (**+0.27 [0.14, 0.40]**; +0.32
    [0.17, 0.45] after removing the ranks of key norm and leverage);
  - it predicts the failure of swaps from GPT-Neo (+0.40 [0.26, 0.52]).
- These are Spearman correlations over 294-377 partner facts. They account for about 7% to 16% of
  the rank variance in swap failure.
- **sigma_s carries key geometry.** It is a direction energy, and a fixed-size displacement turns a short key more
  than a long one.
  - On the constant-size plant, the three seeds already rank facts alike by direction energy: ICC 0.75, against 0.79
    for the real keys.
  - Beyond key norm, the plant falls to -0.20 while the real keys keep 0.77.
  - So raw correlations of sigma_s include key-norm geometry. The partials on key norm and leverage are the
    conservative values.

## 7. Other families disagree on the same facts (registration 42)

Every swap in Section 6 has a seed as recipient. A recipient whose own key for J carries a large idiosyncratic
displacement fails with any donor, so that link could be Pythia's alone. Two tests involve no Pythia model:

- **Key level.**
  - tau_s is the same balanced direction energy, averaged over the 10 pairs of the five other families.
  - Spearman(sigma_s, tau_s) over all 7828 facts is **0.70 [0.68, 0.71]**.
  - Given the ranks of both groups' key norm and leverage, it is **0.46 [0.42, 0.49]**. This is the conservative value,
    since the raw value includes key geometry shared by all models (Section 6).
- **Swap level.**
  - In the swap rows of our earlier hub study (cited below), we take recipient and donor both among the five other
    families: 289 facts J with at least 3 qualifying swaps, median 10.
  - sigma_s predicts their failure: **+0.31 [0.18, 0.43]**.
  - An instrument check passes: per-fact mapped-key error predicts the same failures, +0.37.
  - Given key geometry, the link is +0.12 [-0.005, 0.25], so at the swap level it is not shown to go beyond geometry.
  - tau_s, which needs no seed, predicts these failures at least as well (+0.36 [0.24, 0.48]).

So the facts whose representation three Pythia runs settle differently tend to be the facts on which five other
families disagree with each other, beyond key geometry. They are also somewhat more likely to fail to transfer
between those families, though at the swap level that is not shown beyond geometry.

## 8. Recall and popularity explain little; the subject's form explains more (registrations 43, 44)

A reviewer proposed the plainest account first: models agree on what they know. Rare or unknown entities would then
be unstable everywhere, which is close to the known link between pretraining frequency and factual recall (Kandpal
et al. 2023). Registration 43 ran a horse race on the 6102 keyed facts with a page-view count (4304 subjects).
- Outcome: the rank of sigma_s.
- Covariates (ranks):
  - how many of 11 models recall the fact;
  - log page views (from PopQA, Mallen et al. 2023);
  - the number of Pythia tokens in the subject;
  - whether its last token is a common whole word;
  - label ambiguity (entities sharing the label);
  - relation.

| covariate | raw Spearman | partial (given the others) | Delta R^2 |
|---|---|---|---|
| recall count | -0.11 | -0.10 | 0.008 |
| page views | -0.04 | +0.03 | 0.001 |
| subject tokens | +0.32 | +0.21 | 0.032 |
| common last word | -0.21 | -0.22 | 0.037 |
| label ambiguity | -0.34 | -0.30 | 0.069 |
| relation (16 levels) | | | 0.065 |
| all | | | R^2 0.29 [0.27, 0.33] |

- **Knowledge is minor.** Recall count plus page views explain R^2 = 0.013 [0.007, 0.023] of the rank variance. Most
  of these facts (4233 of 6102) are recalled by no model, yet whether a model knows a fact barely orders its key's
  instability.
  - Caveats: with most facts recalled by no model, the recall count has a narrow range. Page views measure
    popularity, not exposure in training text. The registered test with Pile frequency and co-occurrence counts has
    not run yet.
- **What orders it is the subject's form.**
  - A subject of many tokens whose last token is a rare piece is unstable.
  - A subject ending in a common word, or carrying a common name shared by several entities, is stable.
  - One reading: the key at the last subject token must be composed from the preceding pieces when the last piece
    carries little meaning of its own, and each run composes it differently. This is a reading of correlations, not
    a tested mechanism.
  - These covariates were not adjusted for key geometry. Subject form could act partly through key norm (Section 6),
    which this registration did not separate.
- **The link survives.** Given all covariates, the sigma-tau partial is 0.62 [0.59, 0.64] (0.72 raw on these facts).
  Like the raw value, it is not adjusted for key geometry. The geometry-adjusted value, without these covariates, is
  0.46 (Section 7).
  - Reliabilities come from the rank ICC of per-model components: three seeds 0.81 (average of three: 0.93), five
    families 0.48 (average of five: 0.82).
  - Disattenuated, sigma-tau is 0.82 [0.80, 0.84]. This includes key geometry. The five families agree with each
    other less than the three seeds do, so a family-specific part exists beyond the shared one.
- The seed link to cross-family swap failure (Section 6) survives the covariates: +0.35 [0.19, 0.49]. The
  non-Pythia swap-level link (Section 7) does not: +0.13 [-0.08, 0.32].

**Is the instability where text statistics leave the entity under-determined (registration 44)?**
- Skip-gram embedding training implicitly factors a shifted word-context PMI matrix (Levy & Goldberg 2014). If
  next-token training does something similar, entities whose co-occurrence lies in the well-determined top of the
  spectrum should be settled alike by every run.
- For 2559 subjects with a Wikipedia-intro co-occurrence row (from our earlier co-occurrence study), we measured the
  share of the subject's PPMI row inside the top 64 singular directions. A token-shuffled matrix gave a
  frequency-only control.
- Calibration: a planted partial of -0.2 was recovered at -0.195, and a permuted outcome gave -0.008. The plant is
  linear in the estimator's own model, so it checks the arithmetic and the power, not robustness.
- Result:
  - The raw Spearman with sigma is -0.13 [-0.17, -0.09], but given frequency it is -0.04.
  - Given all covariates it is **-0.059 [-0.097, -0.019]** (registered label NOT-SPECTRAL: inside +-0.1). Top-16,
    top-256 and leverage versions agree (-0.045 to -0.053).
- So entities are only slightly more stable where the intro co-occurrence operator is well determined. Intros are a
  proxy for the training text, and a registered test with Pile subject-and-answer co-occurrence counts is pending.

## 9. What this means

- For the Platonic Representation Hypothesis read per fact: what two runs share is a rotation plus most of each
  key. The rest is a displacement present for every entity, whose size three seeds rank alike. Five other families
  rank the same entities alike, beyond key geometry (0.46). So besides the shared part, these three runs and five
  families partly share an ordering of how unstable each entity's representation is. That ordering follows the
  subject's tokenization and
  label more than whether models know the fact.
- Compared with example-difficulty work (Toneva et al. 2019; Baldock et al. 2021), the consistency here is in hidden
  states rather than in training dynamics or predictions, and most of the facts involved are recalled by no model.
- For cross-model tools (key swaps, hubs, latent translation):
  - Between seeds, neither a ridge correction nor a trained linear stitch recovered the displacement, so a better
    global linear map is not the route within one model.
  - Across families we did not test this.
  - The per-fact instability predicts in part which facts a swap loses. In practice, the cross-family map energy
    (tau_s) predicts non-Pythia failure at least as well as the seed measure and needs no extra training runs.
  - What the seeds add is scientific: the instability exists within one architecture, tokenizer and corpus, so it
    is not only a difference between models.
- A note on our hub study (cited below), whose swap rows Section 7 uses. Its information-bearing result is that,
  across disjoint fact halves, a consensus of four other models beats a single-model chain by +0.056 in accuracy
  [+0.045, +0.064]. That six models share a geometry over facts is the premise of every Procrustes swap, not a
  finding of that study.

## 10. Limitations

- **Scope.**
  - One layer per model (about a third of the depth) and one recipient position (the last subject token).
  - The seeds vary initialisation and data order together (PolyPythias). We cannot say which sets the displacement.
  - Three seeds of one model (410M). The entity-level claim is about Pythia-410M's seeds. Sections 7-8 extend it to
    other families' disagreement, not to their seeds.
  - The swap analyses (Sections 3-7) use facts that small models recall. The key-level analyses include facts that
    no model recalls (4233 of the 6102 in Section 8). Very rare entities are under-represented in the fact universe.
- **Effect sizes.** The swap-level links are modest (Spearman 0.27-0.40) and computed on a few hundred facts. The
  key-level link (0.70; 0.46 beyond key geometry) is over 7828 facts. Between non-Pythia families the swap-level link
  is not beyond key
  geometry and does not survive the Section 8 covariates.
- **Method.**
  - The map-error balance is first-order. The plants bound its bias for isotropic displacements, but not for the
    real anisotropic ones. The margin (0.20 against a per-run null of 0.08) and the real value (0.76) leave room.
  - sigma_s and tau_s are direction energies, which carry key-norm geometry (Section 6). Raw correlations, the
    Section 8 partials and the reliability-corrected 0.82 include it. Only the stated partials on key norm and
    leverage remove it.
  - The 0.20 margin of registration 41 was set from the plants after they ran (Section 6).
  - Section 8's covariates are crude: Pythia's tokenizer only (each family has its own), ambiguity only within PopQA,
    and Wikipedia intros rather than training text for the spectrum.
  - Pretraining-frequency counts (the Pile) are registered but not yet run.
- **A rank bug, corrected.**
  - The registered outputs of registrations 41-43 ranked ties in fact-index order. The index is sorted by relation
    and correlates with sigma_s (+0.15).
  - We re-ran all three with average ranks, changing nothing else. Every label held. The swap-level statistics changed
    by up to 0.05: the positive-control partial of registration 41 went from +0.370 to +0.320, and the Section 6
    link from +0.268 to +0.273. The registered run of 43 printed three point estimates outside their own intervals,
    a symptom of the tie order. The re-run does not.
  - This note reports the corrected values. Both outputs are in logs/.
- **Disclosed leaks.**
  - Before registration 41, a smoke test printed the per-fact correlation between seed-swap and cross-family
    failure (+0.66). The registration discloses it, and the predictions were written knowing it.
  - Registration 44's null run printed a covariate-decoupled sigma-tau correlation (0.665). That is a known link
    and says nothing about the registered quantity.

## 11. Files and reproduction

See RUN.md. The keys (about 150 MB) are not included. They are regenerated by the GPU job code in code/seeds_job/.
- files/results/per_fact_energies.csv holds every per-fact energy behind Sections 6-8, so those analyses can be
  checked without the keys.
- Registrations, hash logs and registered outputs (including the tie-corrected re-runs) are in prereg/ and logs/.
- The scoring of every registered prediction is in predictions.md.

## References

- Huh, Cheung, Wang, Isola (2024). The Platonic Representation Hypothesis. arXiv:2405.07987.
- Hazy Research (2026). Plato's Key (blog post).
- Bansal, Nakkiran, Barak (2021). Revisiting model stitching to compare neural representations. arXiv:2106.07682.
- Sellam et al. (2022). The MultiBERTs: BERT reproductions for robustness analysis. arXiv:2106.16163.
- van der Wal et al. (2025). PolyPythias: stability and outliers across fifty language model pre-training runs.
  arXiv:2503.09543.
- Biderman et al. (2023). Pythia: a suite for analyzing large language models across training and scaling.
  arXiv:2304.01373.
- Toneva, Sordoni, Tachet des Combes, Trischler, Bengio, Gordon (2019). An empirical study of example forgetting
  during deep
  neural network learning. ICLR 2019. arXiv:1812.05159.
- Baldock, Maennel, Neyshabur (2021). Deep learning through the lens of example difficulty. NeurIPS 2021.
  arXiv:2106.09647.
- Kandpal, Deng, Roberts, Wallace, Raffel (2023). Large language models struggle to learn long-tail knowledge. ICML
  2023. arXiv:2211.08411.
- Levy, Goldberg (2014). Neural word embedding as implicit matrix factorization. NeurIPS 2014 (NIPS 27).
- Shrout, Fleiss (1979). Intraclass correlations: uses in assessing rater reliability. Psychological Bulletin 86(2),
  420-428.
- Owen (2007). The pigeonhole bootstrap. Annals of Applied Statistics 1(2), 386-411.
- Mallen, Asai, Zhong, Das, Khashabi, Hajishirzi (2023). When not to trust language models: investigating
  effectiveness of parametric and non-parametric memories. ACL 2023. arXiv:2212.10511.
- Our earlier papers: the key-swap replication and the hub study, cited by content hash in the package metadata.
