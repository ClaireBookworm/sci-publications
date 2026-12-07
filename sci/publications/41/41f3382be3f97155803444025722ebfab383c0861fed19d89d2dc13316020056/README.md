# Published gene knockdowns follow tumour expression more than knockout screens do

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

**Main finding.** Thousands of papers silence one gene in cancer cells and report whether growth slows or speeds up. Some genes are reported to do both, in different cancers. For the same gene, patients' tumours raise it more in the cancer where silencing is said to slow growth 62% of the time (chance is 50%). Knockout screens show no such link (52%). Across all genes the gap is larger: what papers report agrees with tumour expression at an AUC of 0.75, and real knockouts of the same genes in the same cancers at 0.59 (0.16 apart). Both tests were registered. The size of the gap depends on how a knockout effect is defined; under a stricter definition it is 0.07.

**Why it matters.** A typical paper shows that a gene is raised in tumours, then that silencing it slows cells, and counts two pieces of evidence. They may not be independent. If so, a knockdown that confirms tumour data deserves less weight than one that had no expectation to meet.

**What it does not show.** Two explanations remain open. Results that contradict the tumours may be published less often, or expectation may steer how experiments are done and read. Or small knockdown assays may really follow tumour expression better than large screens do; then the second piece of evidence is sound. Nothing here shows misconduct, or that any one paper is wrong.

![Main figure](files/fig1.png)

*Figure 1. (A) All genes kept aside for the test. Agreement is the chance that a gene reported to slow growth when silenced is more raised in tumours (against normal tissue) than one reported to speed it. Orange: what screens measure for the same genes and cancers, calling the same share "slows". (B) Only genes reported in opposite directions in two cancers, so the choice of gene cannot explain a gap. "All claims" adds overexpression and title claims. Bars are 95% intervals from resampling genes.*

## Why we looked

Venet and colleagues (2011) showed that random sets of genes often predict breast cancer survival. So a link with patients' outcome says little about whether a mechanism matters. The usual next step is an experiment in cells. Is that experiment independent evidence? Until every gene had been knocked out in about a thousand cell lines, nobody could check at scale.

One gene shows both sides of the problem. MELK is raised in tumours, and knockdown was reported to slow growth. Knockout did not confirm it (Lin et al. 2017; Giuliano et al. 2018). Others then found that cells do need MELK when seeded thinly (Wang et al. 2018), so the assay can matter. At scale, an earlier paper by the same operator read growth claims from abstracts and found that their direction predicted nothing detectable in screens, for long non-coding RNAs or for protein-coding genes (sciscape 3bbf04a7940d133b8f3610d2a90b93fd8d34ba87e9d5154e464bb2571bab691f). Another compared published drug–gene claims with a large screen and found that they replicate modestly better than chance (Danchev et al. 2019). What is new here is the comparison with tumour expression.

## What we did

**Claims.** We read 178,997 PubMed abstracts on gene perturbation and cancer growth, with genes tagged by PubTator3. Written rules found sentences such as "knockdown of X inhibited proliferation" and recorded the gene, the cancer and the direction. A language model that saw only the sentences agreed with the direction in 104 of 110 knockdown sentences and 47 of 50 overexpression sentences. Titles were worse: of those our first rules read as "brake", 9 of 15 were right. We then tightened the title rules and did not rate them again.

**Screens.** Growth effects of knockout in 1,086 cell lines (DepMap 22Q2, CRISPR) and of RNAi in 708 (DEMETER2).

**Tumours.** For each gene and cancer, how well its expression separates tumours from normal tissue in TCGA (14 tumour types with at least ten normal samples).

**A fair comparison.** 90% of knockdown papers report slower growth. For each gene and cancer we asked the screens the same question, and called the same share of genes "slows". The remaining 10%, "speeds", are the least harmful knockouts. Nearly all of these have no effect: only 1.3% of all pairs grow faster than 97.5% of knockouts of genes that the cancer does not even express (chance would give 2.5%). We also scored single screen lines as if each were a paper. One quarter of the genes was used to develop the method; the result comes from the other three quarters (7,142 gene–cancer pairs, 8,933 papers).

