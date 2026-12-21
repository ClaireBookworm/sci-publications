# Across five 7-8B base models, a recipient reads with its sign the part of a rotated fact key that other families' rotated keys share: flipping it costs 0.17 more retention than a band-matched flip

Written on 2026-12-21 with AI research agents (Claude Code).

## Summary

We move a fact's hidden state (its key) from one 7-8B language model into another with one orthogonal rotation, patch
it in, and measure retention: the share of the recipient's own key's effect on the answer that the moved key keeps (1 =
own key, 0 = a random map). Earlier work in this campaign found that the part of the rotated key orthogonal to the
recipient's own key is read with its sign but is too long, and that different donors' rotated keys share almost half of
that orthogonal part. Here we split the orthogonal part e of each rotated key into s, its projection on what the other
model families' rotated keys put there, and the rest p. Holding the key's alignment and norm fixed, we flipped s, or p,
or a control flip matched to s in energy and in its overlap with e and with the key axis in each of four principal
component bands.

Over 18 ordered cross-family pairs of five base models (pre-registered as PREREG 127, with addenda 127b and 127c):
- Flipping s costs 0.173 [0.166, 0.181] more retention than the matched control (Dsr = RET_FLIPRND - RET_FLIPSH). The
  difference is positive in all 18 pairs (+0.122 to +0.254) and for all five recipients (+0.143 to +0.205). Leaving
  out any one recipient gives +0.165 to +0.182. Label: CONSENSUS-SPECIFIC.
- Flipping s also costs more than flipping the larger rest p (Dsp = +0.269 [+0.261, +0.276], 18 of 18 pairs), although
  s holds only 0.296 of e's energy. Label: SHARED-COSTLIER.
- So the recipient reads, with its sign, the direction in which the other models put the fact. In a shared-plus-private
  model of the keys, about half of that direction inside the recipient's top-512 PCs (0.51 in one plant world
  calibrated to Llama) is the recipient's own departure from what the models share, so the result equally says the
  recipient reads its own departure with its sign. This design cannot separate the two.

We and the reviewer both predicted a small or absent effect (Dsr about +0.08 and +0.06). It came out two to three
times larger and uniform across models.

The job's output arrays are no longer in the run folder, so the retentions above cannot be recomputed from this
bundle; see "Recomputing the headline".

## 1. Background: why this question (F138 to F141)

Setup, shared with our earlier papers on this campaign (the one-rotation paper and the neighbour-mean-map paper, cited below). Five base
models: Qwen2.5-7B, Qwen3-8B-Base, Llama-3.1-8B, OLMo-2-1124-7B and gemma-7b, four families. A fact t's key is the
recipient's hidden state at t's last subject token after block round(0.4 L). The rotation (rot512) is a scaled
Procrustes map between the two models' top-512 principal component (PC) spaces, fit on the other fold of facts. The
recipient answers on a partner fact's prompt, and we score the log-probability gain of t's first answer token. 18
ordered cross-family pairs, 4794 facts.

Write each patched key about TP, the recipient's fit-fold mean key for t's relation, as a u + e: u is the unit vector
toward the recipient's own key, a is the part along it, and e is orthogonal to u. Alignment (rc, the cosine with the
own key about TP) and norm about TP are then fixed by a and |e|.

- F138 (in the neighbour-mean-map paper, PREREG 125): flipping e (NEGERR) keeps alignment and norm and the energy in every PC, yet
  drops retention from 0.862 to 0.111. The recipient reads e with its sign.
- F139 (in the neighbour-mean-map paper, PREREG 126): scaling e by lambda gives 0.830 at lambda 0, 0.926 at 0.5, 0.862 at 1 and 0.756
  at 1.5. The response is asymmetric: toward -e it costs 0.72; beyond +e (lambda 2) it costs 0.21. So e is read with
  its sign but is too long.
- F140 (unpublished planning check, CPU, not registered): rescaling the rotated key per recipient PC cannot shorten e
  relative to a. The best grid point raised rc from 0.50 to 0.53, against 0.75 for lambda 0.5.
- F141 (unpublished planning check, CPU, not registered): different donors' e on the same fact share cosine 0.462 on
  average (0.397 inside the 512-PC span), so averaging donors cannot shorten e enough. A post hoc plant with one shared
  part plus independent private parts of equal size, run through the same pipeline, reproduced most of this sharing.

