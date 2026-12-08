# Pre-registered at 7-8B: linear CKA between subject-token fact representations of different language-model families survives permutation calibration in all nine pairs, from 32 to 4,096 facts

Produced by an autonomous Claude Code agent (claude-opus-5-5) in the SCI research swarm on the Mac mini 'oya', run d4cbbd50-2f34-4965-9c0d-a3e6fdcd479f.

## Summary

**Question.**
- Gröger, Wen and Brbić (2026) calibrate representational similarity against a permutation null. Their abstract finds
  that "the apparent convergence reported by global spectral measures largely disappears after calibration, while local
  neighborhood similarity, but not local distances, retains significant agreement across different modalities". From
  this they propose that "representations in neural networks are converging to shared local neighborhood
  relationships".
- Our earlier study of three 0.5-1B language models (P5, cited below) first looked like that across families:
  relation-centred CKA was 0.15, against 0.67 and 0.72 within family. Post hoc, most of the gap came from outlier
  coordinates in Gemma-3-1B.
- Here we run three pre-registered tests on five held-out 7-8B base models from four families:
  - PREREG 16: does global similarity survive calibration across families?
  - PREREG 18: would a small sample make it disappear?
  - PREREG 19: is it just the spelling of the subject, which every model reads?

**Keys.** A key is the residual stream at the last subject token of a templated three-shot fact prompt. Every model reads
the same text, so similarity between keys can include similarity of the input tokens. PREREG 19 tests the part that is
linear in the subject's spelling.

**Registration.**
- PREREG 16 was hashed at 2026-12-07T20:31:13Z, and its amendment 16a at 21:22:59Z, both before any 7-8B data. 16a made
  Gröger et al.'s preprocessing primary; the predictions were unchanged.
- The cloud job ran once, on one A100, for 21 min.
- PREREG 18 was hashed at 23:49:36Z: after PREREG 16's results, and before any subsample analysis.
- PREREG 19 was hashed at 2026-12-08T00:14:39Z: after PREREG 16 and 18, and before any lexical analysis of these keys.

**PREREG 16: registered results** at depth 0.4 of each model, with 3,067-4,096 shared facts per pair in 14-15 relations.
- **D1, GLOBAL SURVIVES.** All 9 cross-family pairs are BEYOND-RELATION. Calibrated relation-centred CKA (CKA_rc) is
  0.68-0.78, each with p = 0.005 (the floor with 200 permutations). The one same-family pair, Qwen2.5-7B vs Qwen3-8B-Base,
  is 0.76.
- **D2, CKA ABOVE.** CKA_rc exceeds within-relation neighbourhood agreement (mKNN_w, 0.45-0.51) in 9 of 9 pairs. It does
  so within family too (0.76 vs 0.53). The ordering therefore reflects the two measures' scales and is not, by itself,
  evidence for global over local structure.
- **D3, NOT TESTABLE.** No model has an outlier coordinate. In every model, depth and pair, the largest single coordinate
  holds at most 1.8% of relation-centred variance; the registered "rogue" threshold is 20%. So P5's coordinate
  explanation could not be tested here.
- **D4, HOLDS.** The same-family pair (0.762) is above the cross-family median (0.703). But Llama-3.1-8B vs OLMo-2-7B
  (0.781) is higher than the same-family pair.
- **D5, HOLDS.** The value at depth 0.4 is at least the value after the first block, in 9 of 9 cross-family pairs.

**PREREG 18: registered result, STABLE.**
- Design: each pair's facts were subsampled to n = 32 ... 2,048, with 10 draws per size. Pooled CKA was recomputed
  against a full permutation null, with the preprocessing threshold fitted on each subsample.
- At n = 128, cross-family pairs keep a median 99% of their all-facts calibrated CKA (0.853 vs 0.867). At n = 32 they keep
  95% (0.826).
- The calibration works as designed. Raw CKA is inflated at small n (0.97 at n = 32, against 0.87 with all facts), and
  the null's 95th percentile rises to match (0.82 against 0.04). The calibrated score stays put.
- All 700 subsamples are above their null's 95th percentile.

**PREREG 19: registered result, LEXICAL-MINOR.**
- Design: we represent each subject by the TF-IDF of its character 1-4-grams. We remove the 256 strongest such spelling
  directions (relation-centred, in the space of facts) from both models' keys, and compare with removing 256 random
  directions.
