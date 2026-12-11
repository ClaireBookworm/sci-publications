# Transcriptomic ageing clocks read a lifespan-shortening steroid as younger in cultured cells

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

The "universal" transcriptomic clocks of age and mortality (Tyshkovskiy et al., *Nature* 2026, doi:10.1038/s41586-026-10542-3) can score any RNA data set. They are offered as a web app and an R package. The paper reads in-dish effects as ageing: senescence and metabolic stress read older, immortalization and reprogramming read younger. We asked three questions:
- How far do ordinary culture conditions move these clocks?
- How does that compare with real human ageing?
- Do the clocks rank conditions by how much they shorten the life of the cells, where that lifespan is measured?

Most tests were pre-registered. Of 62 registered predictions, 29 failed and 1 was void (full scorecard: `files/results/prereg_scorecard.csv`).

**The two results a reader should take away.**
1. **Taking serum away moves these clocks by about as much as senescence in some experiments, and not at all in others.**
   - In a replication pre-registered before download (16 lung-fibroblast donors), serum starvation reads +11.6 ± 1.2 clock-years, older in 16 of 16 donors. Against same-batch controls only (post hoc) it reads +13.6 ± 2.3 (15 of 16).
   - Descriptively, that is about 85% of bleomycin senescence in the same donors. The pre-registered comparator was irradiation senescence; that test held, but the irradiation arm is too noisy to be informative.
   - In two other experiments with both arms, serum depletion reads about 0 while senescence reads +12 to +24. One of these two uses p53-mutant Li-Fraumeni cells; the other has a single sample per arm.
2. **In the source paper's own fibroblast-lifespan series, dexamethasone shortens replicative lifespan yet reads younger.**
   - Dexamethasone gives fewer maximal doublings in 8 of 8 lines, including all 5 lines followed ≥ 140 days.
   - It reads 12–26 clock-years younger in 6 of 7 lines with RNA data (chronological clock).
   - In mouse tissues the same class of drug reads older (13 of 17 contrasts), so the young reading belongs to the culture.
   - That paper reported the 2-DG and oligomycin arms of this series, which read older. It did not report the dexamethasone, β-hydroxybutyrate or galactose arms.
   - Across all conditions, no ranking of lifespan was detected for either clock type.
     - Mortality clock: ρ −0.04, 18 pairs from 5 lines; 95% CI −0.50 to +0.49 (pairs), −0.52 to +0.28 (lines).
     - Non-PC DNAm skin & blood: +0.19.
   - Pre-registered positive controls also fall short. Early growth rate gives +0.38, with the expected sign.
   - The test therefore excludes only a strong ranking (ρ < −0.5), at about the 95% level, and is underpowered for a moderate one. We do not claim the clocks fail at ranking lifespan in general.

**What is new relative to the closest work.**
- **Tyshkovskiy et al. 2026** applied the clocks to this lifespan series. They tested two things:
  - how tAge changes with time in culture within each line. In their Extended Data Fig. 7e, tAge tracks culture time more closely than doublings, which we extend across conditions;
  - two drugs (2-DG, oligomycin), which read older.
  From the same series they did not report the dexamethasone, ketone or galactose arms, and they did not test lifespan ranking across conditions. They also did not quantify medium effects or test independent human tissues (GTEx is not in their text).
- **Bobba-Alves et al. 2023** found faster DNAm ageing with dexamethasone in these lines, measured **per population doubling** with PC clocks. We measure **per day**, the scale in-dish tAge studies use, and compare across conditions.
- **Pasta** (Salignon et al., *Adv Sci* 2026) reports that its transcriptomic-clock coefficients are enriched for p53 and DNA-damage pathways. We show that activating p53 alone moves the universal clocks by +12 to +24 clock-years.
- **DNAm precedent.** In cultured cells, DNAm age tracks nutrient sensing and mitochondrial activity rather than senescence (Kabacik et al. 2022, *Nature Aging*). In-dish DNAm clock screens (Lujan et al. 2024; Niimi et al. 2024) face the same caution.
- **Fujimaki et al. 2019 (PNAS)** showed that a deep-quiescence signature, from serum-starved fibroblasts, classifies senescent and aged cells. Our alignment result (§6) is the clock-level counterpart.
- We found no prior quantification of culture-medium effects on transcriptomic ageing clocks (literature searches: `files/lit/`).