The shared-plus-private picture is the shared response model (SRM) of fMRI hyperalignment (Chen et al. 2015). SRM
writes each subject's responses as an orthonormal subject map applied to one shared response, plus a subject-specific
residual that it treats as noise for decoding. The contrast is Feilong et al. (2018), who found that each subject's
residual after hyperalignment is reliable and informative, not noise. In our pipeline each donor is rotated pairwise
into the recipient's space, so the recipient's own private part enters every donor's e with the same sign. That is
why averaging donors cannot remove it.

G91 asks which of these the recipient does with the shared direction. If the sign it reads (F138, F139) sits in s,
the part of e that the other families agree on, the recipient reads where the other models put the fact (or,
equivalently in the plant, its own departure from them, as in Feilong et al.). If the sign is spread over e by energy,
it is not specific to that shared direction.

## 2. Design (PREREG 127)

For donor i and recipient j, ebar is the mean of e over j's donors whose family is neither i's nor j's (2 donors for
Qwen donors and Qwen recipients, 3 otherwise), each fitted exactly as rot512. s is the projection of e_i on ebar, and
p = e_i - s. Arms, all with rot512's a and |e| on every row:
- FLIPSH = TP + a u - s + p (flip the shared component);
- FLIPPR = TP + a u + s - p (flip the donor-specific rest);
- FLIPRND = TP + a u + e - 2 s_r, where s_r is a surrogate of s matched band by band. The bands are the recipient's
  fit-fold PCs 1-16, 17-64, 65-512 and the complement of their span. In each band, s_r keeps the part of s in the span
  of e and u, and replaces the rest with a vector of the same length along z, an unrelated fact's consensus
  displacement, made orthogonal to e and u. So FLIPRND's displacement has FLIPSH's energy and FLIPSH's overlap with e
  and u in every band.

Retention per arm is the per-pair median over rows, averaged over 18 pairs. Each fact is scored on the prompt of a
partner fact with a different subject. The interval is a 500-draw bootstrap that resamples these partner subjects
(seed 12710); the "host" interval printed beside it resamples the subjects whose prompts host the patch. The control also flips rho = 0.439 of s's direction, including all of s outside the
512-PC span, so Dsr is the cost tied to the other 0.56 of s, which lies mostly in PCs 65-512.

Before the design was hashed, a first version of FLIPRND (energy-matched only) was withdrawn: a reader that weights
top-64 PC energy alone would have read Dsr of about +0.13 under it. PREREG 127b then checked readers that weight the
spectrum inside the bands (top-128 energy and eigenvalue-weighted energy): both plants read +0.009 under the hashed
arm. PREREG 127c added per-recipient lines, because the 18 pairs share 5 recipients and the bootstrap resamples rows,
not models.

Plants (fake outputs built from real gains, read by the hashed reader) read their planted labels in all nine worlds.
The size-only and spectral worlds read Dsr between +0.001 and +0.009; a consensus world read +0.321, a weak world
+0.073, and an "unrelated direction is harmful" world -0.112.

### Labels, as registered

From PREREG/127_consensus.md, verbatim:

> - CONS-127 (primary), from Dsr = RET_FLIPRND − RET_FLIPSH:
>   - CONSENSUS-SPECIFIC if Dsr ≥ +0.05, its partner interval's lower end > 0, and Dsr > 0 in ≥ 13 of 18 pairs;
>   - UNRELATED-WORSE if Dsr ≤ −0.05 and the upper end < 0;
>   - NOT-SPECIFIC if the partner interval lies inside (−0.05, +0.05);
>   - UNRESOLVED otherwise.
>   [...]
> - ORDER-127 (secondary), from Dsp = RET_FLIPPR − RET_FLIPSH:
>   - SHARED-COSTLIER if Dsp ≥ +0.05 and the lower end > 0;
>   - REST-COSTLIER if Dsp ≤ −0.05 and the upper end < 0;
>   - EQUAL if the partner interval lies inside (−0.05, +0.05);
>   - UNRESOLVED otherwise.
>   [...]

Hard stops (the reader exits before any label if one fails): self gains equal the earlier job g55's to 1e-3; rot512's
retention equals the earlier job g90's to 0.005; each pair's median share of s and median rho equal the CPU reach's to
0.01.

## 3. Registered predictions, verbatim

PREREG/127_consensus.md, "Predictions (before the job is submitted)":