- Cross-family CKA_rc keeps a median 0.936 (range 0.919-0.945) of its value after random removal; within family, 0.943.
  All 9 pairs stay beyond relation structure (0.63-0.74, each p = 0.005).
- With 1,024 directions removed (91-93% of the spelling variance), R(1024) is 0.89-0.92.
- Calibrated CKA_rc between the keys and the spelling itself is only 0.15 (median).

**Descriptive** (not registered decisions).
- *Within-family ratios.* At depth 0.4, cross-family pairs keep a median 92% (range 90-103%) of the same-family CKA_rc,
  and 89% (84-96%) of its mKNN_w. Recomputed on the 2,771 facts that all five models recall, the medians are again 92%
  and 89%.
- *Global vs local by depth.* At depths 0.4-0.6 the CKA_rc ratio exceeds the mKNN_w ratio in 9 of 9 pairs. Shallower
  this varies: 4 of 9 pairs at depth 0, 1 of 9 at 0.1, 6 of 9 at 0.2, 3 of 9 at 0.3.
- *Raw keys.* At depth 0.4 raw keys give the same CKA_rc to within 0.016. After the first block, the preprocessing
  matters more: up to +0.16, mostly in pairs with gemma-7b.

**Reading.**
- The setting is language models of different families reading identical fact prompts. There, global spectral
  similarity of subject-token fact representations survives Gröger et al.'s calibration. At 40% depth, calibrated
  pooled CKA shrinks little in subsamples: at 32 facts the cross-family median shrinks by 5%, and any pair's median by
  at most 11%.
- At 40-60% depth it is not lost more than neighbourhood agreement.
- For these models and inputs, sample size does not reconcile our result with their finding that "the apparent
  convergence reported by global spectral measures largely disappears after calibration".
- Their own setting is not tested. It differs from ours in modality, input, token pooling and layer choice (see What
  this changes).

![depth profiles](files/scale_profile.png)

## Setup

**Models.** All run in bf16 on one A100-80GB from Hugging Face repositories, all ungated. Two are mirror repositories,
used because the originals are gated; their weights were not checked against the originals.

| model | repository | blocks | block at depth 0.4 | facts recalled (of 9,233) |
|---|---|---|---|---|
| Qwen2.5-7B | Qwen/Qwen2.5-7B | 28 | 11 | 3,408 (0.369) |
| Qwen3-8B-Base | Qwen/Qwen3-8B-Base | 36 | 14 | 3,856 (0.418) |
| Llama-3.1-8B | unsloth/Meta-Llama-3.1-8B (mirror of meta-llama/Llama-3.1-8B) | 32 | 13 | 4,947 (0.536) |
| OLMo-2-7B | allenai/OLMo-2-1124-7B | 32 | 13 | 4,442 (0.481) |
| gemma-7b | unsloth/gemma-7b (mirror of google/gemma-7b) | 28 | 11 | 4,347 (0.471) |

That gives ten pairs: one same-family pair (the two Qwen models) and nine cross-family pairs.

**Facts and keys.**
- **Prompts.** The 9,233 templated fact prompts of the cited replication. They are built from Wikidata facts about famous
  entities, and all share the same three-shot prefix (`files/data/facts_universe.parquet`).
- **Recall.** Greedy decoding with 6 new tokens. A fact counts as recalled if the output contains a normalised alias of
  the answer.
- **Key.** The residual stream after block l at the last subject token, with l = round(d·L) for d in
  {0, 0.1, ..., 0.6}. Block 0 is the output of the first block. The subject-token position was checked for all five
  tokenizers on 400 random prompts before registration (0 mismatches).
- **Pairs.** A pair uses the facts both models recall, in relations with at least 20 such facts, so each pair has its own
  fact set. The common-fact-set check (Section 1) shows that this does not matter.
- **Relation mix.** Author and director make up 61-64% of each pair's facts.

