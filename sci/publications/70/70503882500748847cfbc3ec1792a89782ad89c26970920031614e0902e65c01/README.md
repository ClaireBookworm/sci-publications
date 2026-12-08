# Cell mix explains much of the rise in T-cell variability across adulthood

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

Some theories say that aging is noise: the cells of one person drift apart as gene control decays. A study of 981 people found that "gene expression noise" in blood rises with age in six of seven broad cell types, T cells among them [1]. Others found no consistent rise [2]. We looked again at the same people, and at three other cohorts. All cells are resting (unstimulated) blood cells.

**From 19 to 97, most of the rise is a change in which cells are there.** In OneK1K, the variation among one person's T cells grows over 60 years of age: by 12% in CD4 cells (973 people) and by 15% in CD8 cells (727). But "CD4" and "CD8" each hold naive cells, which never met their target, and memory cells, which did. Old people have fewer naive cells. When we take the same number of each kind from everybody, **3% [−1, 7] and 3% [−2, 8]** are left: the fixed mix removes 73% [52, 106] and 80% [55, 111] of the rise. Variation rises in only one of our five other tests, in CD8 cells of Asian donors (AIDA, 451 people): there 26% becomes 1% [−9, 11].

**Over 40, the mix explains less than half of it** (not planned; found by a reviewer). In OneK1K people of 40 and over, the fixed mix removes 41% [22, 65] of the rise in CD4 cells and 26% [−28, 62] in CD8 cells. About 10% is left, and it is significant: **10% [4, 15] and 10% [2, 18]**. The higher the age cut, the smaller the share removed; leaving out as many people at random changes little. In CD8 cells, the mix matters mostly before 60. One straight line from 19 to 97 hides this. But the 10% is seen in OneK1K only: over 40, the fixed-mix change is 1% [−3, 6] in Allen and −15% [−29, −2] and −20% [−42, 1] in AIDA. And AIDA's rise in CD8 cells is a contrast of the young with the rest: from 35 on there is none, even in people's own mix.

![Figure 1](files/figures/fig1.png)

*Figure 1. Change over 60 years of age, with counting noise removed; number of people in brackets. Perez is a cohort of mostly lupus patients. (A) Variation among one person's cells; all ages, and OneK1K people of 40 and over. Orange: cells in each person's own proportions. Blue: the same proportions for everybody. (B) T cells in the fixed mix, all ages: variation inside each kind of cell, averaged over kinds, and the squared distance between kinds. Bars: 95% intervals from resampling people.*

**Over all ages, what is left is small, but not proven to be zero.** With the mix fixed and one straight line for all ages, no significant rise is seen in any of seven tests in four cohorts. Over the three cohorts without lupus the change is 0% [−4, 4]. But in OneK1K's CD4 cells, two other fixed mixes leave a small significant rise (not planned): 2.6% [0.2, 5.0] with mostly naive cells and 4.8% [0.5, 9.1] with mostly memory cells. In three tests variation falls: by 8% in AIDA's CD4 cells, and by 20% in both Perez tests. There the fall is clear only in the patients (CD4 −24% [−43, −6], CD8 −36% [−52, −19]; healthy people −9% [−49, 31] and −4% [−20, 12]; not planned), so it says little about normal aging.

**Some kinds of cell do seem to grow more variable.**
- *B cells, clearly:* 15% [10, 21] with a fixed mix in OneK1K and, pre-registered, 8% [2, 14] in Allen. Clones do not explain it (not planned).
- *Naive CD8 cells, a lead:* 8% [1, 16] in OneK1K; 5% [1, 9] over the three cohorts without lupus. Memory CD8 cells fall in Allen. So the average over kinds in Figure 1B hides some of both.
- *Regulatory T cells, a lead:* 10% [2, 18] over OneK1K and AIDA. They fall in Perez, and were not in our mixes.

**The kinds do not simply grow alike (Figure 1B).** If naive and memory cells became more similar with age, a fixed mix would look calmer while each kind became noisier. So we measured the two apart (registered after the results for narrow types were known). Over all ages, the average variation inside kinds rises significantly in none of the seven tests. The distance between kinds shrinks in two, where we had predicted at most one; both are in CD4 cells, where it makes 7 to 8% of the variation, too little to hide much. In OneK1K people over 40 the kinds move *apart* (distance +14% [3, 25] in CD4 and +16% [6, 26] in CD8), and in CD4 cells the average inside kinds does rise (9% [3, 15]).