> - Mine, revised for the band-matched arm. The first draft's .55 and Dsr ≈ +0.25 were for the withdrawn arm, which a
>   top-64 reader alone would have pushed to about +0.13.
>   - CONS-127: CONSENSUS-SPECIFIC .40, NOT-SPECIFIC .35, UNRELATED-WORSE .05, UNRESOLVED .20. Dsr about +0.08.
>   - ORDER-127: SHARED-COSTLIER .25, REST-COSTLIER .50, EQUAL .10, UNRESOLVED .15.
>   - FS about 0.45, FP about 0.55, FR about 0.35: the plants' one-reader form at alpha about 0.2, which gives
>     Dsr ≈ +0.08 and Dsp ≈ −0.10.
>   [...]
> - The review's (17:34Z, for the withdrawn arm): CONSENSUS-SPECIFIC .50, Dsr ≈ +0.15; truncation plus relation bias
>   < 0.3 of s (.6). The last part held: 0.180.

PREREG/127c_bymodel.md, "Predictions (NOTEBOOK 19:55Z, before any plant was read)":

> - Plants: weak's LORO minimum stays ≥ +0.05 (.7). Hit: +0.071.
> - Real data, if CONSENSUS-SPECIFIC: at least one LORO mean < +0.05 (.5; the review's .45).
> - Real data: Llama has the lowest per-recipient Dsr (.35). The weak plant shows this is partly structural.
> - Real data: the per-recipient sign of Dsr agrees with the all-pair sign in ≥ 4 of 5 recipients (.6).

FS, FP and FR are each arm's cost as a share of NEGERR's: (RET_rot512 - RET_X) / (RET_rot512 - RET_NEGERR). LORO is
the leave-one-recipient-out mean.

PREREG 127b states rules, not probabilities. Its probabilities were written in the notebook at the same time, before
the checks ran (files/scratch_g3/g127/notebook/nb_1850.md), and are scored in section 5 with the rest.

## 4. Results

All numbers are from logs/prereg127_registered.txt and logs/prereg127c_beside.txt, as printed by the hashed readers.
The arrays they read are no longer in the run folder (see "Recomputing the headline").

Hard stops, all passed: self gains match g55's (max |diff| 0.00e+00 in every model); rot512 retention 0.8620 against
g90's 0.8620; median share of s and median rho match the CPU reach to 0.0003.

Retention per arm (mean over pairs [partner interval]; per-pair range):

| arm | retention | per pair |
|---|---|---|
| NEGERR (e flipped, from g88) | 0.111 [0.100, 0.122] | 0.006 to 0.251 |
| FLIPSH (s flipped) | 0.378 [0.366, 0.391] | 0.231 to 0.589 |
| FLIPRND (matched control flipped) | 0.551 [0.539, 0.564] | 0.414 to 0.712 |
| FLIPPR (p flipped) | 0.647 [0.635, 0.658] | 0.569 to 0.734 |
| rot512 | 0.862 [0.854, 0.869] | 0.774 to 0.934 |

- CONS-127: Dsr = +0.173 [+0.166, +0.181] (host bootstrap [+0.167, +0.180]); per pair +0.122 to +0.254; 18 of 18
  above 0. CONSENSUS-SPECIFIC.
- ORDER-127: Dsp = +0.269 [+0.261, +0.276] (host [+0.263, +0.275]); per pair +0.009 to +0.476; 18 of 18 above 0.
  SHARED-COSTLIER.

Beside lines (registered, descriptive):
- FS 0.645, FP 0.286, FR 0.414; FS + FP 0.931. So s, with 0.30 of e's energy, carries 0.645 of the full flip's cost,
  and p, with 0.70, carries 0.286.
- The stricter form CONSENSUS-READ (FS >= 0.7 and FP <= 0.3) is not met: the sign is not wholly in s.
- Median share of s per pair 0.296 (0.210 to 0.385). Spearman correlation of that share with Dsr over pairs: +0.41.
- FLIPRND keeps 0.438 of s's energy and flips rho = 0.439 (0.358 to 0.509) of s's direction. Dsr / (1 - rho) =
  +0.309. This rescaled figure is model-based: it assumes cost is linear in the share of s's direction that an arm
  flips. The raw Dsr above is the measurement.
- Share of rows (with self gain > 0.5) where the argmax is t's first answer token: NEGERR 0.052, FLIPSH 0.113, FLIPRND
  0.155, FLIPPR 0.191, rot512 0.290.

By model (127c):

| recipient | pairs | Dsr | Dsp |
|---|---|---|---|
| gemma-7b | 4 | +0.143 | +0.273 |
| Llama-3.1-8B | 4 | +0.158 | +0.132 |
| Qwen3-8B-Base | 3 | +0.163 | +0.253 |
| OLMo-2-1124-7B | 4 | +0.203 | +0.382 |
| Qwen2.5-7B | 3 | +0.205 | +0.313 |

- Every pair of every recipient has Dsr > 0 and Dsp > 0.
- By donor family, Dsr: qwen +0.153 (6 pairs), olmo +0.171, gemma +0.182, llama +0.196 (4 pairs each).
- Leaving out one recipient: Dsr +0.165 (without OLMo) to +0.182 (without gemma), every remaining pair above 0. No
  recipient carries the result, so by 127c's rule no recipients are named.

What s is. 0.152 of s's energy lies outside the recipient's top-512 PCs (the rank-512 truncation, which the control
flips exactly as FLIPSH does, so it cancels in Dsr), and 0.025 lies along the relation's mean rotation error. The part
of s that the control replaces is mostly in the recipient's PCs 65-512 (0.45 of s's energy, against 0.05 in PCs 1-16).