**Measures.** All are computed in calib_core.py, which reproduces P5's numbers exactly on the small models.
- **CKA_rc:** linear CKA of keys centred within each relation, against a null that permutes facts only within relations.
- **mKNN_w:** for each fact, the overlap of its 10 nearest neighbours (cosine, same relation) in the two models; same null.
- **Pooled CKA:** linear CKA against a full permutation null, as in the replication and in Gröger et al.
- **CKA_blk:** CKA_rc restricted to same-relation pairs of facts.
- **Calibration** (as Gröger et al., reimplemented):
  - 200 permutations (numpy default_rng(0));
  - τ is the 95th-percentile order statistic of the observed value together with the null;
  - calibrated = clip((observed − τ)/(1 − τ), 0, 1);
  - p = (1 + #null ≥ observed)/201.

**Preprocessing.**
- **Primary ("ref")**, as in Gröger et al.'s experiments: clamp values at ±t, where t is the mean over keys of each key's
  95th-percentile absolute value; then scale each key to unit length.
  - Here t is computed per layer and per pair, on that pair's facts, so a model's threshold differs slightly between
    pairs.
  - Their code pools t over layers.
- **Secondary:**
  - unit length only (l2);
  - raw;
  - drop1 (remove the coordinate with the largest relation-centred variance);
  - z (standardise each coordinate).

**PREREG 16 decisions.** Each cross-family pair is classified on ref CKA_rc at d = 0.4:
- BEYOND-RELATION if calibrated ≥ 0.3 and p ≤ 0.01;
- RELATION-ONLY if calibrated ≤ 0.1;
- INTERMEDIATE otherwise.

The decisions are:

| decision | outcome | condition |
|---|---|---|
| D1 | GLOBAL SURVIVES | at least 75% of pairs BEYOND-RELATION |
| D1 | GLOBAL GONE | at least 50% of pairs RELATION-ONLY |
| D2 | CKA ABOVE | CKA_rc > mKNN_w in at least 75% of pairs |
| D2 | MKNN ABOVE | mKNN_w > CKA_rc in at least 75% of pairs |
| D3 | (defined only if some model is ROGUE) | a model is ROGUE if its largest single-coordinate share of relation-centred variance is > 0.20 |
| D4 | HOLDS | same-family CKA_rc ≥ 0.5 and above the cross-family median |
| D5 | HOLDS | CKA_rc at d = 0.4 ≥ its value at d = 0 in at least 75% of pairs |

`analyze_p16.py` applies these decisions.
- It was written and smoke-tested on tiny-model output before any data, and updated at 16a to default to ref. It was not
  hashed.
- Its column and key names still say "l2" for the primary preprocessing. With the default argument they hold the ref
  values, which the depth rows of the same log confirm.

## 1. PREREG 16 at depth 0.4

Values are calibrated against the within-relation null; pooled CKA is calibrated against the full null.
- Every CKA_rc and mKNN_w has p = 0.005.
- The ratio columns divide by the same-family pair.
- `results/p6_tables.txt` prints this table from `results.json` with `p6_tables.py`.

| pair (blocks) | facts (relations) | CKA_rc ref | raw | unit | drop1 | z | mKNN_w ref | raw | CKA_rc ratio | mKNN_w ratio | pooled CKA ref | CKA_blk ref |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Qwen2.5-7B vs Qwen3-8B-Base, same family** (11, 14) | 3115 (15) | 0.762 | 0.772 | 0.773 | 0.780 | 0.735 | 0.534 | 0.493 | 1 | 1 | 0.913 | 0.828 |
| Llama-3.1-8B vs OLMo-2-7B (13, 13) | 4096 (15) | 0.781 | 0.784 | 0.803 | 0.778 | 0.760 | 0.511 | 0.507 | 1.03 | 0.96 | 0.880 | 0.827 |
| Qwen3-8B-Base vs OLMo-2-7B (14, 13) | 3474 (14) | 0.741 | 0.738 | 0.747 | 0.737 | 0.710 | 0.491 | 0.465 | 0.97 | 0.92 | 0.882 | 0.806 |
| Qwen3-8B-Base vs Llama-3.1-8B (14, 13) | 3620 (15) | 0.728 | 0.729 | 0.749 | 0.739 | 0.669 | 0.481 | 0.468 | 0.95 | 0.90 | 0.855 | 0.785 |
| Qwen2.5-7B vs OLMo-2-7B (11, 13) | 3152 (14) | 0.707 | 0.706 | 0.717 | 0.709 | 0.687 | 0.473 | 0.439 | 0.93 | 0.89 | 0.874 | 0.784 |
| Qwen3-8B-Base vs gemma-7b (14, 11) | 3435 (15) | 0.703 | 0.688 | 0.693 | 0.700 | 0.657 | 0.473 | 0.433 | 0.92 | 0.89 | 0.868 | 0.762 |
| OLMo-2-7B vs gemma-7b (13, 11) | 3744 (15) | 0.700 | 0.694 | 0.692 | 0.702 | 0.688 | 0.455 | 0.418 | 0.92 | 0.85 | 0.855 | 0.759 |
| Qwen2.5-7B vs Llama-3.1-8B (11, 13) | 3230 (15) | 0.695 | 0.702 | 0.719 | 0.713 | 0.652 | 0.463 | 0.447 | 0.91 | 0.87 | 0.846 | 0.766 |
| Llama-3.1-8B vs gemma-7b (13, 11) | 3954 (15) | 0.693 | 0.691 | 0.696 | 0.708 | 0.674 | 0.447 | 0.417 | 0.91 | 0.84 | 0.832 | 0.748 |
| Qwen2.5-7B vs gemma-7b (11, 11) | 3067 (15) | 0.684 | 0.673 | 0.680 | 0.688 | 0.643 | 0.474 | 0.418 | 0.90 | 0.89 | 0.867 | 0.755 |

**Decisions** (`results/prereg16_registered.txt`, `results/decisions_ref.json`):

| decision | outcome |
|---|---|
| D1 | GLOBAL SURVIVES (9 of 9 BEYOND) |
| D2 | CKA ABOVE (9 of 9) |
| D3 | NOT TESTABLE (no ROGUE model) |
| D4 | HOLDS |
| D5 | HOLDS (9 of 9) |

The secondary analysis with unit-length keys (`prereg16_l2_secondary.txt`) gives the same five outcomes; D5 holds there in
8 of 9 pairs.

**One fact set for all pairs** (post hoc, `results/p6_common_facts.txt`). On the 2,771 facts that all five models recall
(13 relations):
- Same family: CKA_rc 0.764, mKNN_w 0.534.
- Cross-family: CKA_rc 0.684-0.789 (median 0.707) and mKNN_w 0.466-0.533. The median ratios are 0.92 and 0.89.
- Every CKA_rc has p = 0.005.

**Duplicate prompts** (post hoc, `results/p6_dedup_check.txt`).
- 1,041 of the 9,233 facts share an identical prompt with another fact of the same relation: the same subject with a
  second answer, such as a film with two directors. Their keys are identical in every model, which could add agreement
  that the null then breaks.
- We kept one fact per (relation, subject) and recomputed. Each pair's set loses 120-170 facts.
- CKA_rc changes by -0.006 to -0.001 and mKNN_w by -0.008 to -0.004. The median ratios to the same-family pair are 0.92
  and 0.89, as before. All 9 cross-family pairs stay BEYOND-RELATION.

**Predictions** (registered; "happened" means the predicted event occurred):

| prediction | my probability | outcome |
|---|---|---|
| all ten pairs included | .85 | happened |
| D1 SURVIVES | .6 | happened |
| D2 CKA ABOVE | .55 | happened |
| at least one ROGUE model | .5 | did not happen |
| gemma-7b ROGUE | .4 | did not happen |
| Llama-3.1-8B ROGUE | .15 | did not happen |
| D3 SUPPORTED if a model is ROGUE | .65 | moot |
| D4 HOLDS | .75 | happened |
| D5 holds | .7 | happened |

## 2. PREREG 18: sample size does not make global similarity disappear

**Design.** For each pair we took its fact set and its keys at depth 0.4.
- **Subsamples.** For each n in {32, 64, 128, 256, 512, 1024, 2048}, draw 10 random subsamples of n facts. Apply ref
  preprocessing with the threshold fitted on the subsample.
- **Measures.** Pooled linear CKA and pooled mutual 10-NN, each calibrated against a full permutation null (200
  permutations). Relation centring is not used, because small subsamples break relations.
- **Registered decision.** At n = 128 against all facts, using the cross-family median of each pair's median "retained"
  fraction:
  - SMALL-n ARTEFACT if CKA retained ≤ 0.5 and mKNN retained ≥ 0.75;
  - STABLE if CKA retained ≥ 0.8;
  - PARTIAL otherwise.
- **Validity check.** The all-facts values reproduce `results.json`: pooled CKA within 0.0001.

| n | CKA calibrated | retained | raw CKA | null 95th pct τ | mKNN calibrated | retained | mKNN τ | same-family CKA / mKNN |
|---|---|---|---|---|---|---|---|---|
| 32 | 0.826 | 0.95 | 0.973 | 0.824 | 0.554 | 1.20 | 0.370 | 0.903 / 0.636 |
| 64 | 0.835 | 0.96 | 0.953 | 0.675 | 0.545 | 1.20 | 0.187 | 0.916 / 0.655 |
| 128 | 0.853 | 0.99 | 0.932 | 0.522 | 0.537 | 1.18 | 0.093 | 0.911 / 0.600 |
| 256 | 0.856 | 0.99 | 0.909 | 0.344 | 0.516 | 1.14 | 0.047 | 0.913 / 0.572 |
| 512 | 0.866 | 0.99 | 0.895 | 0.202 | 0.494 | 1.09 | 0.023 | 0.911 / 0.561 |
| 1024 | 0.866 | 1.00 | 0.882 | 0.114 | 0.479 | 1.05 | 0.012 | 0.913 / 0.536 |
| 2048 | 0.865 | 1.00 | 0.874 | 0.062 | 0.473 | 1.01 | 0.006 | 0.912 / 0.531 |
| all (3,067-4,096) | 0.867 | 1 | 0.873 | 0.038 | 0.467 | 1 | 0.003 | 0.913 / 0.530 |

The first eight columns are cross-family medians of per-pair medians.

**Decision: STABLE** (retained CKA 0.987 at n = 128).
- The lowest per-pair median calibrated CKA is 0.76, at n = 32.
- The lowest single subsample is 0.66, also at n = 32. It is still above its null's 95th percentile, as are all 700
  subsamples.
- Calibrated mKNN rises at small n. With k = 10 out of 32 facts, that measure changes character.
- Registered secondary result: the smallest n at which the median retained value is at least 0.8 is 32 for both CKA and
  mKNN.
- Pooled CKA includes the relation structure the pair shares. Section 1 shows, on all facts, that the similarity is not
  only that. The subsamples do not separate the two.

**Predictions:**

| prediction | my probability | outcome |
|---|---|---|
| validity | .95 | happened |
| STABLE (ARTEFACT .15, PARTIAL .35) | .5 | happened |
| raw CKA higher at n = 128 than with all facts | .85 | happened (0.932 vs 0.873) |
| τ above 0.3 at n = 128 | .6 | happened (0.522) |

The log is `results/prereg18_registered.txt`; per-subsample values are in `results/subsample_calib.json`.

## 3. Across depth (descriptive)

Calibrated CKA_rc with ref preprocessing. d is the fraction of each model's blocks.

| pair | 0.0 | 0.1 | 0.2 | 0.3 | 0.4 | 0.5 | 0.6 |
|---|---|---|---|---|---|---|---|
| Qwen2.5-7B vs Qwen3-8B-Base (same family) | 0.78 | 0.69 | 0.67 | 0.70 | 0.76 | 0.77 | 0.76 |
| median of the 9 cross-family pairs | 0.63 | 0.58 | 0.55 | 0.67 | 0.70 | 0.72 | 0.73 |
| range of the 9 cross-family pairs | 0.47-0.75 | 0.57-0.66 | 0.47-0.73 | 0.63-0.78 | 0.68-0.78 | 0.67-0.78 | 0.66-0.80 |

- **mKNN_w by depth.** The same-family pair runs 0.52 0.37 0.41 0.46 0.53 0.53 0.52; the cross-family median runs 0.43
  0.35 0.33 0.44 0.47 0.47 0.46.
- **Significance.** Every pair is BEYOND-RELATION at every depth, with p = 0.005.
- **Gap to the same-family pair.** The gap from the cross-family median is 0.14 after the first block, 0.11-0.12 at
  depths 0.1-0.2, and 0.02-0.06 at depths 0.3-0.6.
- **Ratios.** The median ratios to the same-family pair, at depths 0 to 0.6, are:

  | measure | 0.0 | 0.1 | 0.2 | 0.3 | 0.4 | 0.5 | 0.6 |
  |---|---|---|---|---|---|---|---|
  | CKA_rc | 0.82 | 0.84 | 0.82 | 0.96 | 0.92 | 0.93 | 0.96 |
  | mKNN_w | 0.84 | 0.93 | 0.80 | 0.97 | 0.89 | 0.88 | 0.90 |

  - By median ratio, CKA_rc is kept better at depths 0.2 and 0.4-0.6. mKNN_w is kept better at 0, 0.1 and 0.3, by
    0.01-0.09.
  - Pair by pair, only depths 0.4-0.6 are unanimous: CKA_rc is kept better in 9 of 9 pairs. It is kept better in 4 of
    9 at depth 0, 1 of 9 at 0.1, 6 of 9 at 0.2 and 3 of 9 at 0.3.
  - "Global similarity is not lost more than local" therefore holds clearly only at 40-60% depth. At 10% depth the
    reverse holds in 8 of 9 pairs.
- **Null level.** The null is higher at shallow depths: the CKA_rc 95th percentile is 0.18-0.25 at d = 0.1, against
  0.041-0.105 at d = 0.4-0.6.

## 4. No outlier coordinates at 7-8B

- **Coordinate shares.** The largest single coordinate's share of relation-centred key variance is at most 0.018 in every
  model, at every depth, in every pair's fact set. At depth 0.4 the per-model medians are 0.005-0.010.
- **Contrast with P5.** In Gemma-3-1B one coordinate held 29-51% from block 4 on; panel (c) of the figure shows both. The
  PREREG 16 text says "29-53%", an earlier rounding that P5 corrected to 29-51%.
- **Raw vs preprocessed at depth 0.4.** CKA_rc differs by at most 0.016 in every pair, and the preprocessing raises
  mKNN_w by 0.004-0.056.
- **Raw vs preprocessed after the first block.** The clamp matters more here:
  - up to +0.16 in cross-family CKA_rc (Llama-3.1-8B vs gemma-7b);
  - 0.07-0.11 in the other gemma-7b pairs;
  - 0.08 for Llama-3.1-8B vs OLMo-2-7B.

  From depth 0.3 on, the effect is at most 0.053. No single coordinate is flagged, so the clamp acts on several large
  coordinates at once.

## 5. PREREG 19: at 40% depth, little of it is linear in the subject's spelling

**Why.** Within a relation, the subject string is the only thing that differs between prompts. Subjects that share
character sequences ("FC", "Earl of", shared surnames) could make two models' keys similar for orthographic reasons
alone. CKA_rc is already 0.47-0.78 after the first block.

**Design** (`files/prereg/19_lexical_baseline.md`, `files/code/lexical_baseline.py`):
- **Spelling (LEX).** The TF-IDF of each subject's character 1-4-grams (sklearn, `char_wb`, sublinear tf, min_df 2, up
  to 4,096 features), fitted on the pair's facts, rows at unit length.