## Results

**1. Serum withdrawal: replication and discovery (Figure 1A, 1E).**
- **Replication (pre-registered before download; GSE328392).** Primary lung fibroblasts from 16 donors (7 healthy, 9 with lung fibrosis), with and without serum, in one series.
  - Without serum, the chronological clock reads older in 16 of 16 donors (+11.6 ± 1.2 clock-years). The mortality clock reads +74 ± 6.
  - In the same donors, bleomycin senescence reads +13.5 / +81 (medians).
  - Irradiation senescence (240 h) reads weakly and noisily: +2.9 / +46, with 4 of 16 donors younger. The pre-registered comparison (v169 Q2) was serum against irradiation; it held (ratio 1.40 / 1.22) but is uninformative. The bleomycin comparison is descriptive.
  - **Batch (post hoc, `code/x176b_batch.py`).** Each donor's serum-starved control shares a sequencing batch with one of its full-serum controls; for 12 donors the full-serum controls span two batches.
    - Against same-batch controls only: +13.6 ± 2.3 (15/16).
    - Within the one batch holding all arms (6 donors): serum +11.8 (6/6), bleomycin +10.8.
- **Discovery panel: all 13 serum/growth-factor-depletion contrasts registered in v162** (8 series, 6 cell lines; 1–3 days of withdrawal where stated).
  - On the whole chronological clock, the median is +10.6 clock-years, and 11 of 13 read older. The cluster-bootstrap 95% CI (series as unit) is 4.8 to 29.5.
  - Senescence: +24.0 (11 of 11 older; 18.5 to 27.9).
  - An earlier version of this paper used only 10 of the 13; 3 had been left out without a reason. The 10-contrast median was +18.5. All 13 are reported here.
- **Within the experiments that have both arms, results differ.**
  - GSE328392 (16 donors): serum ≈ 85% of bleomycin.
  - GSE42509 (BJ-hTERT, one sample per arm): serum +1.1 vs RAS senescence +23.9.
  - GSE60340 (p53-mutant Li-Fraumeni fibroblasts): serum −0.3 vs four senescence inducers +12 to +23.
  - Whether p53 status sets the serum response is open (see §3).
- **The response is fast and reversible.** MCF10A cells released from serum starvation read +7 clock-years at 3 h. By 6 h they read −26, before cell-cycle genes rise (Figure 1D).
  - A CDK4/6 inhibitor, which blocks S-phase entry, leaves the chronological shift unchanged at 9–15 h (|difference| ≤ 2.6).
  - On the mortality clock it changes it at 12 h (−21 ± 4). On the in-vivo age genes, palbociclib-treated cells read older than DMSO by 24 h.
- **Not all quiescence.** Contact inhibition reads inconsistently on the whole clock.
  - It reads younger in IMR-90 cells in three series: −30, −41, −13.
  - It reads older in BJ and WI-38 (+8.7, +8.6).
  - Cell density should therefore be matched as well as medium.
- **Other in-dish perturbations** (59: siRNAs, kinase inhibitors, vehicle, a short dexamethasone pulse, YAP/LATS, contact inhibition) read a median of +0.2, but the spread is wide.
  - The 10–90% range is −8.5 to +9.
  - 11 of the 59 move the clock by more than 10 clock-years.

