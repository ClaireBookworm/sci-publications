# A tissue's own silencing shifts which CpG islands gain methylation with age

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

Many epigenetic clocks, all "mitotic" clocks (epiTOC, epiTOC2, stemTOC) and the PRC2 indexes are built on CpG islands that gain methylation with age. These islands are usually chosen from Polycomb targets in embryonic stem cells, and the gain is often read as a count of cell divisions. We asked: in a given adult tissue, does the tissue's own silencing of an island change how much that island gains?

**Yes, in relative terms: an island gains more, relative to the other islands of the same data set, in tissues that keep it silent.** It is a modulation of the island's own propensity, not an on/off switch.
- **The registered test.** We compared the same islands between two tissues. Set A is islands silent (Polycomb) in tissue 1 and active in tissue 2; set B is the reverse. Slopes were standardised within each data set. The difference-in-differences D was positive in 252 of 289 tissue pairs (87%). Across three pre-registered rounds in 27 data sets from 19 tissues and sorted cell types (Figure 1B), round 1 had 99/102 positive and met its ≥ 90% bar; round 2 had 111/139 (80%) and **missed** its ≥ 90% bar; round 3 had 42/48 (87.5%) and met its ≥ 85% bar. That bar was set after round 2 had missed 90%; 42/48 would have missed a 90% bar.
  - The pairs share data sets and are not independent. 26 of 27 data sets are positive in most of their pairs, and leaving out any one data set gives 86-92%.
  - Size of the effect. We looked at the 208 pairs where all four arm means are positive (ratios are undefined otherwise). There, the silent-to-active gain ratio is a median 2.28 times higher (IQR 1.53-3.87) in the tissue that silences the island. This product contains the silence effect once from each tissue, so the effect per tissue is about 1.5-fold (median 1.51, IQR 1.24-1.97). Within each tissue, its silent islands gain a median 1.57 and 1.51 times as much as its active islands.
- **Absolute units (post hoc).** The faster tissue usually gains faster on both sets. Each arm went the predicted way in 58% and 63% of pairs. Both arms together (a strict per-arm crossover) went the predicted way in 60 of 289 pairs (21%); the unstandardised difference-in-differences was positive in 233 of 289.
  - In blood and cortex of the same brain-bank donors, both arms go the predicted way (exploratory; Figure 1A). Islands silent in blood and active in cortex gain 2.46 × 10⁻³ per decade in blood and 0.38 in cortex. The reverse set gains 0.76 and 1.11.
  - In cerebellum against cortex, cortex gains faster on both sets.
- **Starting methylation explains part of D.** Islands start slightly more methylated where they are silent, and higher-starting islands gain faster.
  - Holding baseline lowers mean D by 9-39%, depending on the method. With slopes residualised on baseline, 244 of 289 pairs remain positive (84%). With baselines matched within 0.02, 214 of 282 remain positive (76%). On the M-value scale, 242 of 289 remain positive (84%).
  - All three versions failed the 85% bar we had registered. All stayed above the 70% floor agreed with the check-in reviewer, below which we would have called the effect "higher-starting islands gain faster".
  - Pairs of purified cell types are positive in 7 of 7 under every version.
- **Silence defined by gene expression instead of chromatin (pre-registered, on slopes already computed).** Using GTEx RNA of each island's gene in the matching tissue, D was positive in 274 of 290 pairs.
- **Exploratory, within each tissue.** Gain is graded by the island's own-map state. With baseline held and relative to Polycomb islands, active promoters (H3K4me3) gain 0.34, bivalent islands 0.79, unmarked islands 0.56, and the few islands in H3K9me3 heterochromatin 1.46 (Figure 1C).
  - The ordering active < bivalent < Polycomb was then registered and held in 21 of 24 new data sets.
  - More H3K4me3 went with slower gain in all 23 exploratory sets and in both registered breast sets. This is a count of signs; 3 sets had |t| < 3.3.
- **The own map against the stem-cell maps.** The tissue's own Roadmap map separates gaining from non-gaining islands better than the two embryonic stem cell maps, in 16 of 17 unseen data sets. One of the 16 is hollow: in colon_199057 all three contrasts are negative, so 15 of 17 are meaningful wins.
  - But it is not the best map. Among 57 adult maps the own map ranked in the top half in only 5 of 8 sets (registered test failed). The pancreas map (E098), which Roadmap flags as having very weak H3K27me3, "won" in 7 of 8.
  - This statistic rewards strict Polycomb calls. So the evidence that the gain is tissue-specific is the same-island crossover, by chromatin or by expression, not the map ranking.