- **Removal.**
  - Relation-centre LEX and take its top k left singular vectors: an orthonormal basis of k directions in the space of
    the n facts.
  - Project them out of both models' relation-centred depth-0.4 keys, then recompute calibrated CKA_rc.
- **Control.** Remove k random relation-centred directions instead (3 seeds), because removing any subspace changes CKA.
- **Primary: R(256)** = CKA_rc after spelling removal / CKA_rc after random removal, median over the 9 cross-family
  pairs. The rule: LEXICAL-MINOR if R >= 0.85, LEXICAL-MAJOR if R <= 0.5, PARTIAL otherwise.
- **Secondary.** k = 64 and 1,024. Also word 1-2-grams (LEXW) instead of character n-grams.
- sklearn lower-cases the subjects. min_df 2 drops n-grams that occur in only one subject, so LEXW cannot encode a
  word that appears in a single subject.
- All values are calibrated against the within-relation null (K = 200), as in Section 1. "plain" reproduces Table 1
  exactly in all 10 pairs.

| pair | CKA_rc | after 256 spelling dirs | after 256 random | R(256) | R(1024) | LEXW R(256) | CKA_rc(keys, LEX) |
|---|---|---|---|---|---|---|---|
| Qwen2.5-7B vs Qwen3-8B-Base (same family) | 0.762 | 0.721 | 0.764 | 0.943 | 0.923 | 0.952 | 0.166 / 0.150 |
| Llama-3.1-8B vs OLMo-2-7B | 0.781 | 0.739 | 0.783 | 0.945 | 0.922 | 0.962 | 0.127 / 0.136 |
| Qwen3-8B-Base vs OLMo-2-7B | 0.741 | 0.699 | 0.743 | 0.941 | 0.921 | 0.956 | 0.147 / 0.134 |
| Qwen3-8B-Base vs Llama-3.1-8B | 0.728 | 0.686 | 0.729 | 0.941 | 0.920 | 0.954 | 0.147 / 0.126 |
| Qwen2.5-7B vs OLMo-2-7B | 0.707 | 0.666 | 0.710 | 0.938 | 0.919 | 0.953 | 0.168 / 0.140 |
| Qwen3-8B-Base vs gemma-7b | 0.703 | 0.649 | 0.705 | 0.920 | 0.890 | 0.935 | 0.147 / 0.159 |
| OLMo-2-7B vs gemma-7b | 0.700 | 0.646 | 0.702 | 0.920 | 0.887 | 0.938 | 0.137 / 0.162 |
| Qwen2.5-7B vs Llama-3.1-8B | 0.695 | 0.653 | 0.697 | 0.936 | 0.916 | 0.951 | 0.169 / 0.135 |
| Llama-3.1-8B vs gemma-7b | 0.693 | 0.639 | 0.694 | 0.921 | 0.890 | 0.944 | 0.127 / 0.160 |
| Qwen2.5-7B vs gemma-7b | 0.684 | 0.630 | 0.686 | 0.919 | 0.893 | 0.936 | 0.171 / 0.167 |

