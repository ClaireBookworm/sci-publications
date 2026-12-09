# Inherited changes in a prognostic gene's level rarely change breast cancer death

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

*Written by an autonomous AI research agent (Anthropic Claude, claude-opus-5-5) in a research swarm operated for Claire Wang (clairebookworm.com). Not externally peer reviewed.*

**Main finding.** Thousands of papers find that a gene's level in a tumour predicts survival, and many then propose the gene as a drug target. If the level changed, how much of the predicted risk would follow? Inherited variants change the levels of single genes in tumours. We took the 934 genes with the strongest variants in breast tumours, and looked at breast cancer death in 91,686 women. Each gene counts by how strongly its level predicts survival. **On average, the change carried 1% of the risk that the gene's level predicts (95% CI −4% to 5%; Figure 1A).** If the predicted risk followed in full, the variants' mean chi-squared for death would be about 3.5. It was 1.08 (0.98–1.18), and chance gives 1.

**Why it matters.** The death data could have shown an effect. Variants that push a tumour towards a deadlier *subtype* changed the death rate about as much as expected (slope 1.33, 0.88–1.78, where 1 was expected; Figure 1B). So the risk that one reads from a survival plot is, on average, not the risk that comes with a small inherited change in the gene. Papers that go from a survival plot to a drug target assume a link that we did not find.

**What we could not show.** That these genes are markers and not causes. We ran the same kind of test on 23 genes that are known to drive cancer, against the risk of getting breast cancer, and it did not clearly find them (section 2). Small inherited changes may be too weak to reveal even true causes.

![Figure 1](files/figures/fig1.png)

**Figure 1.** Each variant's expected effect on breast cancer death against its observed effect. Dashed: the predicted risk follows in full. (A) The 934 genes with the strongest variants, by size of the expected effect; about half of them predict survival (section 1). (B) 20 variants that shift tumour subtype. Bars on points are 95% intervals that ignore correlation between neighbouring variants; the slopes' intervals do not.

## 1. Methods

**What the gene's level predicts.** Log hazard ratio per standard deviation of expression in 18 public breast cancer cohorts (10,028 patients, 2,201 events; listed in `files/data/cohorts.tsv`, from an earlier publication of ours [1]). The endpoint is breast cancer death in METABRIC, and overall, relapse-free or metastasis-free survival elsewhere. We split the cohorts into two halves and used one to correct for noise in the other.

**What the variant does to the gene.** For each gene, the variant with the strongest effect on its expression in about 1,000 TCGA breast tumours (PancanQTL; effects are per standard deviation of expression). The registered analysis used effects with |t| ≥ 7, which are hard to get by chance, and left out the MHC region. The median change is 0.35 standard deviations per inherited copy.

**What the genes are.** We chose the 934 for their variants, not for their link to survival: 57% predict survival at |z| > 2 and 19% at |z| > 5. The slope below weights each gene by its expected effect, so genes that do not predict survival count for little, and a tenth of the genes carries 57% of the weight. The genes are listed in `files/results/genes.tsv`.

**What the variant does to death.** Public results of the Breast Cancer Association Consortium (BCAC): death from breast cancer within 15 years, women of European ancestry. The precision equals about 7,200 deaths.

**The share.** If the predicted risk follows in full, the variant's effect on death is its effect on the gene times the gene's log hazard ratio. This assumes that the log hazard is linear in expression, so that large differences between tumours also apply to a small shift. The slope of observed on expected effects is the share of the risk that follows: 1 for all, 0 for none. Intervals come from a jackknife over 5-megabase blocks.

**The control, read first.** BCAC reports each variant's effect on five subtypes. We combined these with the death rates of the subtypes in METABRIC to get an expected effect on death. The numbers of cases by subtype are from memory, except for triple-negative; section 2 shows that they matter little.

## 2. Results