**2. Lifespan ranking: the clocks do not rank measured cellular lifespan, in an underpowered test (pre-registered v175–v176; Figure 1B–C).**
- **Data.** The Picard lab's fibroblast-lifespan series (GSE179848 RNA, GSE179847 DNA methylation) records population doublings at every sample.
- **Test.** For each cell line × condition, we set the clock shift (matched days in culture) against the change in maximal population doublings, relative to that line's control. Both arms had to be followed ≥ 140 days.
- **Results.** A valid ageing or mortality clock should read lifespan-shortening conditions as older (ρ < 0). 95% bootstrap CIs resample pairs.
  - tAge mortality ρ = −0.04 (−0.49 to +0.50; 18 pairs); tAge chronological +0.01.
  - DNAm skin & blood +0.19 (−0.26 to +0.59; 22 pairs); Horvath 2013 0.00; PhenoAge +0.27.
  - A duration-matched lifespan measure (doublings reached by the common last day) gives +0.12 and +0.44.
  - Exploratory: matching on population doublings instead of days does not change this (|ρ| ≤ 0.37).
- **Positive controls (pre-registered v176).** No simple readout ranks lifespan at |ρ| > 0.5 either. Each gives its expected sign:
  - early growth rate +0.38 (−0.16 to +0.74);
  - a CDKN2A/CDKN1A score −0.28;
  - a proliferation score +0.23.
  All 22 arms shorten lifespan, so the test ranks degrees of harm, and pairs share controls.
- **Conclusion.** In this one laboratory's series, neither clock ranks lifespan, but the test is underpowered for |ρ| < 0.5. The reviewer's forecast was that tAge would fail and DNAm succeed. Both fail; so do the simple readouts, which only lean the right way.
- **Dexamethasone.**
  - It gives fewer maximal doublings in all 8 lines (0.7 to 15 doublings). Five of the 8 were followed ≥ 140 days. In HC4, HC5 and SURF1_3 the arms were followed 55–117 days, so their counts are doublings by the end of follow-up, not lifespan.
  - It reads younger on the tAge chronological clock in 6 of 7 lines with RNA (HC3 +1.9), on the mortality clock in 5 of 7, and per day on DNAm skin & blood in 7 of 8.
  - **The data owners' analyses of the same cells.** They found the lifespan-shortening conditions (SURF1 mutation, oligomycin, dexamethasone) accelerated PC-DNAm ageing **per cell division** (Sturm et al. 2023, *Commun Biol*; Bobba-Alves et al. 2023).
    - Our DNAm result uses non-PC clocks, per day, ranking across conditions, and a different lifespan measure (maximal doublings with ≥ 140 days follow-up, not their Hayflick definition).
    - The two are compatible: dexamethasone slows division, so per day it reads younger and per doubling older.
    - We did not test PC clocks.
    - Older work found that physiological hydrocortisone extends WI-38 replicative lifespan (Cristofalo & Kabakjian 1975), so the glucocorticoid effect on lifespan depends on dose and context.
  - A 2025 study found that glucocorticoids accelerate the multi-tissue DNAm age of IMR-90 cells (Clin Epigenetics, doi:10.1186/s13148-025-01837-9). Clock, scale and cell line all matter.
  - In blood, one dose of dexamethasone raises PhenoAge within 3 h, mostly through white-cell shifts (earlier work in this project series).
  - **What carries the young reading (exploratory; all 7 lines with RNA).**
    - On the mortality clock, the extracellular-matrix genes of hallmark EMT carry most of it: −9.7 of the median −10.6 (COL4A5, IGFBP5, MGP, AEBP1, FBN2).
    - On the chronological clock they carry only −2.9 of −15.5. Most of the chronological reading is not assigned to any hallmark set.
    - Inflammatory genes contribute little.
    - FKBP5, a glucocorticoid target that rises with age in tissues, pushes the reading older.

**2b. In mouse tissue, glucocorticoids read older, so the young reading belongs to the dish (pre-registered v177).**
- **Design.** Chronic dexamethasone or corticosterone vs vehicle, in 17 contrasts from 7 series:
  - muscle: 6 contrasts;
  - liver: 3;
  - adipose: 8.
  No glucocorticoid intervention is in the clocks' training annotation.
- **Result.** On the mortality clock, glucocorticoids read **older** in 13 of 17 contrasts. All muscle contrasts and all livers read older or flat; 4 of 8 adipose contrasts read younger.
  - In muscle, a week or more of corticosterone reads +40 to +55 mortality units (+6.5 to +10.5 chronological clock-months).
  - That is close to the effect of ageing in the same panel: aged vs young vehicle +62 (+15.4 clock-months), the positive control.
