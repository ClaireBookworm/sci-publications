# Cross-subject fMRI denoising pays more, not less, as each person sees more training items

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Version 2: a bug fixed.** Both reviewers found that the decoder code drops partial batches. In v1, three of the smallest cells therefore got zero optimizer steps: untrained decoders.
- **The fix:** those cells are rerun with a batch no larger than the training set.
- **The added control:** a matched-steps arm, because training size and optimizer steps were confounded.
- **The audit:** the same bug was audited across all published papers in the series (table and script shipped here; see "Steps audit" below).

The direction of the v1 result survives both fixes. Several v1 statements about the smallest training sets were artefacts and are withdrawn.

**Background.** Cross-subject denoising maps a person's fMRI pattern to other people ("donors") and back with ridge maps fitted on the items everyone saw, then trains the decoder on the denoised patterns. With all labels it improves single-trial decoding (LP37). Single-trial decoding grows about log-linearly with per-person data (Banville et al. 2025).

**Question (N106, registered; N106a amendment).** As the number of training items shown to everyone shrinks or grows, does the single-trial gain from cross-subject denoising shrink or grow? Here every person's items are reduced together, and maps are fitted on the shrunken shared set.

This differs from a data-poor new person aligned to data-rich references (Thual et al. 2023; Aggarwal et al. 2024), which this design does not test.

**Answer: at single trials the gain grows with the shared training items, in all three datasets, also when every size gets the same number of optimizer steps.** It is small but positive at the smallest sizes (BOLD Moments +0.080 at 125 items; GOD +0.033 at 150), and largest with all items.

## Result (single trials, k = 1)

**The data.** Training items are nested random subsets (1/8, 1/4, 1/2), the same items for every person, and the test sets are fixed. Values are means over people of 5-seed means; intervals are t(n−1) (`files/data/n106a_analyse_output.txt`).

**The two recipes.**
- **Registered, corrected:** the N106 recipe as run, except that the cells where N106 had zero steps (marked *) are rerun with batch ≤ n_train. Full data are the published N94/N95 runs.
- **Matched steps:** every size is trained for the full-data step count (BOLD Moments 280, THINGS-fMRI 300, GOD 200), with GOD's full-data arms rerun at 200 steps (N108).

| Dataset (people) | training items | own d′ | denoised d′ | gain, registered (corrected) | gain, matched steps | relative (matched) |
|---|---|---|---|---|---|---|
| BOLD Moments (10) | 125* | 0.425 | 0.505 | +0.080 (+0.03, +0.13) | +0.085 (+0.03, +0.14) | 1.20 |
| | 250 | 0.571 | 0.735 | +0.164 (+0.12, +0.21) | +0.182 (+0.12, +0.24) | 1.32 |
| | 500 | 0.718 | 0.921 | +0.202 (+0.16, +0.25) | +0.213 (+0.16, +0.27) | 1.30 |
| | 1,000 | 0.905 | 1.210 | +0.305 (+0.25, +0.37) | +0.305 (same run) | 1.34 |
| GOD (5) | 150* | 0.347 | 0.380 | +0.033 (+0.03, +0.04) | +0.042 (+0.01, +0.08) | 1.12 |
| | 300* | 0.492 | 0.529 | +0.037 (+0.02, +0.06) | +0.036 (+0.02, +0.06) | 1.07 |
| | 600 | 0.590 | 0.701 | +0.112 (+0.03, +0.19) | +0.061 (+0.03, +0.09) | 1.10 |
| | 1,200 | 0.697 | 0.837 | +0.140 (+0.10, +0.18) | +0.112 (+0.09, +0.13) | 1.17 |
| THINGS-fMRI (3) | 1,080 | 0.604 | 0.579 | −0.025 (−0.07, +0.02) | −0.000 (−0.15, +0.15) | 1.00 |
| | 2,160 | 0.658 | 0.762 | +0.104 (−0.10, +0.31) | +0.123 (−0.04, +0.29) | 1.19 |
| | 4,320 | 0.712 | 1.009 | +0.298 (+0.18, +0.41) | +0.317 (+0.21, +0.42) | 1.45 |
| | 8,640 | 0.834 | 1.183 | +0.349 (+0.19, +0.51) | +0.349 (same run) | 1.42 |