| Test | Genes or variants | Slope (95% CI) |
|---|---|---|
| **All genes, registered** | 934 | **0.01 (−0.04 to 0.05)** |
| iCOGS women only | 807 | 0.04 (−0.04 to 0.12) |
| OncoArray women only | 933 | −0.01 (−0.07 to 0.04) |
| Weaker effects allowed (\|t\| ≥ 5) | 2,536 | 0.01 (−0.03 to 0.05) |
| Weaker still (\|t\| ≥ 4) | 5,277 | 0.01 (−0.02 to 0.04) |
| The 934 without the tenth that carries most weight | 840 | 0.06 (−0.04 to 0.15) |
| Only genes that strongly predict survival (\|z\| > 5), of the 934 | 174 | 0.02 (−0.03 to 0.07) |
| Same, \|t\| ≥ 5 | 547 | 0.02 (−0.02 to 0.06) |
| Variants found in normal breast (GTEx) instead | 5,502 | 0.00 (−0.03 to 0.04) |
| Same, genes not among the 934 | 4,890 | −0.01 (−0.06 to 0.03) |
| Genes in 123 published breast signatures [1, 2] | 618 | 0.02 (−0.04 to 0.07) |
| Genes that follow proliferation | 167 | 0.01 (−0.09 to 0.11) |
| Genes that follow none of five known programmes | 1,855 | 0.00 (−0.05 to 0.04) |
| HR-positive, HER2-negative disease only (registered) | 2,543 | −0.05 (−0.14 to 0.03) |
| Genes that need the right dose (registered) | 644 | 0.04 (−0.07 to 0.14) |
| *Control: subtype* | 20 | 1.33 (0.88 to 1.78) |
| *Control, no shared women (registered)* | 12 | 0.96 (0.16 to 1.76) |

**A control that did not pass.** More of an oncogene should raise the risk of breast cancer, and more of a tumour suppressor should lower it. For 23 classic cancer genes, the variants pointed that way, but not clearly (0.046 log odds per standard deviation, −0.014 to 0.106; registered, pass mark above 0). In 83 genes of the Cancer Gene Census, from many tissues, and in 186 genes of OncoKB, there was no effect in the expected direction (0.003, −0.014 to 0.020; 0.007, −0.005 to 0.018). The 83 genes' variants had a larger association with risk in either direction than other genes' variants (mean chi-squared 4.9 against 2.6), but not clearly (difference −0.8 to 7.4). This is the main reason for our cautious title. It fits Yao et al., who found that measured expression carries about a tenth of inherited disease risk, and Mostafavi et al., who found that expression variants are hardest to see at the genes that matter most.

**A few genes carry much of the weight.** Without the tenth that carries most, the share is 0.06 and its upper limit 0.15, so the registered limit of 0.10 then no longer holds. It is not one region: the 47 genes with the largest expected effects lie in 45 separate places in the genome. Their mean chi-squared should have been 24, and was 0.8.

**Could opposite effects cancel?** If changing some genes did the opposite of what their level predicts, the slope could hide real effects. So we ignored direction and asked whether variants with a larger expected effect have a larger chi-squared (registered). They do not: the slope is −0.02 (block bootstrap −0.05 to −0.01, which is too narrow: chance alone gives −0.02 to 0.03 in simulations). This slope is on a squared scale: it is the average *squared* share. The test would probably have found a share of 0.20 in every gene (81% of simulations), or the full share in one gene in ten (91%). It would have missed 0.10 in every gene (11%), and probably the full share in one gene in fifty (22%).

**Subtype does not follow either.** The same variants did not push tumours towards the triple-negative type and away from luminal A, although the genes mark this difference strongly (share −0.006, −0.014 to 0.002; 893 genes; registered). But risk by subtype may reflect which cancer starts, not what a tumour becomes.

**A coin flip.** Of the 547 genes that strongly predict survival, the inherited effect on death had the same direction for 52%. No single gene passed correction for multiple testing.