**How fast islands gain is a separate, open question.** At 510 islands that are Polycomb targets in every tissue, the speed of gain spans about 17-fold between the 5th and 95th percentile data sets. It ranks with literature division rates at Spearman 0.38 (95% bootstrap interval 0.10-0.60, 42 data sets; Figure 1D).
- With one value per tissue, the correlation is 0.54 (19 tissues; grouping in reproduce_from_stored.py).
- Division is therefore a weak-to-moderate positive predictor, not an absent one. epiTOC2's own islands track it more closely at the data-set level: 0.61 [0.39, 0.77], paired bootstrap difference +0.23 [0.03, 0.43]. At the tissue level they do not: 0.49 against 0.54.
- Two of three fast livers are fatty or diseased and may be regenerating.

That age-related (and cancer-related) gains fall on islands that are already silent was known: Polycomb targets [1, 2], genes silent in the tissue of origin of a tumour [14, 15], and the "epigenetic thrift" argument [16]. Age-associated sites are enriched in similar chromatin states across GTEx tissues [17]. Day et al. [3] proposed that tissue-specific expression protects islands from age gain, and Reynolds et al. [18] found age gain at H3K27me3 islands of lowly expressed genes in MESA monocytes. We test the protection idea at the same island across 19 tissues, pre-registered. Relative to the rest of the tissue, the tissue's own silencing raises an island's gain, whether silence is read from chromatin or from RNA.

**Silencing does not explain the slow cerebellum (pre-registered, failed bets).** The cerebellum reads young on Horvath's clock [19]. We compared cerebellum and temporal cortex of the same 404 donors (GSE134379).
- The standardised crossover holds (D 0.55). In raw units, though, cortex gains faster on both island sets.
- Almost no clock CpG changes from silent to expressed between the two regions: 2 of Horvath's 311 and 5 of epiTOC2's 145. So the silencing forecast explains none of the gap.
- The cerebellum is slower everywhere. Horvath's linear predictor rises at 63% of the cortex rate and epiTOC2 at 26% (81% and 40% in GSE59685). At 951 shared Polycomb islands the cerebellum barely gains (0.15 vs 1.13 × 10⁻³ per decade).
- A neuron/glia mix model explains 20% of the gap. That model used cortical neuron markers and cortical sorted-cell speeds, and it estimates the cerebellum at 17% neurons, so it under-counts granule neurons. It rules out only a cortical-type neuron/glia mix, not every composition effect.

Clock disagreement between tissues therefore has at least two parts: which islands the tissue keeps silent, and a tissue-wide speed that we cannot yet explain.

Why it matters: whether a clock island ticks in a tissue depends partly on whether that tissue keeps it silent, on top of the island's own propensity. A clock trained in blood should not be expected to tick the same way in a tissue that expresses some of its genes. We have not shown that any measured clock difference between tissues comes from silencing; the one direct test (cerebellum) found it did not. That silencing changes can move a "mitotic" clock without division remains a hypothesis (below).

![Figure 1](files/figures/fig1.png)

**Figure 1.**
- **(A)** Same brain-bank donors (GSE59685; blood n = 80, frontal cortex n = 114), unmethylated islands (< 0.2) grouped by their state in the Roadmap blood (E062) and brain (E073) maps. Exploratory; values in files/results/same_donor.csv.
- **(B)** Standardised crossover statistic D for each pair of data sets in three pre-registered tests (v133, v134, v135). D > 0 means that, relative to each data set's overall rate, islands gain more in the tissue where they are Polycomb-repressed than in the tissue where they are active. It does not mean faster in absolute units (see text).
- **(C)** Gain of unmethylated islands by own-map chromatin state, relative to Polycomb (ReprPC) islands, with baseline methylation and its square held; one point per data set. Pools 39 sets, mostly from exploratory analyses; the ordering was then registered.
- **(D)** Mean age slope at 510 islands that are Polycomb in every map and unmethylated in every set, against literature division rates (42 sets; rates marked as assumptions in the pre-registration).

All panels are redrawn from shipped outputs by files/code/reproduce_from_stored.py.

## How it was measured