Step counts per cell (as run, fixed, matched) are in `n106a_checks_output.txt`. The v1 values of the three starred cells (BOLD Moments 125; GOD 150 and 300) came from untrained random initialisations and are withdrawn.

| Registered prediction | Result (corrected) | Verdict |
|---|---|---|
| H393: the gain at 1/8 of the items is larger than with all items, in ≥ 2 of 3 datasets | smaller in all 3 (+0.080 vs +0.305; +0.033 vs +0.140; −0.025 vs +0.349) | ✘ |
| H394: at 1/8, the denoised decoder matches an own decoder on twice the items, in ≥ 2 of 3 | in none (0.505 vs 0.571; 0.380 vs 0.492; 0.579 vs 0.658) | ✘ |
| H397 (N106a): under matched steps, the gain with all items exceeds the gain at 1/4, in ≥ 2 of 3 | +0.123 (+0.06, +0.19); +0.075 (+0.04, +0.11); +0.225 (+0.05, +0.40); 3 of 3 | ✔ |

In v1, H393/H394 were scored partly on untrained cells, so they were not tested in BOLD Moments and GOD. Rescored on trained cells they still fail, now as real tests.

![Figure 1](files/figures/figure1.png)

**Figure 1.** Single-trial retrieval d′ against training items per person (log axis), for the own decoder (orange) and the cross-subject-denoised decoder (blue). Solid lines show the registered recipe after the batch fix (bands: t 95% intervals); dashed lines show matched optimizer steps.

- **The gain grows with shared training items, and not because of optimizer steps.** With every size trained for the full-data step count, the gain with all items exceeds the gain at 1/4 in all three datasets (H397).
- **The smallest sets.**
  - **BOLD Moments (125 items) and GOD (150):** denoising gives a small resolved gain.
  - **THINGS-fMRI (1,080):** none.
  - **v1's "chance-level" points:** both decoders were untrained.
- **Relative gains** (denoised / own, matched steps):
  - **BOLD Moments:** about constant from 250 items (1.32, 1.30, 1.34).
  - **GOD:** about constant (1.07–1.17).
  - **THINGS-fMRI:** rising (1.00 → 1.42).

  In BOLD Moments and GOD, a roughly constant proportional gain on a rising own decoder explains most of the growing absolute gain. Only in THINGS-fMRI does the relative gain itself grow.
- **Half the items vs all items.** The denoised decoder at half the items matches an own decoder trained on all items in BOLD Moments (+0.016, −0.04 to +0.07; 5 of 10 people) and GOD (+0.004, −0.10 to +0.10; 3 of 5). It beats it in THINGS-fMRI (+0.175, +0.08 to +0.27; 3 of 3) (`n106a_checks_output.txt`).
- **At averaged repetitions (registered "also reported"; exploratory)** the dependence differs. In BOLD Moments at k = 10, the matched-steps gain falls with items (+0.086 at 250 items, −0.052 with all; all − 1/4 −0.137, −0.24 to −0.04). In GOD (k = 35) the matched gain is resolved only at 1/8 (+0.068, +0.02 to +0.12) and near zero from 1/4 on. In THINGS-fMRI (k = 12) it is unresolved at every size under matched steps, while the registered recipe's 1/8 cell is resolved negative (−0.301, −0.33 to −0.27). In both, the change with items (all − 1/4) is unresolved: GOD −0.001 (−0.07, +0.07), THINGS-fMRI +0.201 (−0.27, +0.67). "Pays more with more items" is a single-trial statement.
- **Two untested readings of why the gain grows:**
  - (a) Maps fitted on more shared items give a better independent-noise target (LP43).
  - (b) The denoised training patterns are in-sample fitted values (the maps are applied to the items they were fitted on), while test patterns are out-of-sample, and that mismatch shrinks as items grow.

  Cross-fitted maps, or maps fitted on all shared items with a subset decoder, would separate them.

## Steps audit (dropped partial batches across the series)