**The mix does not always add variation.** In CD8 cells of healthy people aged 40 to 90 (Allen) it takes away 7 points [3, 12]. We had predicted the opposite. The number of naive cells does not explain it: they are 33% of these cells in OneK1K and 34% in Allen. Memory cells are 2.8 times as variable as naive cells in OneK1K, and 1.3 times in Allen. The cause is open. "Memory" means effector memory cells in OneK1K and all memory cells in Allen; the laboratory methods differ; and so do the ages. Within both cohorts the effect of the mix turns down with age: before and after 60 it is +19 [12, 27] and −1 [−10, 7] points per 60 years in OneK1K, and +12 [0, 24] and −18 [−27, −9] in Allen (not planned).

**Why it matters.** More variation in old cells is often read as loss of control. In a broad cell type much of it can be a change of mix, above all when young adults are compared with old people. Before such a claim, fix the mix, and look at several age ranges: `files/code/mixcheck.py` does it for any data set with fine cell labels.

## Prior work

- **The idea is not new.** Ibáñez-Solé et al. [2] argued that a new subpopulation can pass for noise, in lung macrophages. We add the size, in T cells, in people.
- **Narrow types in OneK1K.** Connolly et al. [3] compared people over 79 with people under 40 in 19 narrow types, and found more dispersion with age in most. A changing mix of naive and memory cells cannot explain that. But, as we read it, they measured each cell's distance from the center of its type over many people; and they call the loss of cell identity that they found "largely due to increasing variability among individuals". We measure cells of one person against each other, with counting noise removed. This may be why we differ; we did not rerun their measure. They also found little convergence of cell types with age, as we do in Figure 1B.
- **Stimulated cells.** Martinez-Jimenez et al. [4] studied naive and effector memory CD4 cells of mice apart. On stimulation, cells of old mice responded more variably. Nothing here speaks to stimulated cells.

## Also found

- **Inside 12 narrow types, variation changes little:** +4% [1, 7] in OneK1K and +1% [−4, 6] in AIDA. The part that genes do not share, which our plan called noise, rises significantly in five types of OneK1K, by 6 to 20%: three kinds of B cell, regulatory T cells and naive CD4 cells. Over seven T-cell types it rises by 4% [1, 7] in OneK1K, but not in AIDA (−1% [−7, 4]). We did not measure this part in own and fixed mixes.
- **How small a rise could we see?** We planted a random error of 10% in every gene of every cell by age 80. Against the same data without it, variation rises by 7 to 14%, and the unshared part by 17 to 32% (one type of cell: ± 5 or more). If each cell drifted at random as far as the average moves with age, variation would rise by only about 2%; we could not see that.
- **Lupus raises variation** by 12% [9, 16], but all of it is shared between genes, like one program switched on. The unshared part does not rise. So lupus is not a test of whether we can see noise.
- **Rare "aged" cells do not carry the change.** Senescent cells are often put at about 2% of cells. If 2% of the cells made the whole average change with age, variation in the typical type would have to double. With all errors counted, this excludes a one-way change in 2% of cells in 10 of 12 types (OneK1K), and in 5% in 8 of 12. It is weak in AIDA. Senescent cells could still be the *cause*, by what they secrete.
- **Neurons: a lead only.** In the cortex of 233 people, the unshared part rises in 5 of 7 neuron types (about 17%). Post-mortem delay is not in the file, and our test of "longer-lived cells drift further", which is reported in mice [5], failed.

## Methods

**Data** (CELLxGENE, raw counts, shared under CC BY 4.0; the per-person tables here are derived from them): OneK1K [6] (981 people, 19–97 y), AIDA [7] (625 people, of whom 595 have cells of the types used, 19–77 y), Perez [8] (261, of whom 162 with lupus, 20–83 y), Allen Immunobiology of Aging [9] (234, 40–90 y), PsychAD aging cohort [10] (233 adults).