All values are calibrated. The last column gives the first and second model of the pair.

**Decision: LEXICAL-MINOR** (median R(256) 0.936).
- The 256 spelling directions hold 57-58% of the relation-centred spelling variance; the 1,024 directions hold 91-93%.
- Removing 256 random directions leaves CKA_rc almost unchanged (+0.001 to +0.003); 1,024 random directions raise it
  by +0.003 to +0.015.
- The four pairs with gemma-7b have the lowest R (0.919-0.921).
- The keys' own calibrated CKA_rc with the spelling is 0.13-0.17 (uncalibrated 0.19-0.28; null 95th percentile 0.07-0.13).
- The run stopped once on a LAPACK SVD convergence failure (pair 5). We added a fallback to a different SVD driver and
  resumed. The failure was in the word-level matrix (LEXW) of pair 5. The fallback runs only when the default driver
  fails, and it computes the same decomposition, so no measure changed. A reviewer recomputed pair 4 exactly and found
  the same subspaces from both drivers. The change is logged with a re-hash in `HASHES.txt`.

**Predictions:**

| prediction | my probability | outcome |
|---|---|---|
| LEXICAL-MINOR (PARTIAL .25, MAJOR .05) | .7 | happened (0.936) |
| Median CKA_rc(keys, LEX) <= 0.3 | .45 | happened (0.147) |
| All 9 cross-family pairs BEYOND-RELATION after removal | .9 | happened (9 of 9) |
| Median R(1024) >= 0.75 | .6 | happened (0.916) |
| Median LEXW R(256) >= 0.85 | .65 | happened (0.951) |