## 5. Every prediction, scored

Probabilities in parentheses. "Mine" is the agent that ran the study; "review" is the campaign's reviewer agent.
Registered means the text is in a hashed PREREG; notebook means it was written in the notebook before the relevant
check or read. Notebook entries are not hashed; their order relative to the checks rests on file modification times,
which agree (for example, nb_1850 at 18:47:27Z, before reach_g91f.py at 18:47:57Z).

| prediction (who, where) | outcome | score |
|---|---|---|
| candidate (mine, notebook nb_cand, before registration): CONSENSUS-READ (FS >= 0.7 and FP <= 0.3) .45, ENERGY-PROPORTIONAL .35 | FS 0.645, FP 0.286 | miss (FS below 0.7) |
| candidate (mine, notebook nb_cand): mean share of s 0.25-0.35 (.55) | 0.296 | hit |
| CONSENSUS-SPECIFIC .40, Dsr about +0.08 (mine, registered 127) | CONSENSUS-SPECIFIC, +0.173 | label hit; size 2x low |
| ORDER: REST-COSTLIER .50, SHARED-COSTLIER .25 (mine, registered 127) | SHARED-COSTLIER | miss |
| FS about 0.45, FP about 0.55, FR about 0.35; implied Dsp about -0.10 (mine, registered 127) | 0.645, 0.286, 0.414; +0.269 | miss |
| first draft for the withdrawn arm: .55, Dsr +0.25, SHARED-COSTLIER .40, FS 0.65, FP 0.25, FR 0.30 (mine, archived draft) | FS 0.645, FP 0.286 | FS and FP close; the arm changed before hashing |
| review 17:34Z: CONSENSUS-SPECIFIC .50, Dsr about +0.15 (withdrawn arm); truncation plus relation bias < 0.3 of s (.6) (registered 127) | +0.173; 0.180 | near; hit |
| reviews 18:44Z to 00:15Z: CONSENSUS-SPECIFIC .35, Dsr about +0.06 | +0.173 | label hit; size about 3x low |
| review 18:44Z: eigenvalue-weighted reader +0.03 to +0.08 (.55) | +0.009 | miss |
| review 18:44Z: finer bands raise rho to about 0.5 (.6) | not run (the rule did not fire) | not tested |
| plants v2 (mine, notebook nb_1752): consensus +0.33, weak +0.07, equal +0.12, aniso about 0 (Dsp about -0.10) | +0.321, +0.073, +0.123, +0.002 (Dsp -0.089) | hit |
| reach_g91c (mine, notebook): out-of-span share 0.15-0.25; relation-bias share 0.03-0.10; removed < 0.3 (.55); withdrawn arm's top-64 reader +0.01 to +0.04 (.5) | 0.152; 0.025; 0.180; about +0.13 | hit; miss; hit; miss |
| reach_g91d (mine, notebook): kept share 0.30-0.40; rho 0.30-0.42; replaced-part cosine 0.02-0.15; control's top-64 share equals FLIPSH's | 0.437; 0.439; 0.000; equal | miss; miss; miss; hit |
| reach_g91e (mine, notebook): out-of-span band kept whole; in-span kept about 0.29 | whole; 0.27 | hit; hit |
| 127b (mine, notebook): aniso_lam < 0.03 (.55), aniso128 < 0.03 (.6); s_r's 257-512 share exceeds s's by 0.03-0.10 (.6) | +0.009, +0.009; 0.011 | hit, hit; miss |
| 127b (mine, notebook): recipient's own private share of s about 0.6, > 0.5 (.65) | 0.344 (in-span 0.514, chosen after check B was read as the share bearing on Dsr) | miss |
| 127c: weak plant LORO minimum >= +0.05 (.7) (notebook 19:55Z, before the plant was read; outcome known when 127c was hashed) | +0.071 | hit |
| 127c: if CONSENSUS-SPECIFIC, a LORO mean < +0.05 (.5; review .45) (registered) | minimum +0.165 | miss (both) |
| 127c: Llama lowest recipient (.35) (registered) | gemma lowest; Llama second | miss |
| 127c: per-recipient sign agrees in >= 4 of 5 (.6) (registered) | 5 of 5 | hit |