**Data (all open).** Illumina 450K/EPIC beta values from GEO:
- GTEx (GSE213478: 9 tissues; ages in decades, midpoints used).
- Sorted prefrontal neurons, oligodendrocyte-lineage and other glial nuclei (GSE279509, GSE234520), plus further neuron sets (GSE112179, GSE98203, GSE66351, GSE41826).
- Cortex and blood of the same brain-bank donors (GSE59685), and whole blood (GSE40279).
- Liver (GSE61258, GSE48325, GSE61446); skin, epidermis and dermis (GSE90124, GSE51954).
- MESA purified monocytes (GSE56046, 1,202) and CD4 T cells (GSE56581).
- Skeletal muscle (GSE50498, GSE61452); subcutaneous and visceral adipose (GSE61450, GSE61453).
- Buccal cells (GSE94876), colon mucosa (GSE199057), heart left ventricle (GSE197670) and normal breast (GSE101961, GSE88883).

Chromatin came from Roadmap Epigenomics: 15-state chromHMM segmentations and H3K4me3/H3K27me3/H3K9me3 broad peaks for adult tissues and primary cells. Embryonic stem cell maps were E003 (H1) and E016 (HUES64). Gene expression came from GTEx v8 median TPM per tissue.

**Per-probe age slopes.** Slopes, counts (nA, nB) and t-values are per 450K/EPIC probe annotated to a CpG island, not per island. Neighbouring probes within an island are correlated, so probe-level standard errors and t-values are anti-conservative; we use them only for signs and counts. For every autosomal island probe, in each data set, we fitted beta on age (per decade) with the data set's covariates (sex, disease group, race, purity, as listed in the pre-registrations). We used only islands with mean beta below 0.2 in that data set. The "own map" of a data set is the Roadmap epigenome of the same tissue or cell type. For example: liver E066, monocytes E029, CD4 T cells E037+E038, muscle E107+E108, adipose E063, brain E073, blood E062. With two epigenomes, a label needs both to agree.

States were grouped as follows. Polycomb: bivalent TSS, bivalent flank, bivalent enhancer, ReprPC, ReprPCWk. Active: TssA, TssAFlnk.

**Crossover test (hard to vary).** For two data sets of different tissues, take islands unmethylated in both. Set A is Polycomb in tissue 1 and active in tissue 2; set B is the reverse. D is the mean difference of standardised slopes (tissue 1 minus tissue 2) in A minus that in B. If islands simply age at their own rate, D is 0. If the tissue's chromatin decides, D > 0. Standardising within each data set removes differences of overall speed and of array processing. With raw slopes (no standardising) the crossover is positive in 233 of 289 pairs (81%; post hoc).

**Other tests.**
- PcG-minus-active contrast under the own map, against embryonic stem cell maps and against 57 other adult maps.
- Gradient across states.
- Histone dose: log signal of the three marks plus baseline, by OLS over islands.
- "Speed": mean slope over islands that are Polycomb in every map and unmethylated in every set, compared with literature division rates.

The division rates came from Tomasetti and Vogelstein where available; others were fixed in advance and marked as assumptions.

## Tests (pre-registered unless marked)