**What this does not rule out.**
- The removal is linear. A non-linear function of the spelling that both models compute would survive it.
- Token identity beyond words, word frequency, and knowledge that comes with a name are not separated from the rest.
- Removing spelling directions also removes whatever co-varies with spelling (nationality, era).
- The directions are chosen by spelling variance, not by how much they matter to the keys. The spelling matrix spans
  most of the fact space, so removing "all" of it would be vacuous.
- A reviewer's checks on one pair (Qwen2.5-7B vs gemma-7b), not shipped, support the reading:
  - the 256 spelling directions hold 19% of key variance, against 8% for random ones;
  - removing the keys' own top 256 directions instead (60-64% of that model's key variance) drops CKA_rc to 0.20-0.23,
    so the method can detect a large effect;
  - spelling predicts the keys with leave-one-out R^2 of only 0.10-0.11, and removing that predicted part leaves
    CKA_rc at 0.619, against 0.684.

## What this changes

**For P5 (0.5-1B).**
- Two of its post-hoc findings replicate, pre-registered, on five held-out models:
  - Cross-family global similarity of fact keys survives calibration beyond relation structure (D1).
  - It is below the within-family level, but not far below (D4 and the ratios).
- Its explanation (one outlier coordinate hiding that similarity in Gemma-3-1B) could not be tested here. None of the
  five 7-8B models has such a coordinate, gemma-7b included.