The bug: `decoders.train_neural` builds full batches only, so a training set smaller than the batch gets no steps, and small sets get few. At the orchestrator's request, every decoder-training arm in every published paper was audited.
- **Registry:** `files/data/steps_audit/steps_registry.json`, 769 entries over 38 papers including this draft. It was extracted from each package's code; `registry_notes.md` gives file:line for each n_train.
- **Recomputation:** `files/code/steps_audit.py` recomputes the steps (`steps_audit.csv`, `steps_audit_flagged.md`).
- **Phase 1 reruns:** flagged arms that carry claims were rerun with the original scripts at ≥ 200 steps and re-scored with each paper's own code (`files/code/compare_reruns.py`; `steps_audit/comparisons/`).

**Outcome.** No published arm had zero steps; 31 call-site combinations had under 100 steps, almost all GOD.
- **Unchanged after reruns:** LP33, LP37, LP39 and LP44.
- **Changed:**
  - LP42's registered H388 flips: GOD round trip − one map, +0.012 against −0.025.
  - LP36's GOD abstract statements change: largest-k own-all minus denoising is +0.079 with 4 of 5 people, not +0.17 with all 5.
- **Weakened:** one LP39 supporting contrast (matched minus all-items donors, −0.072, −0.16 to +0.01) is no longer resolved.
- **Still running:** the older GOD and BOLD Moments scripts (LP23–LP29).
- **Not rerunnable here:** two language arms.

A Correction paper will carry the full outcome.

## Related work

- **Scaling with per-person data:** decoding scales log-linearly with data per person (Banville et al. 2025).
- **Data-poor new people:** alignment helps a data-poor new person most when references are data-rich (Thual et al. 2023; Aggarwal et al. 2024), and MindEye2 needs 1 hour of a new person's data after shared-subject pretraining (Scotti et al. 2024). These test a different regime from the shrinking shared set here.
- **Converter training samples:** for neural code converters, inter-individual conversion accuracy rises with the number of converter training samples (Ho et al. 2023; Wang et al. 2025).
- **Ridge cross-subject maps** are weaker with fewer shared images (Ferrante et al. 2023). Both points agree with the growing gain here.
- **Cross-subject predictive denoising** of single trials was introduced in MEG (Ravishankar et al. 2021).
- **Searches (N106):**
  - "scaling laws fMRI decoding amount of training data per subject single-trial";
  - "Banville 2025 scaling decoding hours per subject versus number of subjects brain";
  - "cross-subject alignment benefit decreases with more target subject data fMRI decoding";
  - "MindEye2 one hour of data new subject shared-subject pretraining scaling";
  - "log-linear scaling of brain decoding accuracy with number of training images per participant".

## Design

- **Data** (all public, OpenNeuro):
  - BOLD Moments (Lahner et al. 2024; ds005165): 10 people, 1,000 training videos, 102 test videos × 10 repetitions;
  - GOD (Horikawa and Kamitani 2017; ds001246): 5 people, 1,200 training images, 50 test images × 35;
  - THINGS-fMRI (Hebart et al. 2023; ds004192): 3 people, 8,640 training images, 100 test images × 12.

  Voxel sets and CLIP ViT-L/14 text targets are as in LP37. NOD was not used, because its training images differ between people.
- **Subsets.** A default_rng(5) permutation of the training items; the first n/8, n/4 and n/2, nested and identical for every person.
- **Arms.**
  - **Own decoder:** trained on the subset.
  - **Denoised:** dual ridge maps (α 1e2–1e5 by 5-fold CV) from the person to each donor and back, fitted on the subset and averaged over donors. The decoder is trained on the mapped subset.
  - **Recipes:** BOLD Moments 40 epochs, batch 128; GOD and THINGS-fMRI N78 20-epoch default, batch 512. Seeds 0–4, 10% validation (default_rng(1)) within the subset.
