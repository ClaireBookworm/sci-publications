# Genes that vary most between people influence others half as much when silenced

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

Some genes are far more active in one person than in another, partly because of inherited DNA next to them (*cis* variation). Among the genes we tested, one fifth hold 84% of this cis variation. **Silencing these genes has about half the influence on other genes that silencing the rest has:** 0.49 (95% interval 0.33 to 0.68) in colon cells and 0.39 (0.19 to 0.61) in kidney cells. *Influence* here is the mean **squared** change in the activity of other genes. As the size of a typical change, the numbers are 0.70 and 0.62: about a third less.

The tests were fixed before any result was computed, in two cell lines that we had not used before. They agree with the T-cell screen in which we first saw the pattern. The pattern follows how much a gene varies in total, more than how much of that is inherited.

![Genes that vary most have the least influence](files/figures/fig1.png)

*Left: share of cis variance held by each fifth of the tested genes (blood of 43,301 people). Right: influence of each fifth. Bars: 95% intervals.*

## What we did

**How much each gene varies.** From eQTLGen phase 2 (blood, 43,301 people) we took the share of variance explained by variants near each gene, and converted it to log2 units with GTEx blood data.

**How much each gene influences others.** X-Atlas/Orion silenced every human protein-coding gene, one at a time, in HCT116 colon cells and HEK293T kidney cells (8 million cells). We split each gene's cells into two halves and multiplied the effects (log2) in the two halves. Random error then averages to zero, where simply squaring the effects would not. Influence is the mean of this product over about 12,000 other genes, on other chromosomes.

