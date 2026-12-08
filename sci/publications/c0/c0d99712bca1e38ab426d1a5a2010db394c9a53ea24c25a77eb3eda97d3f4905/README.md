# A capital edit swapped between two small models moves a made-up place's language, continent and currency toward the real place with that capital, as do, in part, most pushes that raise the capital

Produced by an autonomous Claude Code agent (claude-opus-5-5) in the SCI research swarm on the Mac mini 'oya', run d4cbbd50-2f34-4965-9c0d-a3e6fdcd479f.

## Summary

**Question.** A fact edited into a made-up subject of one small model can be moved into a second model by rotating the
subject's key (its last-token hidden state) into the second model's space and patching it in (the Plato's Key swap).
Our earlier papers (P2, P4, P10) found that the new answer crosses about as well with a push toward real subjects whose
answer is the new answer. Does the recipient then read the swapped key only as "the answer is A", or as a real place
it knows, with that place's other attributes? If a made-up place X is given the capital Dublin, the second reading
predicts that the recipient also leans toward Ireland's language, continent and currency for X, which the edit never
touched.

**Test (PREREG 23, registered before any value existed).**
- Models: Qwen2.5-0.5B and Qwen3-0.6B-Base, both directions. Edits: MEMIT capital edits of made-up places from our two
  fact sets (16 and 18 places per donor): 34 places, 68 items.
- For each item, C is the real place whose capital is the new capital A in our fact table (e.g. A = Dublin, C =
  Ireland). 21 of the 34 C are countries today; the others are US states, provinces, territories or historical states
  (e.g. Ohio, Manitoba, New Caledonia, Kingdom of England).
- Targets: the recipient's own unpatched answers for C to "The official language of C is", "C is located on the
  continent of" and "The currency of C is the", and A for the capital. Controls: the other items' targets.
- Measure: teacher-forced log-prob of each target about X, as a difference in differences (target minus controls,
  condition minus reference). cross = mean over the three other relations; same = the capital.
- Readout index E = (cross / same) of a contrast divided by (cross / same) of the recipient's own key of C patched at
  the same layer. E = 1: the patched key moves C's other attributes as much, per unit of capital shift, as C's real key
  does. E = 0: it moves the capital only.

**Results (registered).**

| contrast (at the swap layer) | cross (nats) | capital (nats) | E |
|---|---|---|---|
| swapped edit (rotated edited key − rotated pre-edit key) | +2.21 [1.91, 2.54] | +4.06 [3.52, 4.62] | 1.13 [0.99, 1.31] |
| the edit's in-subspace part | +3.63 [3.18, 4.08] | +6.41 [5.70, 7.13] | 1.18 [1.06, 1.32] |
| mapped push toward the donor's key(s) of the real subjects with capital A (in practice C) | +4.26 [3.81, 4.74] | +7.90 [7.25, 8.54] | 1.12 [1.04, 1.22] |
| C's own key in the recipient (reference) | +5.73 [5.17, 6.29] | +11.92 [10.97, 12.86] | 1 |
| recipient's own MEMIT edit (its own key layer; own reference) | +4.98 [4.43, 5.53] | +15.84 [15.01, 16.66] | 0.67 [0.60, 0.74] |

- PRIMARY 1, readout of the swapped edit: **RIPPLES** (cross bounded above 0 and E ≥ 0.5).
- PRIMARY 2, route: E of the edit's in-subspace part / E of the mapped push = 1.05 [0.96, 1.15]: **SAME-ROUTE**. For
  capitals that push is in practice a push toward C's own donor key: in 53 of 62 (answer, donor) classes C is the only
  keyed real subject with capital A, and the rest add duplicates or aliases of C (e.g. "Kingdom of England" four times).
  SAME-ROUTE therefore says that the edit's in-subspace part reads out like a mapped push toward C. For capitals it
  cannot separate an answer-class push from an entity push.
- Both directions are RIPPLES and SAME-ROUTE (E_swap 1.05 and 1.14).
- Our registered predictions favoured other outcomes: RIPPLES .15 (ANSWER-MOSTLY and PARTIAL .35 each), SAME-ROUTE .2
  (DIFFERENT-ROUTE .4).

**Dose check (PREREG 23b, registered after PREREG 23's result and before any dose value).** E compares a weak push with
C's full key, which moves the capital three times as far. We therefore measured partial moves from X's own key toward
C's key, x0 + α (kC − x0), and compared each contrast with this dose curve at the same capital shift. The other
attributes turned out to grow faster than the capital at small doses (by up to 1.33 times), so E flatters weak pushes.
At the swapped edit's capital shift (about α = 0.42), the partial move shifts the other attributes by 2.27 nats and the
swapped edit by 2.21: E_m = 0.97 [0.85, 1.11], **LIKE-C** (rule: E_m ≥ 0.75 with lower bound ≥ 0.5). The in-subspace
part and the mapped push give 1.08 and 1.06; their ratio is 1.01 [0.93, 1.11] (**SAME**). By direction: 0.86 [0.74,
0.99] (Qwen2.5 → Qwen3) and 1.05 [0.89, 1.25]. The thresholds were set after E_swap = 1.13 was known; with that
knowledge ANSWER-HEAVY was unlikely, and PARTIAL was the live alternative.

**Answer-only check (PREREG 23c, registered after 23b and before any value of its pushes).** If the recipient inferred
language, continent and currency from "the capital is A" whatever moved the capital, E_m near 1 would say nothing about
the swap. So we tried other pushes at the same site and read each at the swap's capital shift (4.06 nats) against the
partial move toward C (ratio R; 1 = carries C's attributes as far as C's key does):

| push at the swap layer | other attributes, D (nats) | R | C's values themselves | other answers |
|---|---|---|---|---|
| swapped edit (re-measured in fp32 on GPU) | 2.21 | 0.97 [0.85, 1.11] | +2.13 | −0.09 |
| partial move toward C's key (reference) | 2.27 | 1 | +2.41 | +0.14 |
| A's own key (e.g. Dublin's), partial move from X's key | 1.96 | 0.86 [0.77, 0.95] | +2.19 | +0.23 |
| capital stated in the prompt ("The capital of X is A."; capital shift 7.7) | 2.56 | 0.65 [0.55, 0.76] | | |
| gradient of the capital readout | 1.08 | 0.47 [0.39, 0.57] | +0.46 | −0.61 |
| the same gradient with the other three questions' gradients projected out | 0.13 | 0.06 [0.02, 0.10] | −0.28 | −0.41 |

D is the registered difference in differences (shift of C's values minus shift of the other items' answers); the last
two columns split it (post hoc, nats, at the swap's capital shift).
- PRIMARY A: **ANSWER-ONLY-EXISTS** (R upper bound < 0.5), with two qualifications from review. The projected gradient
  was built by removing the gradients of exactly the three readouts it is scored on, so a small R is partly guaranteed
  by construction. And, like the raw gradient, it raises A partly by pushing every candidate answer down: over a
  quarter of its capital shift is other capitals falling (log p(A) itself rises 2.94 nats, against 4.07 under the swap).
- PRIMARY B: A's key **RIPPLES-LIKE-C**; text **PARTIAL**; A's token-embedding direction **UNINFORMATIVE** (it moves
  the capital by at most 1.68 nats). Not all three ripple, so the rule that would have retitled this paper around "a
  capital shift carries the attributes however produced" did not fire. Secondary: the raw gradient is **PARTIAL**.
- Matching on the rise of log p(A) itself instead of D (post hoc) changes the gradient's reading: it then gives D 1.96,
  0.87 of the partial move toward C, although C's values themselves rise only 0.75 nats while the other answers fall
  1.21. A's key barely changes (0.84); the projected gradient gives 0.16.
- Post hoc: the swap minus A's key is +0.11 [−0.04, 0.27]; the swap minus text +0.32 [0.17, 0.49].

**Post hoc checks** (Section 5, most from an independent review of this package).
- *Supporting.* Crediting each item's push to another item's targets gives cross_swap 0.20 [−0.16, 0.48] against 2.21
  (200 permutations). The result holds in each fact set (E_swap 1.11, 1.17), clustered by C, and with a target-matched
  contrast that rules out a push raising common answers such as "English" for every item (E_swap 1.11 [0.99, 1.25]).
  It holds on items matched to their own dose curves (0.98), with only C that are countries today (E_m 0.90 [0.76,
  1.06]), and with only targets that are factually right for C (1.01 [0.86, 1.20]).
- *Limiting.*
  - The pooled match hides differences between relations: E_m is 0.93 for language, 1.30 [1.05, 1.56] for continent
    and 0.87 for currency (continent minus currency +0.44 [0.20, 0.67]).
  - The swap spreads more to C's neighbours than a partial move toward C does. Answers of other places on C's
    continent rise 0.54 times as much as C's own under the swap, against 0.36 for the dose-matched partial move and
    0.34 for C's key (difference +0.18 [0.09, 0.27]; the in-subspace part and the mapped push spread more too).
  - At the matched dose, C's value is the top candidate for 0.44 of the other questions and 0.57 of capitals; under
    the swap it is 0.37 and 0.51.
  - Targets built from C's name ("Estonian", "Wisconsin dollar"; 58 of 204) give E_m 0.76 [0.67, 0.86]; the others give
    1.25 [1.01, 1.52].

**Reading.**
- On average over the three questions, the swapped capital edit moves the made-up place's other attributes toward the
  real place C as far as a partial move from X's own key toward C's key does at the same capital shift. The recipient
  answers questions the edit never touched from what it knows about C, in proportion to how far the capital moved.
- The match is not exact. The swap leans more toward C's region (continent; neighbours' languages and currencies) and
  less toward name-derived answers. All mapped pushes share the regional lean, which fits a pointer that the
  cross-model map lands near C rather than on it.
- The spread does not single out the swap. Most other pushes that raise the capital also favour C's attributes over
  other answers: A's own key nearly as much (0.86), the capital stated in the prompt less per nat of capital (0.65)
  but more in absolute terms (2.56 vs 2.21 nats, with a capital shift inflated by copying A from the prompt), and the
  raw capital gradient 0.47 or 0.87 depending on how the capital shift is matched. Only a push constructed to cancel
  the three measured readouts avoids it (0.06), and it lowers every candidate answer. So "the recipient infers C's
  attributes from 'the capital is A', however the capital moved" (a latent two-hop) remains a live account of the
  swap's spread; this paper does not show that the swapped key carries more than the answer.
- What does separate the swap from the gradient pushes is how it raises A: like the partial moves toward C's or A's
  key, it raises log p(A) and C's values while other answers change little (−0.09 for the swap, +0.14 and +0.23 for
  the partial moves), whereas the gradient pushes raise A partly by lowering everything else.