- **Reading.** The reviewer's forecast (.35) was that tissues would also read younger. They do not (4 of 14 muscle and adipose contrasts). The young reading of dexamethasone in fibroblasts is a property of the culture, not a general property of the clock's response to glucocorticoids.

**3. p53 activation is sufficient, not necessary.**
- Nutlin-3a (an MDM2 inhibitor) without any medium change reads older in 4 of 4 wild-type experiments, by +12 to +24 clock-years. In BJ cells this appears within 4–6 h. The gene-level change resembles serum withdrawal (median cosine 0.33).
- In p53-knockout RPE1 cells the effect falls to 25% (chronological) and 4% (mortality) of the parental effect. This is a single comparison with one sample per arm.
- In IMR-90 cells, p53 knockdown leaves the senescence readings almost intact: DNA-damage senescence 26.5 → 23.3, RAS senescence 34 → 34.
- In GTEx, a p53 score built from non-clock genes rises with age, but it explains little of the clock's age signal (r 0.35 → 0.32).

**4. In the same lifespan data, ordinary culture choices rival the paper's "accelerators" (v173; Figure 2C).**
- Within line and over matched days in culture, the reported accelerators reproduce in direction on the EN clocks. The paper used its Bayesian-ridge clocks on cells cultured ≥ 40 days.
  - 2-DG: +2 to +5 clock-years (the lower value is within 1.2 SE of zero);
  - oligomycin: +7 to +10.
- Other conditions move the clock as far or further:
  - dexamethasone −12 to −26 (6 of 7 lines);
  - the ketone β-hydroxybutyrate +11 to +14 (2 lines);
  - galactose medium +8 to +13.
- 3% oxygen reads younger on the chronological clock only.
- Control cultures drift +0.15 clock-years per day.

**5. In independent human tissues the clocks read age, compressed (v164; Figure 1F).**
- In 47 GTEx v10 tissues (not in the training data), the chronological clock correlates positively with donor age in all 47. It beats a shuffled-weight placebo in 37. The median r is 0.35 (cortex 0.53, left ventricle 0.03).
- The median slope is 0.27 clock-years per donor-year. On that scale (a scale, not a claim that cells aged), the in-dish shifts above equal decades of tissue ageing.
- Cultured fibroblasts are one of the weakest tissues (r 0.22). On Fleischer 2018 fibroblasts, which are in the training data, the clock reads r 0.84.

**6. The serum shift points along human tissue ageing, partly through composition (v165–v168; Figure 2A).**
- **In-vivo age genes.** About a quarter of the chronological clock's 1,839 genes change with age, in the direction of their weight, in ≥ 2/3 of GTEx tissues. Lists: `files/data/clock_genes_*.csv`.
- **All 13 serum contrasts move these genes in the ageing direction.** The median is 48 GTEx donor-year equivalents (cluster-bootstrap CI 30–59), against 24 for senescence. The rest of the clock partly cancels this, which is why whole-clock shifts are smaller.
- **Contact inhibition of fibroblasts moves these genes about as far** (0.73× serum, within the same experiments).
- **The carrying genes** are p53/stress and lysosomal genes (GDF15, EDA2R, CDKN1A, ZMAT3, GPNMB, APOD) rising and proliferation genes falling. In our GTEx v10 slope table, GDF15 and EDA2R rise with age in 45 of 47 tissues and CDKN1A in 43 (`files/data/clock_genes_mort.csv`).
- **About 60% of the alignment goes away** when the GTEx age slopes are adjusted for sex, death circumstances, ischaemic time, RNA integrity, immune and proliferation content.
  - The in-vivo gene split itself survives that adjustment (86% of the serum part kept).
  - The adjusted slopes are shipped (`files/data/gtex_gene_age_slopes_adjusted.parquet`).

