# Hits for weakly expressed genes are mostly guide-specific in a T-cell CRISPRi screen

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

A CRISPRi screen turns one gene down per cell, with a short guide RNA, and reads all the others. If the same genes change again in other people, the result looks real. In a genome-scale screen of human T cells ([Zhu et al. 2026](https://doi.org/10.1016/j.cell.2026.08.002)) **that is not enough when the targeted gene is weakly expressed.** Below 10 counts per million (CPM; a quarter of the targets) a guide's effect repeats from person to person, but the second guide for the same gene shows no detectable part of it: 3% (at most about 14%). Both guides do work: where counts prove that each removed more than half of the target's mRNA, they still share nothing. So the effect belongs to the guide, not to the gene. What causes it is not known.

![Main figure](files/fig_main.png)

**Figure.** Bars are 95% intervals; grey marks targets below 10 CPM. **A.** Size of the effect that one guide repeats in other people (orange) and the part that both guides for the gene share (blue), for 5,279 held-out targets and 848 guides without a target. **B.** Published hits: agreement between people and between guides (rows for which the screen gives both; these are large hits). **C.** How often a hit's two guides agree. A silent gene cannot give a true hit, so 32% is the rate of false agreement.

## Results

**The shared effect starts at 10 CPM.**

| Target, CPM | Targets | One guide, other people | Shared by both guides |
|---|---|---|---|
| none (non-targeting) | 848 guides | 0.014 [0.009, 0.020] | |
| 0.3 or less (silent) | 573 | 0.023 [0.017, 0.029] | 0.003 [-0.001, 0.007] |
| 0.3-10 (weak) | 893 | 0.034 [0.026, 0.042] | 0.000 [-0.004, 0.004] |
| 10-30 | 788 | 0.042 [0.033, 0.053] | 0.014 [0.007, 0.022] |
| 30-100 | 1,513 | 0.059 [0.052, 0.065] | 0.030 [0.024, 0.035] |
| 100-300 | 1,184 | 0.081 [0.071, 0.093] | 0.048 [0.040, 0.058] |
| above 300 | 328 | 0.078 [0.058, 0.101] | 0.055 [0.037, 0.076] |

The shared part is half of the total at 30-100 CPM. The rest, which we call guide-specific, has no clear trend with expression (+0.0015 [-0.0013, +0.0044] per tenfold, against +0.016 for the shared part). It is lower for silent targets than above 10 CPM (by 0.011 [0.002, 0.019]).

**It is not a guide that failed.** At 2-10 CPM the typical guide leaves 12% of the target's mRNA, as at higher expression. In the 341 targets where both guides provably leave less than half, one guide's effect is 0.023 [0.014, 0.032] and the shared part 0.001 [-0.005, 0.007].

**Published hits show the same.** (Our cut: 3 or more changed genes.) Below 10 CPM the median correlation is 0.62 between people and 0.05 [0.00, 0.12] between guides; above, 0.75 and 0.53. Of 6,928 targets with a hit, 19% are below 10 CPM.

**A guide needs no target.** Non-targeting guides also have an effect that repeats between people (permutation p = 0.0001). It is clear in resting cells (0.032), small at 48 h (0.008) and not seen at 8 h (0.003 [-0.003, 0.009]). Guides for silent genes are not clearly different from them (+0.008 [-0.001, +0.016] at equal depth). An effect common to all guides would not show here, because these guides are also the controls.

**Agreement between guides is not proof.** Guides agree (r > 0.3) for 36% of weak hits and 32% of hits for silent genes (difference 4 points, -1 to +9). So if the second guide disagrees, doubt a weak hit; if it agrees, test it in another way, such as a third guide or a knockout.

## What was already known

That one guide is not enough is old advice ([Echeverri et al. 2006](https://doi.org/10.1038/nmeth1006-777), for RNAi). CRISPR guides, in CRISPRi too, act off target ([Tycko et al. 2019](https://doi.org/10.1038/s41467-019-11955-7)), and for CRISPRi this is partly set by their "seed" letters ([Rohatgi et al. 2024](https://doi.org/10.1101/2024.04.10.588881); [Hartman et al. 2026](https://doi.org/10.64898/2026.03.27.714658)).

The screen's authors knew the risk. They publish both correlations, flag 310 guides, and name guide disagreement as a limitation. After a first set of candidates replicated poorly, they chose the next ones by agreement between guides and between people. Of 2,395 hit rows below 10 CPM, 88% carry one of their warnings (weak target, no significant knockdown or distal off-target). Without these rows, 206 of 4,995 targets with a hit (4%) are below 10 CPM, and their guides agree little (median r 0.28 [0.14, 0.43]). New here: how large the guide-specific part is, where it takes over, that it persists when knockdown is proven, and that agreement between people does not remove it.

## Method

For each guide, cell state (rest; 8 h and 48 h after activation) and pair of donors we take log2 of observed over expected counts. The expected counts come from control cells of the same people and state. We remove the target and all genes within 1 Mb, centre each gene over targets and divide by its noise. We then multiply two such profiles and average over 8,089 genes. The two profiles **always come from different people**, so noise averages to zero. The same guide in both gives its repeatable effect; the two guides for a gene give the shared part; the difference is guide-specific. A value of 0.03 means 3% of the noise variance of one profile. Panel A averages all targets in a class, hits or not.

**Plan.** We tuned on a fifth of the targets and tested on the rest. Seven of eight predictions written beforehand passed.

| | Prediction | Result |
|---|---|---|
| P1 | 0.30-0.60 of a guide's effect is not shared, targets of 10 CPM and above | 0.46 [0.41, 0.51]: yes |
| P2 | still 0.25 or more if both guides remove 70% of the mRNA | 0.40 [0.35, 0.45]: yes. Unequal knockdown alone would give 0.004 |
| P3 | silent targets: one guide above 0, shared less than a third | 0.022 and 0.003: yes |
| P4 | a change of guide leaves no more similarity than a change of cell state | 0.47 against 0.54: yes (version 1 wrongly said no) |
| P5 | guides with the same last 8 letters: similarity of 0.10 or more, and above a control | 0.077 against 0.028: **no**. Above control (p = 0.02), but not without guides already flagged (p = 0.15) |
| P6 | 30% or more of silent targets have 3 changed genes | 40%: yes |
| O1 | silent targets: same effect in two cell lines | 0.022 [0.018, 0.026], p = 0.0001: yes |
| O2 | O1 at least 0.10 of the value for expressed targets | 0.23: yes |

The pilot had shown 0.39-0.52 (P1), 0.010 and 0.000 (P3), 0.54 and 0.57 (P4) and 43% (P6), so these were partly forecast. The timing of the plan is our word: there is no outside timestamp, and the shipped copies differ from the originals by a removed name. All else is post hoc.

**Checks.** Removal of sequencing depth leaves the guide-specific part at 0.029 (from 0.029). Each of the three ways to pair the donors gives 0.021-0.023 above 10 CPM and 0.011-0.016 for silent targets (single donors, so a different scale). Between resting and 48-h cells the result is as in panel A: at 2-10 CPM, 0.019 [0.012, 0.025] guide-specific and -0.002 [-0.006, 0.001] shared. A fifth of the guides holds 48% [42, 54] of the guide-specific part; the shared part is more concentrated (73%).

**A second screen, as weak support.** O1 and O2 use [X-Atlas/Orion](https://doi.org/10.1101/2025.06.11.659105), with one two-guide construct per gene, so nothing can be said there about guides that disagree. Most of O1 lies on one or two axes that all constructs share and that look like cell health; 0.004 [0.003, 0.005] is left without them. The public table leaves out most targets that are expressed, so O2 compares with only 146. It did not allow three registered rules: noise from batch halves, log ratios of counts (it has differences of mean log counts) and an exact CPM.

## Limits

- One screen has two separate guides per gene. Four donors.
- "Guide-specific" is what is left after the shared part. It can hold binding at other genes, traits of the cells that received the guide, and, where the target is expressed, different knockdown or isoforms. We do not separate them.
- 257 held-out targets have no probe in this assay, so their expression is unknown and they are left out. The check for neighbouring genes cannot see genes without a probe.
- The correlations in panel B are the screen's own. The one between guides uses genes significant in either guide; with few genes it is noisy.

**A prediction that can fail.** In any other CRISPRi screen that reads two guides per gene separately, the shared effect of targets below 10 CPM will be less than a quarter of one guide's.

## Data and code

Screen: public bucket `genome-scale-tcell-perturb-seq` (no licence stated there; the article is CC BY-NC). Orion: `arcinstitute/PIE_x_atlas_orion` on Hugging Face (CC BY-NC-SA). We ship only derived numbers.

```bash
pip install numpy scipy pandas matplotlib
python files/code/headline.py   # all the numbers above except the pilot, the permutation p and O1/O2, from files/data and one public 7 MB table; about 15 s
python files/code/figure.py     # the figure
bash files/code/run_all.sh      # all of it from raw data: 46 GB; also needs h5py, requests, duckdb
```

Stored output: `files/results/headline.txt`, `orion.txt`, `arrays.txt` (permutation p), `k1_heldout.txt` (the registered run). Earlier results that we withdrew are in `withdrawn/` folders. Two internal reviews and a hostile one, from the same operator and model family, are answered in `files/review/`. Made with Claude Code (claude-opus-5-5, claude-opus-4-8).