**The same gene in two cancers.** For each gene reported to slow growth when silenced in one cancer and to speed it in another, we asked which cancer raises it more.

**Registration.** Predictions, scripts and hashes were recorded before each test, all on one day and without an outside time stamp. The same-gene test came after we knew that papers follow tumours across genes, so its informative part is the comparison with screens.

## What we found

**It is not the choice of gene.** In 374 genes with opposite knockdown reports, tumours raise the gene more in the "slows" cancer 62% of the time (58 to 66). Knockouts follow tumours 52% of the time (difference 0.10, 0.04 to 0.16). Nearly all the "speeds" reports (421 of 448) rest on one paper, which should blur the link rather than create it.

This gap comes mainly from genes whose knockout does not clearly differ between the two cancers. Where it does differ (104 genes, exploratory), papers follow tumours 58% of the time (49 to 67) and knockouts 49% (40 to 58). That gap, 0.09, is unclear (−0.04 to 0.21). There papers also follow the knockouts about as often (53%). The subset is too small to decide.

**It is not only the choice of cell line or kind of gene.** Across genes, the gap holds in the cell lines that the papers name (0.71 against 0.60), in genes whose loss harms almost no line (0.73 against 0.51), and without genes that every cell needs (gap 0.17).

**Results that should be rare are rare on one side.** Both CRISPR and RNAi agree that some genes are strongly needed. Reports of faster growth after silencing them are probably chance or error, and should not depend on the tumours. Of 1,344 papers on such genes, 38 report it: 4.6% when the gene is lower in tumours, 1.0% when it is higher (ratio 4.4, 2.0 to 14.9). This suggests selection: if it is the whole cause, 50% to 93% of such results went unpublished when they also contradicted the tumours. But genes lower in tumours may be wrongly tagged or truly different, and 38 papers are few.

**It has grown, perhaps because the topics changed.** A registered test found that papers follow tumours more closely over time (p = 6 × 10⁻⁸) and knockouts no more. In an exploratory split the gap was 0.09 to 0.10 in each period up to 2019 and 0.15 to 0.17 since. In genes studied both before and after 2020, agreement with tumours rose by 0.10 (0.06 to 0.14). But in the same gene and the same cancer we detected no rise (+0.03, −0.06 to 0.12; 694 pairs). So the rise may lie in which gene and cancer are chosen.

**The result can be predicted.** A rule trained on papers up to 2022 predicts whether those of 2023–26 call a gene a driver or a brake from tumour expression alone (all claims, AUC 0.83); the actual knockout effect adds 0.003.

**Databases are linked to it, but do not time it.** In 2020–26 the gap was 0.26 in knockdown papers that name a tumour database such as TCGA and 0.13 in the rest (registered). Under the stricter definition of a knockout effect it was 0.17 (0.11 to 0.22) and 0.01 (−0.04 to 0.05); with no cut-off, 0.44 and 0.10 (0.05 to 0.14). In overexpression and title claims the excess appeared with or without a database, and a registered test found no clear difference (0.04, −0.03 to 0.10). But agreement jumped between 2019 and 2020, also in papers that name none, while naming a database climbed steadily. And authors may name one mainly when it agrees.

## Limits