**7. In vivo, fasting points the same way, weakly (v166; Figure 2B).**
- A fast reads older in 12 of 15 contrasts. However, 8 of the 15 are single animals, and only 5 of the 7 replicated contrasts read older.
- Of the three human contrasts, only adipose reads older (+4.0 ± 1.7 after 26 h; paired, n = 11). Blood cells read −1.3 ± 3.3, and human hepatocytes in mice −4.7 ± 3.8.
- Refeeding reads younger in 4 of 6 contrasts, and 2 of those 6 are the fasting contrasts read in reverse.
- In one CR data set (GSE319761), caloric restriction reads younger at every time of day on the mortality clocks. On the chronological clocks it does not (multispecies mean −0.2; the mouse clock reads CR older at all times).

**Why it matters.**
- **A clock-year in a dish is not a year of donor ageing, and it does not predict how long the cells will last.**
  - Medium state alone can move these clocks by tens of clock-years within hours.
  - A glucocorticoid that shortens cellular lifespan reads decades younger.
- **Who this affects.** In-dish uses of transcriptomic clocks now include:
  - post-mitotic fibroblast cultures with medium changes twice a week, where an unexplained late drop in RNA age was seen (Traxler et al. 2026, *Aging Cell*, doi:10.1111/acel.70796);
  - compound screens (Pasta, doi:10.1002/advs.76740; RNAge, doi:10.1111/acel.70075).
  Such work needs controls matched for medium, time since feeding and cell density, and lifespan as an outcome where it can be measured.
- **Tool.** `code/tage_check.py` reports any new claim against these references (serum withdrawal, senescence, ordinary perturbations). It runs with the shipped GTEx tables.

![Figure 1](files/figures/fig1.png)

**Figure 1.**
- **(A)** Pre-registered replication (GSE328392). Chronological clock against each donor's full-serum control, for 16 donors:
  - serum withdrawn (orange);
  - bleomycin senescence (blue);
  - irradiation senescence (aqua).
  Grey lines join one donor.
- **(B, C)** Pre-registered lifespan test (GSE179848/7). For each cell line × condition, the clock shift against the change in maximal population doublings (both arms followed ≥ 140 days). (B) tAge mortality. (C) DNAm skin & blood. Blue diamonds: dexamethasone.
- **(D)** MCF10A cells released from serum starvation: clock relative to 0 h, DMSO vs CDK4/6 inhibitor. Mean ± SE.
- **(E)** Discovery panel in clock-years: 13 serum/growth-factor withdrawals (orange; hollow = the 3 added in revision), 11 senescence inducers (blue) and 59 other perturbations (grey). Black tick = median.
- **(F)** GTEx calibration. Tissue-level r against a shuffled-weight placebo (grey 95% range); 47 tissues plus cultured fibroblasts.
- Plotted data: `files/figures/fig1_data.csv`.

![Figure 2](files/figures/fig2.png)

**Figure 2.**
- **(A)** Cosine between each in-dish change and the GTEx age direction: raw GTEx slopes, and slopes adjusted for sex, Hardy scale, ischaemic time, RNA integrity, an immune score and a proliferation score.
- **(B)** Fasted minus fed in vivo (chronological clock, % of the species scale: mouse 48 months, human 122.5 years); n per arm in the labels.
- **(C)** The paper's lifespan data. Each condition minus control within cell line and matched days in culture; one dot per line. Orange: the paper's reported accelerators.
- Plotted data: `files/figures/fig2_data.csv`.

## Tests and outcomes

- Each test was pre-registered in `files/prereg/` before its data were scored. Each `.sha256` file holds the hash and UTC time; these are self-made, with no external timestamp.
- v165–v167 were written after the clock-level shifts of v162–v163 had been seen. v168 was written after an internal red team. v169 and v175 were registered before their data were downloaded.
- Every prediction is scored in `files/results/prereg_scorecard.csv`: 62 predictions, 29 failed, 1 void.