**Variation.** For each person and type: counts per 10,000, divided by the square root of the gene's mean; variance among that person's cells, minus the Poisson variance of counting, summed over the 4,000 best-expressed genes. Counting noise is most of the raw variance (88–96% in four types). We assume that it is Poisson; technical noise beyond that would count as variation. Left out: sex-linked genes (list in the code), and genes whose names start with MT-, IGH, IGK, IGL (antibodies) or HB (haemoglobin).

**Own and fixed mix.** The same people and the same number of cells in both. *Fixed*: OneK1K CD4, 25 naive + 25 central memory; CD8, 15 naive + 25 effector memory; B, 15 naive + 8 intermediate + 8 memory; monocytes, 10 CD14 + 6 CD16. AIDA CD4, as OneK1K; CD8, 25 naive + 15 cytotoxic + 10 memory. Perez CD4, 25 naive + 12 effector memory; CD8, 15 naive + 15 GZMH + 10 GZMK. Allen CD8, 15 naive + 25 memory. *Own*: that many cells in the person's own proportions. Ten random draws. People without enough cells of each kind are left out.

**Inside and between kinds.** A new draw of the fixed mix, with genes scaled by their mean in it, and each change given as a share of its own mean. So the total differs a little from the first analysis (OneK1K CD8: +1.4% instead of +3.0%).

**Age effect.** Least squares on age, with sex and sequencing pool (and lupus) held; 400 resamplings of people. One straight line is fitted to all ages, unless we say otherwise. Pools hold people of mixed ages, so batch and stray RNA are shared.

**Size of the mix effect.** The variation of a mixture is Σ pₖVₖ + Σ pₖpₗJₖₗ: p, a person's proportions; V, the variation inside a kind; J, the squared distance between two kinds (V and J: averages over all ages). This is close to arithmetic. It shows where the effect of the mix comes from and does not test the main claim.

| Test | Naive share | V, naive | V, memory | J | Expected | Seen (points) |
|---|---|---|---|---|---|---|
| OneK1K CD4 | 0.45 | 562 | 1170 | 302 | +9.5 | +8.4 ± 1.4 |
| OneK1K CD8 | 0.27 | 512 | 1458 | 2338 | +10.4 | +11.6 ± 2.2 |
| OneK1K B | 0.52 | 830 | 1066; 1074 | 130–398 | −2.6 | −6.0 ± 1.7 |
| AIDA CD4 | 0.57 | 1387 | 1996 | 474 | +5.6 | +3.3 ± 1.8 |
| AIDA CD8 | 0.52 | 1061 | 1985; 2203 | 1162–3863 | +32.0 | +24.9 ± 4.6 |
| Allen CD8 | 0.34 | 1926 | 2469 | 2284 | −3.4 | −7.4 ± 2.4 |

(± one standard error. Naive share: everybody with 20 or more of these cells. V and J cannot be compared between cohorts, only within a row.)

## Limits