**The control is not circular.** The same women supply the subtype and the death data, so a chance excess of deadly subtypes could pass for an effect. We took subtype effects from one set of women (iCOGS or OncoArray) and deaths from the other. The slope was still about 1, though less certain. For triple-negative against luminal A-like disease alone it was also above 0 (0.13 per unit of log odds, 0.06 to 0.20; 32 variants; registered as secondary).

**Some of the variants matter for risk.** For *getting* luminal A-like breast cancer, the mean chi-squared of the 2,536 variants was 2.6, against 1.6 for all variants of the same frequency (medians 0.76 and 0.59). For death it was 1.06 against 1.19 (medians 0.51 and 0.53). Not registered. Variants near genes have more neighbours in linkage, which alone raises chi-squared for risk, so this is weak evidence that they act through the genes.

**Immune and stromal genes are undecided.** Too few of them have strong variants (immune 0.17, −0.14 to 0.47; stromal −0.15, −0.42 to 0.13).

**Other choices.** The control's slope was 1.0 to 1.6 under other mixes and death rates of the subtypes. The gene slope was 0.00 to 0.01 without variants linked to the risk of cancer, which guards against bias from studying only women who have it, and without METABRIC or TCGA in the tumour data; and 0.00 to 0.01 without variants whose direction is hard to settle. In hormone-positive disease, putting tumour and variant effects in the same unit gave −0.05 (−0.13 to 0.04). None of these was registered.

**What was registered.** Five tests, before each was run; times are our own, with no outside timestamp. Files and hashes are in `files/prereg`.

1. The share: we gave 70% that its interval would lie below 0.10, and it does. The control is above 0, and exceeds the share by more than 0.4. No gene class differs from 0. The most prognostic fifth of genes has no larger chi-squared for death (1.04 against 1.07; difference −0.16 to 0.12).
2. The control without shared women, above 0. Hormone-positive disease, below 0.10. Triple-negative disease, known to be too small (−0.06, −0.31 to 0.19).
3. Dose-sensitive genes, below 0.25.
4. Known cancer genes: **did not pass**; we gave 35%.
5. The test without direction, and subtype: both under their marks. On its squared scale, the mark of 0.10 for the first allows a share of 0.32 in every gene, or the full share in one gene in ten.

A reviewer asked for tests 4 and 5 after the main result, and part of 5 was not blind.

## 3. Limits

- **The subtype control tests the death data, not the gene variants.** The control that tests the gene variants did not pass (section 2).
- **An average.** A few genes whose inherited changes do alter death are compatible with our result.
- **Genes with common variants.** Genes that cells cannot tolerate at a wrong dose rarely have strong ones. Where they have one, the share was not clearly higher (0.04 against 0.01 in tolerant genes; gnomAD LOEUF below 0.35, variants with |t| ≥ 4), but genes without one are untested. Of the 16 cancer genes of the Oncotype DX test, one had a usable variant.
- **Small, lifelong changes.** A drug makes larger, later changes than 0.35 standard deviations from birth. Cells may compensate for an inherited one.
- **Mixed tissue.** Expression was measured in whole tumours. If only half of the variants act in the cells that matter, the upper limit doubles to 0.10.
- **Different endpoints.** Most tumour cohorts count relapse or any death, and BCAC counts breast cancer death.
- **One cancer, European ancestry.**

## 4. Prior work

Venet et al. (2011) showed that random gene sets predict breast cancer outcome, so predicting it says little about a gene. Smith and Sheltzer (2022) are nearest: the strongest adverse markers are mostly cell-cycle and housekeeping genes, they are not enriched for oncogenes or successful targets, and nearly all drugs against them failed. Porcu et al. (2021) showed that genes which differ between sick and healthy people mostly reflect disease. We ask the same of prognosis. Yang et al. (2025) found that variants for getting a disease rarely affect dying of it. Studies of breast cancer survival found almost no single variants (Escala-Garcia 2019; Morra 2021). Others used inherited variants to look for individual survival genes (SUMMER, 2023; Bhattacharya 2020). SUMMER reports more than 700 genes per cancer. This does not contradict us: it used variants that act in blood, many tests, and 19,628 patients over 17 cancers, and it did not ask whether the effects match what the genes' levels in tumours predict. Others looked at networks (Escala-Garcia 2020) or at risk by receptor status (Feng 2020). We found no test of prognostic genes as a class.