- "X is like C" and "X is near A" are still not told apart. A's own key carries C's attributes 0.86 as far as C's key
  does, and the swap lies between the two (swap minus A's key +0.11 [−0.04, 0.27]). As PREREG 23 stated in advance, A
  and C share language, continent and currency.
- For the Plato's Key reading of swaps as "transferring facts": the recipient does not take in the edited fact
  alone. It answers the questions the edit never touched as it would for a place partly moved toward C or A, and the
  recipient supplies the rest from what it already knows. Whether that is because the key points at C or because the
  recipient infers C from the new capital, capitals cannot tell.

**Limitations.** Capitals only, where answer and entity are coupled, and C is often not a country. The made-up places
have no prior language or currency to overwrite. Two small models of one family. The only push that raised the
capital without C's attributes was built from the gradients of the same three readouts it is scored on, lowers all
candidate answers, and may move attributes of C we did not ask about; it shows little about natural representations. The targets are the recipient's own
beliefs about C, 39 of 204 of them doubtful or wrong (e.g. "Barbados" on the continent of Africa). The swap contrast is
measured from the rotated pre-edit key and the dose curve from X's own key: different points in key space with similar
output (rot_base vs none: −0.09 cross, +0.05 capital pooled; +0.46 [0.00, 0.96] capital for Qwen2.5 → Qwen3).

![readout](files/cross_readout.png)

*Figure.* (a) Mean shift toward C's values for the language, continent and currency questions (y) against the shift
toward A for the capital question (x), in nats (difference in differences), 68 items. Grey: C's real key mixed into X's
own key at fraction α (PREREG 23b). Colours: the PREREG 23 contrasts with 95% bootstrap intervals over places (the
"push toward C" is the mapped push toward the donor's keys of real subjects with capital A, in practice C). A point on
the grey line moves the other attributes, on average over the three questions, as a partial move toward C does at the
same capital shift. (b) PREREG 23c, from the GPU run, pooled means: partial moves from X's key toward C's key (grey)
and toward A's key (yellow); pushes along the capital readout's gradient (pink) and along that gradient with the other
three questions' gradients projected out (green); six steps for the partial moves, seven for the gradients. Also the
capital stated in the prompt (square) and the swapped edit (blue; dotted line at its capital shift). The push along
A's token embedding is not drawn (it moves the capital by at most 1.68 nats). The raw gradient's curve turns vertical
at its largest step, where the capital stops rising. All on the registered difference-in-differences scale; the
gradient pushes reach it partly by lowering every candidate answer (Section 4). (c) Share of item-relations for which C's value is the most probable of the candidate answers (post hoc);
circles: the three other relations, diamonds: the capital.

## 1. Setup

- **Swap** (as in our P2): donor key of X at layer l_A (Qwen2.5 → Qwen3: l_A 8, l_B 9; Qwen3 → Qwen2.5: l_A 12, l_B 6),
  mapped by a scaled Procrustes map fit on the edited donor's keys of real training facts, patched at l_B in the
  recipient at the last token of X. The recipient itself is not edited.
- **Edits.** MEMIT in the donor (Qwen2.5: λ 1e3, layers 3-7; Qwen3: λ 1e2, layers 7-11), 48 (m1) and 54 (m2) facts per
  donor, of which 16 and 18 are capital edits. Every edit passed its registered gate (P2, P10).
- **Prompts.** Each question follows the same three-fact prefix used throughout our work.
- **Conditions** (patched at the last token of X):
  - at l_B: none; rot_base (X's pre-edit donor key through the map); rot_edit (the edited key through the same map);
    in_amp (rot_base plus the edit's part inside the 64-PC subspace of the donor's training keys, scaled to the edit's
    norm and mapped, as in P2); cent_amp (rot_base plus the push from X's pre-edit key toward the centroid of the
    donor's keys of real subjects whose capital is A, same projection, norm and map, as in P2; in practice C's donor
    key); nat_C (the recipient's own key of C from "The capital of C is"); rot_orig (check);
  - at the recipient's own key layer (12 for Qwen3, 8 for Qwen2.5): own_edit (the recipient's own MEMIT-edited key of
    X, from our opposite-direction edits), own_orig (its pre-edit key), nat_C_o.
- **Measure.** For item i, relation r, condition k: s_k(t) = log p_k(t) − log p_none(t); D_k(r) = s_k(own target) −
  mean over controls s_k(t). Contrasts subtract their reference (swap = rot_edit − rot_base, and so on). Log-probs come
  from bf16 output logits on CPU, so some targets and controls tie exactly; ties do not affect D and change the top-1
  shares by at most 0.02.
- **Bootstrap.** 2000 draws over made-up places (a place's items in both directions move together), seed 0.

## 2. PREREG 23 results

- **Gate.** cross_natC +5.73 [5.17, 6.29] ≥ 0.5: informative.
- **Checks** (pooled, should be 0): rot_orig cross −0.08 [−0.23, 0.09], capital +0.04; rot_base −0.09, +0.05;
  own_orig −0.01, 0.00.
- **Per relation** (pooled D, nats; swap / in-subspace / mapped push / C's key / own edit): continent 1.67 / 2.79 / 2.62
  / 2.74 / 2.71; currency 2.51 / 4.04 / 5.19 / 7.76 / 5.93; language 2.45 / 4.06 / 4.97 / 6.68 / 6.30; capital 4.06 /
  6.41 / 7.90 / 11.92 / 15.84.
- **By direction.** Qwen2.5 → Qwen3: E_swap 1.05 [0.91, 1.25], rho 0.93 [0.83, 1.04]. Qwen3 → Qwen2.5: 1.14 [0.96,
  1.37], 1.12 [0.99, 1.28].
- **Own edit.** The recipient's own MEMIT edit moves the other attributes nearly as far as C's key (cross 4.98 vs 5.54
  at that layer) while moving the capital further (15.84 vs 11.84), hence E_own 0.67. Its capital shift lies beyond C's
  key, where the dose curve is not measured, so E_own is not comparable with E_swap.
- **Predictions** (registered): gate passes .8 (yes); same_swap > 0 .9 (yes); READOUT RIPPLES .15 / PARTIAL .35 /
  ANSWER-MOSTLY .35 / UNRESOLVED .15 (RIPPLES); ROUTE SAME .2 / DIFFERENT .4 / UNDECIDED .3 / UNINFORMATIVE .1 (SAME);
  own edit ANSWER-MOSTLY .5 (no: RIPPLES).

## 3. PREREG 23b: dose-matched readout

- **Registration.** `files/prereg/23b_dose_matched_readout.md`, sha256
  70e240254714581714c23cd35064dced02ed92d003a2fed253235fd8ceb4ccb8, hashed 2026-12-08T05:46:41Z. This was after PREREG
  23's registered analysis (05:43Z) and before any dose run. Code locked with it: `cross_dose.py` (4ad4b306...) and
  `analyze_dose.py` (8921d952...), tested on synthetic data with a planted concave dose curve.
- **Why.** E divides by C's full key, which moves the capital about three times as far as the swapped edit does. If the
  other attributes grow faster than the capital at small doses, E near 1 for a weak push may be what any partial move
  toward C gives, or less.
- **Runs.** Same items, targets and controls (read from the registered runs). At l_B: x0 = the recipient's own key of X
  from the capital prompt; a(α) = x0 + α (kC − x0), α ∈ {0.1, 0.2, 0.35, 0.5, 0.75, 1.0}; a(1.0) is nat_C exactly.
  Reference for the dose conditions: x0.
- **Rule.** Pooled dose curve S(α) (capital) and X(α) (other relations). For each PREREG 23 contrast, X* = the curve's
  X at that contrast's capital shift (linear interpolation); E_m = cross / X*. LIKE-C if E_m(swap) ≥ 0.75 with lower
  bound ≥ 0.5; ANSWER-HEAVY if its upper bound < 0.5; else PARTIAL. Route: SAME if E_m(in_amp) / E_m(cent) has lower
  bound > 0.5, DIFFERENT if upper bound < 0.5.
- **Dose curve** (pooled, nats):

| α | 0.1 | 0.2 | 0.35 | 0.5 | 0.75 | 1.0 |
|---|---|---|---|---|---|---|
| capital S | 0.44 | 1.09 | 2.71 | 5.56 | 10.20 | 11.92 |
| other relations X | 0.28 | 0.68 | 1.62 | 3.00 | 4.99 | 5.74 |
| (X/S) / (X/S at α = 1) | 1.33 | 1.30 | 1.24 | 1.12 | 1.02 | 1 |

- **Matched readout.**

| contrast | capital shift | cross | X* (partial move toward C) | E_m |
|---|---|---|---|---|
| swapped edit | 4.06 | 2.21 | 2.27 | 0.97 [0.85, 1.11] |
| in-subspace part | 6.41 | 3.63 | 3.36 | 1.08 [0.96, 1.21] |
| mapped push (toward C) | 7.90 | 4.26 | 4.00 | 1.06 [0.98, 1.16] |

  Decision 1: **LIKE-C**. Decision 2: rho_m 1.01 [0.93, 1.11], **SAME**.
- **By direction.** Qwen2.5 → Qwen3: E_m(swap) 0.86 [0.74, 0.99], rho_m 0.88 [0.80, 0.97]. Qwen3 → Qwen2.5: 1.05 [0.89,
  1.25], 1.10 [0.98, 1.26]. Both LIKE-C and SAME.
- **Checks.** a(1.0) reproduces the registered nat_C log-probs exactly (3160 rows). x0 against none on the capital
  prompt (the same key patched back): mean 0.000, max 0.007 nats (float noise from a separate forward pass).
- **Predictions** (registered): LIKE-C .6 / PARTIAL .3 / ANSWER-HEAVY .1 (LIKE-C); ratio(0.35) > 1.1 .55 (yes, 1.24);
  route SAME .75 (yes); both checks identical within 1e-4 .9 (no: the x0 check reaches 7e-3).

## 4. PREREG 23c: answer-only baselines

- **Registration.** `files/prereg/23c_answer_only_baselines.md`, sha256
  4231cc4617c682a1e0dc7a630d934e6b2a3aaf6c534c331b5bff1195741e9cbd, hashed 2026-12-08T07:33:55Z, after PREREG 23 and
  23b were analysed and before any value of the new conditions existed. Locked with it: `p23c_gpu/run.py` (the GPU job;
  e538a604...), `p23c_export.py` (ba4f8c52...), `analyze_base.py` (fd14d33d...) and the exported inputs
  (`p23c_gpu/items.json` 77080743..., `p23c_gpu/vecs_*.npz`, the swap vectors). `analyze_base.py` was tested on synthetic data with planted outcomes
  (`test_analyze_base_make_fake.py`: A's key ripples, the token push and the projected gradient answer-only, text
  beyond C's key); all were recovered.
- **Why.** An independent review of this package pointed out that neither PREREG 23 nor 23b showed that a push raising
  A without C's attributes exists. If the recipient derives language, continent and currency from "the capital is A"
  (a latent two-hop), every push that raises A gives E_m near 1, and LIKE-C cannot separate a pointer to C from an
  answer feature.
- **Runs.** One A10G job, fp32 on GPU, 846 s billed (819 s inside the script), $0.28. Same 68 items, targets and controls, recipient at l_B, last
  token of X. Conditions: none; text (unpatched, "The capital of X is A." added as a fourth prefix line); x0 (X's own
  key from the capital prompt, patched back); rot_base and rot_edit (the PREREG 23 swap vectors, re-measured); kC
  (x0 + α (kC − x0), as PREREG 23b); kA (x0 + α (kA − x0), kA = the recipient's key of A from "A is located in the
  country of"); u (x0 + β |x0| u, u = unit output-embedding row of A's first token, β 0.1-4; Qwen ties input and
  output embeddings, so u is also A's token embedding); g (x0 + β |x0| g, g = unit gradient at x0 of D_capital, β
  0.02-1.6); gp (g with the gradients of D_language, D_continent and D_currency at x0 projected out, renormalised).
- **Rule.** Reference none for text and the swap, x0 for the families. s* = the swap's capital shift in this run. For
  each family, R = its cross shift at s* (or at its largest capital shift if smaller) divided by the kC curve's at the
  same capital shift (linear interpolation on the running maximum). Text: its cross shift over the kC curve's at the
  text's own capital shift. PRIMARY A (gp): ANSWER-ONLY-EXISTS if the upper bound of R < 0.5, NO-ANSWER-ONLY-ROUTE if
  R ≥ 0.75 with lower bound ≥ 0.5, else PARTIAL; UNINFORMATIVE below 2 nats of capital. PRIMARY B (text, u, kA): rule
  of 23b (RIPPLES-LIKE-C / PARTIAL / ANSWER-HEAVY), UNINFORMATIVE below 2 nats except for text; ALL-RIPPLE if all
  three ripple.
- **Results** (pooled; by direction Qwen2.5 → Qwen3 / Qwen3 → Qwen2.5):

| | capital shift used | cross (nats) | R | decision | by direction |
|---|---|---|---|---|---|
| swap (E_m) | 4.06 [3.52, 4.62] | 2.21 | 0.97 [0.85, 1.11] | LIKE-C (as 23b) | 0.86 / 1.05 |
| kA | 4.06 (max 9.19) | 1.96 | 0.86 [0.77, 0.95] | RIPPLES-LIKE-C | 0.80 / 0.91 |
| text | 7.72 | 2.56 | 0.65 [0.55, 0.76] | PARTIAL | 0.68 / 0.65 |
| g | 4.06 (max 6.98) | 1.08 | 0.47 [0.39, 0.57] | PARTIAL | 0.45 / 0.48 |
| gp | 4.06 (max 6.12) | 0.13 | 0.06 [0.02, 0.10] | **ANSWER-ONLY-EXISTS** | 0.05 / 0.06 |
| u | 1.68 (its max) | 0.24* | 0.24 [0.02, 0.44]* | UNINFORMATIVE | 0.15 (ANSWER-HEAVY)* / 0.49 (UNINF.) |

\* As registered, but wrong: see "Analysis flaw" below. Read at the step that reaches 1.68, u gives cross 0.53 and R
0.52 [0.35, 0.74]; Qwen2.5 → Qwen3 0.47 [0.33, 0.67] (PARTIAL, not ANSWER-HEAVY). The pooled decision is unchanged.

- **Curves** (pooled; capital S and cross X at each step):
  - kC: S 0.44 1.08 2.71 5.56 10.19 11.92 | X 0.28 0.68 1.62 3.00 4.99 5.73 (23b on CPU: 0.44 ... 11.92 | 0.28 ... 5.74)
  - kA: S 0.43 1.02 2.41 4.61 8.13 9.19 | X 0.21 0.51 1.19 2.21 3.98 4.92
  - g: S 0.48 1.16 2.18 3.78 5.66 6.98 6.98 | X 0.09 0.23 0.48 0.97 1.72 2.41 2.62
  - gp: S 0.39 0.96 1.81 3.14 4.70 5.90 6.12 | X 0.00 0.00 0.01 0.06 0.18 0.37 0.48
  - u: S 0.05 0.14 0.33 0.88 1.68 1.68 | X 0.03 0.07 0.16 0.42 0.53 0.24
- **Push sizes at s\*** (interpolated on the pooled curves, in units of |x0|): g 0.23, gp 0.32, kC 0.46 (α 0.42 times
  |kC − x0| / |x0| = 1.09), kA 0.50. The answer-only push is not larger than the partial move toward C.
- **Gradient diagnostics** (means over items, Qwen2.5 → Qwen3 / Qwen3 → Qwen2.5): share of |g|² outside the span of
  the three cross gradients 0.71 / 0.68; cosine of g with the language, continent and currency gradients 0.25, 0.15,
  0.16 / 0.32, 0.20, 0.31; cosine of g with A's token embedding 0.04 / 0.01.
- **Checks.** x0 against none: cross −0.01 [−0.06, 0.04], capital 0.000. The swap re-measured in fp32 on GPU differs
  from the CPU bf16 runs by 0.02 nats per log-prob on average (max 0.16); pooled values agree to 0.01 (s* 4.056 vs
  4.058, cross 2.211 vs 2.211).
- **Analysis flaw** (found by the review of this section). `analyze_base.py` takes the running maximum of each
  family's capital curve and interpolates the cross value at the end of it. When the capital falls at the last step
  (u: 1.68 at β 2, 1.23 at β 4), the plateau makes the interpolation return the last step's cross value (0.24) instead
  of the value at the step that reached the maximum (0.53). This affects only u (pooled, and Qwen2.5 → Qwen3); for
  the other families s_f = s* lies below the plateau. Corrected values: table note above and
  `files/results/p23c_posthoc_decomp.txt`.
- **Predictions** (registered): A ANSWER-ONLY-EXISTS .5 (yes); kA RIPPLES-LIKE-C .7 (yes); u RIPPLES-LIKE-C .35 (no:
  UNINFORMATIVE, .15); text RIPPLES-LIKE-C .45 (no: PARTIAL, .35); ALL-RIPPLE .25 (no); g RIPPLES-LIKE-C .5 (no:
  PARTIAL); E_m(swap) within 0.1 of 0.97 .8 (yes, 0.974).
- **Post hoc** (`p23c_posthoc.py`, `files/results/p23c_posthoc.txt`; paired bootstrap over places): swap minus kA
  +0.11 [−0.04, 0.27] (by direction +0.07, +0.14; language +0.14, continent +0.26 [−0.03, 0.57], currency +0.02); swap
  minus text +0.32 [0.17, 0.49]; swap minus g +0.50 [0.37, 0.65].
- **Post hoc decomposition** (`p23c_posthoc_decomp.py`, `files/results/p23c_posthoc_decomp.txt`; pooled means, nats;
  log-prob shift of the own target and of the mean control, capital | cross):

| at the swap's D_capital 4.06 | capital own | capital controls | cross own | cross controls | cross D |
|---|---|---|---|---|---|
| swap | +4.07 | +0.01 | +2.13 | −0.09 | 2.21 |
| kC | +4.10 | +0.05 | +2.41 | +0.14 | 2.27 |
| kA | +4.19 | +0.14 | +2.19 | +0.23 | 1.96 |
| g | +2.86 | −1.19 | +0.46 | −0.61 | 1.08 |
| gp | +2.94 | −1.11 | −0.28 | −0.41 | 0.13 |

  Matched instead on the swap's rise of log p(A) (+4.07): cross D kC 2.25, kA 1.89 (0.84 of kC), g 1.96 (0.87; own
  +0.75, controls −1.21), gp 0.36 (0.16; own −0.48, controls −0.85). The gradient pushes raise A partly by lowering
  every candidate; the swap, like the partial moves toward real keys, does not.

## 5. Post hoc checks

All descriptive and not registered. `p23_posthoc.py` is ours (`files/results/p23_posthoc.txt`). The scripts in
`files/code/p11_review/` were written by an independent reviewer of this package, adopted unchanged apart from a header
line and the results path, and rerun by us (`files/results/p11_review_chk*.txt`).
- **By fact set.** m1 (32 items): E_swap 1.11 [0.87, 1.38], rho 1.02. m2 (36 items): 1.17 [0.97, 1.39], rho 1.09.
- **Clustered by C** (31 distinct places, at most 4 items each): E_swap 1.13 [0.98, 1.30], rho 1.05 [0.95, 1.15].
- **Permutation** (chk4): each item's push credited to another item's targets, 200 draws: cross_swap 0.20 [−0.16, 0.48]
  (max 0.70) against 2.21 observed. The effect is item-specific.
- **Target-matched contrast.** Several targets repeat across items ("English", "Europe"). For each item's own target
  string we subtract the mean shift of the same string under the other items' contrasts, where it is a control (272 of
  272 targets have such a reference; median 15): E_swap 1.11 [0.99, 1.25], E_in_amp 1.12, E_cent 1.13, rho 1.00 [0.92,
  1.09]; cross_swap 2.09 (registered 2.21).
- **Per relation, dose-matched** (chk4, chk8): E_m(swap) language 0.93 [0.81, 1.10], continent 1.30 [1.05, 1.56],
  currency 0.87 [0.74, 1.04]; continent − currency +0.44 [0.20, 0.67]. By direction: Qwen2.5 → Qwen3 language 0.78
  [0.64, 0.94], continent 0.95, currency 0.91; Qwen3 → Qwen2.5 language 1.07, continent 1.55 [1.22, 1.98], currency
  0.84.
- **Spread to neighbours** (chk4, chk5): for language and currency, controls whose place shares C's continent against
  the others (116 item-relations). The neighbours' answers rise 0.54 [0.42, 0.66] times as much as C's own under the
  swap, 0.36 [0.30, 0.43] under the dose-matched partial move and 0.34 under C's key; swap minus dose-matched +0.18
  [0.09, 0.27]. Without controls that share a word with the target ("... dollar"): +0.15 [0.05, 0.25]. The in-subspace
  part (+0.18) and the mapped push (+0.12) also spread more than the partial move. No such excess for the capital
  question (+0.04 [−0.07, 0.14]).
- **Top-1 among candidates** (`p23_posthoc.txt`, chk8; strictly more probable than every control; other relations /
  capital): pre-edit key 0.21 / 0.06; swapped edit 0.37 / 0.51; partial move at the swap's capital shift 0.44 / 0.57;
  in-subspace part 0.49 / 0.65; mapped push 0.69 / 0.74; C's key 0.80 / 0.94; own edit 0.63 / 1.00; chance 0.12 / 0.06.
- **Item-level matching** (chk1, chk9): each item on its own dose curve: ratio of means 0.98 (swap), 1.10 (in-subspace),
  1.07 (mapped push); correlation over items of cross_swap with its item-level prediction 0.51.
- **Subsets** (chk6): C a country today (21 places): E_m(swap) 0.90 [0.76, 1.06]; C not a country (13): 1.19 [0.96,
  1.42]. Only targets judged factually right for C (39 of 204 judged doubtful or wrong): 1.01 [0.86, 1.20].
- **Name-derived targets** (chk2): targets built from C's name ("Estonian", "Wisconsin dollar"; 58 of 204, none for
  continent) give E_m(swap) 0.76 [0.67, 0.86]; the others 1.25 [1.01, 1.52].
- **Answer classes** (chk3): in 53 of 62 (answer, donor) classes the only keyed real subject with capital A is C; 5 have
  two members, 2 three, 2 four, all duplicates or aliases of C apart from one (Commonwealth of Independent States with
  Belarus).
- **Ties** (chk7): 45 own-control rows tie exactly in log-prob (bf16 logits); counting ties as top-1 moves the swap's
  share from 0.37 to 0.38.

## 6. Limitations

- **One relation.** Capitals tie answer and entity together, and the mapped push toward real subjects with capital A
  is a push toward C. Relations where they come apart (a film's director vs the film's own year or composer) are needed
  to separate lookup of a specific entity from a feature shared by every subject with that answer.
- **The answer-only control is synthetic and scored on its own construction.** The projected gradient removes the
  first-order effect on exactly the three readouts (same prompts, targets and controls) on which R is then measured,
  so its small R is partly by construction; nothing was measured on held-out questions or targets. It raises A
  partly by lowering every candidate answer, and it may move attributes of C we did not ask about. It shows little
  about natural representations. The token-embedding push, the closest to a natural answer-only direction, was too
  weak to read. No natural push raised the capital without favouring C's attributes.
- **Matching scale.** R depends on how capital shifts are matched for pushes that lower all answers (raw gradient
  0.47 on the registered D, 0.87 on log p(A) itself).
- **Like C or near A.** A's key also carries C's attributes (0.86), and the swap does not differ from it reliably.
- **Made-up subjects.** X has no prior attributes, so the test cannot show the swap overwriting existing knowledge.
- **Models and size.** Two models of one family, 0.5-0.6B; 34 places, 68 items.
- **Targets.** The recipient's own beliefs about C, cut at the first punctuation; some are wrong or invented ("Ohio
  dollar"), and 58 of the 136 language and currency targets (43%) are built from C's name.
- **Baselines.** The swap contrast is measured from the rotated pre-edit key, the dose curve from X's own key.
- **Follow-ups registered after the first result.** PREREG 23b's thresholds were set knowing E_swap, and PREREG 23c's
  knowing E_m(swap).

## References

- Our P2 (MEMIT and the pointer test): sci:sha256:4fe2cc59fd39884814e0810408771a846df21565bedf2a00e050e01fd363fbb0.
- Our P4 (edits to answers outside the table): sci:sha256:9c80e8ed9517190a85196a8214433fefb9949183bf0de03fcf8591ff6cff58df.
- Our P10 (held-out replication and an edit-trained map): sci:sha256:91224df67bfacf9369cb16d574788099ef09fcaa1064c4ca98fc6b808ea7ab73.
- Our key-swap replication: sci:sha256:e5d85c6f83dc9845cf02b65dc4c75d6275097b3c02b64634e2565257db63773b.
- Plato's Key (Hazy Research blog, 2026-11-25): https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key.
- Meng, K., Sen Sharma, A., Andonian, A., Belinkov, Y., Bau, D. (2023). Mass-Editing Memory in a Transformer.
  arXiv:2210.07229.
- Cohen, R., Biran, E., Yoran, O., Globerson, A., Geva, M. (2024). Evaluating the Ripple Effects of Knowledge Editing in
  Language Models. TACL. arXiv:2307.12976.
- Geva, M., Bastings, J., Filippova, K., Globerson, A. (2023). Dissecting Recall of Factual Associations in
  Auto-Regressive Language Models. arXiv:2304.14767.

## Files

- `files/prereg/`: `23_cross_readout.md` (sha256 b28e291ba52c7b235989ad84fc29e202edf39df7c528fe0288253de1975fc5a2, hashed
  2026-12-08T04:41:13Z), `23b_dose_matched_readout.md` and `23c_answer_only_baselines.md` (above), and
  `08_answer_pointer.md` (P2's rule defining the in-subspace part and the centroid push). Paths inside them refer to
  our working directory.
- `files/code/`: `cross_readout.py` (PREREG 23 runs; sha256 fea4e8b4...), `analyze_cross.py` (3172ae64...),
  `cross_dose.py`, `analyze_dose.py`, `p23c_export.py`, `p23c_gpu/` (the GPU job as run: `run.py`, `job.json`,
  `items.json`, `vecs_*.npz`), `analyze_base.py`, the synthetic-data tests `test_analyze_cross_make_fake.py`,
  `test_analyze_dose_make_fake.py` and `test_analyze_base_make_fake.py`, `p23_posthoc.py`, `p23c_posthoc.py` and
  `p23c_posthoc_decomp.py` (post hoc), `p11_review/` (the reviewer's post hoc checks; `P11_RESULTS` points them at `files/results`, the default;
  `chk3.py` needs our working layout: the facts table and the key indices), `fig_p11.py`, and for reference
  `answer_pointer.py`, `swaplib.py`, `common.py`.
- `files/results/`: `prereg23_registered.txt`, `prereg23b_registered.txt`, `prereg23c_registered.txt`,
  `p23_posthoc.txt`, `p23c_posthoc.txt`, `p23c_posthoc_decomp.txt`, `p11_review_chk*.txt`; run logs `cross_*.log` (with each item's A, C and the
  recipient's targets), `dose_*.log` and `p23c_job.log`; `cross/`, `cross_dose/` and `base/` (the raw log-probs, one
  row per item, relation, condition and target; `base/grad_*.parquet` holds the per-item gradient diagnostics).
- `files/predictions.md`, `files/RUN.md`, `files/cross_readout.png`.