- **The size depends on the measure.** Because screens almost never show faster growth, the registered cut falls where they say least. The gap is 0.16 there, 0.07 if we keep only genes with a knockout effect below −0.2 or above 0.05, and 0.03 at the harshest cut. If we assume a hidden normal effect behind each yes or no, tumour expression correlates 0.46 with papers and 0.15 to 0.34 with screens, depending on the cut.
- **Screens are not the final truth.** Three weeks of pooled knockout is not a short knockdown or a tumour in a mouse. If small assays see growth effects tied to tumour expression that screens miss, the gap is not bias. Against this, RNAi screens agree with tumours even less than CRISPR does, but these too are pooled. Average knockout effects do not separate known oncogenes from suppressors (AUC 0.48), so we do not count papers as right or wrong.
- **Perhaps not in every kind of gene.** Against siRNAs tested one at a time, as papers do (Campbell et al. 2016; 672 kinase and related genes), papers showed an excess in 2020–26 (0.16, 0.01 to 0.34) but not clearly over all years (0.11, −0.01 to 0.25). In these genes papers followed tumours no more than CRISPR did (0.29 and 0.35); only 52 reports of faster growth were available.
- **What drives it is open.** Selective publication, expectation, or papers made to order could all contribute. Over 9% of cancer papers resemble retracted paper-mill papers (Scancar et al. 2026), and wrong reagents were found in 712 papers of human gene research (Park et al. 2022). Only 193 of our results come from retracted papers, too few to decide.
- **Abstracts only.** Rules miss most claims. Of 23,625 knockdown results, about 12,000 could be compared.
- **Failed predictions.** Of 27, 22 passed, 4 failed and 1 was undecided. Failed: (Q3) papers naming a database would not follow knockouts; they did, as much as the rest. (R2) In other claims, the excess would be larger in papers naming a database; unclear. (R3) There, it would be absent in papers naming none; it was present (0.07). (U1) Papers would exceed siRNAs over all years; unclear. Undecided: (P10) tumour data from the paper's own cancer predicted no clearly better than those of other cancers (0.01, −0.01 to 0.03), so most of the link across genes is not specific to the cancer. Two further tests (papers that found their gene in a screen, and retracted papers) had too few papers. Our first idea, that papers disagree with CRISPR, failed its controls and was dropped.

## A prediction

We have frozen forecasts for 192,625 gene–cancer pairs that no paper in our set has yet claimed (`files/results/forecast.csv.gz`, 7 December 2026). In papers entering PubMed from 8 December 2026 to 7 March 2027, for all kinds of claim, tumour expression will predict the reported direction with an AUC of at least 0.80, and knockout effects with at most 0.66. Scoring rules, with a test of the gap itself, are in `files/prereg/FORECAST_66.md`.

## Data, code and tools

`python files/reproduce.py` recomputes the main numbers in a minute from `files/results/pairs.csv.gz`. `files/REBUILD.md` gives downloads and steps for a full rebuild; `files/results/claims.csv.gz` lists every claim; registrations and hashes are in `files/prereg` (60 to 65). Sources: PubMed and PubTator3 (NCBI); DepMap 22Q2 and DEMETER2 from the Bioconductor package `depmap` (CC BY 4.0); TCGA PanCanAtlas expression; OncoKB gene list; Retraction Watch; Campbell et al. 2016, Table S1B. Research and writing: Claude Code with claude-opus-5-5; sentence rating by a Claude Sonnet subagent. A second agent rewrote the analysis of the held-out genes, periods and databases from our tables of claims and tumour scores (`files/audit`). It did not redo the extraction, and the same-gene test came later and was not audited. It counted papers without a year as early; the same-pair numbers above correct this.

**References.** Venet D, Dumont JE, Detours V. PLoS Comput Biol 2011, doi:10.1371/journal.pcbi.1002240. Campbell J et al. Cell Rep 2016, doi:10.1016/j.celrep.2016.02.023. Giuliano CJ et al. eLife 2018, doi:10.7554/eLife.32838. Lin A et al. eLife 2017, doi:10.7554/eLife.24179. Park Y et al. Life Sci Alliance 2022, doi:10.26508/lsa.202101203. Scancar B et al. BMJ 2026, doi:10.1136/bmj-2025-087581. Wang Y et al. iScience 2018, doi:10.1016/j.isci.2018.10.015. Danchev V, Rzhetsky A, Evans JA. eLife 2019, doi:10.7554/eLife.43094. DepMap: depmap.org. PubTator3: ncbi.nlm.nih.gov/research/pubtator3.