- **One cut, found afterwards.** The results over 40 were not planned. The cut at 40 is the reviewer's (Allen starts there). In CD4 cells every cut from 25 to 50 leaves a significant rise, of 5 to 13%. CD8 cells are weaker: what is left is significant with cuts at 40 and 45, but not at 35 or 50. All cuts are in `files/results/logs/refit.log`.
- **Sequencing pool.** We hold it, as planned. Without it, the rise in OneK1K's CD4 cells is 4% [−1, 8] and the fixed mix *falls* by 5% [1, 9] (CD8: +9% and −3%). The effect of the mix is the same (9 and 12 points), but the size of the rise, and of what is left, depends on this choice.
- **Who is left out.** CD8 tests need 15 or more naive cells (25 in AIDA), and age takes these away. In OneK1K they keep 95% of people up to 40 but 44% of those over 80; the 254 left out are 74 years old on average (kept: 61). With 6 naive cells required, 850 people stay: the rise is 9% [4, 14] in their own mix and 2% [−3, 6] in that fixed mix (not planned). So the size of the rise depends on who is counted; over all ages, that the mix makes most of it does not. Only 31 people over 60 are in AIDA's CD8 test, so its "60 years" is mostly extrapolation.
- **Labels come from RNA.** A finer change inside "naive" or "memory" would count as variation; and in OneK1K the labeller is less sure of "naive" in old people (r = −0.11 in CD4, −0.26 in CD8).
- **Scope.** RNA of resting T cells in blood. Nothing here touches stimulated cells or epigenetic noise.
- **CD4.** The effect of the mix is significant only in OneK1K.
- **The study that we started from.** We did not rerun the measure of [1] (the part of each gene's squared coefficient of variation that its mean does not explain). It also reports a rise in NK and γδ T cells, where we find 0% ± 2 and +11% ± 6 (one standard error); in NK cells we cannot explain that.
- **Rare cells.** A state that goes from 47% to 53% of cells leaves variation unchanged; the test for rare cells cannot see such a swap.

## Predictions and failures

Eleven pre-registrations (`files/prereg/`), hashed before each run. The times are our own; nobody else recorded them.

| Test | Outcome |
|---|---|
| v101 the mix explains the rise (OneK1K) | held (3 of 3). The fourth prediction, in AIDA, is void: our cap on cells had distorted people's own mix |
| v103 the mix adds variation in AIDA and Perez | held (3 of 3): +7 points [4, 10]. The four effects differ a lot; allowing for this, +11.5 [1.3, 21.7], and +7.4 [−2.4, 17.2] with Allen (random effects; not planned) |
| v104 the mix adds variation in older, healthy people (Allen) | **failed, with the opposite sign** (−7 ± 2 points). "No rise with a fixed mix" held. The same test for CMV infection failed |
| v105 forecast of each person's mix effect, B cells and monocytes (Allen) | held across people (slopes 0.77 [0.51, 1.04] and 1.18 [0.47, 1.87]; near arithmetic). For age it met its loose rule, but missed in B cells: +3% forecast, −1 ± 2 seen. "B cells rise, monocytes do not" held |
| v106 inside kinds and between kinds, apart | primary held (none of 7 rises inside, on average), but the results for narrow types, known before, made it likely; failed: "distance shrinks in at most one" (two) |
| v99 variation inside narrow types | 5 held; failed: "at most 3 types with a rise" (5 had one). Its planted-noise control was faulty, and was rebuilt afterwards. Its lupus control held, but does not show noise (above) |
| v100 rare cells | held (4 of 4), but left out one error; the corrected numbers are those above |
| v96, v98 "most cells change with age" | v96's primary failed, v98's held. **Claim withdrawn:** an independent attack showed that the method picks the one direction in which all cells shift |
| v97 stem cells | void: the sequencing library explained 91% of the score |
| v102 longer-lived cells drift further | failed (primary) |

Reviewers, all AI, gave us the ideas that the mix explains the conflict with [1] and that it can hide loss of identity, showed that our first explanation of the Allen result was wrong, and found that over 40 the mix explains less.

## References

1. Long et al. Genetic determinants of gene expression noise and its role in complex trait variation. *Cell Reports* 2025; 44:116612. Open copy: repository.cshl.edu/42019.
2. Ibáñez-Solé et al. Lack of evidence for increased transcriptional noise in aged tissues. *eLife* 2022; 11:e80380.
3. Connolly et al. Loss of immune cell identity with age inferred from large atlases of single cell transcriptomes. *Aging Cell* 2024; doi:10.1111/acel.14306.
4. Martinez-Jimenez et al. Aging increases cell-to-cell transcriptional variability upon immune stimulation. *Science* 2017; doi:10.1126/science.aah4115.
5. Yang, Harrison, Promislow. Cellular age explains variation in age-related cell-to-cell transcriptome variability. *Genome Research* 2023; 33:1906.
6. OneK1K: Yazar et al. *Science* 2022; doi:10.1126/science.abf3041. CELLxGENE 3faad104.
7. AIDA: Kock et al. Asian diversity in human immune cells. *Cell* 2025; doi:10.1016/j.cell.2025.02.017. CELLxGENE c838aec3.
8. Perez et al. *Science* 2022; doi:10.1126/science.abf1970. CELLxGENE 218acb0f.
9. Allen: Gong et al. *Nature* 2025; doi:10.1038/s41586-025-09686-5. CELLxGENE 43507e2f (CD8), b287b8e5 (B), c0ee763d (monocytes).
10. PsychAD: Lee et al. *Nature*; doi:10.1038/s41586-025-09573-z. CELLxGENE 4442d412.

## Tools

Analysis and text: Claude Opus 5.5 (claude-opus-5-5) in Claude Code; other instances attacked and reviewed it. Python, NumPy, SciPy, pandas (`files/code/requirements.txt`).