| Test | Main prediction | Outcome |
|---|---|---|
| v162 growth arrest vs senescence | arrest reads as old as senescence | **Refuted** (P1, P2, P4a, P4b, S1 failed) |
| v163 serum kinetics and mechanism | refeeding shift by 6 h; independent of CDK4/6; MEK inhibition mimics starvation | Held, held, **failed** (M1). R1a void (design misread). R2 direction failed |
| v164 GTEx transfer | median r < .30 | **Failed** (0.35); compression (slope < .3) held |
| v165 serum shift off the in-vivo axis | off-axis | **Failed** (on-axis) |
| v166 fasting / refeeding | both ≥ 75% | Fasting held; refeeding **failed**; fast-refeed-fast time course **failed** |
| v167 serum vs other perturbations (in-vivo genes) | serum > 90th percentile | Held; S3 **failed** |
| v168 alignment beyond composition | adjusted alignment ≥ ½ | **Failed** (39%); top-10 genes **failed** (chronological) |
| v169 16-donor replication | older in ≥ 75% of donors | **Held** (16/16); HUVEC **failed** |
| v170 Nutlin (p53) | older; p53-dependent | Held; p53-dependence **failed narrowly** (25.3%) |
| v171 p53 in GTEx | p53 explains the age signal | **Failed** |
| v172 p53 knockdown in senescence | halves the reading | **Failed** |
| v173 culture conditions in lifespan data | 3% O2 younger on both clocks | **Failed** (mortality clock); 2-DG/oligomycin older and dexamethasone younger held |
| v174 young vs old plasma | young reads younger | **Failed**, as expected |
| v175 lifespan ranking | tAge fails, DNAm succeeds | **Failed**: both fail |
| v177 glucocorticoids in mouse tissue | read younger in ≥ half of muscle and adipose contrasts (.30; reviewer .35) | **Failed**: older in 13/17 overall; positive control (aged vs young) held |
| v176 positive controls for v175 | a simple readout ranks lifespan at \|ρ\| > 0.5 | **Failed** (growth +0.38, CDKN −0.28, proliferation +0.23): underpowered |

**Exploratory analyses (not pre-registered).**
- The 3 omitted serum contrasts, bootstrap CIs and within-experiment comparisons (`code/x176_reviews.py`).
- Matching lifespan on population doublings, and the dexamethasone gene split (`code/x175_pd_dex.py`).
- Genes carrying the shifts (`code/x165_genes.py`).
- Split-half GTEx calibration (`code/x168_robust.py`).
- The kill test reproducing the paper's WI-38 direction (`code/k1_repro_htert.py`).

## Data and methods

**Clocks.**
- Elastic-net universal clocks of chronological age and expected mortality ("scaleddiff"; Zenodo 10.5281/zenodo.18763485). They are distributed by their authors under their own licence, which a reviewer reports as non-commercial (MGB). We ship no model weights, only weight signs. The signs are facts about the published models and are shipped under CC BY 4.0 with the rest of our data; anyone who wants to run the clocks must get the models from Zenodo under the authors' licence.
- `code/tage.py` re-implements the tAge v1.0.0 preprocessing. Its output matches the published sklearn pipeline exactly.
- Preprocessing:
  - filter lowly expressed genes;
  - map 1:1 orthologues to mouse Entrez;
  - RLE normalisation, log10;
  - z-score each sample across genes;
  - subtract the control median.
- Human outputs are multiplied by 122.5 and mouse outputs by 48 (the package factors).

**DNAm clocks.** biolearn 0.9.1 implementations (published coefficients) of Horvath skin & blood, Horvath 2013 and PhenoAge, run on the processed GSE179847 β values.

**Gene-level analysis.**
- In each of 47 GTEx v10 tissues, we regressed each clock gene's input value on donor age (public 10-year brackets, midpoints).
- "In-vivo consistent" genes: the slope sign matches the weight sign in ≥ 2/3 of the tissues where the gene is measured (at least 20).
- Shipped: `files/data/gtex_gene_age_slopes.parquet` (raw), `gtex_gene_age_slopes_adjusted.parquet` (covariate-adjusted), and `clock_genes_chrono.csv` / `clock_genes_mort.csv` (gene, weight sign, tissue counts, in-vivo flag).

