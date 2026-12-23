# With all labels, cross-subject denoising gives a small single-TR gain in continuous-movie fMRI

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Background.** The series' central result was that with all labels, cross-subject denoising improves single-trial decoding: maps to each other person and back, then a decoder trained on the denoised patterns (LP37).
- **Same-person target:** a same-person map onto a noise-independent target gives the same gain where it has enough fitting data (LP38, LP43).
- **Breadth:** all of this rests on four event-related visual datasets.
- **Continuous movies:** Wen 2017 (continuous movies, 3 people) was tested only with half the labels. There, neither the donors nor a same-person cross-repetition map helped (LP35).

**Prior work.** Shared-space methods, hyperalignment (Haxby et al. 2011) and the shared response model (Chen et al. 2015), are the established fMRI way to pool people for denoising and classifying movie data. This paper adds a registered single-TR retrieval test in continuous movies: with all labels, against an own decoder trained on the same labels, and with a same-person-map control.

**Question (N107, registered).** With all labels, does cross-subject denoising improve single-TR decoding of continuous movies, and how much of it does a same-person cross-repetition map give?

**Answer.**
- **Denoising gives a small single-TR gain:** +0.085 d′ (t interval −0.006 to +0.176), positive in 3 of 3 people. This lies inside the event-related range (above NOD's +0.065, below the GOD, BOLD Moments and THINGS-fMRI gains; LP37), and the interval just includes zero.
- **The same-person map gives about a third of it** (+0.032, share 0.38), short of the registered 50% share; its difference from denoising is not resolved. That this is because each training segment was seen only twice is an untested (exploratory) explanation.
- **Neither helps with averaged repetitions.**

## Result

Gain over an own decoder trained on all 18 training segments (single TRs, k = 1). Values are means over 3 people, each a 5-seed mean. Intervals are t(2) (`files/data/n107_analyse_output.txt`).

| | own decoder d′ | cross-subject denoising | same-person cross-repetition map |
|---|---|---|---|
| all labels (N107) | 0.402 | +0.085 (−0.006, +0.176); 3 of 3 people | +0.032 (−0.119, +0.184); 2 of 3 |
| per person, all labels (k = 1) | | +0.043, +0.102, +0.110 | −0.019, +0.016, +0.100 |
| half labels (N93, LP35) | — | +0.023 (−0.03, +0.07) | +0.004 (−0.10, +0.11) |

| Registered prediction | Result | Verdict |
|---|---|---|
| H395: denoising gains over the own decoder (point > 0, at least 2 of 3 people) | +0.085; 3 of 3 | ✔ |
| H396: the same-person map gives ≥ 50% of the denoising gain | share 0.38 (self − dn −0.053, −0.15 to +0.04) | ✘ |

![Figure 1](files/figures/figure1.png)

**Figure 1.** Gain over the own decoder against averaged test repetitions, for cross-subject denoising (blue) and the same-person cross-repetition map (orange). Solid lines: all labels; dashed: half labels (LP35).

- **The all-labels pattern extends to continuous movies, weakly.** The gain is larger with all labels than with half (+0.085 vs +0.023), as in GOD and NOD (LP37). The change from half to all labels is +0.062 (−0.01 to +0.13), not resolved, and labels and the map-fit set changed together (N93 fitted the maps on half-B segments; N107 fits them on all segments, the decoder's own training TRs). The gain lies inside the event-related range (above NOD's +0.065, below the GOD, BOLD Moments and THINGS-fMRI gains), and its interval just includes zero, with 3 people.
- **The same-person map falls short of the registered 50% share here.** Its single-TR gain is a third of the donors' (share 0.38), and its difference from denoising (−0.053, −0.149 to +0.044) is not resolved. An untested (exploratory) explanation: with only two presentations of each training segment, the cross-repetition target averages one presentation. In BOLD Moments it averaged two, and there the map gave the full gain (LP38). N107 does not vary the number of presentations.
- **At averaged repetitions** the gains shrink and turn negative at the point estimate by k = 10 (not resolved): denoising −0.017 (−0.126 to +0.093, positive in 1 of 3 people), same-person −0.054 (−0.194 to +0.085). This is as in the other datasets (LP36/LP37).

## Design

- **Data.** Wen et al. 2017 (Purdue PURR, CC0): 3 people, 18 eight-minute training segments, each seen twice, and 5 test segments seen 10 times. Each TR is a training sample: the two-presentation mean, lagged, as in LP35. Targets are CLIP ViT-L/14 image embeddings of the frames, whitened over all segments. Voxels: whole-brain top-10k (W).
- **Arms.**
  - **Own decoder:** trained on all segments, with one whole segment held out for epoch choice (default_rng(1)).
  - **Cross-subject denoising:** dual ridge maps (α 1e2–1e5, 5-fold CV) to each of the 2 other people and back, fitted on all segments' TR patterns and averaged.
  - **Same-person map:** presentation 1 → presentation 2 of every segment (α 1e2–1e7), applied to the two-presentation means.
  - **Recipe:** contrastive MLP, 40 epochs, batch 128, seeds 0–4. Each decoder takes 31 batches per epoch, 1,240 steps in all, so the series' dropped-batch issue (corrected in LP46) does not arise. The steps audit is in `files/data/steps_audit.csv`: 4,080 training TRs after the one-segment validation hold-out; the partial batch of 112 TRs per epoch is dropped. The N93 half-label comparator had 1,920 TRs, 15 batches per epoch and 600 steps.
- **Test.** 5 segments × 10 repetitions, k ∈ {1, 2, 5, 10}; retrieval d′.

## Limits

- **3 people:** intervals have 2 degrees of freedom, and the denoising gain is borderline.
- **Only two presentations per training segment,** which limits the same-person target.
- **One voxel set, one decoder recipe, no shrinkage control,** and maps that share training items with the decoder.
- **Ridge grid:** cross-validation chose the denoising maps' α at the top of the registered grid (1e5) in 10 of 12 fits, so the denoising arm's optimum may lie outside its grid, and the gain's size may depend on the truncated grid. The self-map grid went to 1e7 (chosen: 1e5).
- **No same-pattern or generic-shrinkage control in Wen:** part of the denoising gain could come from ridge projection or regularisation of the person's own data rather than from donor information. LP33's same-pattern control addressed this only in BOLD Moments. **Registration timestamps** are local `date -u` stamps with sha256 hashes (`files/prereg/`).

## Reproduce

From this folder, with Python 3 (`pip install numpy scipy matplotlib`; Matplotlib 3.11 for a byte-exact figure):

```
python files/code/n107_analyse.py files/data/n107_wen.json /tmp/n107_verdict.json
python files/code/make_figure.py files/data /tmp/figure1.png && cmp /tmp/figure1.png files/figures/figure1.png
```

- **Printed output:** `files/data/n107_analyse_output.txt`.
- **The run:** `n107_wen.py` (log `n107_run_log.txt`). It reuses `n85_run.py`'s preparation, with the public data fetched by `n85_prep.py` (`wen_zip.py`, which needs `fsspec`). `decoders.py` imports `retrieval_score` from `bpdlib.py`, shipped here with that function only. The full run also needs torch, nibabel and transformers.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy, SciPy, nibabel, fsspec, Hugging Face Transformers (CLIP ViT-L/14) and Matplotlib.

## References

- LP43: Cross-subject fMRI denoising helps single trials by supplying an independent-noise target (2026). sci:sha256:cdf57d7b5304647d182db7af170c0efd4ee57bf038d52fa12bb43abcbcfd233d.
- LP38: With all labels, a same-person map gives the full cross-subject denoising gain (2026). sci:sha256:5b73be1c04c56ac7b011b407567e22e4f1a6e9632368b0e422213ec7242f41ed.
- LP37: With all labels, cross-subject fMRI denoising still improves single-trial decoding (2026). sci:sha256:a57368af008b332cf1e06e60eae47120bcc48206bcacbf88d28cb4347d6e9a34.
- LP36: Training on all labelled items beats cross-subject fMRI denoising once repetitions are averaged (2026). sci:sha256:d228dffe8c4b7f231c90bf81f9fac36e91333e47186c2375b20e769658416fd8.
- LP35: The cross-repetition self-map gain seen in BOLD Moments does not reproduce in Wen 2017 (2026). sci:sha256:48469f2d82fb3b6275017b01addb1e2cc98e0d89ce2b32a054e2c76284d2c978.
- Wen H. et al. (2018). Neural encoding and decoding with deep learning for dynamic natural vision. Cerebral Cortex 28(12), 4136–4160; doi:10.1093/cercor/bhx268.
- Ravishankar S., Toneva M. and Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience 15; doi:10.3389/fncom.2021.737324.
- LP46: Correction: adequately trained decoders change statements in LP28, LP29, LP31, LP36 and LP42 (2026). sci:sha256:0ffdb938838a6b232a7a9cb665226ab72121aba513dba38bdbb094870d98ebce.
- Haxby J. V. et al. (2011). A common, high-dimensional model of the representational space in human ventral temporal cortex. Neuron 72(2), 404–416; doi:10.1016/j.neuron.2011.08.026.
- Chen P.-H. et al. (2015). A reduced-dimension fMRI shared response model. Advances in Neural Information Processing Systems 28, 460–468.