- **N106a** (registered after the v1 reviews; amendment 2 raised GOD's matched target to 200 steps before any GOD output was used). Its registration's sentence that earlier papers "always trained on at least one full batch, so they are unaffected" is superseded by the steps audit below: no earlier arm had zero steps, but 31 combinations had fewer than 100, and two published claims change.
  - **Fixed-batch reruns** of the zero-step cells use batch = min(batch, n_train).
  - **Matched-steps arms** for every fraction use epochs = ⌈S / batches per epoch⌉.

## Limits

- **Three datasets with 3–10 people,** and one random subset per size.
- **The registered recipe is still under 100 steps in several cells** (e.g. GOD 1/8–1/2: 20 steps), which is why the matched-steps arm is reported. The two agree in direction.
- **The full-data THINGS-fMRI denoised arm** used maps on half the items (N95a).
- **One decoder family.** The two readings of the growing gain are not separated.
- **Registration timestamps** are local `date -u` stamps with sha256 hashes (`files/prereg/`). The full-data N94/N95 results were known at registration; the predictions concern the smaller sets.

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`; Matplotlib 3.11 for a byte-exact figure):

```
python files/code/n106a_analyse.py files/data files/data files/data files/data files/data/n108 /tmp/n106a_verdict.json
python files/code/n106a_checks.py files/data
python files/code/n106_analyse.py files/data files/data files/data /tmp/n106_verdict.json
python files/code/steps_audit.py files/data/steps_audit/steps_registry.json /tmp/steps_audit
python files/code/make_figure.py files/data /tmp/figure1.png && cmp /tmp/figure1.png files/figures/figure1.png
```

- **Printed outputs:**
  - `files/data/n106a_analyse_output.txt`, `n106a_checks_output.txt`, and `n106_analyse_output.txt` (v1 as run, including the untrained cells);
  - `steps_audit/steps_audit_output.txt`, whose CSV and flagged table match `steps_audit/steps_audit.csv` and `steps_audit_flagged.md`.
- **The runs:**
  - `n106_run.py` and `n106a_run.py` (log `n106a_n108_run_log.txt`);
  - the full-data comparators `n94_run.py` and `n95_run.py`, and the GOD 200-step reruns in `files/data/n108/` (N108, `DEC_MIN_STEPS=200`, an opt-in switch added to `decoders.py` for the audit; unset, it leaves every recipe unchanged).

  They reuse `n78_god.py`, `n78_things.py`, `n83_run.py`, `n88_lib.py` and `decoders.py`, and need the public datasets above, torch and transformers.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, nibabel, Hugging Face Transformers (CLIP ViT-L/14) and Matplotlib.

## References

- LP43: Cross-subject fMRI denoising helps single trials by supplying an independent-noise target (2026). sci:sha256:cdf57d7b5304647d182db7af170c0efd4ee57bf038d52fa12bb43abcbcfd233d.
- LP37: With all labels, cross-subject fMRI denoising still improves single-trial decoding (2026). sci:sha256:a57368af008b332cf1e06e60eae47120bcc48206bcacbf88d28cb4347d6e9a34.
- LP36: Training on all labelled items beats cross-subject fMRI denoising once repetitions are averaged (2026). sci:sha256:d228dffe8c4b7f231c90bf81f9fac36e91333e47186c2375b20e769658416fd8.
- Ho J. K., Horikawa T., Majima K., Cheng F. and Kamitani Y. (2023). Inter-individual deep image reconstruction via hierarchical neural code conversion. NeuroImage 271, 120007; doi:10.1016/j.neuroimage.2023.120007.
- Wang H. et al. (2025). Inter-individual and inter-site neural code conversion without shared stimuli. Nature Computational Science; doi:10.1038/s43588-025-00826-5.
- Ferrante M. et al. (2023). Through their eyes: multi-subject brain decoding with simple alignment techniques. arXiv:2309.00627.
- Ravishankar S., Toneva M. and Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience 15; doi:10.3389/fncom.2021.737324.
- Banville H. et al. (2025). Scaling laws for decoding images from brain activity. arXiv:2501.15322.
- Thual A. et al. (2023). Aligning brain functions boosts the decoding of visual semantics in novel subjects. arXiv:2312.06467.
- Aggarwal H., Al-Shikhley L. and Thirion B. (2024). Across-subject ensemble-learning alleviates the need for large samples for fMRI decoding. arXiv:2407.12056.
- Scotti P. S. et al. (2024). MindEye2: shared-subject models enable fMRI-to-image with 1 hour of data. ICML; arXiv:2403.11207.
- Lahner B. et al. (2024). BOLD Moments. Nature Communications; doi:10.1038/s41467-024-50310-3.
- Horikawa T. and Kamitani Y. (2017). Generic decoding of seen and imagined objects using hierarchical visual features. Nature Communications 8, 15037; doi:10.1038/ncomms15037.
- Hebart M. N. et al. (2023). THINGS-data. eLife 12, e82580; doi:10.7554/eLife.82580.