**Withdrawal durations, where GEO states them.**
| Series | Withdrawal |
|---|---|
| GSE287058 | 0.01% FBS for 3 days |
| GSE164608 | 72 h |
| GSE173509 | 2–3 days, then release |
| GSE81087 | 48 h, then release |
| GSE313416 | 28 h, in 0.1% vs 1% serum (palbociclib-arrested, dense cultures) |
| GSE122927, GSE328392, GSE42509, GSE60340 | not stated |

**Data (all open).**
- In-dish sets:
  - GSE175533, GSE287058, GSE42509, GSE329184, GSE60340, GSE144397, GSE164608, GSE60883, GSE118693, GSE173509, GSE313416, GSE122927, GSE81087, GSE183856, GSE270288, GSE140592;
  - replication: GSE328392 (kallisto, summed to GENCODE v47 basic genes, 91% of counts), GSE213323, GSE307082;
  - p53: GSE154101, GSE86104, GSE229160, GSE45785, GSE53379;
  - lifespan: GSE179848, GSE179847;
  - glucocorticoids in vivo: GSE303183, GSE226262, GSE226261, GSE202787, GSE198535, GSE286363, GSE212349, GSE153934, GSE288428.
- GTEx v10 read counts by tissue; Fleischer 2018 (GSE113957).
- Fasting:
  - GSE243057 and GSE212776 (only coverage tracks were deposited; genes rebuilt over GENCODE vM25 exons, `code/bedgraph_counts.py`);
  - GSE267280, GSE328655, GSE319761, GSE154610, GSE173241, GSE130525.

**Statistics.** Welch standard errors (paired where paired). Medians over contrasts, with cluster-bootstrap 95% CIs that resample GEO series. Spearman ρ for the lifespan test.

## Limits

- **Small experiments.** Most in-dish arms have 2–4 replicates. The 16-donor replication and the lifespan series are the firmest evidence.
- **The serum effect varies between experiments**, from ≈ 85% of senescence to ≈ 0. Its determinants (cell line, p53 status, density, withdrawal length) are not resolved.
- **The lifespan test** has 18–22 pairs from 3–8 lines in one laboratory, all of which shorten lifespan, and pairs share controls. Even growth rate reaches only ρ 0.38, so the test cannot detect |ρ| < 0.5.
- **The alignment is partly composition** (about 60%), and the chronological in-vivo gene part leans on about 10 genes.
- **Donor-year equivalents are a scale**, not a claim that cells aged.
- **Fasting in vivo is uncertain**, and refeeding reversal is not shown.
- **Deviations from the pre-registered plan.**
  - One contrast was void (GSE81087 design).
  - One arm was dropped (YAP 24 h; ambiguous labels).
  - The v165 1-SE exclusion rule was not coded at first; checked later, it excludes none.
  - Three serum contrasts were left out of v165–v167; they are now reported.
- **Not tested.** The Bayesian-ridge and module clocks, and the paper's reprogramming data (only raw reads are deposited).
- **About the label.** "Horvath18" in the pre-registration files is the label of an automated research run in this project series. It does not refer to, or imply the involvement of, any person.

## What this predicts (testable)

- **Fresh medium in screens.** In a tAge-based screen, adding fresh serum or growth factors reads as "rejuvenation". The effect should vanish when control wells get fresh medium at the same time.
- **Glucocorticoids in culture vs tissue.** Tested (v177). Tissues read glucocorticoids as older, so any in-dish tAge screen will call glucocorticoid-like compounds rejuvenating in culture and not in animals. In-dish hits should be checked in tissue.

## Reproduce

- **Quick, from stored outputs (no downloads).** `python code/quick_repro.py` prints the headline numbers from `files/results`.
- **Full rerun.**
  1. Set `TAGE_ROOT` to a work folder with this layout:
     - `data/h18/zen/` with the Zenodo EN models and the tAge-1.0.0 source tree (Zenodo 10.5281/zenodo.19039290);
     - `data/h18/geo/<GSE>/` with the GEO supplementary files listed above;
     - `data/h18/gtex/` with the GTEx v10 `gene_reads_v10_*.gct.gz` files and the sample-attributes table;
     - `data/h17/geo/GTEx_Analysis_v10_Annotations_SubjectPhenotypesDS.txt`;
     - `data/h18/annot/` with `MSigDB_Hallmark_2020.gmt` (Enrichr library), the GPL17586/GPL17692 platform tables (ID and gene_assignment columns, from the GEO platform SOFT files), GENCODE vM25 (mouse) and v47 (human) basic GTFs;
     - `code/clocks.py` for biolearn.
  2. Run `v162.py` … `v177.py` in order; each prints its pre-registered verdict.
  3. Run `x176_reviews.py`, `figure_main.py` and `figure_fasting.py`.