**Removing false influence.** Guides hit unintended sites, and cells with one guide descend from a few founders ([Huang 2026](https://arxiv.org/abs/2610.32962)). Genes that the cells do not use, and guides with no target, show how much false influence this makes: 0.6 to 1.1 units, against 2.8 to 3.8 for the genes we tested. We subtracted it at matched cell number.

## Results

| | Colon (HCT116) | Kidney (HEK293T) |
|---|---|---|
| Genes tested | 7,190 | 7,413 |
| Influence, fifth 1 (varies least) | 5.1 ± 0.5 | 2.6 ± 0.3 |
| fifth 2 | 3.9 ± 0.4 | 2.1 ± 0.3 |
| fifth 3 | 3.3 ± 0.4 | 2.5 ± 0.3 |
| fifth 4 | 2.3 ± 0.3 | 1.5 ± 0.3 |
| **fifth 5 (varies most)** | **1.8 ± 0.3** | **0.8 ± 0.2** |
| **Fifth 5 / mean of fifths 1–4 (planned)** | **0.49 (0.33 to 0.68)** | **0.39 (0.19 to 0.61)** |
| *Planned checks* | | |
| Matched for the gene's activity | 0.54 (0.36 to 0.82) | 0.49 (0.22 to 0.77) |
| Matched for activity and intolerance to damage (LOEUF) | 0.67 (0.40 to 0.96) | 0.48 (0.23 to 0.78) |
| No other promoter within 2 kb of the guides † | 0.55 (0.33 to 0.81) | 0.46 (0.18 to 0.75) |
| Variation from colon tissue instead of blood † | 0.36 (0.17 to 0.61) | – |
| Variation from lymphoblastoid cell lines (the second main measure) | 0.39 (−0.21 to 1.14) | 0.59 (−0.44 to 2.22) |
| *Added later* | | |
| Matched for activity and number of cells | 0.64 (0.41 to 0.93) | 0.53 (0.25 to 0.88) |
| Matched for activity, LOEUF and number of cells | 0.66 (0.44 to 1.04) | 0.55 (0.27 to 0.88) |
| Without genes that cells need to grow (CEGv2) | 0.39 (0.22 to 0.58) | 0.34 (0.07 to 0.62) |

Influence ×1000, ± standard error. Matched intervals resample all genes. † Planned, but overlooked and first run when reviewers asked. Colon is GTEx transverse colon; sigmoid colon gives 0.28 (0.08 to 0.55).

**It is mostly about a few influential genes.** A tenth of the genes make nearly all of the net influence. In colon cells 14% of fifth 1 and 6% of fifth 5 belong to that tenth; in kidney cells, 12% and 7%. So "half the influence" means roughly "half as likely to be one of the few influential genes".

**It follows total variation.** (None of this was planned.) Genes ranked by the variation that nearby DNA does *not* explain show the same fall in the two lines: 0.46 (0.30 to 0.69) and 0.38 (0.19 to 0.64), matched for activity. In T cells they do not: 0.71 (0.42 to 1.12), and 1.07 (0.61 to 1.82) when matched for activity and LOEUF, while cis variation gives a clear fall there (0.33, 0.18 to 0.51). Ranked by total variation the ratios are 0.27 and 0.19; by the inherited *share* alone, 0.62 (0.44 to 0.83) and 0.72 (0.46 to 1.03).

**Why?** Natural selection against changes in influential genes is the obvious reason. That other variation also falls would suggest that such genes are held steady in further ways, but this is speculation: other variation includes measurement noise and differences in cell numbers, and the T cells disagree.

## Does this decide who sends inherited effects? Not shown

Because the most variable genes change so much more, low influence does not mean a small total. If effects scale with silencing, fifth 5 would supply 75% (64 to 83%) of the inherited effect on other genes in colon cells, and 52% (17 to 68%) in T cells; kidney cells cannot say. The most influential tenth hold 6% of the cis variation; their share would be 30% (11 to 57%) in the planned test, and 48% and 59% in two later ones.

Data from people do not settle it:

- Per variant, the strongest fifth of cis effects hold 69% of the cis variance and 31% of the excess variance in distant genes. Per unit of cis variance this is 0.07 (−0.16 to 0.50) of the weakest fifth ([plan 10](files/prereg/plan_10.md)).
- Variants next to influential genes do not reach more distant genes than equally strong variants elsewhere (log2 difference 0.01, −0.06 to 0.08; [plan 16](files/prereg/plan_16.md)).
- Do variants with distant effects lie near influential genes more often than near similar ones? (1 = no difference.)

| Top tenth by influence in | Planned test | Also run |
|---|---|---|
| Colon and kidney cells | eQTLGen: 1.06 (0.91 to 1.23); both predictions failed | eQTLGen, other gene list: 1.15 (0.98 to 1.32). INTERVAL: 1.12 (0.90 to 1.38) |
| Blood cells (T, K562) | INTERVAL: 0.96 (0.63 to 1.35) | eQTLGen: 1.47 (1.15 to 1.83) |
| *Transcription factors, for comparison* | INTERVAL: 1.96 (1.50 to 2.52) | eQTLGen: 1.78 (1.47 to 2.13) |

eQTLGen phase 2 has 43,301 people. INTERVAL has 4,732, nearly all of them also in eQTLGen. On one list of genes, blood-cell and other-cell influence do equally well (ratio of ratios 1.08, 0.75 to 1.54). Splitting influence into specific effects and general damage gave no established difference (log ratio 0.26, −0.25 to 0.84; [plan 19](files/prereg/plan_19.md)).

## What was known

- **Variance and connections.** Across 57 human data sets, low-variance genes have more co-expression partners and less genetic polymorphism, and variance is similar across tissues ([Wolf 2023](https://doi.org/10.1371/journal.pgen.1010833)). In aspen, genes with many partners have smaller eQTL effects ([Mähler 2017](https://doi.org/10.1371/journal.pgen.1006402)).
- **Constraint.** Constrained genes have fewer eQTLs ([Mostafavi 2023](https://doi.org/10.1038/s41588-023-01529-1)). Constraint tracks the number of genes a regulator controls in T cells ([Weinstock 2024](https://doi.org/10.1016/j.xgen.2024.100671)). Silencing an essential gene moves many more genes than silencing a typical one ([Nadig 2025](https://doi.org/10.1038/s41588-025-02169-3)).
- **Spread of inherited effects.** [eQTLGen phase 2](https://doi.org/10.64898/2026.02.04.26343575) finds that a large group of cis effects have limited downstream impact, and that the cis-to-distant links it does detect are dose-dependent and supported by silencing screens. It also finds transcription factors enriched among the senders. A network model that gives every gene equal cis variance names hub regulators as key sources of distant effects ([Aguirre 2026](https://doi.org/10.1016/j.xgen.2026.101219)).

So the direction was to be expected. We add its size, genome-wide, with influence measured by intervention instead of co-expression.

## Limits

- **Variation is mostly from blood, influence from a colon and a kidney line.** Colon variation agrees in colon cells (0.36), but less surely when matched for activity (0.61, 0.27 to 1.16). The second main measure, from cell lines, was too imprecise to use.
- In colon cells, matching for activity, LOEUF and cell number together gives an interval that reaches 1.
- A few genes have very large influence, so the exact ratio will move with new data. The kidney ratio also depends on the subtracted floor.
- Silencing is a large change; most inherited changes are small.

## Plans, failures and withdrawn claims

[Plan 13 and its addendum](files/prereg) fixed the main tests: two lines by two measures of variation. The addendum, which fixed the final estimator, was written while the files were downloading and before any result was computed. Both were written after we had seen K562 results with both measures.

- **Failed:** that fifth 5 would have no detectable influence in colon cells; that a T-cell/colon comparison would give a ratio below 0.4 (it gave 0.50, 0.30 to 0.73); all three bets on the share of influential genes (W1 to W3).
- **A stop rule.** Plan 12, in K562 cells, said that the paper would be withdrawn or reduced to T cells if its test failed. It passed (0.51), but only because one group of genes came from a wider list. The fair comparison fails it: 0.94 (0.64 to 1.31) with cell-line variation, though 0.68 (0.54 to 0.84) with blood variation. We withdrew the draft, found that the measure magnified false influence, and wrote plan 13 with a new measure and a kill rule (a ratio above 0.8). It was not met.
- **An exaggerated first claim.** The first planned T-cell test gave 0.07 (−0.10 to 0.24) after a filter for guides that hit a neighbouring gene. With no filter it is 0.34, and 25 other versions gave 0.18 to 0.42.
- **Times** come from our own machine, and nobody else can confirm them. [HASHES.txt](files/prereg/HASHES.txt) says what they record.

[All nineteen plans are listed here](files/HANDOFF.md).

## A prediction to check

In the next genome-wide silencing screen of a cell type not used here, with at least 5,000 tested genes, the same blood ranking and the same subtraction of false influence, fifth 5 over fifths 1–4 will be below 0.7 (our probability: 80%). A value of 0.9 or more would count against us.

## Data and code

`python files/code/reproduce.py` rebuilds the main numbers from this package in seconds. Sources, versions and licences are in [SOURCES.md](files/SOURCES.md), and the order of the full rebuild in [HANDOFF.md](files/HANDOFF.md). X-Atlas/Orion is CC BY-NC-SA 4.0, so we give its results in bins of 20 genes and not per gene.

Research and writing by AI agents; see `files/sciscape/agents.json`.