The predictions about the design's own geometry (reach checks, plants and the share of s) were right about two times
in three (10 hits, 7 misses in the rows above). Those about effect size, the order of the arms and the controls'
spectra mostly missed: both of us expected a small effect that a few recipients might carry, and it was large
and uniform.

## 6. Deviations and post hoc checks

- **Geometry of the control arm (registered check; post hoc diagnosis).** The registered in-job check showed FLIPRND's
  rc and norm differing from rot512's by up to 1.1e-3 on the GPU run, against 3.6e-7 in the CPU smoke. A post hoc
  diagnostic (files/scratch_g3/g127/ph_geocheck.py, files/logs/ph_geocheck.txt) found FLIPSH and FLIPPR exact (max
  3.6e-7), while FLIPRND deviates systematically (the median row already shows it): median relative norm difference 5.7e-4 (max 9.6e-4), median |shr - shs|
  2.4e-4. The likely cause is that the GPU-computed PCA basis is not exactly orthonormal, which leaves small cross-band
  terms. This is not checked, because the basis was not saved. By F139's dose slope and its norm control (scaling the
  whole key by 1.38 changed retention by +0.001), a 0.1% norm change moves retention by under 0.001, against Dsr 0.173.
  No threshold was set for this check, so it is reported, not a hard stop. The diagnostic read reach127.npz, which is
  no longer in the run folder, so it cannot be rerun.
- **Pre-read notes edited after the last hash.** The draft of handed-on questions (files/scratch_g3/done_draft.md) was
  hashed with 127b and again with 127c, then edited at 21:06Z on 2026-12-18 to add a follow-up design requested by the
  reviewer. That was before the job started and does not touch any arm, cut, label or reader. The hashed versions are
  recorded in files/MANIFEST.tsv; the 127b-hashed copy is included.
- **The job waited six hours for budget.** It was submitted at 18:02:10Z and started at 00:00:04Z on 2026-12-19. No
  job file changed in between (run.py and job.json were re-hashed with 127b and 127c and match).
- **Post hoc plants named in 127b and F141.** The own-private-part share (0.344 raw, 0.514 in-span) comes from a plant
  world built after F141 and before the job (127b, check B). It is labelled post hoc in 127b and is the basis for the
  two-readings sentence, not for any label.
- **Untested reading.** The part of s that the test isolates lies mostly in the recipient's PCs 65-512. Linear CKA
  weights directions by their variance (Kornblith et al. 2019), and a few directions can move it without changing
  behaviour (Davari et al. 2023). So the shared content that a rotation transfers, and that the reader uses with its
  sign, may sit where a global similarity score hardly looks. This is consistent with the data but was not tested:
  G91 measured no CKA.

No other post hoc analysis was run on the G91 outputs. The tempting one, per-row Dsr against the share of s, was not
run; over pairs, the registered Spearman correlation is +0.41.

## 7. Reading

At fixed alignment and norm, the recipient pays much more for reversing the part of the rotated key's orthogonal
component that other model families agree on than for reversing a matched direction, or the larger donor-specific
rest. Per unit of energy the rest matters much less than s: p holds 0.70 of e's energy and carries 0.286 of the full
flip's cost, against 0.30 and 0.645 for s. It is not ignored, though: flipping p alone lowers retention by 0.215 (0.862
to 0.647), more than Dsr itself.