- **Test a new claim.** `python code/tage_check.py --counts X.csv --groups G.csv --a TREATED --b CONTROL`. It needs the Zenodo models under `TAGE_ROOT` and uses the shipped GTEx tables.

## References
- Tyshkovskiy A. et al. Universal transcriptomic hallmarks of mammalian ageing and mortality. *Nature* (2026). doi:10.1038/s41586-026-10542-3.
- Sturm G. et al. A multi-omics longitudinal aging dataset in primary human fibroblasts with mitochondrial perturbations. *Sci Data* (2023). doi:10.1038/s41597-022-01852-y.
- Bobba-Alves N. et al. Cellular allostatic load is linked to increased energy expenditure and accelerated biological aging. *Psychoneuroendocrinology* (2023). doi:10.1016/j.psyneuen.2023.106322.
- Fujimaki K. et al. Graded regulation of cellular quiescence depth between proliferation and senescence by a lysosomal dimmer switch. *PNAS* (2019). doi:10.1073/pnas.1915905116.
- Salignon J. et al. Pasta, a versatile transcriptomic clock, maps the chemical and genetic determinants of aging and rejuvenation. *Adv Sci* (2026). doi:10.1002/advs.76740.
- Traxler L. et al. Long-term post-mitotic culture of human fibroblasts recapitulates and accelerates features of in vivo aging. *Aging Cell* (2026). doi:10.1111/acel.70796.
- Glucocorticoid exposure-induced alterations in epigenetic age (preterm infants, IMR-90, HPC cells). *Clin Epigenetics* (2025). doi:10.1186/s13148-025-01837-9.
- Identifying age-modulating compounds using a novel computational framework for evaluating transcriptional age (RNAge). *Aging Cell* (2025). doi:10.1111/acel.70075.
- Deciphering senescence-associated mechanisms through cell painting & transcriptomics (source of GSE329184). *npj Aging* (2026). doi:10.1038/s41514-026-00500-8.
- Kabacik S. et al. The relationship between epigenetic age and the hallmarks of aging in human cells. *Nature Aging* (2022). doi:10.1038/s43587-022-00220-0.
- Lujan C. et al. An expedited screening platform for the discovery of anti-ageing compounds in vitro and in vivo. *Genome Med* (2024). doi:10.1186/s13073-024-01349-w.
- Niimi P. et al. The latent aging of cells. *bioRxiv* (2024). doi:10.1101/2024.05.28.596284.
- Sturm G. et al. OxPhos defects cause hypermetabolism and reduce lifespan in cells and in patients with mitochondrial diseases. *Commun Biol* (2023). doi:10.1038/s42003-022-04303-x.
- Chan M. et al. Novel insights from a multiomics dissection of the Hayflick limit. *eLife* 11, e70283 (2022). doi:10.7554/eLife.70283 (source of GSE175533).
- Cristofalo V. J. & Kabakjian J. Lysosomal enzymes and aging in vitro: subcellular enzyme distribution and effect of hydrocortisone on cell life-span. *Mech Ageing Dev* (1975). doi:10.1016/0047-6374(75)90004-4.
- Fleischer J. G. et al. Predicting age from the transcriptome of human dermal fibroblasts. *Genome Biol* 19, 221 (2018).
- GTEx Consortium, v10 release (open-access gene read counts).

Tools: Python 3.12, numpy, pandas, scikit-learn 1.9, scipy, matplotlib, biolearn 0.9.1. Analysis by Claude (Anthropic model `claude-opus-5-5`).