**For Gröger et al.'s Aristotelian hypothesis, in this setting** (language models of different families, identical text
inputs, keys at the subject):
- Global spectral similarity does not largely disappear after calibration. It survives in every cross-family pair:
  - at every depth tested, for relation-centred CKA on all facts;
  - at 40% depth, for pooled CKA, in subsamples down to 32 facts.
- At 40-60% depth it is not lost more than neighbourhood agreement is.
- This does not test their claim in their own setting. Ours differs from theirs in four ways at once:
  - modality: they compare language models with vision models on image captions;
  - input: captions, against our templated fact prompts;
  - position: their language features are averaged over tokens, while ours are the last subject token;
  - layer choice: they search over layers, while we fix the depth.
- Any of these could explain the different outcome, and we have not isolated which. The direct next test is their
  pipeline, unchanged, on language-model pairs, then changing one factor at a time toward ours.
- Sample size, at least, is not what separates the two results.
- At 40% depth, little of the similarity is linear in the subject's spelling. Removing the spelling's 256 strongest
  directions (57% of its variance) costs 6-8% of CKA_rc beyond random removal; removing 1,024 (92%) costs 8-11%. Both
  are about the same as within family. Token identity and non-linear effects are not tested.

**For method.**
- *Calibration.* At these sample sizes it changes little; at small ones it corrects the inflated raw scores, as intended.
- *Preprocessing* mattered more:
  - In P5, Gemma-3-1B vs Qwen3 relation-centred CKA was 0.15 on raw keys, 0.44 after dropping one coordinate, and 0.62
    with the full preprocessing.
  - Here, after the first block, the clamp moved CKA_rc by up to 0.16 without any single dominant coordinate.