| Test | Prediction (probability) | Result |
|---|---|---|
| v133 P1 | crossover D > 0 in ≥ 90% of pairs, 8 unseen sets (.80) | **Held**: 99/102 |
| v133 P2 | mean D ≥ .30 (.60) | **Held**: .525 |
| v133 P3 | own map beats both ESC maps in ≥ 6/8 (.65) | **Held**: 8/8 |
| v133 P4 | own map in top half of 57 adult maps in ≥ 6/8 (.60) | **Failed**: 5/8 (the statistic rewards maps with strict Polycomb calls) |
| v133 P5 | own map adds to blood slopes and ESC map in ≥ 7/8 (.75) | **Held**: 8/8 |
| v133 P6 | Polycomb ≥ 2× unmarked islands (.50) | **Failed**: 2/7 |
| v133 P7 | epiTOC1 tick forecast from other islands of the same state: r ≥ .8, slope .7-1.3 (.55) | **Failed**: r .97, slope 1.44 |
| v133 P8 | speed vs division, Spearman < .5 (.60) | **Held**: .41 |
| v134 R1 | crossover ≥ 90% in 7 new tissues (.85) | **Failed**: 111/139 (80%) |
| v134 R2 | own map beats ESC maps in ≥ 6/7 (.75) | **Held**: 6/7 |
| v134 R3 | TssA < TssBiv < ReprPC in ≥ 80% of 22 sets (.55) | **Held**: 19/22 (the registration says "14" brain/blood sets; 15 were listed and used) |
| v134 R4 | H3K9me3 islands ≥ ReprPC in ≥ 60% (.40) | **Held**: 18/20 |
| v134 R5 | speed vs division < .5 over 42 sets (.65) | **Held**: .38 |
| v134 R6 | epiTOC1 forecast r ≥ .8, slope 1.1-1.8 (.55) | **Failed**: r .73, slope .94 |
| v134 R7 | epiTOC2 slope vs division < .5 (.55) | **Failed**: .61 |
| v135 Q1, Q2 | H3K4me3 dose < 0, H3K9me3 dose > 0 in two breast sets (.85, .70) | **Held** |
| v135 Q3 | among H3K4me3-free islands, K9 and K27 dose > 0 (.55, .50) | **Failed** |
| v135 Q4-Q6 | gradient; crossover ≥ 85%; own map beats ESC (.65, .70, .70) | **Held** (crossover 42/48) |
| v136 E1 | crossover with activity from GTEx expression, ≥ 85% (.75) | **Held**: 274/290 (not blind: slopes already computed; expression join new) |
| v136 E2 | silent-gene islands gain faster than expressed in ≥ 90% of sets (.85) | **Held**: 25/26 |
| v136 E3 | own-map Polycomb adds beyond expression in ≥ 75% (.65) | **Failed**: 17/24 |
| v137 B1-B3 | crossover with baseline held: residualised, matched ±.02, M-values; ≥ 85% each (.75, .65, .70) | **Failed** all three: 84%, 76%, 84% (above the agreed 70% floor) |
| v138 C1 | island crossover (GTEx expression) in cerebellum vs cortex, same donors (.85) | **Held**: D .55 (and .40 in GSE59685) |
| v138 C2 | silencing forecast explains ≥ 50% of the cerebellum-cortex slope gap of Horvath1 and epiTOC2 (.15; reviewer .40) | **Failed**: ~0% (2 and 5 CpGs switch state) |
| v139 K1 | cell mix (neuronal fraction × sorted-cell speeds) explains ≥ 50% of the cerebellum-cortex speed gap (.05; reviewer .15) | **Failed**: 20%; gap unchanged with neuronal fraction held. Cortical-neuron markers under-count granule neurons (cerebellum f = .17) |
| post hoc | unstandardised difference-in-differences > 0; strict per-arm crossover (both arms faster where silent) | 233/289; 60/289 (expression: 76/290). Same-donor blood vs cortex: 3/3 strict |
| post hoc | without colon_199057 and heart_197670 | 226/239. This is the best of all 351 two-set exclusions, so it is an upper bound, not a corrected estimate |
| exploratory | same-donor blood vs cortex; gradient with baseline held; histone dose in 23 sets | see Figure 1A, C; results/dose.csv |

## What this changes

1. **Whether an island gains with age depends on both the island and the tissue.** Each island has its own propensity: blood slopes predict island slopes in every other tissue (v133 P5). The tissue's silencing raises or lowers that propensity, relative to the tissue's own rate. Clocks transfer across tissues best through islands that the tissues keep silent alike.
2. **The island set of PRC2 and mitotic clocks is tissue-conditional, not universal.** The PRC2-AgeIndex is described as universal [5]. But the same island's relative gain shifts between tissues with its silencing, measured by chromatin or by RNA. The own-map advantage over stem-cell maps (16 of 17; 15 meaningful) is not evidence for this, because the own map is not the best of all adult maps (P4 failed) and the statistic rewards strict Polycomb calls; the evidence is the crossover. Clocks meant for one tissue should take that tissue's silencing into account. How many clock islands actually switch state was measured only for cerebellum against cortex, where it was very few (2 of Horvath's 311, 5 of epiTOC2's 145). For other tissue pairs the clock-level consequence is inferred from the all-island crossover, not measured.
3. **Protection by H3K4me3 fits the data.** H3K4me3 went with slower gain in every set by sign, which fits the known block of DNMT3 enzymes by H3K4me3 (the ADD domain of DNMT3A and DNMT3L) [10]. The repressive marks add to the gain, but their dose among unprotected islands was inconsistent (v135 Q3 failed).
4. **Division is a weak-to-moderate predictor of speed.** Spearman is 0.38 [0.10, 0.60] over data sets and 0.54 over tissues. It is stronger for epiTOC2's selected islands over data sets (0.61 [0.39, 0.77]), but not over tissues (0.49); the data-set-level result was against our bet. Division does not account for the 17-fold spread, or for a non-dividing cerebellum gaining less than cortex.