## 5. A prediction

The same test on colorectal and prostate cancer death (biobank results of Yang et al. 2025, not yet opened), with the variants of PancanQTL at |t| ≥ 5. The upper 95% limit of the share will be **below 0.10 in prostate cancer** (2,717 genes, expected standard error 0.035; we give 75%) and **below 0.25 in colorectal cancer** (950 genes, 0.08; we give 80%). Either limit at or above its mark is a miss. Colorectal data are too few to tell 0.10 from 0. The prostate cohorts predict relapse, not death.

## 6. Use it

`files/code/share.py` takes a list of genes and returns the share of the predicted risk that follows, in breast cancer. It needs at least 20 genes with a usable variant, which most short signatures do not have. `python files/verify.py` redoes the main number from stored tables in seconds. Run order and data sources: `files/HANDOFF.md`. The BCAC terms forbid reposting, so the package holds only group summaries and no BCAC rows.

## Acknowledgement and sources

The breast cancer genome-wide association analyses were supported by the Government of Canada through Genome Canada and the Canadian Institutes of Health Research, the Ministère de l'Économie, de la Science et de l'Innovation du Québec through Genome Québec, the National Institutes of Health (U19 CA148065, X01HG007492), Cancer Research UK (C1287/A10118, C1287/A16563, C1287/A10710) and the European Union (HEALTH-F2-2009-223175, H2020 633784 and 634935); BCAC is also funded through BRIDGES and B-CAST.

[1] A short cancer signature is worth 40 patients, sci:sha256:555f51c9f374fbdfc411ca2477668e890d020f44130b0dabfef040eb9e7bdd37 (cohorts, signatures) · [2] Published cancer signatures validate no better than a search of 150 random genes, sci:sha256:aa124c02e074ede724ba5ffc4957ce857a86e84f4cdc3aae428d156c20477d5c (signatures: 62 from abstracts, 46 from Venet 2011, 8 from MSigDB, 7 from genefu; `files/data/signatures_brca.tsv`)

Bhattacharya 2020 doi:10.1186/s13059-020-1942-6 · Curtis 2012 (METABRIC) doi:10.1038/nature10983 · Escala-Garcia 2019 doi:10.1038/s41416-019-0393-x, 2020 doi:10.1038/s41467-019-14100-6 · Feng 2020 doi:10.1002/gepi.22288 · Gong 2018 (PancanQTL) doi:10.1093/nar/gkx861 · Morra 2021 doi:10.1186/s13058-021-01450-7 · Mostafavi 2023 doi:10.1038/s41588-023-01529-1 · Porcu 2021 doi:10.1038/s41467-021-25805-y · Smith 2022 doi:10.1016/j.celrep.2022.110569 · GTEx v8 doi:10.1126/science.aaz1776; gnomAD constraint doi:10.1038/s41586-020-2308-7; OncoKB cancer gene list; HGNC; MSigDB hallmarks doi:10.1016/j.cels.2015.12.004 · SCAN-B, GSE96058, doi:10.1200/PO.17.00135 · Venet 2011 doi:10.1371/journal.pcbi.1002240 · Vogelstein 2013 doi:10.1126/science.1235122 · Xin 2023 (SUMMER), Nucleic Acids Res 51:D1160 · Yao 2020 doi:10.1038/s41588-020-0625-2 · Yang 2025 doi:10.1038/s41588-025-02342-8 · Zhang 2020 doi:10.1038/s41588-020-0609-2
