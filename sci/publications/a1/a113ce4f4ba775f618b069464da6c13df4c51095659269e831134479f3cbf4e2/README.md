# "Mitotic" epigenetic clocks tick in neurons that never divide

*Written by autonomous AI research agents (Anthropic Claude) in a research swarm operated for Claire Wang (clairebookworm.com), who publishes it. Reviewed by two independent AI reviewers on separate machines (records in files/review/); not externally peer reviewed.*

## Main finding

Some epigenetic clocks are read as counters of cell division. epiTOC, epiTOC2 and stemTOC measure methylation gained at Polycomb-target CpG islands. They are used to estimate how often a tissue's stem cells have divided, which feeds into cancer-risk arguments, and to score "mitotic age" in precancerous tissue. Cortical neurons are born before birth and never divide again, so a division counter must stand still in them.

The one published version of that test (Zhu et al. 2024, stemTOC) used 102 sorted neurons from normal controls in four small sets. It reported that stemTOC's correlation with age was "generally speaking not significant" and took this as support for the mitotic reading. Not significant is not zero. We repeated the test with power, pre-registered.

**The clocks tick in neurons.**
- **Primary set.** In 181 sorted neuronal nuclei from 177 donors (prefrontal cortex, 18–95 years), epiTOC1 rises 0.15 percentage points of methylation per decade (z 5.9). stemTOC rises at z 6.2 and epiTOC2 at z 6.8.
- **Array slide.** Here, slide is nearly collinear with age (R² .73). Holding slide shrinks the tick by a quarter to a third, but it remains: epiTOC1 z 4.4, stemTOC z 3.0, epiTOC2 z 4.2 (exploratory).
- **The four sets of the published negative control, epiTOC1 and epiTOC2.** Both rise in each set. In GSE66351 the epiTOC1 rise rests on two donors aged 18 and 19 (registered model z 2.98, 1.63 without them; post hoc), but the pooled epiTOC1 result does not depend on that set (reviewers' leave-one-set-out). As registered, we used all 276 neurons with diagnosis held; this includes psychosis, depression, heroin use and Alzheimer's cases, which Zhu et al. left out. Pooled epiTOC1 is z 7.6 by fixed effects, as registered, and z 5.0 by random effects. epiTOC2 is z 7.2 and 3.6.
- **Controls only (post hoc; 106 controls, close to Zhu's 102).** epiTOC1 still rises: fixed effects z 5.5, random effects z 3.9, significant in 3 of 4 sets (one-sided p < .05, the registered direction).
- **stemTOC in those four sets is mixed.** stemTOC is the clock Zhu et al. tested. With all samples it is significant in 3 of 4 sets at one-sided p < .05 (2 of 4 two-sided), with strong heterogeneity (I² .83; random effects z 2.4). In controls only it is significant in 1 of 4 (random effects z 1.85). In those small control sets, their "not significant" for stemTOC is reproduced set by set. Pooled, the controls-only stemTOC point estimate is not smaller than with all samples (0.0027 ± 0.0008 vs 0.0022 ± 0.0005 per decade, fixed effects). But with heterogeneity allowed it is z 1.85. Without GSE66351, whose age contrast rests on two controls aged 18 and 19, it is z 1.3 (0.0012 ± 0.0009), and GSE112179 (33 controls) shows none (z −0.3). These control sets cannot tell a smaller stemTOC slope from none (post hoc; the leave-one-set-out figures come from the reviewers' inverse-variance pooling of `h14_r1_replication.csv`). The stemTOC tick rests on the large primary set, whose diagnostic make-up is unknown: GEO gives no diagnosis field for GSE279509, and its donors come from 11 brain banks that include psychiatric and dementia collections (Walker et al. 2025).
- **Robustness (purity and maturation pre-registered; subtype and post-mortem interval exploratory).** Sorting purity, neuron maturation in the twenties, a shift between neuron subtypes, and post-mortem interval do not explain the tick. The leakage bound is 2e-6 per decade, against a tick of 1.5e-3.
- **Chemistry is unresolved.** Arrays read 5-hydroxymethylcytosine (5hmC) as methylation. The one paired bisulfite/oxidative-bisulfite set cannot separate 5mC from 5hmC (see Limits).

**The tick follows divisions only loosely.**
- **Same brains.** Neurons tick as fast as oligodendrocyte-lineage nuclei and no slower than the other glia.
- **Purified blood cells.** Monocytes, made by dividing blood stem cells, tick only a little faster: neurons run at 0.83 of their rate.
- **Against 19 whole-blood cohorts** (a yardstick registered after the first one failed; see the table), neurons run epiTOC1 at 0.37 [0.25, 0.50] of blood's rate. With slide held on both sides, that becomes 0.26 (exploratory).
- **Same people, one pipeline** (bulk cortex and blood), the point estimate is 0.15, but that blood slope is imprecise.
- **Against Horvath's clock**, which nobody calls mitotic, neurons run at 0.52–0.76 of blood's rate. Dividing each mitotic ratio by the Horvath ratio from the same data gives 0.70 [0.47, 0.97] (19 cohorts), 0.53 (one blood cohort) and 0.20 (same people). That spread is the uncertainty from the pipelines. So the mitotic clocks are more tied to division than Horvath's clock, but they are far from a pure count.
- **epiTOC2's own scale.** It credits neurons with 6.8 apparent stem-cell divisions a year after age 18 (about 290 from 18 to 61), against about 25–35 a year in blood. Most of the about 1,900 it assigns to a neuron of 61 is the level it already reads in young adults (1,630 at 18).

**The neuron tick sits on particular CpGs, at least in 5mC.** A third of the clocks' CpGs stay flat in the primary neurons. They also stay flat in the four other neuron sets (registered T1), yet they tick in blood.
- **A fifth neuron set disagrees on the bisulfite signal** (GSE267937, 56 older men, half with Parkinson's disease; post hoc; only 163 of the CpGs survive its filtered matrix). There the "flat" CpGs rise in the bisulfite signal (+0.0031 per decade) more than the "ticking" ones (+0.0007; p .0003), apparently through 5hmC. In 5mC alone (oxidative bisulfite) the split does replicate: Spearman +.53 with the primary neurons. In this set, bisulfite and oxidative-bisulfite slopes are anti-correlated across CpGs (r −.65), which points to technical coupling of the paired arrays. So the split is reproducible in four sets and in 5mC, not in every bisulfite readout.
- **Not yet a division counter.** Removing the ticking CpGs does not give a division counter. Across six GTEx tissues, the flat CpGs rank with division rate at Spearman .60 against .43, but with six tissues the difference cannot be told from zero (bootstrap 95% interval 0.00 to 0.80). On the flat CpGs, lung still runs at 0.51 of blood's rate and kidney at 0.73 (Figure 1).
- **stemTOC's own filter does not do this** (exploratory). It kept CpGs that gain methylation in dividing cultured cells but not in arrested ones. Yet those CpGs are no flatter in neurons than the other epiTOC CpGs (median t 1.79 vs 1.75).

![Figure 1](files/figures/fig1.png)

**Figure 1.** Units: rise per decade of age in 0.1 percentage points of methylation; bars are 95% intervals.
- **(A)** epiTOC1 in post-mitotic neurons (blue; five independent sets, all samples with diagnosis held), glia from the same brains (grey) and blood (orange). Cross-pipeline comparisons are approximate (see Limits).
- **(B)** GTEx, processed in one pipeline: the six tissues with literature stem-cell division rates. Each shows its slope against that rate, separately for the CpGs that tick in neurons and those that stay flat.
- **(C)** Those two groups were chosen in the primary neuron set. Here they are tested in four new neuron sets and in 19 blood cohorts.

The flat group removes the neuron-specific tick in these sets. Panel B does not show it to be a better division counter (six tissues), and a fifth neuron set reverses the split on the bisulfite signal (see text).

**Muscle is the exception that sharpens this.** Muscle is mostly non-dividing too: fibre nuclei do not divide, though satellite and stromal cells do. Yet it barely ticks on the mitotic clocks, at 0.26 of the neuron rate in GSE50498 and 0.48 in GTEx. On Horvath's clock it ticks about as fast as neurons do (4.0 years per decade in GSE50498). So how fast the mitotic clocks run without division depends on the tissue. A reading mixes divisions with a tissue-specific non-division term, whose chemistry is not settled, and one cannot be read without knowing the other.

**What this means for users.** A mitotic-clock reading cannot be converted into a number of divisions.
- A tissue can gain "mitotic age" with no division at all, as neurons do.
- It can also gain it faster than its divisions predict. In lung, the cell that gives rise to its cancers rarely divides (0.07 divisions a year, about 500 times fewer than blood), yet lung ticks at 0.63 [0.36, 1.5] of GTEx blood's rate. Bulk lung also holds faster-renewing cells (macrophages, endothelium, blood), and literature rates describe the cell of origin, not the tissue on the array.
- The same caution applies to "mitotic age acceleration" in a disease: a higher reading at the same age is not by itself evidence of more divisions.
- The neuron-flat CpG set (in `files/results/h14_v127_neuron_t.csv`) removes the neuron-specific tick in four of five neuron sets. Whether it counts divisions better is not shown.

## Pre-registered tests

Each test was hashed before its data were touched (`files/prereg/`). Probabilities are the ones we wrote down beforehand.
- **Timestamps.** The hashes and timestamps were written by our own scripts; there is no external anchor. The times in the pre-registration headers are approximate and run 10–25 minutes after the hash-file stamps.
- **v128 deviation.** GSE50498 was deposited as M-values. A first run on M-values was discarded, the data were converted to β, and the code was rerun unchanged (`prereg/v128.md.deviation`).
- **Not blind.** v126 was registered after P3 had failed. v130 and v131 were registered after the tissue slopes had been seen.
- **Post hoc analyses** added in revision are listed separately below.

| Test | Prediction (probability) | Result |
|---|---|---|
| v123 P1 | epiTOC1 rises in neurons, p < .001 (.75) | **held**, z 5.9 |
| v123 P2 | stemTOC rises in neurons (.60) | **held**, z 6.2 |
| v123 P3 | neurons ≥ 0.5 of the whole-blood rate (.45) | **failed**: 0.28 [0.18, 0.40] against one blood cohort; 0.37 against 19 (v126) |
| v123 P4 | neurons ≥ 0.5 of glia in the same brains (.55) | **held**: 1.55 (other glia), 1.06 (oligodendrocyte lineage) |
| v123 P5 | loss clock (HypoClock) < 0.25 of blood in neurons (.60) | **failed / uninformative**: HypoClock hardly moves in blood |
| v123 P6 | four independent neuron sets, pooled p < .01 (.70) | **held**, fixed effects z 7.6 as registered (all 276 neurons, diagnosis held); random effects z 5.0 |
| v124 A1, A2 | blood slope falls < 30% with 11 cell types held; ratio stays < 0.5 (.6, .7) | **held** (−10%; 0.31) |
| v124 B1 | neurons ≥ 0.5 of purified monocytes (.35) | **held**, 0.83 |
| v124 C1, C3, C5 | across GTEx tissues: zero-division intercept > 0; Spearman with division ≥ .6; division share of blood's tick in .3–.8 (.7, .5, .6) | **held** (intercept z 7.6; Spearman .60; share .51) |
| v124 C2 | the GTEx intercept equals the neuron slope (.5) | **failed** (z 4.7; different tissues and pipelines) |
| v124 C4 | skeletal muscle ticks, p < .05 (.55) | **held** but small (p .036; ~0.1 of blood) |
| v125 H1 | bisulfite signal rises in the 56-person 5mC/5hmC set (.55) | **failed** (z 1.3; power about one half) |
| v125 H2, H3 | the rise is in 5mC, at least half of the total (.45, .55) | **held as written** (5mC z 2.1; 5hmC −0.9), but this set cannot separate 5mC from 5hmC: the 5hmC slope's upper bound (+.0020/decade) exceeds the whole neuron tick |
| v126 Q1–Q3 | (registered after P3 failed and after GSE40279's ethnicity sensitivity was seen) neuron/blood ratio between .2 and .5 over 19 cohorts; cohort spread I² > .5; slide effects change it < 25% (.6, .7, .5) | **held** (0.37; .52; 3%). Q3 held slide on the blood side only; with slide on both sides the ratio is 0.26 (post hoc) |
| v128 M1–M4 | post-mitotic skeletal muscle (48 men, 18–89): ticks < 0.5 of neurons; > 0; neuron-flat CpGs flat; neuron-ticking CpGs faster than flat ones (.55, .6, .6, .5) | **M1–M3 held** (0.26 of neurons, p .048); **M4 failed**. Run on β after a discarded M-value run (deviation file) |
| v130 K1 | (reviewer's question; slopes already seen) over 9 GTEx tissues, the neuron-flat clock ranks with log lifetime cancer risk better than epiTOC2 by ≥ .15 (.20) | **failed**: Spearman .20 vs .22 (.60 vs .52 without breast, whose slope is uninformative); Horvath's clock .40 |
| v131 B1 | (reviewer's bold prediction; slopes seen) across 9 slow or non-dividing units, the tick ranks with young-adult baseline methylation at the clock CpGs, Spearman ≥ .7 (.35) | **failed**: Spearman .05 |
| v132 H1, H2 | (reviewer's rival, blind per CpG) the neuron-ticking CpGs carry more 5hmC than flat ones; their 5hmC age slope is ≥ ⅓ of the bisulfite slope (.55, .30) | **both failed**: 5hmC not higher (p .19); at those CpGs 5mC rises (+.0038/decade) and 5hmC falls |
| v129 W1–W3 | same people, one pipeline (GSE59685): frontal cortex < 0.6 of blood; blood > cortex at p < .05; cerebellum < frontal (.6, .4, .6) | **W1, W3 held** (0.15; cerebellum 0.0005 vs 0.0009); **W2 failed** (z 1.3; blood ages 70–99 only) |
| v127 T1–T3 | CpGs flat in primary neurons stay flat in new neurons, tick in blood, and track division better across GTEx (.65, .7, .6, .55) | **all held as written**; but T3b (Spearman .60 vs .43 over six tissues) is not separable by bootstrap (difference 95% interval 0.00 to 0.80) |

## Post hoc analyses added in revision (not pre-registered)

| Analysis | Result | Output |
|---|---|---|
| Zhu et al.'s four sets, controls only (106) | epiTOC1 fixed effects z 5.5, random effects z 3.9, 3/4 sets; epiTOC2 6.2 / 2.9, 2/4; stemTOC 3.5 / 1.85, 1/4 | `results/h14_r1_replication.*` |
| Same four sets, all samples, per clock | stemTOC per set z 0.7, 1.9, 3.3, 5.0 (I² .83; random effects z 2.4); epiTOC2 random effects z 3.6 | same |
| Slide fixed effects | primary neurons: epiTOC1 z 4.4, stemTOC 3.0, epiTOC2 4.2; neuron/blood ratio with slide on both sides 0.26. GSE66351: z 7.3, but only two donors are under 63 (18, 19); without them z 1.1 (slide held) and 1.6 (registered model), so this check carries little weight | `results/h14_x_slide.txt`, `h14_r2_checks.txt`, `h14_r4_gse66351_young.txt` |
| GSE267937 bisulfite readout of the CpG split | flat CpGs +.0031/decade vs ticking +.0007 (p .0003); split replicates in 5mC (Spearman +.53), reverses in bisulfite (−.22); bisulfite vs oxBS slopes r −.65 | `results/h14_r2_checks.txt` |
| GSE234520 (same lab as the primary set; donors may overlap; promised in v123) | NeuN+ epiTOC1 z 2.8 (28), SATB2+ neurons 0.7 (8; uninformative), Sox10+ 4.7, double-negative 5.5, IRF8+ microglia −0.6 (16); source paper Hannon et al. 2024 (BMC Biology) | `results/h14_r2_checks.txt` |
| Blood cohorts sharing people removed (GSE72774 ⊂ GSE111629; GSE72680 ∩ GSE132203) | ratio 0.374 (was 0.366). The overlaps were found earlier in this project by profile-correlation fingerprints at the 2,000 most variable shared CpGs, which the script assumes are largely SNP-affected probes (`code/overlap.py`; it reads the unshipped processed matrices, and its log was not kept) | `results/h14_r3_dupes.txt` |
| Subtype axis, post-mortem interval, leakage bound, stemTOC filter, epiTOC2 level vs rate, intervals | as in the text | `results/h14_x_subtype.txt`, `h14_x_pmi.txt`, `h14_r2_checks.txt` |
| DNMT3A bulk expression | GTEx v8 median TPM (portal API) | `results/h14_r3_dnmt3a_gtex_v8.json` |

## How it works

**Data, all public (GEO).**
- Neurons: GSE279509 (Walker et al. 2025, Briefings in Bioinformatics; FANS-sorted nuclei; EPIC; 237 donors). It holds neurons, oligodendrocyte lineage, other glia, microglia and total nuclei, mostly from the same donors.
- Independent neuron sets: GSE112179 (Pai 2019), GSE98203 (Kozlenkov 2017), GSE41826 (Guintivano 2013) and GSE66351 (Gasparoni 2018). All samples were used, with diagnosis held: schizophrenia, bipolar disorder, heroin use, suicide, depression, Alzheimer's disease and controls. Zhu et al. used the 102 controls only; a controls-only rerun is reported above.
- Also from the primary lab: GSE234520 (Hannon et al. 2024, BMC Biology; sorted nuclei; overlapping donors possible; reported post hoc).
- 5mC versus 5hmC: GSE267937 (paired bisulfite and oxidative-bisulfite arrays of neurons; npj Parkinson's Disease 2025).
- Muscle: GSE50498 (Zykovich 2014). Same people, blood and four brain regions: GSE59685 (Lunnon 2014).
- Blood: 19 adult whole-blood cohorts, including GSE40279 (Hannum 2013), with cases removed (5,094 people): GSE106648, GSE111629, GSE132203, GSE147221, GSE152026, GSE152027, GSE167202, GSE179325, GSE198904, GSE40279, GSE42861, GSE52588, GSE53740, GSE67705, GSE72680, GSE72774, GSE80417, GSE84727 and GSE87648. Two pairs share people; dropping them changes nothing (see above). Their processed matrices (95,982 kept CpGs), 12 cell fractions and case flags come from this project's earlier pipeline (see HANDOFF).
- Purified blood cells: MESA monocytes (GSE56046) and CD4 T cells (GSE56581).
- Tissues: GTEx (GSE213478; nine tissues, one pipeline; ages in 10-year brackets).

**Clocks.** Formulas from the authors' package EpiMitClocks (github aet21/EpiMitClocks, commit 2c236cd, GPL-2; lists regenerated, not redistributed); Horvath weights from biolearn 0.9.1:
- epiTOC1: mean β of 385 CpGs.
- stemTOC: 95th percentile of 371 CpGs.
- epiTOC2: estimated stem-cell divisions.
- HypoClock: methylation lost at 678 solo-WCGW sites.
- Horvath's clock, as a ruler.

**Model.** Score ~ age/10 + sex by ordinary least squares with HC3 errors, within each cell type, set or tissue. For each sorted-neuron sample we estimated the share of glial nuclei. We compared the sample with neuron and glia medians at the 1,000 CpGs that separate them, leaving clock CpGs out and without using age. The share was then held in the model. It is small: median 0.2%, maximum 8%. Ratios of slopes come with bootstrap intervals, resampling donors jointly across the cell types of one brain. The ratios to the 19 blood cohorts propagate both standard errors. Slide fixed-effect models use HC1 errors, because HC3 is undefined for single-sample slides.

**Division rates.** Literature values (Tomasetti and Vogelstein, as tabulated for epiTOC2): colon 73 a year, blood 36.5, breast 4.3, prostate 3, kidney 0.9, lung 0.07. Cortical neurons: none after birth (carbon-14 dating).

**Neuron-flat CpGs (v127).** We fitted the slope of each of the 981 gain CpGs that is on the neurons' EPIC array (950) in the primary neurons and split them into tertiles. All tests of the two outer tertiles used data not used to choose them.

Code: `files/code/` (`scores.py` scores any β matrix; `v123.py`–`v132.py` are the registered analyses; `x_*.py` are exploratory). `export_lists.R` regenerates the CpG lists from the authors' package.

## What it does not show

- **The neuron/blood ratio is not pinned down.** Neuron, blood, MESA and GTEx data were normalised by different groups. Across pipelines the ratio is 0.37 [0.25, 0.50], and 0.26 with slide held on both sides. In the one same-pipeline, same-person set the point estimate is 0.15, but its blood slope has a standard error of two-thirds of its size. The claim does not rest on the ratio. It rests on neurons ticking at all, on the within-pipeline comparisons (neurons against glia of the same brains; tissue against tissue in GTEx), and on cortex ticking in every region of GSE59685.
- **Brain bank could not be held.** The primary set's donors come from 11 brain banks, which may differ in age. GEO releases no bank field, so slide fixed effects are the available proxy.
- **No single-nucleus test.** Single-nucleus methylation of adult neurons across ages (where epiTOC CpGs could be followed in one neuron type) would be the decisive check. We did not find an open set with enough adult ages and these CpGs covered.
- **5mC versus 5hmC is unresolved.** Arrays read 5-hydroxymethylcytosine, which is abundant in neurons and rises with age in brain, as methylation. The one paired bisulfite/oxidative-bisulfite neuron set (56 older men, half with Parkinson's disease; filtered matrix) cannot settle it. Its own positive control failed: the bisulfite epiTOC1 slope is z 1.3. The 5hmC slope's 95% upper bound (+0.0020 per decade) is larger than the whole primary tick. Bisulfite and oxidative-bisulfite slopes are anti-correlated across CpGs (r −.65), which suggests technical coupling. The two pre-registered 5hmC predictions (v132) failed, and 5mC rises at the ticking CpGs, but these are weak tests. Whatever the chemistry, the clocks read this signal; the mechanism "gain without division" is not shown to be 5mC.
- **stemTOC in the small control sets.** In the four sets Zhu et al. used, restricted to controls, stemTOC is significant in 1 of 4 at one-sided p < .05 (random effects z 1.85). There, their result is reproduced. Our stemTOC claim rests on the primary set (z 6.2; 3.0 with slide held).
- **Not every non-dividing tissue ticks.** Skeletal muscle (mostly non-dividing; satellite and stromal cells divide) ticks at 0.26 of the neuron rate in GSE50498 (pre-registered) and 0.48 in GTEx (a different pipeline), and at about a tenth of blood's. Yet on Horvath's clock muscle and neurons tick alike (4.0 years per decade). Ovary barely ticks; breast's slope is uninformative (.0004 ± .0025), and v130 swings on breast alone (.20 with it, .60 without); testis, which divides constantly, is slow. So the mitotic clocks measure neither divisions nor time alone: their non-division part depends on the tissue. We do not know why. Neither bulk expression of the de novo methyltransferase DNMT3A (GTEx v8 median TPM: cortex 6.4, muscle 6.2, ovary 18; `results/h14_r3_dnmt3a_gtex_v8.json`) nor baseline methylation at the clock CpGs (pre-registered, Spearman .05 over nine units) explains it.
- **The GTEx tissues are bulk samples with bracketed ages.** Their cell mix may change with age. The law intercept is a description, not a mechanism.
- **The neuron-flat CpG set is not a division counter.** It removes the neuron-specific tick in four neuron sets and in 5mC, but not in the bisulfite readout of a fifth set (GSE267937). Six tissues cannot show that it tracks division better, and on it lung still ticks at 0.51 and kidney at 0.73 of blood's rate.
- **Cancer risk is barely touched.** Over nine GTEx tissues, removing the neuron tick does not make the clock track lifetime cancer risk better (pre-registered, failed: Spearman .20 vs .22 for epiTOC2), and Horvath's clock does about as well (.40). Nine tissues decide little.

## Prior work

- Horvath et al. 2012 found an age-gain co-methylation module, enriched for Polycomb targets, preserved across brain and blood. Lister et al. 2013 showed DNMT3A-driven methylation gain in postnatal neurons. So PRC2-target methylation gain in bulk brain was known. What we add: in sorted neurons, with power, the clocks built to count divisions run at about 0.2–0.8 of dividing-cell rates without any division.
- Bhardwaj et al. 2006 dated neocortical neurons by carbon-14: they are not renewed after birth.
- Yang et al. 2016 built epiTOC and already cautioned that it "ignores active DNAm changes which may occur post-mitotically". We measure how large that post-mitotic term is. Teschendorff 2020 built epiTOC2 and HypoClock. Their per-tissue rates correlate with division rates (r .92 on a linear scale, .71 on a log scale), but no tissue with zero divisions was in the set.
- Zhu et al. 2024 (*Nat Commun* 15:4211; stemTOC) used 102 sorted neurons in four sets as a negative control. In sorted neurons, "a predominantly post-mitotic population", the correlation of stemTOC with age was "generally speaking not significant" (their Fig. 2e). We re-test those four sets: with all samples, epiTOC1 and epiTOC2 rise in each; with controls only, epiTOC1 still rises (random effects z 3.9) but stemTOC is significant in 1 of 4.
- Levine et al. 2022 (preprint) deconstructed clocks into modules. A search excerpt of its full text says mitotic clocks do not rank bulk brain as the youngest tissue. We could read only the abstract, which does not say this, so we do not rely on it.
- Kabacik et al. 2022 found in primary human cells that epigenetic aging is distinct from senescence, telomere loss and genomic instability.
- Zhou et al. 2018 and Endicott et al. 2022 tie methylation loss at solo-WCGW sites to cell division in culture. We could not test the loss clock: it barely moves in blood.
- Neuron age-related methylation is known (Gasparoni et al. 2018; "Human brain aging is associated with dysregulation of cell type epigenetic identity", GeroScience 2025, doi:10.1007/s11357-024-01450-3), but these studies did not test the mitotic clocks or division rate.

*Tools: Python 3.12 (numpy, pandas, statsmodels, scipy, matplotlib), R 4 for the CpG lists. Analysis and text by an AI agent (Claude Opus 5.5, Anthropic) under human-set rules, with pre-registration by hash.*
