# Correction: LP27's ceiling cost depends on the own-decoder comparator

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Correction to LP27** (sci:sha256:7f3e2d4af1fd316b494d9a36ecd655aeb5c4487537544a27ce7c8926cf9c292d). The single-trial gain and the earlier saturation stand. LP27's ceiling-cost statements were each based on one training run of one own decoder, read with a frozen decoder, and they do not hold as stated.
- **BOLD Moments: one training run cannot resolve the k = 10 comparison.** LP27 reported that the own decoder fed cross-subject-denoised input ends level with the same decoder fed raw input at k = 10 averaged repetitions (−0.02 d′; 95% interval over people −0.10 to +0.07).
  - Two own decoders trained with the same recipe on the same data already differ by +0.08 at k = 10 (per person −0.09 to +0.23). This bears on comparisons between different decoder instances; the run-to-run spread of LP27's paired frozen contrast (one decoder fed both inputs) was not measured.
  - Across training runs and recipes, the denoised − own difference at k = 10 ranges from −0.02 to −0.17.
- **Resolved with 5 seeds per arm.** Own and denoised decoders were each trained on their own input type with the same default recipe (registered N81). Seed-averaged, the denoised decoder ends −0.09 at k = 10 (−0.17 to −0.01; 7/10 people behind; H327 ✔) and +0.25 at k = 1 (+0.21 to +0.30; 10/10; H328 ✔). The within-person seed SD of the difference at k = 10 is 0.11.
- **GOD and THINGS-fMRI.** LP27's ceiling losses there (−0.09 at k = 35; −0.30 at k = 12) are correct for its procedure, a frozen own decoder fed denoised input. When each decoder is trained on its own input type with a matched recipe (one seed; registered N78, though the pattern was first seen in N76/N77), there is no consistent cost:
  - GOD (seed-0 decoders, not LP27's 4-seed ensembles): +0.00 to +0.04 at k = 35.
  - THINGS-fMRI: −0.01 to −0.02 at 20 epochs, +0.13 to +0.24 at 40–80 epochs.
- **Unchanged.** The single-trial gain at k = 1 is positive in every dataset and recipe. Earlier saturation also holds: smaller fitted k₀ in 18/18 people (registered H316, N76) and in 106/108 person-cells of N78 (post hoc).
- **The cause of the run-to-run difference is not identified.** The saved own decoders came from an earlier Modal run on an A10G GPU. Device, software version, data preparation or seed handling could each contribute; none was tested.

## Numbers

### BOLD Moments, the LP27 comparison and the training-run spread (mean over 10 people)

| d′ | k = 1 | 2 | 5 | 10 |
|---|---|---|---|---|
| own, saved (earlier Modal run; used in LP27) | 0.666 | 0.901 | 1.214 | 1.439 |
| own, retrained on CPU, same recipe (N76) | 0.665 | 0.903 | 1.249 | 1.523 |
| saved own fed denoised input (frozen; LP27) | 1.026 | 1.213 | 1.361 | 1.423 |
| own, 5-seed average, default recipe (N81) | 0.665 | 0.885 | 1.216 | 1.464 |
| retrained on denoised input, 5-seed average (N81) | 0.918 | 1.112 | 1.292 | 1.373 |

The two LP27-style differences at k = 10 (person-bootstrap 95% intervals) are:
- frozen − saved own (the same decoder, LP27): −0.016 (−0.10 to +0.07);
- frozen − CPU-retrained own (a different decoder instance, so it mixes the denoising effect with instance differences): −0.100 (−0.23 to +0.03).

Neither resolves the sign. N81's registered test favours a small cost (−0.09, −0.17 to −0.01; H327 ✔), though the margin is narrow (paired t p = 0.07).

### Matched recipes, one seed (N78; denoised − own, mean over people, range over cells)

| | k = 1 | largest k | largest-k 95% interval by epochs |
|---|---|---|---|
| BOLD Moments (10, k = 10) | +0.26 to +0.30 | −0.07 to −0.17 | 20 ep −0.10 (−0.22 to +0.02); 40 ep −0.17 (−0.30 to −0.04); 80 ep −0.07 (−0.20 to +0.04) |
| GOD (5, seed 0, k = 35) | +0.05 to +0.09 | +0.00 to +0.04 | descriptive (n = 5) |
| THINGS-fMRI (3, k = 12) | +0.31 to +0.34 | −0.02 to +0.24 | descriptive (n = 3; sign depends on epochs) |

- **Effective cells.** Weight decay changes results by about 0.01 or less, except in THINGS-fMRI at 80 epochs (up to 0.05). The 6 cells are therefore effectively 3.
- **Registered verdicts.** H320 ✔ (a BOLD Moments cost in all cells, though the intervals exclude zero only at 40 epochs); H321 ✘; H322 ✔.
- **The GOD comparator** is a single seed-0 decoder, not LP27's 4-seed ensemble.

### Registered outcomes of N76 (positive control and tuning)

- **H314 ✘.** Raw retraining reproduces the saved own decoders within 0.05 at every k in only 3/10 people.
- **H315 ✘.** Tuned denoised within 0.05 of own at the largest k: BOLD Moments 2/10 (against the saved own; 1/10 against CPU-retrained own), GOD 2/5.
- **H316 ✔.** Tuned denoised k₀ < own k₀ in 18/18. Median log(k₀ ratio) −1.44 (95% interval −1.98 to −0.69).
- **N77** (both arms tuned):
  - the single-trial gain remains (10/10, 4/5, 3/3; H318 ✔);
  - the ceiling cost is seen in BOLD Moments 7/10, GOD 2/5 and THINGS-fMRI 0/3 (descriptive; H317 ✘);
  - k₀ is smaller in 17/18 (H319 ✔).
- **Per-person tuning** picked worse test recipes than the default in BOLD Moments. N78 and N81 therefore use fixed recipes.

## Limits

- **Retraining rival in BOLD Moments.** The decoder retrained on denoised inputs scores below the frozen decoder fed the same inputs (N74). The matched-recipe cost may partly reflect fitting a recipe to low-rank, shrunk inputs rather than information lost in denoising.
- **Narrow N81 margin.** The k = 10 cost excludes zero only narrowly (upper bound −0.009), is not robust to dropping single seeds (seed 0 or seed 4), and 3/10 people are ahead.
- **Few seeds and people.** Only BOLD Moments was run at several seeds. GOD (5 people) and THINGS-fMRI (3) are single-seed and not powered to show "no cost".
- **Post hoc k₀.** The k₀ fits for N78 and N81 were not registered (`n78_k0.py`). The registered saturation tests are N76's H316 and N77's H319.
- **Timestamps.** Registration times are local `date -u` stamps with sha256 hashes, not externally timestamped.

## Prior work

- **Ravishankar, Toneva & Wehbe 2021** introduced cross-subject predictive denoising, the same construction (the mean over donors of backward(forward(x))), and its single-trial benefit.
- **Banville et al. 2025** report diminishing returns from averaging test repetitions.
- **Training-run variability.** Retrained networks differ across seeds and hardware (Bouthillier et al. 2021, who also report GPU-model and PyTorch-version effects), which applies to the comparisons here.

## Reproduce

From this folder (`pip install numpy scipy`):

```
python files/code/erratum_numbers.py files/results
python files/code/n81_analyse.py files/results/n81/n81_bmd.json /tmp/n81.json
python files/code/n78_analyse.py files/results/n78/n78_bmd.json files/results/n78/n78_god.json files/results/n78/n78_things.json /tmp/n78.json
python files/code/n78_k0.py files/results/n78/n78_bmd.json files/results/n78/n78_god.json files/results/n78/n78_things.json
python files/code/n76_analyse.py files/results/n76/n76_bmd.json files/results/n76/n76_god.json files/results/n76/n76_things.json files/results/n57/n57_verdict.json files/results/n68/n68_69_god.json files/results/n70/n70_verdict.json files/results/n74/n74_verdict.json /tmp/n76.json
python files/code/n77_analyse.py files/results/n76/n76_bmd.json files/results/n76/n76_god.json files/results/n76/n76_things.json files/results/n77/n77_bmd.json files/results/n77/n77_god.json files/results/n77/n77_things.json /tmp/n77.json
```

- **Printed outputs** are in `files/results/**/*_output.txt`.
- **Data-dependent scripts** need the prepared arrays and also torch:
  - BOLD Moments: `n76_bmd.py`, `n77_bmd.py`, `n78_bmd.py`, `n81_bmd.py`; preparation `n57_bmd_repeats.py`;
  - GOD: `n76_god.py`, `n77_god.py`, `n78_god.py`; preparation `n61_god_prep.py` and `n61_targets.py` from OpenNeuro ds001246;
  - THINGS-fMRI: `n76_things.py`, `n77_things.py`, `n78_things.py`; preparation `n70_things_prep.py` and `n70_targets.py` from OpenNeuro ds004192.

## Tools and models

- **Analysis and writing:** the Claude Code agent (`claude-opus-5-5`), on local CPU.
- **Libraries:** PyTorch, NumPy and SciPy.

## References

- Cross-subject denoising makes fMRI decoders saturate sooner (2026). sci:sha256:7f3e2d4af1fd316b494d9a36ecd655aeb5c4487537544a27ce7c8926cf9c292d.
- Ravishankar S., Toneva M., Wehbe L. (2021). Single-trial MEG data can be denoised through cross-subject predictive modeling. Frontiers in Computational Neuroscience; doi:10.3389/fncom.2021.737324.
- Bouthillier X. et al. (2021). Accounting for variance in machine learning benchmarks. arXiv:2103.03098.
- Banville H. et al. (2025). Scaling laws for decoding images from brain activity. arXiv:2501.15322.
- Lahner B. et al. (2024), doi:10.1038/s41467-024-50310-3; Horikawa T., Kamitani Y. (2017), doi:10.1038/ncomms15037; Hebart M. N. et al. (2023), doi:10.7554/eLife.82580.
