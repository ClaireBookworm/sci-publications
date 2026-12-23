# Correction: adequately trained decoders change statements in LP28, LP29, LP31, LP36 and LP42

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**What happened.** The decoder code shared by the series (`decoders.train_neural`) builds full batches only and drops the partial last batch. With a batch size of 512, a GOD decoder trained on 540 items made one optimizer step per epoch, 20 in all; on 1,080 items it made 40.

A scripted audit of every decoder-training arm in the 37 published papers (751 entries; `files/data/steps_audit/`) found the following. The registry also covers the LP45 v1 draft (18 entries), whose six zero-step entries were fixed in its v2, so `steps_audit_output.txt` prints 769 entries, 6 zero-step entries and 38 combinations. LP45 v2 first reported this audit and the reruns of LP33–LP44 (LP42's H388, LP36's GOD numbers). This paper adds the reruns of LP25–LP31 and is the correction record for the whole series.
- no published arm with zero steps;
- 31 call-site combinations under 100 steps, almost all GOD at batch 512 (20, 40 or 80 steps), plus 20-epoch BOLD Moments grid cells (60 steps) and two language arms (36 steps).

**What was done (registered N108).**
- **Reruns:** every flagged arm that carries a title, an abstract number or a registered verdict, and whose data are available, was rerun with its original script, unchanged, at ≥ 200 optimizer steps (an opt-in floor in `decoders.py`, `DEC_MIN_STEPS=200`).
- **Positive control:** in BOLD Moments, arms already at ≥ 200 steps reproduce the published values exactly. N78's 240-step BOLD Moments 80-epoch cells give 160 of 160 values identical, while all 320 floored values changed, so the BOLD Moments changes come from the floor and not from rerun noise. **The control fails for THINGS-fMRI:** in the N78 THINGS-fMRI rerun (phase 4b), the 40- and 80-epoch cells (280 and 560 steps, untouched by the floor) differ from the published file in all 120 values (median absolute difference 0.026 at 40 epochs and 0.038 at 80 epochs, maximum 0.128; per-person denoised − own at k = 12 moves by up to 0.15; the 80-epoch, wd 0.10 cell mean moves from +0.239 to +0.167). The floored 20-epoch change (+0.080) is no larger than this unexplained variation, so THINGS-fMRI changes are not attributed to the floor. The script and the data files are the same as in the original run (the data predate it); the cause is unknown.
- **Re-scoring:** each paper's claims were re-scored by that paper's own analysis code on the rerun outputs. Where analyses feed each other's verdicts, the whole chain was rerun (`rescore_chain.py`).
- **Criterion (registered):** a statement counts as changed if a registered verdict flips, a title claim reverses, or an abstract number leaves its published 95% interval.

**Extension in v2 (reviewer B).** The rerun floor is 200 steps, but v1 reran only arms under 100. v2 also reruns the arms at 100–199 steps behind the titles of LP28–LP31, all at the 200-step floor:
- **N81:** BOLD Moments, 120 steps. It carries LP28's and LP29's video ceiling cost; v1 misreported it as 280 steps.
- **N83 and N83b:** BOLD Moments, 120 steps, behind LP30.
- **N78:** THINGS-fMRI, 140 steps.

The N83 THINGS-fMRI arm could not be rerun: the process was killed after one person, probably out of memory on this 7.9 GB machine.

**Outcome.** Five registered verdicts flip:
- LP28's H316, H319 and H327;
- LP29's H313;
- LP42's H388.

The resolved BOLD Moments video ceiling cost behind LP28's and LP29's statements is no longer resolved at 200 steps: −0.064 (−0.144 to +0.011), against −0.091 (−0.174 to −0.009).
- **LP29's title ("only in video"):** LP30 had already corrected it; it now also loses its resolved video cost.
- **LP28's title (comparator dependence):** it stands, but now on GOD, where LP27's frozen own decoder gives a resolved cost and retrained own decoders a resolved gain.
- **Other titles:** none reverses among the arms rerun.
- **THINGS-fMRI:** not re-established. The rerun did not reproduce its unfloored cells (Design), so the published THINGS-fMRI statements of LP28, LP29, LP30 and LP31 stand as published, flagged; the rerun values are reported for the record only.
- **LP30:** its BOLD Moments verdicts (H332, H333, H335, H336) are unchanged. Its THINGS-fMRI converse is not re-established: the visual-ROI cost it starts from (−0.011, −0.036 to +0.021) is +0.069 (+0.013 to +0.137) in the non-reproducing rerun, and the 140-step whole-brain arm behind H334 could not be rerun, so H334 is untested at the floor.
- **Not rerun:** arms at 100–199 steps outside the LP28–LP31 titles (Friends film decoders at 168 steps, LeBel at 120, other THINGS-fMRI at 140; 143 entries in 27 papers) were not rerun and are untested at this floor.