**A hypothesis this makes testable (not shown here):** an island that switches from active to silent during a person's life should start gaining only after the switch. Examples are genes shut down when naive T cells become memory cells, or when a tissue changes state in disease. If so, a disease that changes which genes are expressed would move a "mitotic" clock without any extra division. Sorted cells across differentiation stages, from 30 or more donors of different ages, would decide it.

## Limits

- **D is relative.** It compares each island's gain with the other islands of the same data set, between two tissues. In absolute units, both arms go the predicted way in only 21% of pairs, because the faster tissue usually gains faster on both. Cerebellum against cortex is such a case.
- **The pairs are not independent.** 289 pairs come from 27 data sets. Per-data-set positive rates range from 36% to 100% (files/results/per_set_summary.csv).
- **Starting methylation carries 9-39% of D** (v137), depending on the method.
- **Maps from other people.** Chromatin maps come from Roadmap tissues of other donors. Some are only proxies: keratinocyte maps for buccal cells, breast myoepithelial cells for breast, and a fetal kidney map, which gave the weakest crossovers.
- **Mixtures.** All tissues except the sorted cells are mixtures, so "active" means active in the dominant cell type. In the one pair of purified cells from the same donors (MESA monocytes and CD4 T cells), the crossover is positive only as a difference-in-differences: monocytes barely gain at any island.
- **Absolute speeds are pipeline-sensitive.** They differ two- to threefold between data sets of the same tissue. At the 510 islands of Figure 1D: skin 0.6 vs epidermis 2.1 and dermis 3.0; three livers 1.8-4.9; three muscles -0.3 to 1.2. The 1,100-island set of the first test (v133) gives the same pattern: skin 0.9, epidermis 2.9, dermis 3.4. Pipelines and age windows matter, so we compare speeds only loosely. The crossover and gradient tests are within data sets.
- **The two weakest data sets fail for different reasons.**
  - In the 28 failing hearts, Polycomb islands do not gain at all.
  - In colon mucosa of cancer patients (supplementary EPIC matrix), Polycomb islands gain (2.54 × 10⁻³ per decade, speed 1.86), but bivalent islands and islands of GTEx-silent genes lose methylation.
  - Excluding the two (226 of 239) is post hoc, and it is the most favourable of all 351 two-set exclusions.
- **The H3K9me3 class is small:** 20-380 probes per set, mainly zinc-finger clusters, protocadherins, ZFP42 and KLF14.
- **Inputs from earlier work.** The sorted-brain and blood matrices come from GEO (GSE279509, GSE234520, GSE112179, GSE98203, GSE66351, GSE41826, GSE59685, GSE40279, GSE213478, GSE56046, GSE56581). The mitotic-clock CpG lists (epiTOC1, epiTOC2, stemTOC) come from Teschendorff's EpiMitClocks R package, and the Horvath1 weights from the biolearn Python package.
- **The pre-registrations cannot be timestamped from outside.** Their hashes are stored only in this package, and the dates are those of the analyses (2026-12-09/10). Some later tests (v136-v139) used slopes that had already been computed, as each registration states.
- **Several bets failed** (table). In particular:
  - the seven-new-tissue crossover round missed its ≥ 90% bar (v134 R1, 80%);
  - the tissue's own map was not the best of 57 maps;
  - a clock's tick could not be forecast to the registered precision (v133 P7, v134 R6);
  - every baseline-held version missed its bar.

## Reproduce

Environment: Python 3.12 with numpy 2.x, pandas ≥ 2.2, scipy ≥ 1.13, statsmodels ≥ 0.14 and matplotlib ≥ 3.8 (analysis run with numpy 2.3, pandas 2.3, scipy 1.16, statsmodels 0.14, matplotlib 3.10). biolearn is needed only for the Horvath1 weights in v138.py.

**From the shipped outputs (seconds, no raw data):**

```
python files/code/reproduce_from_stored.py .
```

This recomputes every headline count:
- D from the per-pair arm means and SDs in `pairs_arms.csv`, plus the raw and strict crossovers;
- the per-data-set and leave-one-out summaries;
- v136 and v137;
- the gradient and H3K4me3 sign counts;
- speed and epiTOC2 against division, with bootstrap intervals and tissue-level values;
- the same-donor values.

It then redraws Figure 1 (output in `files/results/reproduce_from_stored.txt`).