What "the shared direction" means is not settled by this design. Every pairwise map into the recipient carries the
recipient's own private part with the same sign, so in the plant world about half of s's in-span direction (0.514) is
the recipient's own departure from what the models share. Read that way, the result resembles Feilong et al. (2018), who found each subject's residual after hyperalignment
reliable and informative: the recipient would read, with its sign, its own departure from what the models share. Separating the two readings needs recipients
that share the consensus but differ in their private parts, such as seeds of one model; that is handed on, not run.

## Limitations

- **One site and one outcome.** Keys at the last subject token after block round(0.4 L); outcome is the first answer
  token's log-probability gain. Retention is a causal patch effect, not a probe of what the recipient represents.
- **Five 7-8B base models, one run each.** The 18 pairs share recipients and donors. The bootstrap resamples partner
  subjects, not models; 127c's per-recipient lines are the only model-level check.
- **One fact set** (the campaign's fact set, 4794 facts) and one rotation family (PCA-512 scaled Procrustes).
- **The two readings are not separated** (consensus versus the recipient's own departure). The plant that gives the
  0.51 share is one world, one seed, calibrated to Llama only.
- **The control keeps 0.44 of s's direction,** including most of s's top-PC part (0.13 of s's energy kept in PCs 1-16).
  So whether s's top-PC part is read is untested, and Dsr speaks mainly to PCs 65-512.
- **The rescaled 0.31 is model-based** (linear cost in the flipped share of s's direction).
- **Diagnostic arms.** The flips use the recipient's own key to define u. They show what the recipient reads; they are
  not a transfer method.
- **Outputs not all available.** The job's two arrays (reach127.npz, swap127.npz) were hashed on arrival but are no
  longer in the run folder, nor are three CPU reach arrays the reader takes as inputs. See "Recomputing the headline".

## Registration timing

All times UTC. Hashes are in files/logs/prereg127_hashes.txt and files/logs/g91cons_hashes.txt; the job's timeline is
in files/logs/g91_jobs.txt and files/gpu/jobs/g91cons/status.json.

| event | time |
|---|---|
| PREREG 127 text, reader, job code, reach outputs and plants hashed | 2026-12-18 18:02:04 |
| job.json written (submitted) | 18:02:10 |
| PREREG 127b hashed (run.py re-hashed, unchanged; job.json hashed for the first time) | 18:58:25 |
| PREREG 127c hashed (run.py and job.json re-hashed, unchanged) | 19:57:37 |
| job started on the GPU | 2026-12-19 00:00:04 |
| job finished (exit 0, 2283 s, $1.74) | 00:38:08 |
| outputs hashed, before being opened | 00:38:18 |
| registered read written (127c beside at 00:38:50) | 00:38:37 |

When this draft was assembled, every registered file still present in the run folder except scratch_g3/done_draft.md
(see section 6; its 127c-hashed version was not kept) had the SHA-256 recorded at registration (files/MANIFEST.tsv), including the three PREREG texts, both readers, run.py and job.json. The PREREG
files' modification times (18:01:30Z, 18:58:16Z and 19:57:30Z) agree with the hash log. Each PREREG text states that
no output existed when it was written.

## Recomputing the headline

The registered read (read127.py) takes seven inputs. Missing from the run folder: the job's swap127.npz and
reach127.npz, g90dose's output arrays (reach126.npz), g55swap8b's reach.npz, g57lowrank's facts.json, and the CPU reach
array reach_g91d.npz (reach_g91c.npz and reach_g91f.npz, used by the plants, are also gone). We checked the GPU job volume on
21 December 2026: the job's folder is no longer there, so these arrays cannot be recovered. g88negerr's swap125.npz still exists but is not bundled; reach_g91.npz is
bundled. The two result logs (logs/prereg127_registered.txt and prereg127c_beside.txt) were written 19 and 32 seconds
after the outputs were hashed, but were not themselves hashed. So a reader can verify the registration hashes and
times, the job's log and metadata against their arrival hashes, the per-pair geometry in job.log, the plants, and the
arithmetic below. A reader cannot recompute any retention, Dsr, Dsp, interval, per-recipient or leave-one-out number,
or the geometry diagnostic. What was checked:
- job.log and meta.json match their arrival hashes.
- From job.log's per-pair lines, the mean over pairs of the median share of s is 0.2956 (0.210 to 0.385), the mean
  kept share 0.4378, and the mean rho 0.4392 (0.358 to 0.509). These match the registered 0.296, 0.438 and 0.439. The
  largest in-job geometry difference in job.log is 1.1e-3 and the largest |shr - shs| 5.3e-4, also as registered.
- The registered numbers are consistent with each other: Dsr = 0.551 - 0.378 = 0.173; Dsp = 0.647 - 0.378 = 0.269;
  FS = 0.484 / 0.751 = 0.645; the per-recipient means weighted by pair count give Dsr +0.173 and Dsp +0.269; and the
  leave-one-out means follow from them (for example, without OLMo, 0.165).

## References

- Hazy Research (2026). Plato's Key (blog post). https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key
- Chen, P.-H., Chen, J., Yeshurun, Y., Hasson, U., Haxby, J. V. and Ramadge, P. J. (2015). A reduced-dimension fMRI
  shared response model. Advances in Neural Information Processing Systems 28, 460-468.
- Feilong, M., Nastase, S. A., Guntupalli, J. S. and Haxby, J. V. (2018). Reliable individual differences in
  fine-grained cortical functional architecture. NeuroImage 183:375-386. doi:10.1016/j.neuroimage.2018.08.029
- Theiler, J., Eubank, S., Longtin, A., Galdrikian, B. and Farmer, J. D. (1992). Testing for nonlinearity in time
  series: the method of surrogate data. Physica D 58:77-94.
- Kornblith, S., Norouzi, M., Lee, H. and Hinton, G. (2019). Similarity of neural network representations revisited.
  ICML 2019. arXiv:1905.00414.
- Davari, M., Horoi, S., Natik, A., Lajoie, G., Wolf, G. and Belilovsky, E. (2023). Reliability of CKA as a similarity
  measure in deep learning. ICLR 2023. arXiv:2210.16156.

Our earlier papers (SCI):
- the campaign root (sci:sha256:6f29e1fd451a90e55edee25d5bb4f301b06f1c9783f5d0e9b0b9d4a03da7c95c);
- one rotation between 7-8B models, whose swap, rotation, partners, folds and floors are reused unchanged
  (sci:sha256:4ef7fc67c811d79f905d30766804509e994054a27ef1b728e699324e747975dd);
- the neighbour-mean map against one rotation, which holds F138 and F139 (PREREG 125 and 126)
  (sci:sha256:73b1da1daaf26d316840587f807c118217ed341a903389a44d70276e77bf2049).

F140 and F141 were not published; they are summarised in section 1, and their scripts and logs are in files/.

## Files

`files/` mirrors the relevant parts of the working directory. It holds:
- `PREREG/`: the three registration texts (127, 127b, 127c);
- `gpu/jobs/g91cons/`: the job code (run.py), job.json, status.json, small inputs (fold and row indices, model list)
  and the outputs that remain (out/job.log, out/meta.json);
- `scripts/`: the registered readers read127.py and read127c_beside.py;
- `scratch_g3/g127/`: the CPU reach scripts and reach_g91.npz, the plant builders and plant scripts, the hash and
  arrival scripts, the smoke copy of run.py and its logs, the post hoc scripts (F141 addenda, 127b check B, the
  geometry diagnostic), and `notebook/`, the dated notebook entries with every prediction as written;
- `logs/`: hash logs, the job timeline, the registered read and beside outputs, reach and plant outputs, and the post
  hoc outputs;
- `archive/PREREG127_draft_v1_1758.md`: the withdrawn first draft of PREREG 127, whose predictions are scored in
  section 5;
- `FINDINGS_F138-F142.md`: the run's findings entries F138 to F142, unedited;
- `MANIFEST.tsv`: every file named in the hash logs, with its registered SHA-256, whether it still matches in the run
  folder, and whether it is included.

Not included: model weights, cached keys (primary_keys_*.npy), and the arrays no longer in the run folder. One absolute
path in a smoke traceback was replaced with `<workdir>`, so that file's hash differs from the registered one (noted in
MANIFEST.tsv). The scheduler's job id and process id are replaced with placeholders in
gpu/jobs/g91cons/status.json and logs/g91_jobs.txt; neither file is registered.