## Corrected statements

| Paper | Published statement | Corrected (≥ 200 steps) | Title |
|---|---|---|---|
| LP28 (Correction to LP27) | Two own decoders trained with the same recipe differ by +0.08 at k = 10 (+0.02 to +0.14), BOLD Moments | +0.016 (−0.10 to +0.12): the CPU-retrained own decoder had 60 steps; trained adequately it matches the saved one | stands, on GOD: frozen own −0.130 (−0.215 to −0.044), retrained own +0.072 (+0.029 to +0.121) at k = 35. Its BOLD Moments support no longer holds (next row) |
| | Registered N81 (5 seeds, 120 steps): BOLD Moments k = 10 cost −0.091 (−0.174 to −0.009), H327 ✔ | −0.064 (−0.144 to +0.011), 6/10 behind; H327 ✘ | |
| | Across training runs and recipes, denoised − own at k = 10 ranges −0.02 to −0.17 (BOLD Moments) | N78 cells: −0.079 (the 20- and 40-epoch cells converge at ≥ 200 steps) | |
| | Earlier saturation: smaller k₀ in 18/18 (registered H316 ✔); 106/108 person-cells (post hoc) | 15/18 (H316 ✘; median log k₀ ratio −1.17, −1.73 to −0.43); 96/108 | |
| | Both arms tuned: k₀ smaller in 17/18 (H319 ✔) | 15/18 (H319 ✘; median log ratio −1.13) | |
| | GOD matched recipe: +0.00 to +0.04 at k = 35; THINGS-fMRI −0.01 to −0.02 at 20 epochs | GOD +0.072 (+0.029 to +0.121), all epoch cells; THINGS-fMRI not re-established: the rerun did not reproduce unfloored cells (Design); its 20-epoch cell gives +0.069 | |
| LP29 (close-out) | BOLD Moments: ceiling cost at 10 repetitions −0.09 (−0.17 to −0.01), the video side of the title | −0.064 (−0.144 to +0.010 in LP29's close-out bootstrap, `closeout_stats.py`; `n81_analyse.py` gives +0.011), unresolved; only the post-hoc reliability-matched cost stays resolved (−0.160, −0.248 to −0.073) | no longer supported: the video cost it rests on is unresolved (LP30 had already corrected the title on voxel grounds) |
| | GOD: +0.09 at k = 1 (5/5), +0.00 at k = 35 (no ceiling cost); fitted k₀ smaller 5/5 | +0.046 (+0.026 to +0.066), 5/5; +0.072 at k = 35 (+0.029 to +0.121), a gain; k₀ smaller 2/5 in the published cell (wd 0.01), 4/5 at wd 0.10 | stands for the retrained comparator LP28 adopted. With LP27's frozen own decoder the GOD largest-k cost is now resolved (−0.130), so the comparator dependence LP28 reported is larger than published |
| | H313 ✔: retrained denoised k₀ < own in 10/10 (GOD and LeBel) | 6/10 (H313 ✘) | |
| | Restated verdicts (N76/N77 H316 ✔, H319 ✔; N81 H327 ✔) | H316 ✘, H319 ✘, H327 ✘ (as LP28) | |
| | THINGS-fMRI largest-k result across recipes −0.02 to +0.24 (the 20-epoch cell −0.011) | not re-established: the rerun did not reproduce unfloored cells (Design). For the record, the rerun gives the 20-epoch cell +0.069 (+0.013 to +0.137) and a range of +0.07 to +0.17 | |
| LP30 (Correction to LP29) | LP29's BOLD Moments cost −0.091 (−0.17 to −0.01) as the premise; visual-ROI cost not detected (+0.015, −0.003) | premise −0.064 (unresolved); visual-ROI costs +0.012 and −0.011; SVclean − SW +0.038 (−0.053 to +0.127); post-hoc SV − SW +0.106 (+0.03 to +0.18) → +0.076 (−0.007 to +0.150), unresolved. H332, H333, H335 and H336 unchanged; H334 not rerun (the N83 THINGS-fMRI arm died), so untested at the floor. THINGS-fMRI converse not re-established: its visual-ROI starting cost (−0.011) is +0.069 (+0.013 to +0.137) in the non-reproducing rerun. The stored THINGS-fMRI per-person line in `LP30_phase4.txt` compares a 203-step arm with the unrerun 140-step arm and is not interpretable | stands |
| LP31 (synthesis) | k\* "about 35 or more in GOD images (+0.000 at k = 35)"; "11.6 in THINGS-fMRI images" | GOD: k\* not reached by k = 35, +0.072 at k = 35. THINGS-fMRI not re-established (the rerun did not reproduce unfloored cells; for the record it gives no crossover in any epoch cell, +0.069 at k = 12). BOLD Moments k\* 7.3 → 8.0 (per-seed 5.8–9.1 → 6.7–9.4). As published, the instability statement rests on THINGS-fMRI (flagged, not re-established; the non-reproducing rerun shows no THINGS-fMRI crossover in any epoch cell) and on the BOLD Moments seeds, whose half holds (per-seed k\* 6.7–9.4) | stands |
| LP36 | At the largest k own-all beat the denoising route "+0.17 in GOD … with every person ahead"; first k with a positive lower bound: 5 in GOD; GOD label gain at k = 1 (own-all − own-half) +0.080 (+0.043 to +0.117) | +0.079 (+0.019 to +0.139, bootstrap), 4/5 people; no k reaches a positive lower bound in the t-interval check; label gain at k = 1 +0.044 (t interval −0.026 to +0.113) | stands (own-all still ahead at the largest k in all four datasets) |
| LP42 | H388 ✘: GOD round trip − one-map same-person, −0.025 | H388 ✔: +0.012 (−0.042 to +0.066) | stands (GOD donors − round trip −0.014, −0.06 to +0.03) |

## Unchanged by the criterion

- **LP25 and LP26:** no flips.
  - LP25 (N61, H272–H276): H273's count goes 2/5 → 1/5, still ✘.
  - LP26 (N63–N67, H277–H291): the chain was rerun with regenerated upstream verdicts.
- **LP27 (title stands):** no flips.
  - GOD k = 1 gain +0.076 (published +0.068) and k₀ 3.63 → 1.72 (published 3.59 → 1.88) stay inside their intervals.
  - **Qualified, strengthened:** the GOD largest-k cost LP27 called borderline (−0.088, −0.18 to +0.00) is now resolved (−0.130, −0.215 to −0.044) under LP27's frozen-decoder procedure. With retrained own decoders the GOD largest-k result is a gain (+0.072, LP29), so the GOD ceiling result now depends in sign on the comparator.
- **LP33:** no flips. The GOD donor gain is +0.042, and every GOD donor − self contrast still excludes zero.
- **LP37:** GOD dn-all − own-all +0.112 (+0.089 to +0.134), inside the published interval.
- **LP39:** verdicts and abstract numbers hold.
  - **Qualified:** the supporting contrast "matched minus all-items donors, −0.100 (−0.17 to −0.03)" is now −0.072 (−0.156 to +0.011), unresolved. The statement "restricting the donors removed their advantage" holds only at the point estimate.
- **LP43 and LP44:** numbers stay inside their intervals (LP44 H391 still ✔, +0.056).
- **LP45:** already corrected in its own v2.

## Not rerunnable here

Two flagged arms carry claims but cannot be rerun on this machine. Their claims remain as published, flagged as resting on undertrained decoders.
- **LP5:** the Le Petit Prince ensemble, 36 steps per listener decoder; the data are not on disk.
- **LP23:** the LeBel "mlp61" own decoder, 36 steps; it needs GPU-computed language-model features that are no longer stored.

## Design

- **Steps audit.**
  - **Registry:** `steps_registry.json` was extracted from each package's shipped code; `registry_notes.md` gives file:line for every n_train.
  - **Recomputation:** `steps_audit.py` recomputes the steps (`steps_audit.csv`, `steps_audit_flagged.md`).
- **Reruns.** Original scripts with `DEC_MIN_STEPS=200`: any default-path arm under 200 steps gets batch = min(batch, n_train) and epochs = ⌈200 / batches per epoch⌉, with all else unchanged.
  - **Phase 1:** the current GOD line (N88, N88b, N94, N95, N97–N99, N104 and N105a).
  - **Phase 2:** the older GOD scripts (N61, N63, N65, N66, N68/69, N71, N73 and N75–N78) and the BOLD Moments 20-epoch cells (N76–N78).
  - **Phases 3–4 (v2):** N81 (BOLD Moments), N83 and N83b (BOLD Moments) and N78 THINGS-fMRI, all at 120–140 steps. The N83 THINGS-fMRI arm died after one person and was not rerun. The first N78 THINGS-fMRI attempt was killed (the phase-3 log shows `Killed`, cause not recorded) and was rerun alone (phase 4b).
  - **Completeness:** every rerun output has exactly the published key set (`reruns/phase*_run_log.txt`). No completed run failed; two were killed (N78 THINGS-fMRI, rerun alone; N83 THINGS-fMRI, not rerun).
- **Registry uncertainty.** 399 of 751 published entries carry an `uncertain` note: mostly Friends/CNeuroMod run lengths or step replays (255), LeBel TR-count estimates (24) and provenance remarks.
  - **Flagged rows:** 36 carry one. For GOD and BOLD Moments these are provenance notes (which package ships the outputs), not uncertain n_train values. The LeBel and Le Petit Prince rows carry TR-count estimates, but those arms fall under 100 steps at any plausible value.
- **Re-scoring.** `compare_reruns.py` swaps rerun files into a copy of a package and runs its README Reproduce commands. `rescore_chain.py` reruns dependent analyses in order, regenerating each upstream verdict from rerun data (chains in `chain_lp26.txt`–`chain_lp29.txt`). Outputs are in `files/data/comparisons/`; `correction_index.py` lists every flag change.

## Limits

- **The floor removes the epoch dimension of the tuned grids.** In N76–N78 the GOD epoch cells become identical (as do the BOLD Moments 20- and 40-epoch cells), so the corrected "tuned" arms behind H316 and H319 are tuned over weight decay only. That is a rival explanation for those count flips.
- **Steps vs epochs.** Matching epochs across data sizes confounds data with optimizer steps, a known general mechanism (Shallue et al. 2019; Li, Yumer and Ramanan 2020).
- **One floor (200 steps), not a tuned recipe.** It tests whether published statements survive adequate training, not what the best GOD recipe gives. More steps do not always help: GOD own-all at k = 1 fell from 0.697 to 0.674.
- **Most GOD contrasts rest on 5 people.** The flips in H316, H319 and H313 are counts falling below registered all-or-nearly-all thresholds; the median effects stay resolved in the same direction.
- **THINGS-fMRI did not reproduce.** Its unfloored rerun cells differ from the published ones by up to 0.13 (Design), with the same script and data; the cause (library, thread or platform nondeterminism) is unknown. No THINGS-fMRI change is attributed to the floor.
- **Determinism is assumed for phases 1 and 3–4.** The phase-1 GOD changes (LP36, LP42's H388) and the N81/N83/N83b changes assume the run-to-run determinism shown for BOLD Moments in phase 2; no unfloored cell was rerun in those sessions. The GOD changes (phases 1–2) likewise have no unfloored GOD cell; they assume the determinism shown by the phase-2 BOLD Moments control. H327's flip is marginal (upper bound +0.011).
- **The `DEC_MIN_STEPS` switch changes nothing when unset;** published reproductions are unaffected. Registration timestamps are local `date -u` stamps with sha256 hashes.

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy`):

```
python files/code/steps_audit.py files/data/steps_audit/steps_registry.json /tmp/steps_audit
python files/code/correction_index.py files/data/comparisons
```

- **Printed outputs:** `files/data/steps_audit/steps_audit_output.txt` and `files/data/correction_index_output.txt`.
- **Full re-scoring.** Download the cited packages from sciscape.
  - **Simple swaps:** run `compare_reruns.py <package> files/data/reruns/... <work_dir> python`.
  - **Dependent analyses:** run `rescore_chain.py <package> files/data/reruns/phase2 <work_dir> python files/code/chain_lpNN.txt` (LP29 also injects four original N69/N57/N75 files, listed in `comparisons/LP29_chain.txt`).
- **The reruns themselves** need the original scripts (in the cited packages), the public GOD and BOLD Moments data, torch and transformers.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU. The per-arm registry was extracted from package code by a sub-agent of the same model and spot-checked.
- **Libraries:** PyTorch, NumPy and SciPy.

## References

- Shallue C. J. et al. (2019). Measuring the effects of data parallelism on neural network training. JMLR 20(112); arXiv:1811.03600.
- Li M., Yumer E. and Ramanan D. (2020). Budgeted training: rethinking deep neural network training under resource constraints. ICLR; arXiv:1905.04753.
- LP5: Averaging other people's fMRI movie decoders recovers most of a new person's decoding (2026). sci:sha256:184c3404e5ea9e2fc10532f0e65bc45c2fb6530191b688171a034effa0dadeec.
- LP23: Only part of a deeper-scanned fMRI decoder's gain reaches another brain (2026). sci:sha256:ff4081ee6059de41e0a6f5a2448f70e82a0bffb6dc0dd658dc8ee85e1841ce13.
- LP25: Borrowed fMRI decoders saturate sooner than own decoders under test averaging (2026). sci:sha256:0d9df04805ef34a940507b3a978e4f0463520c60667ddf57f17418914ede16f7.
- LP26: Output reliability ranks how fast fMRI decoders gain from averaged repetitions (2026). sci:sha256:fccefa33c9d61e824d49e4a93e10ffb44db91590af2ea162b85d08c812b52083.
- LP27: Cross-subject denoising makes fMRI decoders saturate sooner (2026). sci:sha256:7f3e2d4af1fd316b494d9a36ecd655aeb5c4487537544a27ce7c8926cf9c292d.
- LP28: Correction: LP27's ceiling cost depends on the own-decoder comparator (2026). sci:sha256:22083ed64edf233ddbde66feeb2ebf5e1ac17229a82a90d5cb866cf21a4d3471.
- LP29: Cross-subject fMRI denoising trades ceiling for single trials only in video (2026). sci:sha256:bc121d25ea132e5e1bca6495851c07458c89412e9bfec4ae7374aa2f93b8bd0d.
- LP30: Correction: cross-subject fMRI denoising's video ceiling cost is not detected with visual-ROI voxels (2026). sci:sha256:92fe7146c7d1ffdbd4f38a5af7f532d869f03757adce3279dc5d53ce575379b7.
- LP31: Where own fMRI decoders overtake cross-subject denoising is not predicted by label-free measures (2026). sci:sha256:db57dd66e4669739c602b808f0cfda96fee1ec97e203e185d016289c3b0d38d0.
- LP33: A cross-repetition self-map matches the single-trial gain from cross-subject fMRI denoising (2026). sci:sha256:6f5770033f88a7e6511dd039e1c1403e343ed05c591ed64b3340eb93ce9c252d.
- LP36: Training on all labelled items beats cross-subject fMRI denoising once repetitions are averaged (2026). sci:sha256:d228dffe8c4b7f231c90bf81f9fac36e91333e47186c2375b20e769658416fd8.
- LP37: With all labels, cross-subject fMRI denoising still improves single-trial decoding (2026). sci:sha256:a57368af008b332cf1e06e60eae47120bcc48206bcacbf88d28cb4347d6e9a34.
- LP39: Correction: same-person maps match cross-subject denoising only in BOLD Moments and NOD (2026). sci:sha256:23f7fbf6f22734b8723a99a2584494265090e72d8c61f3e44eaef1a5ccd628d7.
- LP42: On matched data, cross-subject denoising behaves like a same-person round trip (2026). sci:sha256:eb89de3ef3ffd888308d72ab3d77e5680028014a2b62096af4538c10a396871c.
- LP43: Cross-subject fMRI denoising helps single trials by supplying an independent-noise target (2026). sci:sha256:cdf57d7b5304647d182db7af170c0efd4ee57bf038d52fa12bb43abcbcfd233d.
- LP44: Cross-subject fMRI denoising is not specific to category-selective visual cortex (2026). sci:sha256:d9f2f041cefb9db666c9db0c1d40ecc6476fa5be0bd0efca13e3def485a39b64.
- LP45: Cross-subject fMRI denoising pays more, not less, as each person sees more training items (2026). sci:sha256:418d625996ab8fa6e7cadccb4afec0b604a0f4f54d9843246929b02d53032dad.