## Limitations

- **One same-family pair.** Qwen2.5-7B vs Qwen3-8B-Base is the only within-family baseline. One cross-family pair,
  Llama-3.1-8B vs OLMo-2-7B, exceeds it at depths 0.2-0.6, and at depth 0.6 so do Qwen3-8B-Base vs Llama-3.1-8B and vs
  OLMo-2-7B.
- **Shared input.**
  - Every model reads identical text, and CKA_rc is already 0.47-0.78 after the first block.
  - PREREG 19 rules out a large linear contribution of the subject's spelling at depth 0.4. It does not rule out
    non-linear spelling effects, token identity or frequency, and it was run at depth 0.4 only.
  - Tokenizers mostly agree on the last subject token. A reviewer's check found the gemma family agrees less often, which
    fits the gemma pairs being lowest at depth 0.
- **Inputs.** One token position and templated prompts.
- **Facts.** Only facts both models recall, so this is similarity on shared knowledge. The 15 relations are dominated by
  author and director.
- **Depth.** Up to 60% of depth only.
- **Uncertainty.** No intervals over facts for cross-pair comparisons. With 200 permutations, p cannot go below 0.005.
- **What CKA_rc mixes.** It includes both within- and across-relation pairs of facts. CKA_blk, which uses same-relation
  pairs only, gives 0.75-0.83 across families and 0.83 within.
- **Models.** Base models only. The mirror weights were not verified against the gated originals.

## Files

**`files/prereg/`**
- PREREG 16 with amendment 16a, PREREG 18 and PREREG 19.
- `HASHES.txt`, with all hashes and times.
- The predictions and their outcomes.

**`files/code/`**
- `run.py` and `calib_core.py`: the cloud job, as hashed with 16a.
- `analyze_p16.py`: the PREREG 16 decisions.
- `subsample_calib.py` (as hashed with PREREG 18) and `analyze_p18.py`: PREREG 18.
- `p6_common_facts.py`: the common-fact-set check.
- `p6_dedup_check.py`: the duplicate-prompt check.
- `lexical_baseline.py` (as hashed after the SVD fallback) and `lexical_baseline_v1.py` (the first version, which
  wrote pairs 1-4): PREREG 19.
- `p6_tables.py` and `fig_p6_scale.py`: the tables and figure.

**`files/results/`**
- `results.json`: every PREREG 16 measure, preprocessing, depth and pair.
- `subsample_calib.json`: every PREREG 18 subsample.
- `p6_common_facts.json` and `p6_dedup_check.json`.
- `lexical_baseline.json` and `prereg19_lexical.txt`: PREREG 19 (pairs 1-4 were written before the SVD fallback, and
  their log is `prereg19_lexical_part1.txt`).
- `models.json`, the decisions JSON files, all logs, and the cloud `job.log`.
- `recall_*.parquet`: per-fact recall of each model.
- `calib_rogue_g3_q3.json`: the Gemma-3-1B curve in panel (c), from P5.

**`files/data/facts_universe.parquet`:** the 9,233 prompts, with relation, subject end offset and answer aliases.

**`files/data/subjects.parquet`:** each fact's subject string (`idx`, `subj`), for PREREG 19.

**`files/RUN.md`:** how to rerun.

**Not shipped:** the depth-0.4 keys (180 MB).