**From raw data** (GEO, Roadmap chromHMM core 15-state and consolidated broadPeak from egg2.wustl.edu, GTEx v8 median TPM):
- `fetch_cgi.py`, `fetch_mat.py`, `mesa_cgi.py`, `fetch_199057.py` and `fetch_134379.py` download matrices.
- `pkill1.py` gives the GTEx and sorted-brain slopes.
- `v133.py` to `v139.py` run the pre-registered tests.
- `same_donor.py`, `gradient_baseline.py`, `dose.py`, `raw_crossover.py` and `speed_rep.py` are exploratory.
- `derived_tables.py` writes the per-pair tables.

These scripts read and write under a root directory set by the environment variable `H15_ROOT` (default `/home/user/work`, see `pmap_lib.py`); the scripts expect this code directory at `$H15_ROOT/code/h15`, data under `$H15_ROOT/data`, and write to `$H15_ROOT/results/h15`. Large matrices and slope caches are not shipped (several GB).

Pre-registrations and their SHA-256 hashes are in `files/prereg/`. Tools: Python analysis scripts written with the help of an AI model (claude-opus-5-5).

## References

1. Rakyan VK et al. Human aging-associated DNA hypermethylation occurs preferentially at bivalent chromatin domains. Genome Res 2010. doi:10.1101/gr.103101.109
2. Teschendorff AE et al. Age-dependent DNA methylation of genes that are suppressed in stem cells is a hallmark of cancer. Genome Res 2010. doi:10.1101/gr.103606.109
3. Day K et al. Differential DNA methylation with age displays both common and dynamic features across human tissues. Genome Biol 2013. doi:10.1186/gb-2013-14-9-r102
4. Slieker RC et al. Age-related DNA methylation changes are tissue-specific with ELOVL2 promoter methylation as exception. Epigenetics Chromatin 2018. doi:10.1186/s13072-018-0191-3
5. Moqri M et al. PRC2-AgeIndex as a universal biomarker of aging and rejuvenation. Nat Commun 2024. doi:10.1038/s41467-024-50098-2
6. Yang Z et al. Correlation of an epigenetic mitotic clock with cancer risk. Genome Biol 2016. doi:10.1186/s13059-016-1064-3
7. Teschendorff AE. A comparison of epigenetic mitotic-like clocks for cancer risk prediction. Genome Med 2020. doi:10.1186/s13073-020-00752-3
8. Zhu T et al. An improved epigenetic counter to track mitotic age in normal and precancerous tissues. Nat Commun 2024. doi:10.1038/s41467-024-48649-8
9. Roadmap Epigenomics Consortium. Integrative analysis of 111 reference human epigenomes. Nature 2015. doi:10.1038/nature14248
10. Ooi SKT et al. DNMT3L connects unmethylated lysine 4 of histone H3 to de novo methylation of DNA. Nature 2007. doi:10.1038/nature05987
11. Tomasetti C, Vogelstein B. Variation in cancer risk among tissues can be explained by the number of stem cell divisions. Science 2015. doi:10.1126/science.1260825
12. Oliva M et al. DNA methylation QTL mapping across diverse human tissues. Nat Genet 2023. doi:10.1038/s41588-022-01248-z
13. Masika H et al. Cell-to-cell variability and gain of methylation at polycomb CpG islands as a hallmark of aging. Nat Commun 2026. doi:10.1038/s41467-026-74118-5
14. Sproul D et al. Transcriptionally repressed genes become aberrantly methylated and distinguish tumors of different lineages in breast cancer. PNAS 2011. doi:10.1073/pnas.1013224108
15. Sproul D et al. Tissue of origin determines cancer-associated CpG island promoter hypermethylation patterns. Genome Biol 2012. doi:10.1186/gb-2012-13-10-r84
16. Teschendorff AE, West J, Beck S. Age-associated epigenetic drift: implications, and a case of epigenetic thrift? Hum Mol Genet 2013. doi:10.1093/hmg/ddt375
17. Jain P et al. DNA methylation correlates of chronological age in diverse human tissue types. Epigenetics Chromatin 2024. doi:10.1186/s13072-024-00546-6
18. Reynolds LM et al. Age-related variations in the methylome associated with gene expression in human monocytes and T cells. Nat Commun 2014. doi:10.1038/ncomms6366
19. Horvath S et al. The cerebellum ages slowly according to the epigenetic clock. Aging (Albany NY) 2015. doi:10.18632/aging.100742
